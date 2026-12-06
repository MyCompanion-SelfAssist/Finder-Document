# Finder REST API

The base path is `/api/v1`. Interactive OpenAPI docs are served at **`/api/v1/docs`**, and the raw schema at `/api/v1/openapi.json`. That generated schema is the authoritative, field-level reference. This page covers the conventions, security rules and the endpoints that need explanation.

## Conventions

### Authentication

1. `POST /auth/login` with `{"username", "password"}` returns `{"access_token", "token_type": "bearer", "expires_in", "user"}`. `user` is the same object as `GET /auth/me`: it includes `permissions` (the effective permission keys), `is_super_admin` and `must_change_password`. It also sets an **httpOnly refresh cookie** scoped to `/api/v1/auth`, with `SameSite=Strict`, and `Secure` in production.
2. Send `Authorization: Bearer <access_token>` on every other call. Access tokens last `FINDER_ACCESS_TOKEN_MINUTES` (30 by default).
3. When a call returns `401`, call `POST /auth/refresh` with no body; the cookie is sent automatically. You get a new access token and a **rotated** refresh cookie. Reusing an already-rotated refresh token revokes that whole token family, which logs out a stolen session.
4. `POST /auth/logout` revokes the refresh token and clears the cookie.

**Sessions.** Each sign-in starts a *session*: one refresh-token family. The access token carries its id (`sid`), and every request checks that the session is still active. Ending a session (`DELETE /auth/sessions/{id}`, or an admin action) signs that device out on its next request, not only at its next refresh. Reusing a rotated refresh token ends only the session it belongs to.

**Lockout.**

| Rule | Result |
|---|---|
| `FINDER_LOGIN_MAX_FAILURES` (5) consecutive wrong passwords for an account | Account locked for `FINDER_LOCKOUT_MINUTES` (15): `423 account_locked`, even with the right password. It unlocks by itself, or an admin unlocks it (`POST /users/{id}/unlock`). |
| More than 10 attempts for the same username and client IP within 5 minutes | `429 too_many_attempts` until the window passes |

Every attempt, successful or not, is recorded with its IP, user agent and reason (`GET /users/{id}/logins`). An unknown username and a wrong password return the same `401`.

**Forced password change.** When `must_change_password` is set (temporary password from an admin), every endpoint except `/auth/me`, `/auth/change-password`, `/auth/logout` and `/auth/refresh` returns `403 password_change_required`. New passwords need at least `FINDER_PASSWORD_MIN_LENGTH` (12) characters and must not equal the username (`400 weak_password`).

### Roles and permissions

Access is controlled by **permissions**. A role is a named set of them; each user has exactly one role. `GET /permissions` lists the catalog:

| Group | Permissions |
|---|---|
| Search & view | `search.files`, `search.content`, `search.code`, `logs.view`, `json.view`, `preview.files`, `preview.images`, `files.download` |
| Actions | `desktop.open`, `scans.run`, `excel.export`, `excel.import` |
| Administration | `users.view`, `users.manage`, `roles.manage`, `roots.manage`, `settings.manage`, `monitoring.view`, `audit.view` |

Built-in roles (read-only; copy one to make a custom role):

| Role key | Permissions |
|---|---|
| `super_admin` | All, always (including permissions added later). Sees every directory and every user. |
| `admin` | Developer + `scans.run`, `excel.import`, `users.view`, `users.manage`, `roots.manage`, `monitoring.view`, `audit.view` |
| `developer` | Viewer + `files.download`, `desktop.open`, `excel.export` |
| `viewer` | `search.files`, `search.content`, `search.code`, `logs.view`, `json.view`, `preview.files`, `preview.images` |

Rules enforced by the server:

- **Directory scope.** A Super Admin sees every root. Everyone else sees only the roots granted to them (`PUT /users/{id}/roots`). A root the user cannot access returns **404**, the same as a missing one, so its existence is not revealed.
- **User scope.** An Admin sees and manages only the users whose `manager_id` is the Admin. Other users return 404.
- **No escalation.** A user can only assign a role whose permissions are a subset of their own; `super_admin` can only be assigned by a Super Admin. Nobody can change their own role, status or manager.
- **Last Super Admin.** The last active Super Admin cannot be demoted, deactivated or deleted (409).
- **Deleting** a user is a soft delete: they cannot sign in, their sessions end, and their audit history is kept.

A missing permission returns `403 forbidden`. Each endpoint below lists the permission it needs; **signed in** means any active user.

