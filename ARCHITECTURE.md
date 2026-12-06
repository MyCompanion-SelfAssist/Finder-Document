# Finder — File & Directory Explorer: Architecture & Design

> **Next version:** the multi-machine design (central Server A + agents, RBAC v2, Excel, images) is proposed in [ARCHITECTURE-V2-MULTI-MACHINE.md](ARCHITECTURE-V2-MULTI-MACHINE.md).

Status: **Design proposal (pre-implementation)** · Date: 2026-12-04

This document covers the requirements analysis, the recommended architecture, the technology stack, the folder structures, the database design, the API design, the UI layout and the phased build plan. Code is written only after this design is agreed.

---

## 1. Requirements analysis: key decisions

| Concern | Decision | Why |
|---|---|---|
| Where data comes from | **Index plus live file system.** Metadata, symbols and small text content go into an index. Browsing, previews and log searches read the disk directly. | Searching the index is fast. Reading the disk live means browsing and log tails are never stale. |
| Log search | **Streamed from disk at request time and not indexed in full.** Results come back as NDJSON. | Logs are large and change constantly. Indexing them in full would make the database very large and leave it out of date. |
| Content search | SQLite **FTS5 with the `trigram` tokenizer** narrows down the candidate files. The exact match or regex is then checked against the file itself. | Trigram indexing finds substrings, not just whole words. Checking against the file gives exact line numbers and context. |
| Code symbols | Python uses `ast` (it parses the code and never runs it). JS, TS/TSX, Go, Rust, Java, Kotlin, C, C++, C#, PHP, Ruby, shell and YAML use **Tree-sitter** with declarative per-language rules; anything else falls back to regex extractors. | `ast` is exact for Python. Tree-sitter is language-aware (methods vs functions, receivers, nesting) and parses without running anything. Each grammar ships as a wheel, so nothing is downloaded at runtime. |
| JSON formatter | Pasted JSON is processed **in the browser, in a Web Worker**. JSON files on the server are loaded through the file API, with a size limit. | No round trip to the server, pasted data never leaves the browser, and the UI stays responsive on large documents. |
| "Open directory / file" | The browser never opens local paths itself. With **desktop integration** on (`FINDER_DESKTOP_INTEGRATION=true`, API on the user's own Mac), the API runs macOS `open` via `subprocess` with an argument list: folders in Finder, files **in a text editor** (`open -a <editor>` / `open -t`), PDFs and images in Preview, anything else only *revealed* (`open -R`). Without it, results open in the app's own browser and preview panel. Operator role; every call is audited. | Browsers cannot open arbitrary local paths. A default-app `open` could run a script or launch an app bundle, so files are only ever handed to an editor or viewer. |
| Read/write | **Read-only.** The API has no write endpoints at all. Write actions (rename, delete, mkdir) can come later behind a feature flag and the admin role. | Least privilege. Roots are also mounted read-only in Docker as a second layer of protection. |
| Background work | An in-process **job runner** (thread pool and job table) with **APScheduler** for scheduled scans, behind a `JobRunner` interface. | Runs on a single node with no Redis. It can be replaced by Celery or RQ when scaling out. |
| Database | **SQLite (WAL mode) first, PostgreSQL later.** A `SearchBackend` interface has two implementations: FTS5 on SQLite, and `pg_trgm` plus `tsvector` on PostgreSQL. | SQLite needs nothing to set up. Only the search backend depends on the database engine. |

### Path security model (the most important rule)

* The client **never sends absolute paths**. Every reference is a `(root_id, relative_path)` pair.
* The server resolves paths with `os.path.realpath`, then requires `os.path.commonpath([root_real, target_real]) == root_real`. This also stops symlinks that point outside the root.
* It rejects NUL bytes, absolute paths, drive letters and `..` left over after normalisation, and it checks user permissions on the root.
* One function, `resolve_safe_path()` in `core/security/paths.py`, is the **only** way code reaches the file system. A test suite tries traversal attacks against it: `../`, encoded variants, symlink escapes and Unicode tricks.
* Discovered files are never run, imported or `eval`'d.

---

## 2. Technology stack

### Frontend
| Area | Choice |
|---|---|
| Framework | Vue 3 (Composition API, `<script setup>`), **TypeScript**, Vite |
| UI library | **PrimeVue 4** (Aura theme). It has a strong DataTable (virtual scroll, lazy paging), Tree, TreeTable, Toast, ConfirmDialog, Splitter and Breadcrumb, plus dark mode |
| Styling | **Tailwind CSS** for layout and spacing, with PrimeVue design tokens for components |
| State and routing | Pinia, Vue Router |
| HTTP | Axios (interceptors for auth refresh, error toasts and request IDs) |
| Code and text viewing | **CodeMirror 6**: virtualised so it handles large files, highlights about 40 languages (grammars load on demand), has a line gutter, shows search marks and lints JSON. Eleven code themes (GitHub, One, Solarized, Xcode, Dracula, Monokai, Nord, Tokyo Night), defined as palettes in code; users pick one per app mode. |
| Charts | Chart.js (through PrimeVue Chart) |
| Icons | PrimeIcons, or Lucide |
| Tests | Vitest and Vue Test Utils; Playwright for end-to-end tests (Phase 5) |

*Alternatives considered:* Naive UI is very good for TypeScript but has a weaker data table. Element Plus is mature but looks dated. Vuetify is heavy and Material-styled. PrimeVue has the most complete set of admin-dashboard components.

### Backend
| Area | Choice |
|---|---|
| Runtime | Python 3.11+ |
| API | FastAPI, Pydantic v2, `pydantic-settings` |
| ORM and migrations | SQLAlchemy 2.0 (typed), Alembic |
| Authentication | JWT access tokens (30 min by default, bound to a session id checked on every request) and rotating refresh tokens in an httpOnly cookie; password hashing with `argon2-cffi`; account lockout after 5 failures, per-IP throttle, every attempt recorded |
| Scheduling | APScheduler |
| File watching (optional) | `watchdog`, for near-real-time incremental indexing |
| Logging | Standard-library `logging` with a JSON formatter, request-ID middleware and an audit trail in the database |
| Tests | pytest, httpx `TestClient`, `tmp_path` fixture trees |
| Quality | ruff, mypy (strict on `core/`) |

---

## 3. System architecture

```
┌──────────────────────────── Frontend (Vue 3 SPA) ────────────────────────────┐
│ Dashboard │ Global Search │ Files │ Folders │ Code │ Logs │ JSON │ History │  │
│ Scans │ Monitoring │ Settings          Pinia stores · Axios API clients      │
└───────────────────────────────┬──────────────────────────────────────────────┘
                                │ REST /api/v1  (JSON + NDJSON streams)
┌───────────────────────────────▼──────────────────── API layer (FastAPI) ─────┐
│ auth · users · roots · fs · search · code · logs · json · history · scans ·  │
│ dashboard · system · settings · audit      (routers = thin, validate + call) │
└───────────────────────────────┬──────────────────────────────────────────────┘
┌───────────────────────────────▼──────────────── Business logic (services) ───┐
│ SearchEngine  DirectoryScanner  FileIndexer  LogParser  CodeAnalyzer         │
│ JsonProcessor PermissionManager  PreviewService  StatsService                │
└──────────┬───────────────────────────┬───────────────────────────┬───────────┘
┌──────────▼──────────┐  ┌─────────────▼─────────────┐  ┌──────────▼──────────┐
│ Data layer          │  │ Infrastructure            │  │ File system access  │
│ SQLAlchemy repos    │  │ JobRunner + APScheduler   │  │ resolve_safe_path() │
│ SearchBackend       │  │ TTL cache · error handler │  │ streaming readers   │
│ (FTS5 | pg_trgm)    │  │ JSON logging · audit      │  │ type detection      │
└─────────────────────┘  └───────────────────────────┘  └─────────────────────┘
```

Rules for the layers:
* **Routers** only validate input, check permissions through dependencies and call a service. They contain no business logic.
* **Services** contain no FastAPI imports, so they can be tested and reused from jobs.
* **Repositories** own all SQL. Services depend on the `SearchBackend` *interface*, never on a specific database engine.
* Modules talk to each other only through service interfaces, never through each other's models.

### Scanning and indexing flow
1. `ScanJob` is created (manual or scheduled; full or incremental) and queued on the `JobRunner`.
2. `DirectoryScanner` walks the tree iteratively with `os.scandir`, skips exclude globs, does not follow symlinks by default, and reports progress every N entries.
3. For each entry it compares `(size, mtime_ns, inode)` with the stored row. Unchanged entries are skipped, which makes incremental scans cheap. New or changed entries are upserted and queued for content work.
4. `FileIndexer` classifies each file (extension, then a content sniff that checks for NUL bytes in the first 8 KB). For a text file under `max_index_size` (default 2 MB), it stores the content in FTS. For code, `CodeAnalyzer` extracts symbols.
5. Rows not seen in this scan are marked `is_deleted` (soft delete; purged after N days).
6. A bottom-up pass computes each folder's `total_size`, `file_count` and `dir_count`.
7. Writes are batched in transactions of about 1,000 rows. A job can be cancelled between batches.

### Large file handling
* Previews read pages **by line**, using a sparse line-offset index stored for each file (one byte offset every 1,000 lines, cached). Opening line 2,000,000 jumps there directly instead of reading from the start.
* Log and content searches are **generators**: line by line, a `deque` for the lines before a match, a counter for the lines after, a result limit, a time budget and cancellation when the client disconnects. Results stream to the browser as NDJSON, so the first hits appear right away.
* There are hard limits on preview bytes, download size and index size, all configurable.

---

## 4. Folder structure

### Backend
```
backend/
├── pyproject.toml
├── alembic.ini
├── .env.example
├── app/
│   ├── main.py                    # app factory: middleware, routers, lifespan
│   ├── core/
│   │   ├── config.py              # Settings (pydantic-settings)
│   │   ├── logging.py             # JSON logging, request-id
│   │   ├── errors.py              # AppError hierarchy + handlers
│   │   ├── deps.py                # get_db, get_current_user, require_role
│   │   └── security/
│   │       ├── paths.py           # resolve_safe_path()  ← single FS gate
│   │       ├── passwords.py
│   │       ├── tokens.py
│   │       └── permissions.py     # PermissionManager (RBAC + root ACL)
│   ├── db/
│   │   ├── base.py  session.py
│   │   └── search_backend/        # base.py, sqlite_fts.py, postgres.py
│   ├── infra/
│   │   ├── jobs.py                # JobRunner interface + thread impl
│   │   ├── scheduler.py           # APScheduler wiring
│   │   ├── cache.py
│   │   └── fs/                    # streaming readers, type detection, line index
│   ├── modules/
│   │   ├── auth/       router.py service.py schemas.py
│   │   ├── users/      router.py service.py schemas.py models.py repository.py
│   │   ├── roots/      …
│   │   ├── fs/         router.py service.py schemas.py preview.py   # browse/stat/preview
│   │   ├── indexer/    scanner.py indexer.py classifier.py models.py
│   │   ├── search/     router.py service.py schemas.py query.py
│   │   ├── code/       router.py service.py schemas.py models.py
│   │   │               extractors/ (base.py, python_ast.py, regex_lang.py, registry.py)
│   │   ├── logs/       router.py service.py schemas.py parser.py   # level/timestamp parsing
│   │   ├── json_tools/ router.py service.py schemas.py
│   │   ├── history/    …
│   │   ├── scans/      router.py service.py schemas.py models.py
│   │   ├── dashboard/  router.py service.py schemas.py
│   │   ├── system/     router.py service.py schemas.py
│   │   ├── settings/   …
│   │   └── audit/      …
│   └── cli.py                     # create-admin, add-root, scan
├── migrations/
└── tests/
    ├── conftest.py                # app, client, fixture file tree, auth helpers
    ├── core/test_paths_security.py
    └── modules/<module>/test_*.py
```

### Frontend
```
frontend/
├── package.json  vite.config.ts  tailwind.config.ts  tsconfig.json
└── src/
    ├── main.ts  App.vue
    ├── router/            index.ts, guards.ts (auth, role)
    ├── layouts/           AppLayout.vue (sidebar + topbar), AuthLayout.vue
    ├── api/               http.ts (axios instance), stream.ts (NDJSON reader)
    ├── stores/            auth.ts, ui.ts (theme, sidebar), roots.ts
    ├── shared/
    │   ├── components/    PathBreadcrumb, ResultActions (Open Dir/Open File/Copy Path/Details),
    │   │                  FileIcon, SizeLabel, CodeViewer, FilterBar, EmptyState, StatCard
    │   ├── composables/   usePagination, useStreamSearch, useClipboard, useConfirm
    │   └── utils/         format.ts, highlight.ts, path.ts
    ├── modules/
    │   ├── dashboard/     views/ components/ store.ts api.ts types.ts
    │   ├── search/        …   (global search)
    │   ├── explorer/      …   (file + folder browsing, details drawer)
    │   ├── code/          …
    │   ├── logs/          …
    │   ├── json/          …   workers/json.worker.ts
    │   ├── history/       …
    │   ├── scans/         …
    │   ├── monitoring/    …
    │   └── settings/      …   (roots, users, preferences)
    └── tests/
```
Each frontend module owns its own views, components, Pinia store, API client and types. Module routes are lazy-loaded.

---

## 5. Database design

```
users            id PK · username UQ · full_name · email · password_hash · role_id FK(roles)
                 manager_id FK(users) · is_active · must_change_password · failed_attempts
                 locked_until · password_changed_at · deleted_at · created_at · last_login_at
roles            id PK · key UQ · name UQ · description · is_system
role_permissions role_id FK · permission · PK(role_id, permission)    -- catalog lives in code
refresh_tokens   id PK · user_id FK · token_hash UQ · family_id (= session) · ip · user_agent
                 expires_at · revoked_at
login_events     id PK · user_id FK NULL · username · success · reason · ip · user_agent · created_at
roots            id PK · name UQ · path UQ · is_enabled · include_globs JSON · exclude_globs JSON
                 follow_symlinks · max_index_size · scan_cron · last_scan_at
root_access      user_id FK · root_id FK · PK(user_id, root_id)        -- all but Super Admins see only granted roots

entries          id PK · root_id FK · parent_id FK(entries) · rel_path · name · ext
                 kind(file|dir|symlink) · category(code|log|json|text|data|binary|other)
                 language · size · mtime · inode · is_deleted · content_indexed · last_seen_scan_id
                 -- dirs: total_size · file_count · dir_count
                 UQ(root_id, rel_path) · IX(root_id, parent_id) · IX(name) · IX(ext) · IX(category)
                 IX(mtime) · IX(size)
entry_content    FTS5(content, tokenize='trigram'), rowid = entries.id      -- Postgres: tsvector + pg_trgm GIN
symbols          id PK · entry_id FK · name · kind(function|class|method|variable|constant|interface)
                 language · line · end_line · signature · parent_name   IX(name) · IX(kind)
line_index       entry_id FK · mtime · offsets BLOB                       -- sparse offsets for big files

scan_jobs        id PK · root_id FK · type(full|incremental) · trigger(manual|scheduled|watch)
                 status(queued|running|succeeded|failed|cancelled) · progress · started_at · finished_at
                 files_seen · added · modified · deleted · error_count · message
scan_errors      id PK · scan_id FK · rel_path · error · created_at
search_history   id PK · user_id FK · module · query · filters JSON · result_count · duration_ms · created_at
recent_access    user_id FK · entry_id FK · accessed_at · PK(user_id, entry_id)
shortcuts        id PK · user_id FK · root_id FK · rel_path · label · position
settings         key PK · value JSON · updated_at · updated_by
audit_logs       id PK · user_id · action · root_id · rel_path · status · ip · user_agent · details JSON · created_at
```
Notes: the tree is stored as an adjacency list (`parent_id`), so navigation is O(children). `rel_path` prefix queries cover recursive scopes. Paths are stored relative to the root, so a root can be moved by editing a single row.

---

## 6. API design (`/api/v1`)

All endpoints require a bearer token except `auth/login`. Errors use one shape: `{ "error": { "code", "message", "details", "request_id" } }`. Lists are paginated: `?page=&page_size=` returns `{ items, total, page, page_size }`.

| Area | Endpoint | Notes |
|---|---|---|
| Auth | `POST /auth/login` · `POST /auth/refresh` · `POST /auth/logout` · `GET /auth/me` | refresh token in an httpOnly cookie |
| Users (admin) | `GET/POST /users` · `GET/PATCH/DELETE /users/{id}` · `PUT /users/{id}/roots` | |
| Roots | `GET /roots` · `POST/PATCH/DELETE /roots/{id}` (admin) | the path is validated as an existing directory |
| File system | `GET /fs/list?root_id&path&sort&page` | live listing of a directory |
| | `GET /fs/stat?root_id&path` | metadata and details |
| | `GET /fs/tree?root_id&path&depth` | lazy tree nodes |
| | `GET /fs/preview?root_id&path&start_line&lines` | paged and size-limited; binary files refused |
| | `GET /fs/download?root_id&path` | streamed; size-limited; audited |
| | `POST /fs/reveal` | optional, admin-only, local mode only |
| Search | `GET /search?q&scope=files,folders,content,code,logs,json&mode=partial\|exact\|regex&case&ext&category&size_min&size_max&modified_from&modified_to&root_id` | global search, results grouped by scope |
| | `GET /search/files` · `GET /search/folders` | index-based, with filters |
| | `POST /search/content` | **NDJSON stream**: path, line, column, snippet |
| Code | `GET /code/symbols?name&kind&language&mode` | |
| | `POST /code/search` | keyword search in code; NDJSON with snippets |
| Logs | `GET /logs/files?q&root_id` | |
| | `POST /logs/search` | body: files or globs, keywords, mode, levels[], from, to, context, sort. Returns an **NDJSON stream** |
| | `GET /logs/context?root_id&path&line&before&after` | |
| JSON | `GET /json/file?root_id&path` | raw text with a size cap; formatting happens in the browser |
| | `POST /json/validate` | for documents too large for the browser |
| History | `GET /history?module` · `DELETE /history` · `DELETE /history/{id}` · `GET /history/recent-files` | |
| Scans | `POST /scans {root_id,type}` · `GET /scans` · `GET /scans/{id}` · `GET /scans/{id}/errors` · `POST /scans/{id}/cancel` | |
| Dashboard | `GET /dashboard/summary` | counts, storage by category, recent items, scan status, search activity (cached about 30 s) |
| System | `GET /system/health` (no auth; liveness) · `GET /system/metrics` · `GET /system/jobs` · `GET /system/errors` | |
| Settings | `GET /settings` · `PUT /settings` (`settings.manage`) | limits, retention, reveal mode, theme defaults |
| Shortcuts | `GET/POST/DELETE /shortcuts` | |
| Audit | `GET /audit?user&action&from&to` (`audit.view`) | |

Access is permission-based (since v2 Phase 2): built-in roles **Super Admin**, **Admin**, **Developer** and **Viewer**, plus custom roles. The catalog, the role contents and the scope rules (Admins manage only their assigned users; no privilege escalation) are in [API.md](API.md#roles-and-permissions).

---

## 7. UI/UX design

```
┌───────────────────────────────────────────────────────────────────────────────┐
│ ☰ Finder   [ 🔍 Global search…   (/ to focus) ▾scope ]     ◐ theme  🔔  👤 admin │  ← top bar
├──────────────┬────────────────────────────────────────────────────────────────┤
│ ▣ Dashboard  │ Home / projects / api / src                         ← breadcrumb │
│ 🔍 Search    │ ┌────────┬────────┬────────┬────────┬────────┐                   │
│ 📄 Files     │ │Folders │ Files  │ Logs   │ JSON   │Indexed │   ← stat cards    │
│ 📁 Folders   │ │ 12,408 │ 230,11 │  1,204 │    866 │ 244 k  │                   │
│ </> Code     │ └────────┴────────┴────────┴────────┴────────┘                   │
│ ≡ Logs       │ ┌─ Storage by type (donut) ─┐ ┌─ Search activity (7d line) ─┐   │
│ { } JSON     │ └───────────────────────────┘ └─────────────────────────────┘   │
│ ⟲ History    │ ┌─ Scan status ─────────────┐ ┌─ Recent files ──────────────┐   │
│ ⟳ Scans      │ │ ● /srv/app  running 64%   │ │ api/main.py      2 min ago  │   │
│ ◔ Monitoring │ └───────────────────────────┘ └─────────────────────────────┘   │
│ ⚙ Settings   │ Quick access:  [★ app logs] [★ configs] [★ src]                  │
└──────────────┴────────────────────────────────────────────────────────────────┘
```

**Explorer (files and folders):** the folder tree is on the left; the centre has a filter bar and a data table (name, path, size, modified, type, actions); a **details drawer** on the right shows metadata and a preview. Every result row uses the shared `ResultActions` component: *Open Directory · Open File · Copy Full Path · View Details*. "Open Directory" goes to the parent folder and highlights the row.

**Log explorer:** a filter panel (files or globs, keywords, level chips DEBUG, INFO, WARNING, ERROR, CRITICAL with colours, date-time range, mode, context lines). Results stream into a virtualised list grouped by file. Clicking a result opens a context view with the match centred and "load more above/below".

**Code explorer:** tabs for Symbols and Text search. Results show `path:line`, the kind badge and a highlighted snippet. Opening a result shows the file in CodeMirror scrolled to that line.

**JSON:** a split view with a CodeMirror input (line numbers, error markers) on one side and an output tab (formatted, tree or minified) on the other. The toolbar has Format, Minify, Validate, Copy, Expand all and Collapse all, and a search field.

**Shared patterns:** dark and light mode (follows the system setting, with a toggle); responsive layout (sidebar collapses under 1024 px); skeleton loaders; toasts for errors and successes; ConfirmDialog for destructive actions (clear history, cancel scan, delete root); keyboard shortcuts (`/` focuses search, `g f` opens Files, and so on); empty states with suggested actions.

---

## 8. Testing strategy
* **Backend:** unit tests per service; API tests per router with `TestClient` against a temporary SQLite database and a fixture tree built in `tmp_path`. A dedicated **security suite** covers traversal, symlink escape, access to roots the user is not granted, role enforcement and size limits. There are performance smoke tests on a generated tree of about 100k files and a 1 GB generated log.
* **Frontend:** Vitest for stores, composables and key components; Playwright for the main end-to-end flows (login → search → open file → copy path).
* **CI:** `ruff`, `mypy`, `pytest --cov`, `vue-tsc`, `vitest` and build.

## 9. Deployment
Docker Compose with two services. `api` runs uvicorn with one worker as a non-root user, on a read-only filesystem, with the database in a volume. `web` is nginx: it serves the static build, proxies `/api` without buffering (NDJSON streaming) and sets CSP and security headers. Roots are mounted **`:ro`**. Settings come from environment variables. Backups use SQLite's online backup API. The health endpoint drives the container healthchecks. Full details are in [DEPLOYMENT.md](DEPLOYMENT.md).

---

## 10. Phased plan and the result of each phase

| Phase | Builds | Done when |
|---|---|---|
| 1. Setup | Backend skeleton (config, logging, errors, database and migrations, `resolve_safe_path` with tests); Vue app skeleton (layout, sidebar, theme, router, Axios, auth placeholder) | `pytest` passes; `npm run dev` shows the shell; `/system/health` responds |
| 2. Core | Roots, scanner and indexer (incremental), fs browse and preview, folder and file explorer, global search (metadata and content) | Scan a real directory, browse it, search it, open results |
| 3. Specialised | Log explorer (streaming), JSON tools, code symbols and code search | Each module works end to end with tests |
| 4. Dashboard and UI | Dashboard stats, history, recent files, shortcuts, monitoring, scan management UI | Dashboard reflects live data |
| 5. Security and optimisation | Authentication, RBAC, root ACLs, audit log, scheduler, watchdog, caching, end-to-end tests | Security suite and end-to-end tests pass |
| 6. Deployment | Docker, nginx, production configuration, backup and restore, documentation | `docker compose up` gives a working deployment |

Note: authentication is wired as a **dependency from Phase 1**, starting as a stub that returns a development admin user. All routes are therefore protected by design, and Phase 5 replaces the stub with real authentication.

## 11. Open questions
1. **Deployment target:** ~~a personal tool on this Mac or a shared server?~~ **Answered:** a local tool on the user's Mac, pointed at an existing project directory, with Finder integration. Docker/server deployment remains supported.
2. **Scale:** roughly how many files across all roots? Below about 2 million, SQLite is fine; well above that, start with PostgreSQL.
3. **Write operations:** strictly read-only for good, or rename, move and delete later?
4. **Code languages** to prioritise, beyond Python, JS and TS.

---

## 12. As built: differences from this design

The design above was written before implementation. This section records where the build differs and why.

| Topic | Design | As built | Reason |
|---|---|---|---|
| UI library version | PrimeVue (latest) | **PrimeVue 4.5 + `@primeuix/themes` 2** | PrimeVue 5 requires a commercial license key and shows a banner without one. v4 is MIT-licensed and has the same components. |
| PostgreSQL | Second search backend (`pg_trgm`) | **Not implemented.** `PostgresSearchBackend` is a stub, and the API refuses to start on a non-SQLite URL. | SQLite + FTS5 met the performance targets. PostgreSQL stays an extension point. |
| Content search query | FTS `MATCH` restricted to the scope | FTS lookup in a **`MATERIALIZED` CTE**, then filtered by scope | Combining `rowid IN (scope)` with `MATCH` made SQLite probe FTS once per row: 4.5 s, against 15 ms with the CTE. |
| Migrations | Alembic | Alembic, **run automatically on start**; legacy `create_all` databases are stamped | One upgrade path for Docker and bare metal |
| Scaling | uvicorn workers | **One worker** | Scans, the scheduler and the login throttle are in-process. Running several workers would need a shared job queue and rate limiter, which no requirement called for yet. |
| File watching | Optional `watchdog` | **Not implemented**; scheduled incremental scans instead (per-root interval) | An incremental scan of ~50k files takes under 1 s, and watchers are unreliable on network and bind mounts. |
| Log search results | One hit per matching line | Filter-only searches return **one hit per record** (first line); keyword searches also match inside stack traces | Avoids counting one exception as N errors |
| Charts | Through PrimeVue Chart | Chart.js used directly (tree-shaken) | Smaller bundle and full control of accessibility (tooltips, `sr-only` table) |
| Testing and CI | pytest, Vitest, Playwright, mypy, coverage, CI | pytest (103), Vitest (15), `vue-tsc`, ruff, and a migration-drift test. Playwright was used for manual end-to-end runs, but **no browser suite or CI pipeline is in the repository yet**. | Next step: commit the end-to-end script and add a CI workflow. |

Additions not in the original design:

- the production secret-key check;
- request-id sanitising and `finder.security` logging of blocked paths;
- automatic scanning of `FINDER_INITIAL_ROOTS` on first start;
- `X-Request-ID` propagated through nginx;
- a Content-Security-Policy with no inline scripts (the theme bootstrap moved to `public/theme-init.js`).

Changes for the local-directory release (Local Directory Search & Explorer):

- **Desktop integration** (`app/infra/desktop.py`, `POST /fs/open`) replaces "Reveal on host": open file, open containing folder and reveal, `desktop.open` permission, audited, with the editor-only policy above.
- **Tree-sitter** symbol extraction for 14 languages plus `import` symbols; Python stays on `ast`.
- **Configuration** is its own category (YAML, TOML, INI, `.env*`, Dockerfile…), with YAML top-level keys as symbols.
- **Sensitive files** (`.env`, private keys, credentials, `*secret*`) are listed by name but never content-indexed, so content search cannot surface their values; the preview asks first.
- **Global search categories:** All, Folders, Files, Source code, Functions, Classes, Logs, JSON, Configuration, Other and Contents, with a lower-bound flag (`more`) where a search stops early.
- **Log levels** are the canonical DEBUG, INFO, WARNING, ERROR, CRITICAL; aliases (WARN, FATAL, CRIT…) are normalised.
- **Startup:** new `FINDER_INITIAL_ROOTS` get a full scan; roots that already exist get an incremental scan, so changes made while the app was stopped are picked up. Invalid paths are logged and skipped.
- **UI:** grouped sidebar with counts and a root switcher, breadcrumb header with Rescan, preview drawer, five actions on every result, neutral palette with a validated green accent (`#16825d` light, `#2fa57a` dark).

Question 1 in §11 is answered (local Mac tool). The others still use the defaults: scale up to a few million files, strictly read-only, and the languages listed in [API.md](API.md#code-code).
