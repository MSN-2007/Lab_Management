# Change Log — RoboLab (`homelab` branch)

All notable changes for the **Home Lab Edition** are documented in this file.

## 2026-12-29 — Documentation Sync (`homelab`)
- Added [`AGENTS.md`](AGENTS.md) alongside [`agent.md`](agent.md).
- Updated [`README.md`](README.md), [`CONTRIBUTING.md`](CONTRIBUTING.md), [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md), and [`agent.md`](agent.md):
  - Updated repository URL from `Lab_Management-.git` to `Lab_Management.git`.
  - Documented the three-branch layout (`main`, `homelab`, `PBL`) and linked `agent.md`, `AGENTS.md`, and `log.md`.

## 2026-12-29 — Home Lab Edition (Auth-Free, Admin-Only)
- **Removed authentication flow**:
  - Deleted `templates/login.html` and `templates/register.html`.
  - Removed `/login`, `/register`, `/logout`, `/launch-demo`, `/demo-login/<user_id>`, and `/switch-role/<user_id>` routes from `app.py`.
  - Updated `get_current_user()` and `login_required` in `app.py` to automatically resolve and operate as the local `Admin` user without any login screen.
  - Updated `templates/layout.html` to remove the **Active Persona** role-switcher dropdown and **Log Out** link.
  - Redirected `/profile` fallback to `dashboard` instead of `login`.
- **Single-role (`Admin`-only) enforcement**:
  - Removed `Lab Technician`, `Faculty`, and `Student` roles from `database/seed.sql`, `db.py`, and `database/robolab.db`.
  - Locked `role_id = 1` (`Admin`) in `app.py` and removed role selectors/filters in `templates/users.html`.
- **Documentation**:
  - Added [`agent.md`](agent.md) with branch rules, architecture, and verification steps.
  - Added `log.md` to track ongoing Home Lab Edition changes.
  - Updated [`README.md`](README.md) to reflect the auth-free, single-role Home Lab Edition.

## 2026-12-29 — Open-Source Branch Split (`main` / `PBL`)
- Created `PBL` branch preserving original presentations, report PDF, demonstration video, and personal info.
- Cleaned `main` by removing all project submission artifacts and personal information.
