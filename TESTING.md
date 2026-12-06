# Testing

## Running the suites

```bash
# Backend: 120 tests, about 2 s
cd backend
.venv/bin/pytest -q                      # everything
.venv/bin/pytest tests/modules/logs -q   # one module
.venv/bin/pytest -k traversal -v         # by name
.venv/bin/ruff check app tests           # lint
.venv/bin/alembic check                  # models and migrations in sync

# Frontend: 22 unit tests, plus type checking and a production build
cd frontend
npm test                # Vitest
npm run typecheck       # vue-tsc, strict
npm run build           # also type-checks
```

Run all of these before merging. They need no network access and no external services.

## How the backend tests work

`tests/conftest.py` sets the `FINDER_*` environment **before** the app is imported:

- a temporary SQLite database;
- `FINDER_ENVIRONMENT=test`, which stops the scheduler from starting;
- a fixed admin password and secret key.

It then builds one **fixture tree** for the whole session:

```
project/
  src/app.py  src/utils.js  src/server.go  src/nested/helper.ts     code with known symbols
  config/settings.json  config/broken.json                         valid and invalid JSON
  logs/app.log  logs/access.log                                    multi-line ERROR record, levels, timestamps
  docs/README.md   image.bin                                       text and binary
  node_modules/…                                                   must be excluded from the index
  escape_link -> /outside/the/root                                 symlink escape attempt
```

The test session never reads `backend/.env` (it is disabled in `tests/conftest.py`), so a local setup with real roots or desktop integration cannot change test results.

Session fixtures: `app_client` (FastAPI `TestClient`), `admin_headers`, and `root`, which registers the tree as a root and waits for the first full scan. Helpers: `wait_for_scan()` polls a scan job, and `ndjson()` decodes streamed responses. Tests run against the real HTTP layer and a real SQLite database; nothing is mocked except the file tree, which is real files in a temp directory.

## What is covered

