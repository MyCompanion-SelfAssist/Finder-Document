# Finder v2: multi-machine architecture and development plan

Status (2026-12-05): **Phase 1 (plan) and Phase 2 (users and RBAC) are done**; the §12 defaults were accepted. Phases 3–10 are not built yet. This extends [ARCHITECTURE.md](ARCHITECTURE.md), which describes the current single-server system. Nothing here replaces a working feature. Each change below says how today's behaviour is kept.

---

## 0. The design in one screen

1. **Control plane and data plane are split.**
   - **Server A** is the control plane: web UI, API, users, permissions, machines, history, audit, notifications and the central database.
   - **Each machine's agent** is the data plane: it scans, indexes and searches its own disk.
   - Files and their index stay on the machine they belong to. Nothing is copied to Server A.
2. **Every machine is served by the same agent code, Server A included.** Server A's own directories are served by an **embedded agent** running inside the API process. Today's local Mac setup keeps working unchanged: it becomes a one-machine deployment called "This computer".
3. **Agents only connect outward**, over HTTPS/WSS to Server A. No agent machine opens a listening port, and Server A never reaches into a machine's disk.
4. **A root (directory) keeps its `root_id`, and a root now belongs to a machine.** Every existing API that takes `root_id` keeps its shape. The server routes each call to the right machine.
5. **RBAC becomes permission-based.**
   - Four built-in roles: Super Admin, Admin, Developer, Viewer. Custom roles are supported.
   - Access is also granted per machine and per root.
6. **Excel is for exchange, reporting and backup, never the primary database.**
   - Imports only touch configuration data, always run as a dry run first, never delete, and never carry passwords or machine secrets.
7. **PostgreSQL holds Server A's central data in production.**
   - SQLite stays the default for development and single-machine use.
   - SQLite is always used for each agent's local index.
8. **No Redis yet.** One API process holds the agent connections. Redis only becomes useful when the API needs several worker processes (§13).

---

## 1. Review of the current system

This maps each new requirement to what already exists, so nothing is built twice.

| Requirement | Exists today | Action |
|---|---|---|
| User CRUD, change password, last login, active flag | `modules/users`, `modules/auth`, Settings → Users panel | **Extend**: deactivate vs delete, reset password, details page, search/filter, activity |
| RBAC | Rank order `viewer < operator < admin`; per-user root grants (`root_access`) | **Replace** with permissions + roles; **migrate** existing users (§4.4) |
| Failed-login protection | In-memory throttle, 5 failures per (username, IP) per 5 min | **Persist**: `login_events`, account lockout, login history |
| Sessions | Rotating refresh tokens with reuse detection | **Extend**: list and revoke sessions |
| Audit log | `audit_logs` (actions, IP, user agent, root, path) | **Extend** with `machine_id`; activity views per user |
| Search history | `search_history` per user | **Extend**: machine filter, admin filter by user |
| Shortcuts ("Quick access") | `shortcuts` (folders and files) | **Becomes Favorites** (adds saved searches and machines); data migrated |
| Scheduled and incremental scans | Per-root interval, APScheduler, incremental scanner | **Extend**: cron schedules, remote machines, missed-run handling |
| File change detection | The scanner counts added/modified/deleted but does not record which files | **Add** `file_changes` history |
| Images | Classified as category `image`; open in Preview on the Mac | **Add** dimensions, thumbnails, viewer, gallery |
| Previews | Text/code (CodeMirror), JSON, logs | **Add** image, PDF, Markdown, CSV/TSV, XML views |
| Monitoring | Server A health page | **Extend** per machine; new Machine Monitoring page |
| Dashboard | Totals for one server | **Extend** across machines |
| Desktop "Open file / folder" | `infra/desktop.py` on the API host | **Becomes an agent capability**, so it runs on the machine that has the file |
| Code analysis | `ast` + Tree-sitter + regex | **Reused** unchanged, inside the agent core |
| Excel, machines, agents, notifications, duplicates | none | **New** |

The change touches these parts of today's code:
- **Root handles.** 40 backend module files use `root_id`. They stay valid because a root becomes machine-scoped and is routed.
- **Backend role checks.** Endpoints use 55 `CurrentUser`, 19 `AdminUser` and 7 `OperatorUser` dependencies. These become permission checks.
- **Frontend role checks.** 22 `hasRole()` calls become `can()`.
- **Database.** The single Alembic baseline is followed by incremental migrations.

---

## 2. Target architecture

```mermaid
flowchart LR
  subgraph Users["Users (any browser)"]
    B1[Browser]
  end
  subgraph A["Server A (control plane)"]
    NG[nginx<br/>HTTPS, static UI]
    API[FastAPI<br/>REST + browser WebSocket]
    GW[Agent gateway<br/>WSS endpoint]
    EA[Embedded agent<br/>Server A's own roots]
    SCH[Scheduler and jobs<br/>scans, exports, health]
    DB[(PostgreSQL<br/>central data)]
    EADB[(SQLite<br/>local index)]
  end
  subgraph MB["Machine B: Mac"]
    AB[finder-agent<br/>background service]
    IB[(SQLite index)]
    FB[/Project folders<br/>read-only/]
  end
  subgraph MC["Machine C: Windows / Linux"]
    AC[finder-agent]
    IC[(SQLite index)]
    FC[/D:\Projects<br/>read-only/]
  end
  B1 -- HTTPS --> NG --> API
  API --- DB
  API --- GW
  API --- EA --- EADB
  SCH --- API
  AB -- "outbound WSS<br/>(agent dials out)" --> NG
  AC -- outbound WSS --> NG
  NG --> GW
  AB --- IB
  AB --- FB
  AC --- IC
  AC --- FC
```

### 2.1 What lives where

