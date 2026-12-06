# Deployment guide

Finder runs as two processes:

- **API**: FastAPI and uvicorn. It holds the SQLite database, the scanner and the scheduler.
- **Web**: nginx. It serves the built UI and reverse-proxies `/api/` to the API.

Only nginx is exposed. The directories you explore are mounted read-only into the API.

```
 browser ──HTTPS──▶ nginx :8080 ──/api/──▶ uvicorn :8000 ──▶ SQLite (/data/finder.db)
                     │                         │
                     └─ static UI (dist/)       └─ read-only mounts /roots/* (scanned, previewed)
```

## 0. Local Mac (your own project directory)

Use this when Finder should search a directory that already exists on your Mac. Files are read
in place: nothing is uploaded, moved or copied, and Finder never writes to them.

1. Install the API and UI once (see the README quick start).
2. Create `backend/.env` (it is gitignored). The directory is configured here, not in code:

   ```bash
   FINDER_INITIAL_ROOTS=["/Users/you/Documents/My Projects/Trade"]   # JSON list; spaces are fine
   FINDER_DESKTOP_INTEGRATION=true          # enables Open file / Open containing folder / Show in Finder
   FINDER_DESKTOP_EDITOR=Visual Studio Code  # app for "Open file"; empty = default text editor
   FINDER_BOOTSTRAP_ADMIN_PASSWORD=choose-a-password
   ```

3. Start the API from `backend/` (`.venv/bin/uvicorn app.main:app --host 127.0.0.1 --port 8000`) and the UI (`npm run dev` in `frontend/`).

At startup the API validates every `FINDER_INITIAL_ROOTS` entry (absolute, exists, readable, not a
system directory). A new root is registered and fully scanned; a root it already knows gets an
incremental scan, which re-reads only new and modified files and drops deleted ones. A path that
fails validation is logged (`Initial root ... skipped`) and the app still starts. More roots can be
added, renamed, disabled or rescanned under **Settings → Directories** without restarting.

**Keep it on localhost.** Desktop integration runs `open` on the machine the API runs on, so bind
the API to `127.0.0.1` and do not enable it in Docker or on a shared server. "Open file" sends
text-like files to the editor (never to an app that could run them), opens PDFs and images in
Preview, and only reveals anything else in Finder. If the directory is under `~/Documents`,
`~/Desktop` or `~/Downloads`, macOS may ask once whether the terminal app running the API may
access that folder; allow it, or scans will report permission errors.

**Secrets.** Files such as `.env`, private keys and credential files are listed by name but never
content-indexed. To hide them completely, add them to the root's exclude globs.

## 1. Docker Compose (recommended for servers)

### First start

```bash
cp .env.example .env
```

Edit `.env`:

```dotenv
FINDER_SECRET_KEY=<output of: python -c "import secrets; print(secrets.token_urlsafe(48))">
FINDER_BOOTSTRAP_ADMIN_PASSWORD=<initial admin password>
FINDER_HOST_ROOT=/srv/projects          # host directory to explore
FINDER_INITIAL_ROOTS=["/roots/main"]    # register it (and scan it) on first start
FINDER_HTTP_PORT=8080
```

Then build and start:

```bash
docker compose up -d --build
docker compose ps          # both services should become "healthy"
```

Sign in as `admin` and change the password (**Settings → Preferences → Change password**). On first start the API logs `Scan 1 succeeded …` once the initial index is built.

### What the Compose file enforces

| Setting | Why |
|---|---|
| Roots mounted with `:ro` | The application is read-only by design; the mount makes that a kernel guarantee. |
| `read_only: true`, with `tmpfs` for scratch space | Nothing in the containers can be modified at runtime, except the database volume. |
| API runs as UID 10001, `cap_drop: ALL`, `no-new-privileges` | Least privilege |
| API not published (`expose` only) | All traffic goes through nginx and its security headers. |
| `FINDER_ENVIRONMENT=production` | JSON logs, `Secure` cookies, and a refusal to start with a weak or default `FINDER_SECRET_KEY` |
| uvicorn `--proxy-headers` | The audit log and login throttling see the real client IP from `X-Forwarded-For`. Safe only because the API is reachable from nginx alone. |

### Adding directories

1. Add a read-only mount to the `api` service in `docker-compose.yml`:

   ```yaml
   volumes:
     - finder-data:/data
     - /srv/projects:/roots/main:ro
     - /var/log/myapp:/roots/app-logs:ro
   ```

2. Run `docker compose up -d` to recreate the container.
3. In **Settings → Directories → Add directory**, enter the *container* path (`/roots/app-logs`), optional exclude globs and an optional scan interval. Leave *Scan now* checked.
4. Grant non-admin users access to it: **Settings → Users**, edit the user, then **Directories this user can access**.

The UID 10001 user needs read permission on mounted files. If permissions are restrictive, grant read access with group permissions or an ACL (`setfacl -R -m u:10001:rX /var/log/myapp`). Do not run the container as root.