### Paths

Files are always addressed as **`root_id` + `path`**, where `path` is relative to the root and uses `/` separators (`""` means the root itself). The server:

- rejects absolute paths, drive letters, `..` segments, NUL bytes and over-long paths;
- resolves symlinks and rejects any result outside the root.

Both cases return **403 `path_forbidden`** and are written to the server log.
- returns the absolute path only as display data (`full_path`) and never accepts one.

### Pagination

List endpoints take `page` (from 1) and `page_size` (1–500, default 50). They return:

```json
{ "items": [...], "total": 1234, "page": 1, "page_size": 50, "pages": 25 }
```

### Errors

Every error has the same shape. `request_id` matches the `X-Request-ID` response header and the server logs.

```json
{ "error": { "code": "path_forbidden", "message": "Path resolves outside the allowed root", "details": null, "request_id": "9f1c2a7d3b4e5f60" } }
```

| Status | Typical `code` |
|---|---|
| 400 | `weak_password`, `bad_request`, `invalid_pattern` (bad or unsafe regex), `empty_query`, `invalid_root`, `not_a_directory`, `not_a_file`, `root_disabled` |
| 401 | `unauthorized` (missing or invalid credentials or token), `token_expired` |
| 403 | `forbidden` (missing permission), `path_forbidden` (path outside the root or malformed), `password_change_required`, `session_revoked` |
| 404 | `not_found`, `http_404` (unknown route) |
| 409 | `conflict` (e.g. a scan is already running, removing the last Super Admin, or deleting a role still in use) |
| 413 | `file_too_large` |
| 415 | `unsupported_file` (e.g. a preview of a binary file) |
| 422 | `validation_error` (`details` lists the fields) |
| 423 | `account_locked` |
| 429 | `too_many_attempts` |

### Search modes

The search endpoints share these options:

| Field | Values |
|---|---|
| `mode` | `partial` (substring, the default), `exact` (whole name, or whole word in content), `regex` (Python `re` syntax) |
| `case_sensitive` | `false` by default |

Regexes are limited to `FINDER_MAX_REGEX_LENGTH` characters. Invalid patterns and patterns with nested quantifiers, such as `(a+)+`, are rejected with `invalid_pattern`. Every search stops after `FINDER_SEARCH_TIME_BUDGET_SECONDS` and reports `truncated: true`.

### Streaming responses (NDJSON)

Content, code-text and log searches can read many files, so they **stream** results as newline-delimited JSON (`Content-Type: application/x-ndjson`). Each line is one event:

| `type` | Fields | Meaning |
|---|---|---|
| `files` | `total` | (logs) number of files that will be searched |
| `match` | `root_id`, `root_name`, `rel_path`, `full_path`, `line`, `text`, `spans` (`[[start, end], ...]`), `before`/`after` (`[[line, text], ...]`); logs add `level`, `timestamp` | one matching line |
| `progress` | `files_scanned`, `files_total`, `total` | sent periodically |
| `file_error` | `rel_path`, `message` | one file could not be read; the search continues |
| `error` | `message` | the search failed; this is the last line |
| `done` | `total`, `files_scanned`, `files_matched`, `truncated`, `duration_ms`; logs add `levels` (counts per level) | the last line |

Cancel a search by closing the connection; the server stops reading files. Behind a proxy, disable response buffering for `/api/` (the shipped nginx config already does).

```bash
curl -N -H "Authorization: Bearer $T" -H 'Content-Type: application/json' \
  -d '{"q":"timeout","levels":["ERROR"],"context":2}' http://localhost:8080/api/v1/logs/search
```

---

## Endpoints

### Auth: `/auth`

| Method | Path | Notes |
|---|---|---|
| POST | `/auth/login` | `{username, password}` → token and refresh cookie. `401` wrong credentials, `423 account_locked`, `429 too_many_attempts`. |
| POST | `/auth/refresh` | Uses the cookie; rotates it |
| POST | `/auth/logout` | Ends the current session |
| GET | `/auth/me` | Current user, with `permissions` and `is_super_admin` |
| PATCH | `/auth/me` | `{full_name?, email?}`: edit your own profile. Other fields are ignored; only an administrator can change a username, role or access. Audited as `auth.profile_update`. |
| POST | `/auth/change-password` | `{current_password, new_password}`. Ends every other session and clears `must_change_password`. |
| GET | `/auth/sessions` | The user's active sessions: `{id, created_at, last_used_at, expires_at, ip, user_agent, current}` |
| DELETE | `/auth/sessions/{id}` | End one of your own sessions |

