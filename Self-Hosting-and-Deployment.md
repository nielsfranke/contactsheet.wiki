# Self-Hosting and Deployment

ContactSheet ships as **Docker Compose** with three services — `backend` (FastAPI), `frontend` (Next.js), and `nginx` (routing + static files). Everything persists to a single `./data` directory.

## Quick start

```bash
git clone https://your-git-host/contactsheet.git contactsheet
cd contactsheet
cp .env.example .env
docker compose up -d
```

Open **http://localhost:8765**. On a fresh install you land on the **first-run setup wizard** — create your admin username and password in the browser. No secrets are required in `.env`.

> **Non-interactive setup:** set `ADMIN_PASSWORD` (and optionally `SECRET_KEY`) in `.env` before the first boot and setup completes automatically.

Database migrations run automatically on container start, so there's nothing to run by hand.

## Environment variables

All are optional — leave them blank to use the setup wizard. Set them in `.env`.

| Variable | Default | Description |
|---|---|---|
| `SECRET_KEY` | auto-generated | JWT signing key; persisted to the DB if unset. Generate one with `openssl rand -hex 32`. |
| `ADMIN_USERNAME` | `admin` | Admin login username (or chosen in the wizard). |
| `ADMIN_PASSWORD` | _wizard_ | Admin password; if unset you create it on first run in the browser. |
| `PORT` | `8765` | Host port nginx is exposed on. |
| `COOKIE_SECURE` | `false` | Set `true` when served over HTTPS so the auth cookie is marked Secure. |

Other limits (video size, token TTLs, thumbnail sizes, etc.) have sensible defaults in `backend/app/config.py` and can be overridden via the same `.env` if you build your own image.

## Behind a reverse proxy (HTTPS)

Run something like **Nginx Proxy Manager** or Caddy in front of the container:

- Point a proxy host at your Docker host on the `PORT` you exposed (default `8765`).
- Enable **WebSockets** and terminate SSL there (e.g. Let's Encrypt).
- Set `COOKIE_SECURE=true` in `.env` so the admin cookie is HTTPS-only.
- If clients reach galleries on a **different domain** than your admin host, set the **Public base URL** in **Settings → General** so share links use the right origin. See **[[Sharing and Access]]**.

## Updating

```bash
git pull
docker compose up -d --build
```

Migrations run on start, so a rebuild applies any new schema automatically.

## Backups

All state lives in **`./data`**:

- `contactsheet.db` — the SQLite database (galleries, settings, comments, etc.)
- `uploads/` — original photos & videos and generated previews
- `branding/`, `watermarks/`, `exports/` — logos, watermark images, and generated ZIPs

To back up, snapshot the whole `./data` directory. For a consistent database copy while running, stop the stack first (`docker compose down`) or use SQLite's online backup — the DB runs in WAL mode, so a naive file copy mid-write can miss recent changes.

Restoring is just putting `./data` back and `docker compose up -d`.

## Resources & health

The compose file sets modest limits (backend ~1 GB / 2 CPU, frontend ~512 MB) and a backend healthcheck on `/api/health`; the frontend waits for the backend to be healthy before starting. Adjust the limits in `docker-compose.yml` for your hardware.

---

Back to the **[[Home]]** index.
