# AGENTS.md — RoboLab (`homelab` branch)

Instructions for coding agents working in this repository. For full architecture details, see [`agent.md`](agent.md). For history, see [`log.md`](log.md).

## Branch Rules (`homelab`)
- This branch is the **auth-free, single-role (`Admin`-only) Home Lab Edition**.
- **Do NOT** re-add `/login`, `/register`, `/logout`, `/switch-role`, `/demo-login`, or `templates/login.html` / `templates/register.html`.
- **Do NOT** introduce non-Admin roles or role selectors/filters; every user row uses `role_id = 1` (`Admin`).
- **Do NOT** add academic submission files (`.pdf`, `.pptx`, `.mp4`) or personal information.

## Development Rules
- Use parameterized SQL (`%s` placeholders) via `query_db()` / `execute_db()` in `db.py` (auto-translates to `?` on SQLite).
- Keep changes compatible with both **SQLite** (`database/robolab.db`) and **MySQL 8.x** (`database/schema.sql`), across **Windows, Linux, and macOS**.
- Keep static assets offline-friendly (no required external CDNs).
- Update [`log.md`](log.md) when making notable changes.

## Repository Branches
- **`homelab`** (this branch) — Auth-free, Admin-only Home Lab Edition.
- **`main`** — Open-source multi-role edition (Admin, Lab Technician, Faculty, Student).
- **`PBL`** — Original academic submission archive (do not modify).

## Verification
```bash
python -m py_compile app.py db.py
python -c "import app; c = app.app.test_client(); assert c.get('/').status_code == 200; assert c.get('/login').status_code == 404"
```
