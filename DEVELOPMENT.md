# Development guide

## Setup

```bash
# Backend: Python 3.11+
cd backend
python3.11 -m venv .venv
.venv/bin/pip install -e ".[dev]"
cp ../.env.example .env        # optional; FINDER_* variables also work
FINDER_BOOTSTRAP_ADMIN_PASSWORD=dev-password-123 \
FINDER_INITIAL_ROOTS='["/absolute/path/to/some/project"]' \
.venv/bin/uvicorn app.main:app --reload        # http://127.0.0.1:8000/api/v1/docs

# Frontend: Node 20+
cd frontend
npm install
npm run dev                                     # http://localhost:5173 (proxies /api → :8000)
```

The development database is `backend/data/finder.db`. Delete it to start over; migrations recreate it, and the bootstrap admin and initial roots are seeded again.

Use `http://localhost:5173`, not `127.0.0.1`. Vite listens on `localhost`, which may resolve to IPv6 only.

## Repository layout

```
backend/
  app/
    main.py                 app factory, startup (migrations, bootstrap admin, initial roots, scheduler)
    core/                   cross-cutting: config, errors, logging, deps (auth/role/path dependencies), schemas
      security/             paths.py (root confinement), passwords, tokens, permissions
    db/                     engine/session (SQLite pragmas), Base + UTCDateTime, migrations/, search_backend/
    infra/                  jobs.py (thread-pool runner), scheduler.py, cache.py, fs/ (classifier, streaming reader)
    modules/<feature>/      router.py · service.py · schemas.py · models.py: one folder per feature
  tests/                    core/ and modules/<feature>/ mirror app/
frontend/src/
  api/                      http.ts (axios + token refresh), stream.ts (NDJSON), index.ts (typed endpoints), types.ts
  stores/                   auth, ui (theme, sidebar, details drawer), roots
  router/                   routes + NAV + auth guard
  layouts/AppLayout.vue     sidebar, top bar, global search, details drawer
  shared/components/        ResultActions, CodeViewer, PathBreadcrumb, MatchSnippet, StatCard, BarList, …
  shared/composables/       useNavigation (open dir/file, copy path, details), useStreamSearch, useQueryState, …
  shared/utils/             format, highlight, path, fileIcon, repeatSearch
  modules/<feature>/        one folder per page: explorer, viewer, search, code, logs, json, dashboard, …
docs/                       ARCHITECTURE, API, DEVELOPMENT, DEPLOYMENT, TESTING
deploy files                docker-compose.yml, backend/Dockerfile, frontend/Dockerfile, frontend/nginx.conf
```

## Backend conventions

- **Layering.** `router.py` handles HTTP concerns: parameters, auth dependencies and audit records. `service.py` holds logic and takes a `Session` plus plain values. `schemas.py` holds Pydantic I/O models and `models.py` holds SQLAlchemy tables. Services never import FastAPI request objects.
- **File access always goes through `resolve_safe_path(root.path, rel_path)`** (`app/core/security/paths.py`). In routers, use the `RootPathDep` dependency. It checks that the user may access the root, validates the relative path and returns a `RootPath` with `.root` and `.safe` (the resolved real path). Never `open()` a client-supplied path any other way, and never accept absolute paths from clients.
- **Root visibility.** Use `accessible_root_ids(db, user)` and `get_accessible_root(db, user, root_id)` from `core/security/permissions.py`. Inaccessible roots must look like missing ones (404).
- **Permissions.** Guard routes with `CurrentUser` (any signed-in user) or `Perm("scans.run")` (an `Annotated` user that must hold the permission) from `app/core/deps.py`. Never check role names. To add a permission, add it to `PERMISSIONS` in `app/modules/roles/catalog.py` and to the built-in roles that should have it. Built-in roles are synced on startup; Super Admin gets new permissions automatically.
- **Errors.** Raise subclasses of `AppError` (`app/core/errors.py`) with a stable `code`. Don't raise `HTTPException`.
- **Never execute discovered content.** Code is parsed with `ast`, Tree-sitter or regexes, JSON with `json.loads`, and logs are read as text. No `eval`, `exec`, `import` or `subprocess` on user content. The only subprocess is opt-in desktop integration (`app/infra/desktop.py`): macOS `open` with an argument list, a validated path, and never a file's default app unless it is a PDF or image. Keep it that way: new file types go to the editor, or are refused.
- **Large files.** Read with `app/infra/fs/reader.py` (`iter_lines`, `read_line_range`, `read_text_limited`), which streams with size caps. Do not call `Path.read_text()` on user files.
- **Timestamps.** Use `UTCDateTime` columns and `utcnow()` from `app/db/base.py`. SQLite does not store time zones, and this type returns aware UTC values.
- **Audit** admin actions and downloads with `record(db, "area.action", user=..., request=..., **details)`.
- **Style.** Run `ruff check app tests`; the rules are in `pyproject.toml`. Line length is 120.