### Users: `/users`

| Method | Path | Permission | Notes |
|---|---|---|---|
| GET | `/users` | `users.view` | Paginated. Filters: `q` (name, username, email), `role` (key), `status` (`active\|inactive\|locked\|deleted`), `manager_id`. Each user has `role`, `role_name`, `status`, `is_locked`, `locked_until`, `must_change_password`, `manager_id`, `last_login_at`. |
| POST | `/users` | `users.manage` | `{username, full_name?, email?, role, manager_id?, root_ids?, password?, must_change_password?}`. Without `password` the server generates one, returns it **once** as `temporary_password`, and sets `must_change_password`. An Admin's new users are assigned to that Admin. |
| GET | `/users/{id}` | `users.view` | |

Profile fields on create and edit: `username` is 3–64 letters, digits, `.`, `_` or `-`, unique ignoring case. `email` must look like an address, is stored lowercase and is unique among accounts that are not deleted (409 otherwise). `full_name` and `email` are trimmed, and `""` clears them.
| PATCH | `/users/{id}` | `users.manage` | `{username?, full_name?, email?, role?, manager_id?, is_active?}` (`manager_id` only by a Super Admin). A new username takes effect at once (the old one stops working; the audit entry keeps `previous_username`). |
| DELETE | `/users/{id}` | `users.manage` | Soft delete; ends all sessions |
| POST | `/users/{id}/deactivate`, `/activate` | `users.manage` | Deactivating ends all sessions |
| POST | `/users/{id}/unlock` | `users.manage` | Clears the lockout and the failure counter |
| POST | `/users/{id}/reset-password` | `users.manage` | Returns `{temporary_password, must_change_password: true}` once; ends all of that user's sessions |
| GET / PUT | `/users/{id}/roots` | `users.view` / `users.manage` | `{root_ids: [...]}`. An Admin can only grant or remove roots they can see; grants outside their scope are kept. |
| GET | `/users/{id}/sessions` | `users.view` | Active sessions |
| DELETE | `/users/{id}/sessions/{sid}` | `users.manage` | Sign that device out |
| GET | `/users/{id}/logins` | `users.view` | Sign-in attempts, newest first; `success=true\|false`. `reason` is one of `ok`, `bad_password`, `locked`, `disabled`, `deleted`. |
| GET | `/users/{id}/activity` | `users.view` | The user's audit entries; `action` filter |

### Roles: `/roles`

| Method | Path | Permission | Notes |
|---|---|---|---|
| GET | `/permissions` | signed in | The catalog: `{key, label, description, group}` |
| GET | `/roles` | signed in | Roles with `permissions`, `is_system`, `user_count` |
| POST | `/roles` | `roles.manage` | `{name, description?, permissions: [...]}`; the key is derived from the name. Unknown permission keys → 422. |
| PATCH | `/roles/{id}` | `roles.manage` | Custom roles only (built-in → 403) |
| DELETE | `/roles/{id}` | `roles.manage` | Custom roles only; 409 while any user has it |

### Roots: `/roots`

| Method | Path | Role | Notes |
|---|---|---|---|
| GET | `/roots` | signed in | Accessible roots, with last scan, size and disk usage. Disabled roots only with `roots.manage`. |
| POST | `/roots` | `roots.manage` | `{name, path, exclude_globs?, follow_symlinks?, max_index_size?, scan_interval_minutes?, scan_now=true}`. The path must be an absolute, existing directory that the server can read (`invalid_root` otherwise). A root created by a user who is not a Super Admin is granted to them. |
| GET / PATCH / DELETE | `/roots/{id}` | signed in / `roots.manage` / `roots.manage` | Deleting removes the index, never files |

### File system: `/fs` (live disk access)

All of these take `root_id` and `path`. Permissions: `list`, `tree`, `stat` need `search.files`; `preview` needs `preview.files`; `download` needs `files.download`; `open` and `reveal` need `desktop.open`.

