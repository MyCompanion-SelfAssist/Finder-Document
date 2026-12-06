# Finder — File & Directory Explorer

A web platform for searching and browsing large directory trees, built around three operations: find files, find inside files, and jump to where they are. It indexes the directories you configure, then lets you:

- **Search everything at once.** File and folder names, file contents, functions and classes, log lines and JSON keys.
- **Explore files and folders.** Filter by name, extension, type, size and date, with exact, partial, case-sensitive or regex matching.
- **Explore code.** Find functions, classes, methods, variables, constants and imports in Python (`ast`), JavaScript/TypeScript, Java, Kotlin, C#, Go, Rust, C/C++, PHP, Ruby, shell and YAML (Tree-sitter), and SQL and others (patterns).
- **Search logs.** Stream through multi-GB log files by keyword, level and time range, with context around each hit. Multi-line records such as stack traces are understood.
- **Format JSON.** Format, minify, validate (with error line and column), browse as a tree and search keys and values. This runs in your browser.
- **Navigate from any result.** Every result has **Open file**, **Open containing folder**, **Copy full path**, **View details** and **Preview content**. On your own Mac, Open uses Finder and your editor (macOS `open`, run by the API); elsewhere it opens inside the app.

It also includes a dashboard, scheduled and incremental scans, search history, system monitoring, users and roles, and an audit log.

> **Roadmap.** Multi-machine search with agents, roles and permissions, Excel import/export and image previews are planned in [docs/ARCHITECTURE-V2-MULTI-MACHINE.md](docs/ARCHITECTURE-V2-MULTI-MACHINE.md).

> **Security model.** Users can only reach paths inside the configured root directories. Paths are resolved and validated on the server, including symlinks. The application is read-only and never executes the files it finds. See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md#path-security-model-the-most-important-rule).

| | |
|---|---|
| Backend | Python 3.11+, FastAPI, SQLAlchemy 2, Alembic, SQLite (WAL + FTS5 trigram) |
| Frontend | Vue 3, TypeScript, Vite, Pinia, Vue Router, PrimeVue 4, Tailwind CSS 4, CodeMirror 6, Chart.js |
| Deployment | Docker Compose: nginx (UI + reverse proxy) and the API |

---

## Quick start (your existing directory on a Mac)

Search a project folder in place, with no upload and no copy. Requirements: Python 3.11+ and Node.js 20+.

```bash
cd backend && python3.11 -m venv .venv && .venv/bin/pip install -e ".[dev]"
cat > .env <<'ENV'
FINDER_INITIAL_ROOTS=["/Users/you/Documents/My Projects/Trade"]
FINDER_DESKTOP_INTEGRATION=true
FINDER_DESKTOP_EDITOR=Visual Studio Code
FINDER_BOOTSTRAP_ADMIN_PASSWORD=choose-a-password
ENV
.venv/bin/uvicorn app.main:app --host 127.0.0.1 --port 8000    # terminal 1
cd ../frontend && npm install && npm run dev                    # terminal 2
```

Open <http://localhost:5173> and sign in as `admin`. The directory is scanned on first start and checked incrementally on every later start; use **Rescan** in the header any time. Details and safety notes are in [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md#0-local-mac-your-own-project-directory).

## Quick start (Docker)

```bash
cp .env.example .env
# Edit .env and set at least:
#   FINDER_SECRET_KEY                 python -c "import secrets; print(secrets.token_urlsafe(48))"
#   FINDER_BOOTSTRAP_ADMIN_PASSWORD   password for the first admin account
#   FINDER_HOST_ROOT=/path/to/explore     mounted read-only at /roots/main
#   FINDER_INITIAL_ROOTS=["/roots/main"]  registers it as a root on first start
docker compose up -d --build
```

Open <http://localhost:8080> and sign in as `admin`. The first scan of `/roots/main` starts automatically. You can follow it under **Scan Management**.

