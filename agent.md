# Agent Guide — RoboLab (Home Lab Edition)

This document describes the architecture, conventions, and guardrails for AI coding agents and contributors working on the **`homelab`** branch of **RoboLab**. See also [`AGENTS.md`](AGENTS.md) for the concise agent entrypoint and [`log.md`](log.md) for the change history.

## Branch Purpose
- **`homelab`**: Single-user / trusted-LAN **Home Lab Edition** with **no authentication pages** (`/login`, `/register`, `/logout`, `/switch-role`, `/demo-login` are removed) and **only the `Admin` role** (`role_id = 1`).
- Opens directly into the dashboard as the local Home Lab Administrator (`get_current_user()` automatically resolves the Admin record from `USERS`).
- Do **not** merge submission artifacts (`.pdf`, `.pptx`, `.mp4`), personal info, or multi-role auth gates back into this branch.

## Other Branches in This Repo
- **`main`**: Open-source multi-role edition (Admin, Lab Technician, Faculty, Student) with login/register flow and no submission artifacts or personal info.
- **`PBL`**: Original academic submission archive (presentations, report PDF, demonstration video).

## Architecture Overview
- `app.py` — Flask routes, Jinja2 rendering, context processor (`inject_global_metrics`), and no-op `login_required` decorator that ensures session defaults to `Admin` (`role_id = 1`).
- `db.py` — Dual-engine DB layer (SQLite auto-fallback at `database/robolab.db` or MySQL 8.x via `.env`).
- `config.py` — Cross-platform configuration loader.
- `database/schema.sql` — 3NF DDL (19 tables, views, triggers).
- `database/seed.sql` — Home Lab seed data (`Admin`-only role).
- `database/queries.sql` — Reusable SQL analytics & reporting queries.
- `templates/` — Jinja2 HTML templates (no `login.html` or `register.html`).
- `static/` — Offline-ready CSS, JS, and FontAwesome assets.

## Conventions & Rules for Agents
1. **Keep it Auth-Free**: Never re-introduce `/login`, `/register`, `/logout`, or redirects to an auth page.
2. **Keep it Admin-Only**: Every insert/update to `USERS` must use `role_id = 1`. Do not add role dropdowns or restrictions for non-Admin roles.
3. **Parameterized SQL Only**: Always use `%s` placeholders via `query_db` / `execute_db` (the DB layer handles SQLite `?` translation).
4. **Cross-Platform & Dual-DB Compatibility**: Keep changes compatible with both SQLite and MySQL, and Windows/Linux/macOS.
5. **Log Changes**: Record meaningful changes in [`log.md`](log.md) with the date, branch, and summary.
6. **Keep Repo URLs Current**: Use `https://github.com/MSN-2007/Lab_Management.git` in documentation links.

## Quick Verification
```bash
python -m py_compile app.py db.py
python -c "import app; client = app.app.test_client(); print(client.get('/').status_code)"
```