| Method | Path | Notes |
|---|---|---|
| GET | `/fs/list` | Directory listing; `sort` = `name\|size\|mtime\|type`, `desc`, `q` (name filter), `show_hidden`, pagination |
| GET | `/fs/tree` | Immediate subfolders only (lazy tree), with `has_children` |
| GET | `/fs/stat` | Details: size, times, permissions, owner, category, language, `indexed`, `previewable`, folder totals |
| GET | `/fs/preview` | Text window: `start_line`, `lines` (≤ `FINDER_MAX_PREVIEW_LINES`), `with_total`. Over-long lines are truncated. Binary files return 415. |
| GET | `/fs/download` | `Content-Disposition: attachment`, served as `application/octet-stream` and never rendered inline. Limited to `FINDER_MAX_DOWNLOAD_SIZE`. |
| POST | `/fs/open` | Only if `FINDER_DESKTOP_INTEGRATION=true`. Body `{root_id, path, action}` with `action` = `open_file\|open_folder\|reveal`. Runs macOS `open` on the API host (see below). Returns `{action, note}`; audited as `desktop.<action>`. |
| POST | `/fs/reveal` | Same switch. Equivalent to `/fs/open` with `action=reveal` (selects the item in Finder). |

`/fs/stat` also returns `sensitive: true` for files such as `.env`, private keys and credential files. These are listed by name but **never content-indexed**; the UI asks before previewing them.

**Desktop actions are deliberately narrow**, because `open` on macOS can launch whatever a file's default app is:

| Action | What runs | Refused / changed |
|---|---|---|
| `reveal` | `open -R <path>` (selects it in a Finder window) | never launches anything |
| `open_folder` | `open <dir>` | app/plugin bundles (`.app`, `Contents/Info.plist`…) are revealed instead, because opening them launches them |
| `open_file` | text-like files (code, logs, JSON, config, data, text): `open -a "$FINDER_DESKTOP_EDITOR"` or `open -t` (default text editor). PDFs and images: `open` (Preview) | any other type → `400 unsafe_to_open` (use reveal) |

Without the switch these endpoints return 403; on a non-macOS host `open_file` returns `409 desktop_unavailable`. The UI then falls back to in-app navigation and copy-path.

### Search: `/search` (index-backed)

`search.files` for names; `/search/content` needs `search.content`. In global search, the `content` scope needs `search.content` and the `functions`/`classes` scopes need `search.code`; scopes the user lacks are silently left out.

| Method | Path | Notes |
|---|---|---|
| GET | `/search` | Global search across the whole tree. `q`, `mode`, `case_sensitive`, `root_id`, `ext`, `scope` (repeatable: `folders, files, code, functions, classes, logs, json, config, other, content`), `limit` (≤ 100 per group). Each group returns `{total, items, more}`; `more: true` means the total is a lower bound (content search stops at `limit`). |
| GET | `/search/files` | Files by name, with filters: `ext` (repeatable), `category`, `size_min`/`size_max` (bytes), `modified_from`/`modified_to` (ISO 8601), `path_contains`, `root_id`/`path` (search within a folder), `sort` = `name\|size\|mtime\|path\|relevance` |
| GET | `/search/folders` | Same filters; results include recursive size and file and folder counts |
| POST | `/search/content` | **NDJSON**. `{q, mode, case_sensitive, root_id?, path?, ext[], category[], language[], context=2, max_results=500, max_per_file=50}`. The trigram index selects candidate files, then each one is verified line by line on disk. |

`category` is one of `code, log, json, config, data, text, image, archive, document, binary, other`. `config` covers YAML, TOML, INI, `.env*`, `.properties`, Dockerfile, Makefile, `requirements.txt` and similar.

### Code: `/code`

All need `search.code`.

| Method | Path | Notes |
|---|---|---|
| GET | `/code/languages` | Names of the languages with a symbol extractor |
| GET | `/code/symbols` | `q`, `mode`, `kind` (repeatable: `function, method, class, interface, variable, constant, import`), `language`, `root_id`/`path`, pagination. Each result has its signature, line and parent class. |
| POST | `/code/search` | **NDJSON** text search restricted to source files (`language[]`, `ext[]`) |
| GET | `/code/outline` | Symbols of one file (`root_id`, `path`) in line order |

Symbols are extracted statically. Python uses its `ast` parser; JavaScript, TypeScript/TSX, Go, Rust, Java, Kotlin, C, C++, C#, PHP, Ruby, shell and YAML (top-level keys) use **Tree-sitter** grammars; remaining languages fall back to pattern rules. **Source code is never imported or executed.**

### Logs: `/logs`

All need `logs.view`.