| Data | Location | Why |
|---|---|---|
| Users, roles, permissions, sessions, login events | Central DB | One identity for every machine |
| Machines, hashed credentials, root configuration, access grants | Central DB | Server-side authorization |
| Search history, favorites, audit, notifications, export jobs | Central DB | Per user, cross-machine |
| Scan jobs (status mirror), file change history, machine stats snapshots | Central DB | Dashboards and history must work while a machine is offline |
| Duplicate-finder results | Central DB | Can span machines |
| File and folder index, symbols, full-text index, hashes, image metadata | **Agent's SQLite** | Data stays on its machine; search runs where the data is |
| Thumbnails | Agent disk cache (optional short-lived cache on Server A) | Generated next to the originals |
| File contents | **Never stored on Server A.** Previews and downloads are streamed through it on demand. | Privacy and storage |

For today's index tables (`entries`, `symbols`, `content_fts`), "moving to the agent" means the embedded agent gets its own SQLite file. The index can be rebuilt from disk, so a **rescan** fills it and no data migration is needed.

### 2.2 One interface for every machine

```text
MachineConnector (Protocol)
  ├─ EmbeddedConnector   in-process calls into finder_core (Server A's own roots)
  └─ RemoteConnector     RPC over the agent's WebSocket session
```

- **How a call is routed.** An endpoint resolves `root_id → machine → connector` and calls an operation from the fixed list in §2.3, such as `fs.stat` or `search.entries`.
- **Where today's code goes.** Today's services in `fs`, `search`, `code`, `logs`, `json_tools`, `indexer` and `scans` become the **agent core** (`finder_core`), which both connectors use. The same code therefore runs on Server A and on every agent.

### 2.3 Agent protocol

**Enrollment (one time per machine)**

```mermaid
sequenceDiagram
  participant Admin
  participant UI as Finder UI
  participant S as Server A
  participant Ag as Agent (Machine B)
  Admin->>UI: Register machine "MacBook" (OS: macOS)
  UI->>S: POST /machines
  S-->>UI: machine_id + one-time enrollment code (valid 24 h, shown once)
  Admin->>Ag: finder-agent enroll --server https://serverA --code XXXX-XXXX
  Ag->>S: POST /agent/enroll {code, hostname, os, agent_version}
  S-->>Ag: machine credential (256-bit secret; Server A stores only its hash)
  Ag->>Ag: save credential (OS keychain, else file readable only by its owner)
  Ag->>S: connect WSS /agent/ws (Authorization: Machine <id>:<secret>)
  S-->>Ag: hello-ack {session, protocol version, policies}
```

**Session**
- **Connecting.** The agent dials `wss://serverA/api/v1/agent/ws`. Its `hello` message carries the protocol version, OS, hostname, agent version, capabilities (desktop open on/off, Pillow available, etc.) and the roots it currently allows.
- **Message format.** Every message is a JSON envelope: `{id, type: request|response|chunk|end|error|event|cancel, op, payload}`.
  - Binary data (thumbnails, previews, downloads) goes in binary frames of at most 1 MiB, each tagged with its request id.
- **Heartbeat.** Every 30 s the agent sends counts by category, scan state, CPU/memory/disk, index size, queue depth and agent version. A machine is marked **offline** after 90 s with no heartbeat.
- **Flow control.**
  - At most 8 requests in flight per agent; at most 30 s per request (unary calls).
  - Streams may last longer, but each chunk must arrive within 30 s.
  - If the browser disconnects, Server A sends `cancel` and the agent stops the work.
- **Reconnects** use exponential backoff with jitter (1 s → 5 min).
- **Credential rotation.** Every 30 days, or when an admin clicks *Rotate*, Server A sends `credential.rotate` with a new secret. The agent stores it and acknowledges, and only then is the old secret revoked. A machine is never locked out halfway through.
- **Versioning.** Server A refuses incompatible protocol versions with a clear "update the agent" status rather than failing silently.

**Fixed operation list.** There is no generic "run" or "exec" operation, and nothing outside this list is accepted.

| Operation | Purpose | Limits |
|---|---|---|
| `fs.list`, `fs.tree`, `fs.stat` | Browse | Page size ≤ 1000 |
| `fs.preview` | Text window | Same limits as today's `/fs/preview` |
| `fs.read_bytes` | Download, PDF/image original | `max_download_size`, per-machine switch |
| `image.thumbnail`, `image.render` | Thumbnails and converted full-size images | Pixel and size caps (§6) |
| `search.entries` | Files and folders by name and filters | Page ≤ 100, offset ≤ 2000 |
| `search.content`, `code.search`, `logs.search` | Streamed line matches | Existing `max_results` and time budget |
| `code.symbols`, `code.outline` | Symbols | Existing limits |
| `logs.context`, `json.read` | Existing behaviour | Existing limits |
| `scan.start`, `scan.cancel`, `scan.status` | Indexing | One active scan per root |
| `hash.candidates` | Duplicate finder | Batched |
| `desktop.open` | Open file or folder **on that machine** | Agent opt-in, same safe policy as today (§2.5) |
| `roots.validate` | Check a proposed root against the agent's allowlist | — |

Events from the agent: `heartbeat`, `scan.progress`, `scan.finished` (with a batch of file changes), `error`.

### 2.4 Multi-machine search

```mermaid
sequenceDiagram
  participant U as Browser
  participant S as Server A
  participant M1 as MacBook agent
  participant M2 as Server B agent
  participant M3 as PC Office agent (offline)
  U->>S: GET /search?q=order&machines=all
  S->>S: authorize: machines and roots this user may search
  par fan-out with 5 s timeout per machine
    S->>M1: search.entries / code.symbols ...
    S->>M2: search.entries / code.symbols ...
  end
  Note over S,M3: offline: skipped, reported, not waited for
  M1-->>S: hits + totals
  M2-->>S: hits + totals
  S-->>U: merged groups, each hit tagged with machine,<br/>plus machines: {MacBook: ok, Server B: ok, PC Office: offline}
```

