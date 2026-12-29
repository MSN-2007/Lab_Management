# AGENTS.md — RoboLab (`main` branch)

Instructions for coding agents working in this repository. For full architecture details, see [`agent.md`](agent.md). For history, see [`log.md`](log.md).

## Branch Rules (`main`)
- This branch is the **open-source multi-role edition** (`Admin`, `Lab Technician`, `Faculty`, `Student`) with login/register flow.
- **Do NOT** add academic submission files (`.pdf`, `.pptx`, `.mp4`), OneDrive/SharePoint links, or personal information.
- **Do NOT** remove RBAC or auth pages on `main` (that belongs on the `homelab` branch).

## Development Rules
- Use parameterized SQL (`%s` placeholders) via `query_db()` / `execute_db()` in `db.py` (auto-translates to `?` on SQLite).
- Keep changes compatible with both **SQLite** (`database/robolab.db`) and **MySQL 8.x** (`database/schema.sql`), across **Windows, Linux, and macOS**.
- Keep static assets offline-friendly (no required external CDNs).
- Update [`log.md`](log.md) when making notable changes.

## Repository Branches
- **`main`** (this branch) — Open-source multi-role edition.
- **`homelab`** — Auth-free, single-role (`Admin`-only) Home Lab Edition.
- **`PBL`** — Original academic submission archive (do not modify).

## Verification
```bash
python -m py_compile app.py db.py
python -c "import app; c = app.app.test_client(); assert c.get('/').status_code == 200; assert c.get('/login').status_code == 200"
```