### TLS

Terminate TLS in front of the `web` service, either with an existing reverse proxy or load balancer, or in nginx itself. To do it in nginx, mount certificates and add a server block to `frontend/nginx.conf`:

```nginx
server {
    listen 8443 ssl;
    http2 on;
    ssl_certificate     /etc/nginx/certs/fullchain.pem;
    ssl_certificate_key /etc/nginx/certs/privkey.pem;
    add_header Strict-Transport-Security "max-age=31536000" always;
    # ...same locations as the :8080 server...
}
```

Behind an outer proxy, forward `X-Forwarded-For` and `X-Forwarded-Proto`, and **disable response buffering** for `/api/`. Search results stream as NDJSON, and a buffering proxy delays them until the search finishes.

The refresh cookie is `Secure` in production. Browsers only store it over HTTPS (or on `localhost`), so a plain-HTTP deployment on another host will log users out every 30 minutes.

## 2. Bare-metal / VM install

Requirements are Python 3.11+, Node 20+ (only to build the UI) and nginx.

```bash
# As root: service user and directories
useradd --system --home /opt/finder --shell /usr/sbin/nologin finder
mkdir -p /opt/finder /var/lib/finder && chown finder: /var/lib/finder

# Code
cp -r backend /opt/finder/backend
cd /opt/finder/backend && python3.11 -m venv .venv && .venv/bin/pip install .

# UI
cd frontend && npm ci && npm run build && cp -r dist /usr/share/finder-ui
```

Create `/etc/finder.env` with mode `0600`, owned by root, containing the same variables as `.env`, plus:

```dotenv
FINDER_ENVIRONMENT=production
FINDER_DATABASE_URL=sqlite:////var/lib/finder/finder.db
```

Then create `/etc/systemd/system/finder.service`:

```ini
[Unit]
Description=Finder API
After=network.target

[Service]
User=finder
WorkingDirectory=/opt/finder/backend
EnvironmentFile=/etc/finder.env
ExecStart=/opt/finder/backend/.venv/bin/uvicorn app.main:app --host 127.0.0.1 --port 8000 --workers 1 --proxy-headers --forwarded-allow-ips 127.0.0.1
Restart=on-failure
# Hardening: read-only everywhere except the database directory.
ProtectSystem=strict
ReadWritePaths=/var/lib/finder
ProtectHome=read-only
PrivateTmp=true
NoNewPrivileges=true

[Install]
WantedBy=multi-user.target
```

For nginx, use `frontend/nginx.conf` with `root /usr/share/finder-ui;` and `proxy_pass http://127.0.0.1:8000;`. Start the service with `systemctl enable --now finder`.

## 3. Database

**SQLite in WAL mode is the supported database.** It handles concurrent readers alongside the scanner's batched writes. The benchmark in [§7](#7-sizing) used about 50k files; the design targets millions of index entries on local SSD storage.

- Keep the database on a **local disk**, not NFS or SMB, because SQLite locking is unreliable on network file systems.
- **PostgreSQL is not supported yet.** The ORM models and migrations avoid SQLite-specific types, but full-text content search is built on SQLite FTS5. `PostgresSearchBackend` (`backend/app/db/search_backend/sqlite_fts.py`) is a documented stub for a `pg_trgm` implementation. Until it is implemented and tested, the API refuses to start with a non-SQLite `FINDER_DATABASE_URL`.

### Migrations and upgrades

The schema is managed by **Alembic** (`backend/app/db/migrations`). On every start the API runs `alembic upgrade head`, so an upgrade is:

```bash
# Back up first (see below), then:
git pull                                   # or unpack the new release
docker compose up -d --build               # migrations run on start
docker compose logs api | grep -i alembic  # shows each applied revision
```

To run migrations by hand, for example to inspect a production database before starting the new version:

```bash
cd backend
FINDER_DATABASE_URL=sqlite:////var/lib/finder/finder.db .venv/bin/alembic current
FINDER_DATABASE_URL=sqlite:////var/lib/finder/finder.db .venv/bin/alembic upgrade head
```

A database created by a pre-migration development build has tables but no `alembic_version`. Starting the API detects this and stamps it at the initial revision, without data loss. The bare `alembic upgrade head` command does not do this; for such a database, run `alembic stamp 0001` first.

## 4. Backup and recovery

The database holds users, roles, root definitions, settings, search history, shortcuts and the audit log. The **file index can always be rebuilt** by re-scanning, so the backup only needs to be consistent, not frequent.

Take an online, consistent backup while the API is running:

```bash
# Docker
docker compose exec api python -c "import sqlite3; s=sqlite3.connect('/data/finder.db'); d=sqlite3.connect('/data/backup.db'); s.backup(d); d.close()"
docker compose cp api:/data/backup.db ./finder-$(date +%F).db
docker compose exec api rm /data/backup.db

# Bare metal
sqlite3 /var/lib/finder/finder.db ".backup '/backups/finder-$(date +%F).db'"
```

