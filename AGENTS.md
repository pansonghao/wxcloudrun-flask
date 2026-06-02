# AGENTS.md

## Cursor Cloud specific instructions

### What this repo is

WeChat Cloud Run (微信云托管) Flask starter: a counter demo with MySQL (`GET`/`POST /api/count`) and a Bootstrap UI at `/`. See `README.md` for API details.

### Services

| Service | Purpose | Notes |
|---------|---------|--------|
| **Flask app** | HTTP API + UI | Entry: `python3 run.py <host> <port>` (Dockerfile uses port **80**; use **8080** locally without root) |
| **MySQL** | `flask_demo` / `Counters` table | Env: `MYSQL_USERNAME`, `MYSQL_PASSWORD`, `MYSQL_ADDRESS` (`host:port`, default `127.0.0.1:3306`) |

There is no `docker-compose` in-repo. MySQL is not started by the update script.

### Python 3.12 + pinned `greenlet==1.1.2`

`requirements.txt` pins `greenlet==1.1.2`, which does not build on Python 3.12. After `pip install -r requirements.txt` fails (or proactively), install a compatible greenlet and `cryptography` (MySQL 8 `caching_sha2_password`), then install the rest without the greenlet pin:

```bash
.venv/bin/pip install 'greenlet>=3.0' cryptography
.venv/bin/pip install -r requirements.txt --no-deps
```

### MySQL for local dev

Example (Docker; requires `fuse-overlayfs` storage driver on this VM — see `/etc/docker/daemon.json`):

```bash
sudo docker run -d --name mysql-flask \
  -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=flask_demo \
  -p 3306:3306 mysql:8
# Apply schema from container.config.json executeSQLs, or CREATE TABLE Counters manually
```

If auth errors occur with PyMySQL, either install `cryptography` or switch root to `mysql_native_password` in MySQL.

### Run / test (standard commands)

```bash
# from repo root, with venv active or .venv/bin/python3
export MYSQL_USERNAME=root MYSQL_PASSWORD=root MYSQL_ADDRESS=127.0.0.1:3306
.venv/bin/python3 run.py 0.0.0.0 8080
```

- UI: `http://127.0.0.1:8080/`
- API: `curl http://127.0.0.1:8080/api/count` and `curl -X POST -H 'content-type: application/json' -d '{"action":"inc"}' http://127.0.0.1:8080/api/count`

No in-repo linter or test suite; smoke-test via the API/UI above.

### Long-running processes

Use a named **tmux** session (e.g. `flask-dev-server`) for the dev server so it survives backgrounding. MySQL container must be running separately before starting Flask.
