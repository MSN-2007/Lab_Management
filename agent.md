# Agent Guide — RoboLab (`main` branch)

This document describes the architecture, conventions, and guardrails for AI coding agents and contributors working on the **`main`** (open-source multi-role) branch of **RoboLab**. See also [`AGENTS.md`](AGENTS.md) for the concise agent entrypoint and [`log.md`](log.md) for the change history.

## Branch Purpose
- **`main`**: Open-source, multi-role Robotics Lab Management System supporting **Admin**, **Lab Technician**, **Faculty**, and **Student** roles with login/registration and quick demo persona switching.
- Do **not** add academic submission artifacts (`.pdf`, `.pptx`, `.mp4`), OneDrive/SharePoint links, or personal information to this branch.

## Other Branches in This Repo
- **`homelab`**: Auth-free, single-role (`Admin`-only) Home Lab Edition.
- **`PBL`**: Original academic submission archive (do not modify).

## Architecture Overview
- `app.py` — Flask routes, RBAC checks, Jinja2 rendering, login/register/logout, demo showcase controls, and context processor (`inject_global_metrics`).
- `db.py` — Dual-engine DB layer (SQLite auto-fallback at `database/robolab.db` or MySQL 8.x via `.env`).
- `config.py` — Cross-platform configuration loader.
- `database/schema.sql` — 3NF DDL (19 tables, views, triggers).
- `database/seed.sql` — Sample multi-role seed dataset.
- `database/queries.sql` — Reusable SQL analytics & reporting queries.
- `templates/` — Jinja2 HTML templates including `login.html` and `register.html`.
- `static/` — Offline-ready CSS, JS, and FontAwesome assets.

## Conventions & Rules for Agents
1. **No Personal Info or Submission Files**: Keep `main` clean for open-source distribution.
2. **Preserve RBAC**: Keep Admin, Lab Technician, Faculty, and Student capabilities consistent across routes and templates.
3. **Parameterized SQL Only**: Always use `%s` placeholders via `query_db` / `execute_db` (the DB layer handles SQLite `?` translation).
4. **Cross-Platform & Dual-DB Compatibility**: Keep changes compatible with both SQLite and MySQL, and Windows/Linux/macOS.
5. **Log Changes**: Record notable changes in [`log.md`](log.md).
6. **Keep Repo URLs Current**: Use `https://github.com/MSN-2007/Lab_Management.git` in documentation links.

## Quick Verification
```bash
python -m py_compile app.py db.py
python -c "import app; c = app.app.test_client(); print(c.get('/').status_code, c.get('/login').status_code)"
```