To make more directories searchable, add more read-only mounts in `docker-compose.yml` and register them in **Settings → Directories**. Production details (TLS, backups, upgrades, monitoring) are in [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md).

## Quick start (local development)

Requirements: Python 3.11+ and Node.js 20+.

```bash
# 1. API (http://127.0.0.1:8000, docs at /api/v1/docs)
cd backend
python3.11 -m venv .venv
.venv/bin/pip install -e ".[dev]"
FINDER_BOOTSTRAP_ADMIN_PASSWORD='choose-a-password' \
FINDER_INITIAL_ROOTS='["/absolute/path/to/a/project"]' \
.venv/bin/uvicorn app.main:app --reload

# 2. Web UI (http://localhost:5173; proxies /api to the API)
cd frontend
npm install
npm run dev
```

The database is created at `backend/data/finder.db`, and migrations run automatically on start. More detail is in [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md).

## Configuration

All settings are environment variables with the `FINDER_` prefix. You can also put them in a `.env` file. Every option is listed with its default in [.env.example](.env.example). The most important ones:

| Variable | Default | Purpose |
|---|---|---|
| `FINDER_SECRET_KEY` | dev placeholder | Signs access tokens. **Required in production**: the app refuses to start without a 32+ character key. |
| `FINDER_BOOTSTRAP_ADMIN_PASSWORD` | none | Password for the `admin` user created on first start when no users exist. If unset, a random password is generated and printed once in the log. |
| `FINDER_INITIAL_ROOTS` | `[]` | Root directories registered on start (JSON list). |
| `FINDER_DATABASE_URL` | `sqlite:///backend/data/finder.db` | Database location. |
| `FINDER_ENVIRONMENT` | `development` | `production` enables JSON logs, secure cookies and the secret-key check. |
| `FINDER_MAX_INDEX_SIZE` | 2 MB | Larger text files are still searchable by name and are scanned live, but not stored in the full-text index. |

Runtime options such as theme, page size and history retention are edited by admins in **Settings → Application**.

## Roles

Access is controlled by permissions grouped into roles. Manage them under **Administration → Users** and **Roles & permissions**.

| Role | Can |
|---|---|
| Viewer | Search, browse and preview within the directories granted to them |
| Developer | Viewer, plus download, open on the desktop and export |
| Admin | Developer, plus scans, directories, monitoring, the audit log, and managing **the users assigned to them** |
| Super Admin | Everything, on every directory and every user |
| Custom | Any subset of permissions, built in **Roles & permissions** |

Accounts lock for 15 minutes after 5 wrong passwords. Admins can unlock accounts, reset passwords (the user must choose a new one at next sign-in), see sign-in history and end sessions. Details: [docs/API.md](docs/API.md#roles-and-permissions).

## Documentation

| Document | Contents |
|---|---|
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Design decisions, components, database schema, security model, UI layout |
| [docs/API.md](docs/API.md) | REST endpoints, authentication, streaming search format, errors |
| [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) | Project layout, adding a module or language extractor, migrations, conventions |
| [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) | Docker Compose, TLS, bare-metal install, backups, upgrades, monitoring, sizing |
| [docs/TESTING.md](docs/TESTING.md) | Test suites, how to run them, what they cover, manual and performance checks |

## Known limitations

- **PostgreSQL is not supported yet.** The models and migrations avoid SQLite-only features, but content search currently needs SQLite FTS5, and the PostgreSQL search backend (`pg_trgm`) is only a stub. Nothing has been tested against PostgreSQL. SQLite in WAL mode is the supported database; see [DEPLOYMENT.md](docs/DEPLOYMENT.md#3-database).
- **Single API process.** Scans, the scheduler and login throttling run in-process, so run one API worker. This handles hundreds of concurrent users; see the sizing notes.
- **Regex safety.** User regexes are length-limited, rejected if they contain nested quantifiers, and bounded by a search time budget. They are not run in a sandboxed engine.
- **Read-only by design.** There is no upload, edit, rename or delete.