### Adding a backend module

1. Create `app/modules/<name>/` with `__init__.py`, `router.py`, `service.py`, `schemas.py` and, if needed, `models.py`.
2. Import new models in `app/db/models.py`, so Alembic and the app see them.
3. Add the router to `_module_routers()` in `app/main.py`; it is mounted under `/api/v1`.
4. Create a migration (below) and add tests under `tests/modules/<name>/`.
5. Document the endpoints in `docs/API.md`.

### Database migrations

```bash
cd backend
# After changing models in app/modules/*/models.py:
.venv/bin/alembic revision --autogenerate -m "add foo to entries"
# Review the generated file in app/db/migrations/versions/. SQLite uses batch mode for ALTERs.
.venv/bin/alembic upgrade head     # or just restart the API: it upgrades on start
.venv/bin/alembic check            # must print "No new upgrade operations detected."
```

`tests/core/test_migrations.py::test_models_match_migrations` fails if a model change has no migration. The FTS5 table `entry_content*` is outside the ORM and excluded from autogenerate. Change it with `op.execute(...)` in a migration.

### Adding a language to the Code Explorer

1. Map file extensions to the language name in `CODE_LANGUAGES` (`app/infra/fs/classifier.py`).
2. Add symbol patterns to `_TABLE` in `app/modules/code/extractors/regex_lang.py`. Each entry is `(kind, compiled_regex)` with a named group `name`. Kinds are `function | method | class | interface | variable | constant`. For a language with a safe, non-executing parser in the standard library, write an extractor class like `python_ast.py` and dispatch to it in `registry.py`.
3. Add a test with a small source sample in `tests/modules/code/test_code.py`.
4. Optional: add syntax highlighting in `frontend/src/shared/codemirror/languages.ts` (`LOADERS`) and the extension mapping in `frontend/src/shared/utils/path.ts`.

### Adding a code theme

Code themes are plain palettes in `frontend/src/shared/codemirror/themes.ts`. Add one object to `THEMES`, with an `id`, a `name`, `dark`, the editor colours (background, gutter, selection…) and one colour per token kind (keyword, string, type, function…). `buildTheme` turns it into CodeMirror styles. The theme then appears in every theme picker. `codemirror.spec.ts` checks that every palette is complete. Users choose one theme for light mode and one for dark mode (Settings → Preferences → Code theme, or the picker above any code), stored in the browser.

Existing files are re-extracted by a **Full re-index**. Incremental scans only process changed files.

## Frontend conventions

- **API access** goes through `src/api/index.ts`, with typed functions per endpoint and types in `api/types.ts`. `http.ts` keeps the access token in memory, never in localStorage. On a 401 it refreshes once, shared across concurrent requests, and retries. Streaming endpoints use `streamNdjson` via `useStreamSearch`, which batches UI updates and aborts on navigation.
- **Result actions.** Every result row uses `<ResultActions :loc="...">`. Its four actions (Open directory, Open file, Copy full path, View details) come from `useNavigation()`, so behaviour is identical everywhere. `openDirectory` goes to `/browse?root&path&highlight` and `openFile` goes to `/view?root&path&line`.
- **URL state.** Searches keep their parameters in the query string (`useQueryState`), so results can be bookmarked, shared and restored with Back.
- **UI kit.** PrimeVue 4 (Aura preset, indigo) plus Tailwind 4 utilities. The CSS layer order is `theme, base, primevue, components, utilities`, so utilities win. Dark mode is the `.app-dark` class on `<html>`; use `dark:` variants.
- **Tailwind source detection.** `style.css` declares `@source '.'` so every file in `src/` is scanned. Without it, `.gitignore` patterns (for example `logs`) silently drop a whole module's classes.
- **Charts** follow the rules in `ActivityChart.vue` and `BarList.vue`: a single series colour (`#257de0` light, `#338ced` dark), no legend for a single series, hover tooltips, and an `sr-only` table alternative.
- **Heavy work stays off the main thread.** JSON parsing and stats run in `modules/json/json.worker.ts`. CodeMirror language packs are lazy-loaded.
- **Check before committing.** `npm run typecheck` (strict `vue-tsc`), `npm test` (Vitest) and `npm run build`.

### Adding a page

1. Create `src/modules/<name>/<Name>View.vue`.
2. Add the route in `src/router/index.ts`, plus an entry in `NAV` if it belongs in the sidebar. Set `meta.permission` (and `permission` on the `NAV` entry) for pages that need one. In components, use `auth.can('…')`.
3. Add API functions and types in `src/api`.
4. Use `PageHeader`, `EmptyState` and the `card` class for consistency.