| Area | File | Checks |
|---|---|---|
| **Path security** | `core/test_paths_security.py` | `..` (with `/` or `\` separators), absolute paths, drive letters, NUL bytes, over-long paths; symlink escape blocked, symlink inside the root allowed; `/data/root` vs `/data/root2` prefix confusion; normalisation |
| | `modules/fs/test_fs.py` | Traversal through every `/fs` endpoint returns 403 and is logged on `finder.security`; binary preview refused; downloads are attachments; reveal disabled by default |
| | `modules/fs/test_desktop.py` | Desktop integration with `subprocess` mocked: text files go to the configured editor or `open -t`, PDFs/images to the viewer, other types refused (`unsafe_to_open`), app bundles revealed instead of opened, endpoint 403 when disabled, traversal blocked, every action audited |
| | `modules/logs/test_logs.py` | Traversal through explicit log-file selection returns 403 before streaming starts |
| **Auth** | `modules/auth/test_auth.py` | Login returns permissions, bad password, invalid token, unauthenticated access, refresh rotation **and reuse detection** (a replayed refresh token ends that session and only that session), public health endpoint |
| **RBAC** | `modules/rbac/test_rbac.py` | A viewer sees only granted roots; others return 404; admin endpoints return 403; the last Super Admin cannot be removed; audit log records actions |
| **Users & roles** | `modules/users/test_users_rbac.py` | Built-in roles and the permission catalog; custom role create/update/delete (built-ins read-only, in-use role → 409); per-endpoint permission checks; **an Admin sees and manages only their own users and cannot assign roles above their own**; last Super Admin protected; **lockout after 5 failures → 423, unlock, login events and audit**; unknown and disabled users; admin reset → forced password change (other endpoints 403) → sessions ended; deactivate and soft delete end sessions; listing and ending sessions (revoked access tokens stop working at once); list filters; weak passwords rejected; **renaming a user** (old username stops working, audited), email validation and uniqueness, clearing fields; users edit their own name and email but not their username or role, and not while a password change is pending |
| **Roots** | `modules/roots/test_roots.py` | System directories rejected as roots, duplicates rejected; `FINDER_INITIAL_ROOTS` accepts paths with spaces, logs and skips missing ones, and does not duplicate on restart |
| **Scanning** | `modules/scans/test_scans.py` | Full-scan counts; incremental scan detects added, modified and deleted files; concurrent scan returns 409; excluded directories are not indexed |
| **Search** | `modules/search/test_search.py` | Name search (partial, exact, regex, case), relevance order, extension, category, size and path filters, folder search with aggregates, streamed content search, exact-word content match, global search per category (functions, classes, configuration, other), content totals flagged as lower bounds when capped, YAML keys as symbols, **secrets in `.env` never content-indexed** |
| **Code** | `modules/code/test_code.py` | Python AST extraction (classes, methods, constants), **extraction never executes code** (a source file whose top level writes a marker file is parsed, and the marker never appears), JS and Go extractors, import symbols, symbol search, code text search, outline |
| | `modules/code/test_treesitter.py` | Extractor choice per language; TS/TSX classes, methods, interfaces, type aliases, arrow-function consts, variables and imports; Go receivers as parents; Rust, Java, Ruby (top-level `def` is a function); YAML top-level keys only; malformed, deeply nested and oversized input stays bounded |
| **Logs** | `modules/logs/test_logs.py` | Timestamp and level parsing for ISO, CLF, syslog, JSON and `level=` formats; one hit per multi-line record for filter-only searches; keyword hits inside stack traces; date range; date sorting; context endpoint |
| **JSON** | `modules/json_tools/test_json.py` | Error line and column, format, minify, reading a JSON file under a root |
| **Misc** | `modules/misc/test_dashboard_history.py` | Dashboard totals, shortcuts, history and recent files, settings, system endpoints |
| **Platform** | `core/test_migrations.py` | Fresh database migrated to head; a legacy `create_all` database is stamped; idempotent restart; **models match migrations**; **a v1 database (admin/operator/viewer users, refresh tokens) upgrades to RBAC with users, roles and sessions intact** |
| | `core/test_config.py` | Production refuses a default or short secret key; access logs carry the request id; unsafe client request ids are replaced |

Frontend (Vitest, `src/**/*.spec.ts`):

| File | Checks |
|---|---|
| `modules/json/jsonTools.spec.ts` | Format and minify; error line and column for V8 and Firefox messages, including V8's position-less errors (located by the fallback scanner); truncated input; depth statistics |
| `shared/utils/utils.spec.ts` | Highlight span merging, byte and duration formatting, path helpers |
| `shared/codemirror/codemirror.spec.ts` | Every code theme palette is complete and valid, ids are unique, unknown ids fall back to the mode's default; every language the backend reports has a grammar; extension mapping; unknown languages fall back to plain text |
| `shared/utils/repeatSearch.spec.ts` | "Repeat search" rebuilds the right page and filters for file, log and global searches |

## Writing tests

- Put tests next to the module they cover: `tests/modules/<module>/test_*.py`.
- Use the shared `root` fixture for read-only checks. A test that changes files must create its **own** root in `tmp_path` (see `test_incremental_scan_detects_changes`), so the session tree stays stable for other tests.
- For each new endpoint that takes a path, add a traversal case (`"../x"`, plus a symlink pointing outside) that expects **403 `path_forbidden`**.
- For streamed endpoints, assert the event sequence: `match*`, then `progress*`, then a final `done`.
- Every bug fix gets a regression test. Examples: `test_level_filter_reports_each_record_once` and `test_access_log_carries_request_id`.

## Manual and end-to-end checks

There is no automated browser suite in the repository yet. Before a release, click through the UI against a realistic directory, or script it with Playwright:

1. Sign in. Dashboard totals match **Scan Management**.
2. **File Explorer**: name search with extension and size filters; the **File contents** tab streams results.
3. On any result, try all four actions: **Open directory** (the folder opens with the item highlighted), **Open file** (the viewer jumps to the line), **Copy full path**, **View details**.
4. **Folder tree** in Browse expands lazily and follows the breadcrumb.
5. **Code Explorer**: symbol search, the outline in the file viewer, the text-in-code tab.
6. **Log Explorer**: level chips, date range, sorting, the context dialog with "load more", and repeating a log search from **Search History**.
7. **JSON Formatter**: paste invalid JSON (the error line is marked), format, the tree view, search, copy and download.
8. Dark mode on every page, and a 390 px wide viewport (no horizontal scrolling).
9. Sign in as a viewer: only granted roots are visible, and admin pages are hidden.
10. **Users**: create a user with a generated password (shown once), sign in as them in a private window, and confirm the forced password change. Lock an account with five wrong passwords, check **Sign-in history**, and unlock it. End a session from **Sessions** and confirm that browser is signed out on its next request.
11. **Roles**: copy a built-in role, change its permissions, assign it, and confirm that the user's menu and pages follow.
12. The browser console has no errors. The single 401 from the session-restore refresh before login is expected.

## Performance checks

Rebuild a large synthetic tree and time the operations listed in [DEPLOYMENT.md §7](DEPLOYMENT.md#7-sizing). The reference numbers came from about 50k files and a 1,000,000-line log. A regression of more than 2× on name search (indexed) or the log filter (streaming) needs investigation. To see a query plan, set `FINDER_DEBUG=true` and use `EXPLAIN QUERY PLAN`. The content search relies on a `MATERIALIZED` CTE so that SQLite does not probe FTS once per row (`app/db/search_backend/sqlite_fts.py`).