| Method | Path | Notes |
|---|---|---|
| GET | `/logs/levels` | `DEBUG, INFO, WARNING, ERROR, CRITICAL` (aliases such as `warn`, `fatal`, `crit` are accepted and normalised) |
| GET | `/logs/files` | Log files by name or glob (`q`, e.g. `*.log`, `app*`), newest first |
| POST | `/logs/search` | **NDJSON**. `{q?, mode, case_sensitive, files: [{root_id, path}]?, file_name?, root_id?, path?, levels[], date_from?, date_to?, context=2, sort: file\|date_desc\|date_asc\|relevance, max_results=1000, max_files=200}` |
| GET | `/logs/context` | Lines around one line: `root_id`, `path`, `line`, `before`, `after` (each up to 1000) |

Timestamps are recognised in ISO 8601, Apache/nginx common log, syslog and JSON-lines (`timestamp`/`time`/`@timestamp`) formats. Levels are recognised as uppercase words, `level=...`, `[warn]` and JSON `level` fields. Lines without a timestamp, such as stack-trace lines, belong to the record above them:

- **Filter-only searches** (level or date, no keyword) report each record once, at its first line. The trace is visible in `after` or through `/logs/context`.
- **Keyword searches** also match inside continuation lines, which inherit the record's level and time.

Sorting by date or relevance buffers up to `max_results` hits before sending them.

### JSON tools: `/json`

| Method | Path | Notes |
|---|---|---|
| GET | `/json/file` | `json.view`. Raw text of a JSON file under a root (≤ `FINDER_MAX_JSON_FILE_SIZE`). The UI formats it in the browser. |
| POST | `/json/validate` | `{text}` → `{valid, error?: {message, line, column}}` |
| POST | `/json/format` | `{text, indent=2, sort_keys=false, minify=false}` → `{result}` |

The web UI does all formatting locally in a Web Worker; these two endpoints are for API clients.

### History and shortcuts

| Method | Path | Notes |
|---|---|---|
| GET | `/history` | The user's searches; filter by `module` or `q` |
| DELETE | `/history`, `/history/{id}` | Clear (optionally by `module`) or remove one |
| GET | `/history/recent-files` | Files the user recently opened |
| GET / POST / DELETE | `/shortcuts`, `/shortcuts/{id}` | Quick-access pins: `{root_id, path, label}` |

### Scans: `/scans`

| Method | Path | Role | Notes |
|---|---|---|---|
| POST | `/scans` | `scans.run` | `{root_id, type: incremental\|full}` → 202 and the job. 409 if one is already running. |
| GET | `/scans` | signed in | History; filter by `root_id` and `status` (`queued, running, succeeded, failed, cancelled`) |
| GET | `/scans/{id}` | signed in | Progress: files seen, added/modified/deleted, errors, `progress` 0–1 |
| GET | `/scans/{id}/errors` | signed in | Unreadable paths, with reasons |
| POST | `/scans/{id}/cancel` | `scans.run` | Cooperative; already committed batches are kept |

**Incremental** scans re-read only entries whose size, mtime or inode changed, and soft-delete entries that disappeared. **Full** scans re-index everything. Roots with `scan_interval_minutes` are scanned automatically; the scheduler checks once a minute.

### Dashboard, system, settings, audit

| Method | Path | Role | Notes |
|---|---|---|---|
| GET | `/dashboard/summary` | signed in | Totals, storage by type, top extensions, per-root status, recent searches and files, 14-day activity, shortcuts |
| GET | `/system/health` | **none** | `{status, database, scheduler, version, uptime_seconds}`; 503 when unhealthy. Used for probes. |
| GET | `/system/metrics` | `monitoring.view` | Memory, CPU count, index and DB size, search latency per module (24 h) |
| GET | `/system/jobs` | `monitoring.view` | Running and queued background jobs |
| GET | `/system/errors` | `monitoring.view` | Recent application errors and failed scans |
| GET / PUT | `/settings` | signed in / `settings.manage` | `{default_theme, default_page_size, history_retention_days, show_hidden_files}` |
| GET | `/audit` | `audit.view` | A Super Admin sees everything; others see only entries by themselves and the users they manage. Actions: `auth.login` (successful and failed), `auth.lockout`, `auth.change_password`, `auth.profile_update`, `auth.session_revoke`, `user.create\|update\|delete\|activate\|deactivate\|unlock\|reset_password\|roots\|session_revoke`, `role.create\|update\|delete`, `root.create\|update\|delete`, `settings.update`, `scan.start\|cancel`, `file.download`, `desktop.open_file\|open_folder\|reveal`. Filter by `action`, `username`, `date_from`, `date_to`. Blocked path attempts go to the `finder.security` log. |
