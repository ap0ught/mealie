# Mealie on familyman + Frameo — run journal

## The question

Run the Mealie backend on this server (`familyman`, 192.168.86.174) and display the
frontend on the Frameo frame (192.168.86.108). Started from the fork `ap0ught/mealie`,
branch `mealie-next` @ `3560db97b` (upstream `mealie-recipes/mealie` main @ `4a280cb`
+ 3 commits: openai dep bump, favicon/custom-title feature, ruff 0.17.0).

## Setup facts

- **Repo location:** `~/code/mealie` — moved here (same filesystem `mv`) from
  `~/Documents/Default Project/mealie` per the `~/code` convention. `origin` =
  `ap0ught/mealie` (fork, default branch `mealie-next`), `upstream` =
  `mealie-recipes/mealie`. Chosen so the working copy is the fork, matching the
  `sifry` pattern (`origin` = own fork, `upstream` = original).
- **Fork branch state (2026-10-14):** `mealie-next` @ `3560db97b` is ahead of
  upstream main `4a280cb` by 3 commits (`ce0be52` openai v3.27.0, `6fb78ba` app
  icon/favicon/title customization #8078, `3560db9` ruff v0.17.0 #8726). No
  divergence — the fork can fast-forward on upstream merges.
- **Frame identity (read via ADB):** model `FRAME156`, brand `Pastigio`, Android
  8.1.0, 1920x1080 @ density 170, ADB over Wi-Fi at `192.168.86.108:5555`,
  browser installed: `acr.browser.lightning` (Lightning) + `com.android.webview`.
  Rooted; Tasker restores ADB-over-Wi-Fi after reboot (see
  `~/code/github/frameo-159k/docs/adb-wifi-tasker.md`).
- **Server toolchain:** CachyOS, `uv 0.12.1`, node `v22.23.1`, `pnpm 12.11.2`
  (via corepack), docker 29.8.2, python 3.14.7, `task` NOT installed — use
  `uv`/`pnpm` directly instead of Taskfile targets.
- **How single-port serving works:** `mealie/app.py` mounts the SPA only when
  `PRODUCTION=true` (`if settings.PRODUCTION and not settings.TESTING:
  spa.mount_spa(app)`). `mount_spa` mounts `SPAStaticFiles` from
  `settings.STATIC_FILES` (default: `mealie/frontend`, i.e. inside the package
  dir) if that dir exists. `ui:build` produces `frontend/dist`; the package
  task `py:package:copy-frontend` copies it to `mealie/frontend`. So: build →
  copy → set `PRODUCTION=true` → one port (9000) serves API + frontend.
- **Env config:** `.env` loaded from repo root (`mealie/core/config.py`:
  `dotenv.load_dotenv(BASE_DIR/.env)`). `PRODUCTION` is a required field with no
  default. `SECRET`/`SESSION_SECRET` auto-generated into the data dir if absent.
  `API_HOST=0.0.0.0` and `API_PORT=9000` are defaults — no override needed for
  LAN reachability. `BASE_URL` default is `http://localhost:8080` (there is an
  `is_default_base_url` property; links/recipe URLs use BASE_URL).
- **LAN topology:** server `192.168.86.174/24` (wlan0), frame `192.168.86.108`,
  same subnet. Frame pings the gateway 0% loss; frame→server reachability still
  to be verified.

## Dated log

- **2026-10-14** — Cloned upstream, oriented (repo/service/controller, Taskfile,
  AGENTS.md). Identified the frame device over ADB. Established fork layout.
  Decided single-port production-style serving over dev mode (2 ports) because
  the frame only needs one URL and `mount_spa` makes it one build step.

## Blockers (dependency order)

### B1. Python deps installed

`uv sync --extra pgsql --group dev` (what `setup:py` runs; pgsql extra is
harmless and matches `py:postgres`). Status: not run yet.

### B2. Frontend built and copied into the package

`pnpm install` in `frontend/` (corepack pnpm 12.11.2), then `pnpm generate`
(`ui:generate`), then `cp -a frontend/dist mealie/frontend`
(`py:package:copy-frontend` minus the generate dep). Node v22 vs. the engine
range in `frontend/package.json` not yet checked — potential dead end.

### B3. `.env` configured

Needs at minimum `PRODUCTION=true`. Decide `BASE_URL`:
`http://192.168.86.174:9000` makes generated recipe/share URLs correct from the
frame; the default `localhost:8080` would only matter for email links. Database
stays default SQLite in the data dir.

### B4. Backend running and serving the SPA

`uv run python mealie/app.py` (binds 0.0.0.0:9000). Verify: `/api/health` (or
equivalent) 200 from the server, and `GET /` from the frame side returns
`index.html`. Note `app.py` main() runs uvicorn with `reload=True` — watch
memory/watcher behaviour on a headless box; may prefer a plain uvicorn
invocation.

### B5. Frame displays it

Open `http://192.168.86.174:9000` in the frame's Lightning browser via
`adb -s 192.168.86.108:5555 shell am start -a android.intent.action.VIEW -d ...`.
Android 8.1 + Lightning browser: unknowns are TLS (not needed, plain HTTP) and
whether the app's WebSocket/SSE features work under that old WebView. Kiosk
lockdown is deliberately out of scope until the basic flow works.

### B5. Frame displays it

**Solved 2026-10-14.** `adb -s 192.168.86.108:5555 shell am start -a
android.intent.action.VIEW -d http://192.168.86.174:9000` opened the URL in the
frame's existing browser task ("Activity not started, its current task has been
brought to the front" — the browser was already running, e.g. MagicMirror tabs
from earlier use). Screenshot via
`adb shell screencap -p /sdcard/x.png && adb pull` shows the Mealie **Sign in**
page fully rendered, including the first-run banner with the seeded admin
credentials (`change@example.com` / `MyPassword`). No WebView shims, no TLS
needed (plain HTTP on LAN).