Do **not** copy `finder.db` with `cp` while the API is running. In WAL mode, recent writes live in `finder.db-wal`.

To restore:

```bash
docker compose stop api
docker compose cp ./finder-2026-01-31.db api:/data/finder.db   # bare metal: cp into /var/lib/finder
docker compose start api                                     # pending migrations run automatically
```

Then run a **Full re-index** for each root under **Scan Management** to bring the index up to date with the disk.

If the database is lost entirely and there is no backup:

1. Start with an empty volume. The bootstrap admin is recreated and `FINDER_INITIAL_ROOTS` are re-registered and scanned.
2. Recreate the remaining roots and users.

## 5. Monitoring

| Signal | Where |
|---|---|
| Liveness/readiness | `GET /api/v1/system/health` (no auth). Returns 200 `{"status":"ok",…}`, or **503** when the database or scheduler is down. nginx has its own `GET /healthz`. Both containers define Docker `HEALTHCHECK`s. |
| Application logs | stdout, one JSON object per line: `ts, level, logger, msg, request_id`. Use `docker compose logs -f api`, or ship them to your log stack. |
| Request tracing | Every response carries `X-Request-ID`; nginx forwards its own `$request_id`. Search for that id in the logs. |
| Security events | Logger `finder.security` (blocked path-traversal attempts, WARNING). Failed logins appear in **Settings → Audit log** and `GET /api/v1/audit`. |
| In-app dashboard | **System Monitoring**: uptime, memory, index size, running scans, search latency (average/p95/max per module, 24 h), recent errors and failed scans |
| Metrics API | `GET /api/v1/system/metrics` (authenticated) for scraping |

Alert on health ≠ 200, failed scans (`GET /api/v1/scans?status=failed`), and an unusual number of `finder.security` warnings or failed logins.

## 6. Production checklist

- [ ] `FINDER_SECRET_KEY` is random and at least 32 characters. The app refuses to start otherwise. Rotating it logs everyone out.
- [ ] The bootstrap admin password has been changed after first login.
- [ ] Served over HTTPS (required for the `Secure` refresh cookie).
- [ ] Every root is mounted read-only and contains only what users may see. Exclude secrets (`.env`, key files) with exclude globs or by not mounting them.
- [ ] Non-admin users are granted only the roots they need.
- [ ] `FINDER_DESKTOP_INTEGRATION` (and the legacy `FINDER_ENABLE_REVEAL`) stay `false` on servers. They only make sense when the API runs on the user's own Mac.
- [ ] Scheduled backups of the database are in place, and a restore has been tested.
- [ ] Health check and log shipping are wired into monitoring.

## 7. Sizing

These figures were measured on a laptop (Apple Silicon, SSD) with about 50,000 files:

| Operation | Time |
|---|---|
| Full scan and index | 6.1 s |
| Incremental scan (no changes) | 0.8 s |
| File-name search | 17–23 ms |
| Symbol search | ~20 ms |
| Content search (trigram index + verification) | 8–139 ms |
| Regex content search | ~44 ms |
| Log level filter across a 1,000,000-line file | 2.1 s, about 217 MB peak RSS for the API |

Guidelines:

- **Memory.** About 150 MB idle. Log and content searches stream, so memory does not grow with file size.
- **Disk.** The index grows with the number of entries plus the text it stores, capped per file by `FINDER_MAX_INDEX_SIZE` (2 MB by default). Larger files are still searched live.
- **CPU.** Scans use `FINDER_SCAN_WORKERS` threads (2 by default). Searches run on uvicorn's thread pool.
- **One API worker.** Scans, the scheduler and the login throttle are in-process, so do not raise `--workers` or run replicas. One worker serves a team comfortably because the hot paths are indexed SQLite queries. Scaling out would require moving those three pieces out of the process; see ARCHITECTURE.md §11.

## 8. Troubleshooting

| Symptom | Cause / fix |
|---|---|
| API exits with `FINDER_SECRET_KEY must be set…` | Production mode needs a strong secret; set it in `.env`. |
| Logged out every ~30 minutes | The refresh cookie was rejected: the site is served over plain HTTP. Enable HTTPS. |
| Search results appear all at once after a long pause | A proxy is buffering `/api/`. Set `proxy_buffering off` (nginx) or the equivalent. |
| "Directory is not readable by the server" when adding a root | Give UID 10001 (Docker) or `finder` read and execute permission, and check the path is the *container* path. |
| A file is found by name but not by content | It is binary, larger than `FINDER_MAX_INDEX_SIZE`, or changed since the last scan. Run a scan, or use **File contents** search, which verifies on disk. |
| `database is locked` in logs | The database is on a network file system, or a backup used `cp`. Move it to local disk and use the online backup command. |