- **Merging.** Groups are merged by score, then by name. Totals are summed, and `more: true` is set if any machine stopped early.
- **Machine status.** Every response says which machines were searched, timed out, are offline or were not permitted, so a missing result is never silent.
- **Streamed searches** (contents, code text, logs) are interleaved into one NDJSON stream. Each hit carries `machine_id`, and each machine's `done` event is reported separately.
- **Paging.** Each machine returns its top `page × size` hits and Server A merges them. Deep pages are capped at offset 2000; narrow the search instead.
- **Offline machines are not searched.** An optional central name catalog would let offline machines answer name searches (§12, decision 1).

### 2.5 Previews, downloads and "Open" on remote machines

- **Preview, thumbnail and download** stream from the agent through Server A to the browser.
  - Server A authorizes the user.
  - The agent validates the path against its own allowlist.
  - Neither side trusts the other alone.
- **Open file / Open containing folder** execute **on the machine that has the file**, never on Server A. Three switches must all be on:
  1. the agent's local config has `desktop_integration = true` (off by default);
  2. the user has the `desktop.open` permission;
  3. the UI labels the action with the machine: **"Open on MacBook"**. If you are browsing from another computer, the window opens on that machine, not yours.
- **Fallback.** When any switch is off, the UI offers Preview and Download instead.
- **Opening policy per OS.** The rule from `infra/desktop.py` is kept: text goes to an editor, images and PDFs to a viewer, and anything else is only revealed, never run.
  - macOS: `open -a <editor>`/`open -t`, `open -R`.
  - Windows: `explorer /select,` to reveal; the configured editor or Notepad for text. `ShellExecute` is never used on unknown types.
  - Linux: `xdg-open` for folders only; a configured editor for text.

---

## 3. Security model

| Threat | Control |
|---|---|
| A user reaches another user's machine or directory | Per-request checks: permission + machine grant + root grant. A missing or unauthorized resource returns 404 (existing pattern) |
| Directory traversal | `resolve_safe_path` runs on Server A **and** inside the agent (shared core). Symlink escapes are blocked, as today |
| A compromised or misconfigured Server A asks for `/etc` | **The agent is the final authority.** Its local `agent.toml` lists `allowed_base_dirs`; roots outside it are refused. The UI can add roots only *inside* those bases |
| Stolen machine credential | Stored hashed on Server A; on the agent it lives in the OS keychain or an owner-only (0600) file. Rotation and revocation; disabling a machine closes its socket at once |
| Agent impersonation, or someone listening on the network | TLS only (`wss://`). Plain `ws://` is allowed only for `localhost` in development. Optional certificate pinning in `agent.toml` |
| Remote code execution | No exec operation; a fixed operation list validated by Pydantic on both ends; message size limits; the agent runs as a normal user, never root/Administrator |
| Discovered code executing | Unchanged: parse only (`ast`, Tree-sitter, regex). Never imported or run |
| Secrets in indexed folders | Unchanged: `.env`, keys and credentials are listed by name only, never content-indexed; preview asks first |
| Hostile images | Pillow decompression-bomb limit (`MAX_IMAGE_PIXELS`), 50 MP cap, byte caps, decoding in the agent only |
| Hostile SVG | Shown only through `<img>` (scripts never run there). Served with `Content-Security-Policy: default-src 'none'; sandbox` and `nosniff`; never inlined into the page |
| Hostile HTML/Markdown | HTML is shown as source, never rendered. Markdown is rendered with raw HTML disabled, then sanitized (DOMPurify) |
| Excel formula injection | Every exported cell starting with `= + - @` (or a tab/carriage return) is written as text with a leading `'` |
| Malicious Excel upload | `.xlsx` only, size cap (10 MB), openpyxl in read-only mode, no macros (`.xlsm` refused), formulas read as values |
| Brute force | Persistent lockout per account and per IP throttle (§4.3) |
| Search abuse, resource exhaustion | Token-bucket rate limits per user (search 60/min, downloads 30/min) and per machine (8 in flight) |
| Privilege escalation by Admins | An Admin cannot grant a permission they lack, cannot edit Super Admins, and can only manage users and machines assigned to them |
| Accountability | Every remote operation is audited: user, machine, root, path, action, result. Unauthorized attempts notify Super Admins |

---

## 4. Users and RBAC

### 4.1 Permission catalog

Permissions are defined in code; roles store which ones they include.

| Group | Permissions |
|---|---|
| Search and view | `search.files` (files, folders, global), `search.content`, `search.code`, `logs.view`, `json.view`, `preview.files`, `preview.images`, `files.download`, `duplicates.view`, `changes.view` |
| Actions | `desktop.open`, `scans.run`, `scans.schedule`, `excel.export`, `excel.import` |
| Administration | `users.view`, `users.manage`, `roles.manage`, `machines.view`, `machines.manage`, `roots.manage`, `settings.manage`, `monitoring.view`, `audit.view`, `notifications.receive` |

### 4.2 Built-in roles

| Permission | Super Admin | Admin | Developer | Viewer |
|---|:-:|:-:|:-:|:-:|
| Search, preview, images, logs, JSON, code | ✓ | ✓ | ✓ | ✓ (permitted resources only) |
| Download | ✓ | ✓ | ✓ | — |
| Open on machine (`desktop.open`) | ✓ | ✓ | ✓ | — |
| Run scans | ✓ | ✓ | — | — |
| Excel export | ✓ | ✓ | ✓ (only data they can see) | — |
| Excel import | ✓ | ✓ (assigned scope) | — | — |
| Users and access grants | ✓ all | ✓ assigned users | — | — |
| Machines and roots | ✓ all | ✓ assigned machines | — | — |
| Roles (custom) | ✓ | — | — | — |
| System settings | ✓ | — | — | — |
| Monitoring, audit, notifications | ✓ | ✓ (assigned scope) | — | — |

- **Custom roles** are any subset of the catalog, created by a Super Admin.
- **Built-in roles** cannot be deleted. Their permission sets can be viewed and copied but not edited, so upgrades stay predictable.

**Resource scope is separate from permissions.** A user sees a machine or root only if:
- they are a Super Admin;
- they have a grant on that machine (all its roots); or
- they have a grant on that root.