## Dated log (cont.)

- **2026-10-14** — B1 done: `uv sync --extra pgsql --group dev` clean, no
  lxml/python-ldap build failures on CachyOS. B2 done: `pnpm install` 21.5s
  (corepack pnpm 11.23.0 per `packageManager` field), `pnpm generate` (=
  `nuxt generate --spa`) produced `frontend/dist` (also `.output/public`;
  `dist` is the path the Dockerfile's
  `COPY --from=frontend-builder /frontend/dist ./mealie/frontend` expects).
  Copied `frontend/dist` → `mealie/frontend`. B3 done: `.env` with
  `PRODUCTION=true`, `DATA_DIR=/home/cmayfield/code/mealie/dev/data`,
  `BASE_URL=http://192.168.86.174:9000`. Key config finding:
  `config.py` defaults `PRODUCTION` to **"True"** already, but with
  PRODUCTION and no `DATA_DIR`, the data dir would be `/app/data` (Docker
  convention) — so `DATA_DIR` must be set explicitly on bare metal.
  B4 done: `uv run python mealie/app.py` from repo root; "Application startup
  complete"; `GET /` → 200 text/html (SPA), `GET /api` → 200. Config
  pre-flight (`get_app_settings()` in a script) passed: PRODUCTION True,
  0.0.0.0:9000, correct BASE_URL/DATA_DIR. B5 done (see above). Frame→server
  ping: 0% loss, ~4–14 ms.

- **2026-10-14 (gotcha caught post-B5)** — Nuxt 4's `frontend/dist` is itself
  a **symlink** to `frontend/.output/public`. The first copy,
  `cp -a frontend/dist mealie/frontend`, copied the *link* (cp -a preserves
  links), leaving `mealie/frontend` a symlink into gitignored
  `.output/` — fragile: a `pnpm clean-install`/`nuxt clean` or rebuild
  invalidates it. Fixed with `cp -aL` (dereference) — a real directory, which
  matches what the Docker build produces (`COPY --from=frontend-builder
  /frontend/dist ...` resolves the link). Any future rebuild must use
  `cp -aL`.
- **2026-10-14 (upstream gap noted)** — `determine_secrets()` writes
  `.secret` AND `.session_secret` into the data dir, but upstream `.gitignore`
  only lists `.secret` (line 11). `dev/data/.session_secret` is therefore
  untracked-and-unignored; it must not be `git add`ed. Candidate one-line
  upstream contribution.
- **2026-10-14** — Post-swap re-verify: `GET /` still 200; frame (192.168.86.108)
  confirmed talking to the API directly in the backend log
  (`POST /api/groups/seeders/foods 200`).

## Status table

| Item | Status |
| --- | --- |
| Fork checked out at `~/code/mealie` on `mealie-next` | working |
| Frame reachable over ADB (Wi-Fi) | working |
| Frame→server LAN reachability | working (0% loss, ~4–14 ms) |
| B1 python deps | working |
| B2 frontend build + copy | working |
| B3 `.env` | working |
| B4 backend serving SPA on :9000 | working (started 2026-10-14, log `/tmp/opencode/mealie-backend.log`) |
| B5 frame browser showing Mealie | working (login page screenshot verified) |
| Login as seeded admin + change credentials | not done (needs human or scripted login) |
| Persistence across server reboot | deliberately not done (ask before adding) |
| Frame kiosk/lockdown | deliberately not done (out of scope for now) |
| uvicorn `reload=True` on long-running box | not a problem so far; `main()` runs with the dev reload watcher — if it ever flaps, switch to plain `uvicorn` without reload |

## What the next attempt needs, concretely

1. Log in as `change@example.com` / `MyPassword` (first-run banner), set a real
   email + password.
2. Decide persistence: systemd user/ system unit vs. "run when needed". The
   backend is currently a background shell process (shell ID
   `sh_13c505c9d001Gma7BMfbGXcSVH`, log `/tmp/opencode/mealie-backend.log`) and
   will die on reboot/shell exit.
3. Frame side: the URL opened into whatever browser task was frontmost
   (Lightning with MagicMirror tabs). If dedicated use is wanted, kiosk the
   frame to `http://192.168.86.174:9000` (see `~/code/github/photo-frame-dashboard`
   kiosk app as the reference method).