The existing `root_access` grants keep working.

### 4.3 Account security

- **Passwords.** Argon2id hashing (as today); minimum 12 characters, not equal to the username.
- **Reset by an admin.** A temporary password is shown once, and the user must change it at next login (`must_change_password`).
- **Lockout.**
  - After 5 failed logins in 15 min, the account is locked for 15 min.
  - Admins can unlock it early.
  - The per-IP throttle stays.
  - Both survive restarts, because they are stored in the database.
- **Sessions.** Each refresh-token family is a session with device, IP and last-used time. Users can revoke their own sessions; admins can revoke them for users in their scope.
- **Login history.** `login_events` records successes and failures with a reason (bad password, locked, disabled).
- **Deactivate vs delete.**
  - Deactivating blocks login and ends sessions immediately.
  - Delete is soft (`deleted_at`) so the audit trail stays intact.
  - A Super Admin can anonymize a deleted user.
  - The last active Super Admin can never be removed or demoted (today's rule, carried over).

### 4.4 Migration of existing users (no loss of access)

| Today | After migration |
|---|---|
| `admin` | Super Admin |
| `operator` | **"Operator"**, a custom role created by the migration: Developer + `scans.run`. Keeps today's exact abilities |
| `viewer` | Viewer |
| `root_access` grants | Kept as root grants on the embedded "This computer" machine |

---

## 5. Excel data management

### 5.1 Should Excel be the database? No.

| Criterion | Excel as primary store | Database + Excel exchange (**recommended**) |
|---|---|---|
| Concurrent users and agents writing | File locking and lost updates | Transactions |
| Integrity (unique usernames, foreign keys) | None | Enforced constraints |
| Partial writes or crashes | Corrupted workbook | Atomic commits, write-ahead log |
| Size | 1,048,576 rows per sheet; slow beyond ~100k | Millions of rows, indexed |
| Query speed (search, filters) | Full file read every time | Indexed queries in ms |
| Security (password hashes, tokens) | Anyone with the file sees everything | Secrets never leave the DB |
| Reporting, sharing, offline review | Excellent | Provided by export |

This matches your preference. **SQLite/PostgreSQL run the application; Excel is for reporting, exchange and backup.** A full *configuration* backup to Excel is supported. The authoritative backup is still the database backup (DEPLOYMENT.md §4), because Excel cannot hold hashes, secrets or the file index.

### 5.2 Worksheets

| # | Sheet | Export | Import | Match key | Notes |
|---|---|:-:|:-:|---|---|
| 1 | Users | ✓ | ✓ | `username` | No password column on export or import. New users get a temporary password, listed once in the import report |
| 2 | Roles & Permissions | ✓ | ✓ | role `name` | One row per role, one column per permission (✓/blank). Built-in roles are read-only |
| 3 | Machines | ✓ | ✓ | `machine_id`, else `name` | Metadata only. Credentials are never exported. New machines get enrollment codes in the import report |
| 4 | Directory Configurations | ✓ | ✓ | (`machine`, `path`) | Validated against the agent's allowlist when the machine is online, else marked "pending validation" |
| 5 | Folder Inventory | ✓ | — | — | Derived from the index; re-created by scanning |
| 6 | File Inventory | ✓ | — | — | Split into `File Inventory (2)`… past 1,000,000 rows |
| 7 | Code Search Results | ✓ | — | — | Exported from a search, capped at 100k rows |
| 8 | Log Search Results | ✓ | — | — | Same |
| 9 | Search History | ✓ | — | — | Append-only history |
| 10 | Scan History | ✓ | — | — | Append-only history |
| 11 | User Activity Logs | ✓ | — | — | Audit is never importable (tamper-proof) |
| 12 | System Configuration | ✓ | ✓ | setting `key` | Only settings the importer could edit in the UI |

### 5.3 Import pipeline (safe by construction)

1. **Upload.** `.xlsx` only, ≤ 10 MB, opened read-only. Formulas are read as their stored values.
2. **Parse and validate** with the same Pydantic schemas the API uses. Each row gets one of: `create`, `update`, `unchanged`, `error` (with cell reference, e.g. `Users!C14: invalid email`).
3. **Dry-run report.** Counts and a row-by-row diff (old value → new value) appear on screen, and the same report can be downloaded as `.xlsx` with an `Errors` column.
4. **Apply**, only after explicit confirmation, choosing a mode:
   - **Add only** (default): existing records are never touched.
   - **Add and update**: changed fields only. Blank cells mean "leave as is", never "clear".
   - **Never delete.** Removing a row from the sheet does nothing.
5. **Integrity checks.**
   - Everything happens in **one transaction**: all rows apply, or none do.
   - **Optimistic concurrency**: if a record changed after the dry run, the apply stops and asks for a new dry run.
   - A **database snapshot** is taken before apply (SQLite online backup; on PostgreSQL the transaction plus regular backups).
   - **Permission checks per row**: an Admin cannot import a Super Admin or grant permissions they lack.
6. **Audit.** One `excel.import` record with counts, plus per-record audit entries as with UI edits.

### 5.4 Export

- **Choosing data.** Pick sheets and filters (date range, machine, root, user, category) and export all matching records. Tables in the UI also offer **Export selected** (ticked rows) and **Export filtered** (current filters).
- **Memory.** Written with openpyxl in write-only (streaming) mode, so memory stays flat on large inventories.
- **Formatting.** Header row frozen, column widths set, ISO timestamps (UTC, plus local time in a second column), formula-injection escaping.
- **Templates** (`GET /excel/templates/{sheet}`):
  - a header row, with dropdowns for roles, OS and yes/no;
  - a `README` sheet explaining each column;
  - a hidden `_meta` sheet with the schema version, so old templates are detected.
- **Scheduled exports** (`excel_export_jobs`):
  - each has a name, sheets, filters, cron schedule, retention (keep last N) and owner;
  - files are written under Server A's data directory and listed in the UI for download;
  - a failure notifies the owner.

---

## 6. Images and previews

- **Recognised formats:** PNG, JPG/JPEG, GIF, WEBP, BMP, SVG, TIFF, ICO.
  - During scans the agent reads **only the header** (Pillow) to record width, height, format and animation.
  - SVG size comes from its `viewBox`/`width`/`height`, parsed with defusedxml.
- **Image search.** Files with category `image` get extra filters: extension, size, date, and **width/height range**. They work across machines like any other search.
- **Thumbnails.**
  - Generated by the agent on demand at 256 px and 1024 px, as WebP.
  - EXIF orientation is applied.
  - Cached on the agent's disk, keyed by (root, path, mtime, size); the cache has a size cap (default 1 GB, least recently used dropped first).
  - The gallery never loads originals.
- **Full-size view.**
  - PNG, JPEG, GIF and WebP originals are streamed (subject to caps).
  - TIFF, BMP and ICO are converted to PNG/WebP by the agent, because browsers can't show them reliably.
  - SVG is served as described in §3.
- **Image viewer.** Fit / 100%, zoom (wheel, buttons, keyboard), rotate 90° (view only; the file is never changed). Details shown: dimensions, size, format, full path, machine, modified date. Actions: Copy path, Open containing folder (on that machine), Download.
- **Gallery.**
  - Grid and list layouts.
  - Lazy loading with infinite scroll and an "N of M" indicator; the backend pages with a cursor.
  - Filters as in image search, grouped by folder or not.
- **Other previews.**

  | Type | Preview |
  |---|---|
  | TXT, code (Python, JS, TS, HTML, CSS, SQL…), XML, logs | CodeMirror with highlighting (existing) |
  | JSON | Existing formatter / tree view |
  | Markdown | Rendered (sanitized), with a *Source* toggle |
  | CSV/TSV | Table of the first 1,000 rows, with a *Source* toggle |
  | PDF | The browser's own PDF viewer in a sandboxed frame, streamed through Server A, ≤ 50 MB |
  | HTML | Source view only |
  | Office files | Metadata only (later: text extraction) |

---

## 7. Other modules

| Module | Design |
|---|---|
| **Favorites** | `shortcuts` becomes `favorites` with `type` = `folder \| file \| search \| machine`; the migration copies existing shortcuts. A saved search stores its query, module and filters. Shown on the dashboard and in a sidebar section |
| **Duplicate file finder** | A background job per scope (machines/roots, minimum size, default 1 KB). It goes from cheap to expensive: (1) group by size from the index; (2) for size collisions the agents compute a partial hash (first and last 64 KB); (3) full SHA-256 only for partial collisions. Hashes are cached in the agent index by (path, mtime, size). Cross-machine groups are matched centrally on (size, sha256). The results page shows groups, locations, wasted space and Copy path / Open folder. **Nothing is ever deleted** |
| **File change monitoring** | The scanner already detects added, modified and deleted files. It will now send them in `scan.finished`, stored in `file_changes` with 90-day retention. Above 10k changes in one scan, only per-directory counts are kept for the excess. Pages: change timeline with filters (machine, root, folder, type, date), and per-directory change counts. Change detection stays scan-based, not file-watcher-based (ARCHITECTURE.md §12 explains why) |
| **Search history** | Adds `machine_ids` and the per-machine result status. Filters: user (admins), machine, module, date, text. "Search previous results" means searching your history and re-running a query with one click; result lists are not stored, to save space |
| **Notification center** | `notifications` and per-user read state. A bell in the header and a page. Updates arrive over the browser WebSocket, with 30 s polling as a fallback. Recipients: users with `notifications.receive` whose scope covers the machine. Triggers: machine offline > 5 min, agent auth failures, scan failed or > 100 scan errors, indexing failure, unauthorized access attempts (403/404 bursts), agent disk < 5% free, index DB > configured size, scheduled export failed. Email and webhooks later |
| **Scheduled scanning** | Per root: cron expression (or the existing interval), type incremental/full, optional time window. Runs on Server A's scheduler and sends `scan.start` to the agent. If the machine is offline the run is marked **missed** and, if configured, runs when it reconnects. Manual scans and scan history as today, plus a machine column |
| **Machine Monitoring page** | Table: status, last heartbeat, agent version, OS, CPU/memory/disk, index size, roots, active scans, request latency (p50/p95), error rate. Detail page: 24 h heartbeat chart, recent errors, credential age, Rotate / Disable / Remove |
| **Dashboard** | Adds: machines total/online/offline, indexed folders/files/images/code/logs/JSON across machines (last known values for offline machines, with their age), last sync time, active scans, agent health list. Plus a **machine selector** (All machines / each machine) that drives the totals and the global search bar |

---

## 8. Data model

### 8.1 Central database (ERD)

```mermaid
erDiagram
  USERS ||--o{ SESSIONS : has
  USERS ||--o{ LOGIN_EVENTS : logs
  ROLES ||--o{ USERS : assigned
  ROLES ||--o{ ROLE_PERMISSIONS : grants
  USERS ||--o{ USER_MACHINE_ACCESS : granted
  USERS ||--o{ ROOT_ACCESS : granted
  USERS ||--o{ MACHINE_ADMINS : administers
  USERS |o--o{ USERS : manages
  MACHINES ||--o{ USER_MACHINE_ACCESS : ""
  MACHINES ||--o{ MACHINE_ADMINS : ""
  MACHINES ||--o{ MACHINE_CREDENTIALS : authenticates
  MACHINES ||--o{ MACHINE_HEARTBEATS : reports
  MACHINES ||--o{ ROOTS : owns
  ROOTS ||--o{ ROOT_ACCESS : ""
  ROOTS ||--o{ SCAN_JOBS : scanned
  ROOTS ||--o{ SCAN_SCHEDULES : scheduled
  SCAN_JOBS ||--o{ SCAN_ERRORS : records
  SCAN_JOBS ||--o{ FILE_CHANGES : detects
  USERS ||--o{ SEARCH_HISTORY : runs
  USERS ||--o{ FAVORITES : saves
  USERS ||--o{ AUDIT_LOGS : acts
  NOTIFICATIONS ||--o{ NOTIFICATION_READS : read
  USERS ||--o{ NOTIFICATION_READS : ""
  USERS ||--o{ EXPORT_JOBS : owns
  EXPORT_JOBS ||--o{ EXPORT_FILES : produces
  USERS ||--o{ IMPORT_RUNS : performs
  DUPLICATE_SCANS ||--o{ DUPLICATE_GROUPS : finds
  DUPLICATE_GROUPS ||--o{ DUPLICATE_MEMBERS : contains
```

### 8.2 Table definitions (new and changed)

Every table has `id` (PK) and `created_at`/`updated_at` unless noted. Timestamps are UTC.

| Table | Columns | Notes |
|---|---|---|
| `users` *(changed)* | + `role_id` FK roles, + `full_name`, + `manager_id` FK users NULL, + `must_change_password` bool, + `failed_attempts` int, + `locked_until` ts NULL, + `deleted_at` ts NULL; `role` (string) dropped after migration | `username` unique; `is_active`, `last_login_at` kept |
| `roles` | `name` unique, `description`, `is_system` bool | 4 built-in + migrated "Operator" |
| `role_permissions` | `role_id` FK, `permission` str; PK(role_id, permission) | Permission keys validated against the catalog in code |
| `sessions` *(was `refresh_tokens`)* | + `family_id`, `user_agent`, `ip`, `last_used_at`, `revoked_at` | Rename via migration; reuse detection unchanged |
| `login_events` | `user_id` NULL, `username`, `success` bool, `reason`, `ip`, `user_agent` | Indexed (user_id, created_at), (ip, created_at); 180-day retention |
| `machines` | `machine_uid` uuid unique, `name` unique, `os` (macos/windows/linux), `hostname`, `agent_version`, `status` (pending/online/offline/disabled), `is_enabled`, `capabilities` JSON, `allowed_base_dirs` JSON (reported by agent), `last_seen_at`, `last_ip`, `is_embedded` bool | One row `is_embedded=true` = "This computer" |
| `machine_credentials` | `machine_id` FK, `secret_hash`, `kind` (enrollment/credential), `expires_at`, `revoked_at`, `last_used_at` | Enrollment codes: single use, 24 h |
| `machine_admins` | PK(`user_id`, `machine_id`) | Admin scope |
| `user_machine_access` | PK(`user_id`, `machine_id`) | Grants all roots of a machine |
| `machine_heartbeats` | `machine_id`, `cpu`, `mem`, `disk_free`, `index_bytes`, `queue`, `latency_ms`, `stats` JSON | 1 per minute kept 24 h, then hourly rollups kept 30 days |
| `roots` *(changed)* | + `machine_id` FK (existing rows → embedded machine); `name` unique **per machine**; + `stats` JSON (last known counts), + `validation` (ok/pending/refused) | `path` stays the machine-local path |
| `root_access` | unchanged | |
| `scan_jobs` *(changed)* | + `machine_id`, + `missed` bool, + `schedule_id` | |
| `scan_schedules` | `root_id`, `cron`, `type`, `window_start/end`, `run_missed` bool, `is_enabled` | Existing `scan_interval_minutes` kept as a shortcut |
| `file_changes` | `machine_id`, `root_id`, `scan_id`, `rel_path`, `change` (added/modified/deleted), `size_before/after`, `mtime_before/after`, `detected_at` | Indexed (root_id, detected_at); 90-day retention |
| `search_history` *(changed)* | + `machine_ids` JSON, + `machine_status` JSON | |
| `favorites` *(was `shortcuts`)* | `user_id`, `type`, `label`, `machine_id` NULL, `root_id` NULL, `rel_path` NULL, `search` JSON NULL, `position` | |
| `audit_logs` *(changed)* | + `machine_id` | Append-only |
| `notifications` | `type`, `severity`, `title`, `body`, `machine_id` NULL, `data` JSON, `dedupe_key` | De-duplicated within 10 min |
| `notification_reads` | PK(`notification_id`, `user_id`), `read_at` | |
| `export_jobs` | `owner_id`, `name`, `sheets` JSON, `filters` JSON, `cron` NULL, `retention` int, `last_run_at`, `last_status` | |
| `export_files` | `job_id` NULL, `owner_id`, `path`, `size`, `sheets`, `row_counts` JSON | Ad-hoc exports have `job_id` NULL; expire after 7 days |
| `import_runs` | `user_id`, `filename`, `mode`, `status` (validated/applied/failed/expired), `summary` JSON, `report_path`, `snapshot_path` | |
| `duplicate_scans` | `requested_by`, `scope` JSON, `min_size`, `status`, `groups`, `wasted_bytes` | |
| `duplicate_groups` / `duplicate_members` | `size`, `sha256` / `machine_id`, `root_id`, `rel_path`, `mtime` | Results only; never acted on |
| `settings` | unchanged | New keys: lockout policy, rate limits, retention, agent policy |

### 8.3 Agent index (SQLite, on each machine)

The existing `entries`, `symbols` and `content_fts` tables move here unchanged. `entries` gets these new columns:

- `width`, `height`, `image_format`, `animated` (images);
- `hash_partial`, `sha256`, `hash_mtime` (duplicate finder).

The agent also keeps `agent_meta` (schema version, machine id) and the thumbnail cache on disk.

---

## 9. API plan (additions)

Existing endpoints keep their paths. Where a `root_id` is accepted, it now routes to the root's machine. List and search endpoints gain `machine_id` (repeatable; omitted = all permitted machines).

| Area | Endpoints |
|---|---|
| Users | `GET /users?q=&role=&status=&machine_id=`, `POST /users`, `GET/PATCH /users/{id}`, `POST /users/{id}/deactivate\|activate\|unlock\|reset-password`, `DELETE /users/{id}` (soft), `GET /users/{id}/activity`, `GET /users/{id}/logins`, `GET/DELETE /users/{id}/sessions/{sid}`, `PUT /users/{id}/access` (machines and roots) |
| Me | `GET /auth/me` (+ permissions), `GET /auth/sessions`, `DELETE /auth/sessions/{sid}` |
| Roles | `GET /roles`, `GET /permissions`, `POST /roles`, `PATCH/DELETE /roles/{id}` (custom only) |
| Machines | `GET/POST /machines`, `GET/PATCH/DELETE /machines/{id}`, `POST /machines/{id}/enable\|disable\|rotate-credential\|enrollment-code`, `GET /machines/{id}/health`, `GET/POST /machines/{id}/roots` |
| Agent (machine auth only) | `POST /agent/enroll`, `WS /agent/ws` |
| Search | Existing `/search`, `/search/files`, `/search/folders`, `/search/content` + `machine_id`; responses add `machine` on each hit and a `machines` status map |
| Images | `GET /images` (gallery: cursor, filters incl. width/height), `GET /fs/thumbnail?root_id=&path=&size=256\|1024`, `GET /fs/image?root_id=&path=` (original or converted) |
| Files | `GET /fs/raw?root_id=&path=` (PDF/image streams, sandbox headers), `POST /fs/open` now routed to the owning machine's agent |
| Excel | `GET /excel/sheets`, `GET /excel/templates/{sheet}`, `POST /excel/export` (sheets, filters, ids) → file, `GET /excel/files`, `GET /excel/files/{id}`, `POST /excel/import` (upload → dry run), `POST /excel/import/{run}/apply`, `GET /excel/import/{run}/report`, `GET/POST/PATCH/DELETE /excel/schedules` |
| Favorites | `GET/POST /favorites`, `PATCH/DELETE /favorites/{id}` (replaces `/shortcuts`; the old path stays as an alias for one release) |
| Duplicates | `POST /duplicates/scans`, `GET /duplicates/scans/{id}`, `GET /duplicates/scans/{id}/groups` |
| Changes | `GET /changes?machine_id=&root_id=&path=&change=&from=&to=`, `GET /changes/summary` |
| Notifications | `GET /notifications`, `POST /notifications/read`, `WS /events` (browser: notifications, machine status, scan progress) |
| Schedules | `GET/POST /scans/schedules`, `PATCH/DELETE /scans/schedules/{id}` |
| Dashboard | `GET /dashboard/summary?machine_id=` (adds machine and image totals, last sync, agent health) |

API.md will be updated module by module as each phase ships.

---

## 10. Folder structure

```text
Finder/
├─ core/                      NEW: shared library used by Server A (embedded agent) and every agent
│  ├─ pyproject.toml          package: finder-core
│  └─ finder_core/
│     ├─ paths.py             resolve_safe_path (moved from backend/app/core/security)
│     ├─ classify.py          classifier, sensitive-file rules
│     ├─ extractors/          python_ast, treesitter, regex (moved)
│     ├─ index/               SQLite models, scanner, FTS, migrations (moved)
│     ├─ search/              entries, content, symbols, logs (moved)
│     ├─ logs/ json_tools/    parsers (moved)
│     ├─ images/              meta.py, thumbnails.py, convert.py (new)
│     ├─ hashing.py           partial and full hashes (new)
│     ├─ desktop/             macos.py, windows.py, linux.py (from infra/desktop.py)
│     └─ protocol/            Pydantic message and operation schemas, shared by both ends
├─ backend/                   central API (Server A)
│  └─ app/
│     ├─ core/                config, deps (permission dependencies), errors, logging, security
│     ├─ infra/               jobs, scheduler, cache, ratelimit.py (new)
│     ├─ connectors/          NEW: base.py, embedded.py, remote.py, router.py
│     ├─ gateway/             NEW: agent WebSocket endpoint, sessions, heartbeat monitor
│     └─ modules/
│        ├─ auth  users  audit  settings  history  dashboard  system   (extended)
│        ├─ roles             NEW: roles, permission catalog
│        ├─ machines          NEW: registration, credentials, roots per machine
│        ├─ fs  search  code  logs  json_tools  scans                   (now call connectors)
│        ├─ images            NEW: gallery, thumbnails, raw
│        ├─ excel             NEW: sheets/ (one exporter/importer per sheet), templates, schedules
│        ├─ favorites         RENAMED from shortcuts
│        ├─ notifications     NEW
│        ├─ duplicates        NEW
│        └─ changes           NEW
├─ agent/                     NEW: runs on each machine
│  ├─ pyproject.toml          package: finder-agent (depends on finder-core)
│  ├─ finder_agent/
│  │  ├─ __main__.py          CLI: enroll | run | status | doctor | install-service | uninstall-service
│  │  ├─ config.py            agent.toml: server URL, allowed_base_dirs, desktop_integration, limits
│  │  ├─ credentials.py       OS keychain (keyring) or owner-only file
│  │  ├─ connection.py        WSS client, reconnect/backoff, heartbeat, credential rotation
│  │  ├─ dispatcher.py        fixed operation table → handlers; validation; concurrency limits
│  │  ├─ handlers/            fs, search, code, logs, images, scans, hashes, desktop
│  │  ├─ health.py            CPU, memory, disk, index size
│  │  └─ service/             launchd.plist, finder-agent.service (systemd), windows-task.xml
│  └─ tests/
├─ frontend/src/
│  ├─ modules/
│  │  ├─ users  roles  machines  machine-monitoring  gallery  excel  favorites
│  │  ├─ notifications  duplicates  changes                               (new)
│  │  └─ dashboard  search  explorer  code  logs  json  viewer  scans  history  settings  (extended)
│  ├─ shared/components/      MachineSelect, MachineBadge, MachineStatusBar, ImageViewer, ImageThumb,
│  │                          PdfFrame, MarkdownView, CsvTable, PermissionGate, ImportDiffTable
│  └─ stores/                 auth (permissions, can()), machines, notifications
└─ docs/                      + AGENT.md (install per OS), SECURITY.md, EXCEL.md
```

---

## 11. Development plan

Each phase ends with:
- passing tests (backend, agent, frontend);
- `vue-tsc` and a production build;
- updated docs;
- a manual check in the browser.

Existing features must keep working at every step. All backend and frontend tests stay green throughout (after Phase 2: 120 backend, 15 frontend).

| Phase | Scope | Done when | Key tests |
|---|---|---|---|
| **1. Architecture** ✅ | This document; decisions in §12 confirmed | You approve the plan | — |
| **2. Users and RBAC** ✅ | Roles, permission catalog, migration of existing users, permission dependencies replacing `AdminUser`/`OperatorUser`, `can()` in the UI, lockout, login history, sessions, reset/deactivate/unlock, user pages (list, filters, details, activity) | All existing endpoints enforce permissions; old roles mapped; admin scope rules work | Permission matrix per endpoint, escalation attempts, lockout timing, last-super-admin guard, migration of a v1 database |
| **3. Database and Excel** | PostgreSQL support for central tables (CI runs tests on both SQLite and PostgreSQL), new central tables, Excel export (12 sheets), templates, import pipeline (dry run, apply, report), scheduled exports | Round trip: export → edit → import with no unintended changes | Formula injection, malformed files, blank-means-unchanged, optimistic-concurrency conflict, transaction rollback, 1M-row split |
| **4. Images and previews** | Image metadata in scanner, thumbnails, converted images, image viewer, gallery, PDF/Markdown/CSV previews | Gallery of the Trade project loads only thumbnails | Decompression bomb, SVG served safely, EXIF rotation, cache invalidation on change |
| **5. Agent core and agent** | Extract `finder_core`; embedded agent for Server A (index moves to its own SQLite, rebuilt by rescan); `finder-agent` CLI, config, connection, dispatcher, handlers; service files for macOS/Windows/Linux | Server A's own features work through the embedded agent; a standalone agent passes the same test suite | Shared tests run against both connectors; allowlist enforcement on the agent side; no exec path |
| **6. Machines** | Registration, enrollment, credentials and rotation, enable/disable/remove, roots per machine with agent validation, machine pages | A second agent (e.g. a Linux VM or Docker container) enrolls, appears online, and goes offline when stopped | Enrollment single use and expiry, revoked credential rejected, rotation without lockout |
| **7. Multi-machine search** | Fan-out and merge, machine selector, per-machine status in results, streamed search multiplexing, machine column everywhere | "All machines" search returns tagged results from 2+ agents with one offline | Timeouts, partial failures, ordering, pagination cap, permission filtering per machine |
| **8. Remote preview and access** | Previews, thumbnails, downloads and PDF through agents; Open/Reveal executed on the owning machine; "Open on <machine>" UI | Open from the browser on Server A opens the file on Machine B | Path checks on both sides, size caps, agent opt-in respected, audit entries |
| **9. Monitoring, notifications, scheduling** | Heartbeats storage and rollups, Machine Monitoring page, multi-machine dashboard, notification center, cron schedules and missed runs, file change history, duplicate finder, favorites, history filters | Pulling a machine's network cable produces an offline notification within ~2 min | Rule triggers, de-duplication, retention jobs, duplicate detection across machines |
| **10. Hardening and deployment** | Rate limits, security review (`/security-review`), load test (10 machines × 100k files), PostgreSQL production compose, agent installers and AGENT.md, SECURITY.md, backup/restore drill | Fresh install from the docs on all three OSes; security checklist passes | End-to-end suite (Playwright) committed; performance budget met |

**Phase 2 as built.** Endpoints, rules and error codes are in [API.md](API.md#roles-and-permissions). Differences from §4:

- Migration `0002` maps v1 `admin` → Super Admin and `viewer` → Viewer. v1 `operator` users get a custom role **Operator** (Developer + `scans.run`), created only if such users exist, so nobody loses or gains access.
- A session is one refresh-token family. The access token carries its id, so ending a session takes effect on the next request rather than at token expiry.
- Machine-level grants (`PUT /users/{id}/access`) wait for Phase 6; until then, directory grants use the existing `PUT /users/{id}/roots`.
- The Excel and image permissions (`excel.*`, `preview.images`) already exist in the catalog, so the roles are ready when Phases 3–4 add those endpoints.

**Order dependencies.**
- Phases 2 and 3 do not depend on agents, so they can ship and be used before the multi-machine work.
- The Machines sheet in Phase 3 exports only "This computer" until Phase 6.
- Image features are built in `finder_core` from Phase 4 onward, so agents get them automatically.

---

## 12. Decisions for you (my recommended defaults)

1. **Offline machines and search.**
   - **Default:** federated only. Offline machines are listed as "offline – not searched".
   - **Alternative:** agents also sync a *name-only catalog* to Server A, so offline machines still answer file and folder name searches (no contents, no preview). Adds central storage and sync code.
2. **Server A's own directories.**
   - **Default:** the embedded agent ("This computer"), so the current setup keeps working with no extra process.
   - **Alternative:** require a separate agent even on Server A.
3. **Where Server A runs, and how agents reach it.** Agents need an HTTPS URL they can reach.
   - **Default:** your Mac stays Server A for now (Phases 2–5). The URL decision comes in Phase 6: a private network such as Tailscale/WireGuard (no public exposure, recommended), or a public domain with a TLS certificate.
4. **Central database.**
   - **Default:** PostgreSQL in production compose; SQLite remains supported for single-machine and development.
5. **Remote "Open".**
   - **Default:** runs on the file's machine only when that agent opted in. Otherwise Preview/Download is offered.

## 13. Out of scope for now

- Write operations: rename, move, delete. The system stays read-only.
- Email/SMS notifications.
- File watchers (inotify/FSEvents).
- Several API worker processes; this would need Redis for routing agent sessions.
- Office document text extraction.
- SSO (OIDC/SAML).

Each can be added later without changing the architecture above.
