# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed
- First-run failure when `.env.example` was copied without editing: `JWT_SECRET_KEY` and `DB_PASSWORD` are now empty in the template, and `docker-compose.yml` stops immediately with an actionable message instead of crash-looping the backend/web containers.
- README (EN/JA): a single onboarding route (`docker compose`) with a one-line `sed` that fills `DB_PASSWORD` / `JWT_SECRET_KEY`, plus first-use, stop, restart and reset instructions.

## [0.3.4] - 2026-12-31

### Security
- **Dependencies**: third-party libraries used by the server, the web UI and the MCP server were updated to versions that fix known vulnerabilities. **Please update** if you use v0.3.3 or earlier.
- **Docker images**: the web image now uses nginx 1.30 (was 1.27, no longer maintained), and the bundled rule engine is built without its unused network features.

### Notes
- No new features and no database changes.

### Upgrading from v0.3.3
1. **Back up** (`docker compose exec db pg_dump -U senn senn > backup.sql`).
2. `git pull`, then `docker compose pull && docker compose up -d`. If you build from source, use `docker compose up -d --build` instead.
3. If you use the MCP server, run `cd mcp-server && npm ci && npm run build` again.

## [0.3.3] - 2026-10-14

### Added
- **AI Agent comments show who ran them.** The connect page and the personal API key screen now say whose account the AI Agent acts as ("This will connect as ...'s account." / "Actions performed by AI Agent with this key will be recorded as ...'s actions."), in both English and Japanese.
- **Tooltips on the ticket detail properties.** Hover a property in the ticket sidebar to see what it means.
- **MCP server guide**: tips on how to ask your AI (for example Claude Code) to work with your Senn.

### Changed
- **The "latest AI run" box in the ticket header was moved** into the "..." menu as "View AI run history" (time, who ran it, status, tokens), so the header layout no longer breaks.

### Fixed
- **Editing and deleting AI Agent comments**: whether you may edit or delete a comment is now decided by one shared rule, so the list, the edit action and the delete action always agree between the screen and the server.

## [0.3.2] - 2026-10-13

### Security
- **Wiki**: strengthened the safety of the HTML shown for Wiki pages (output is now sanitized with an allow-list). **Please update**; see the security advisory published with this release.
- **Two-factor codes**: failed attempts are now counted per user in the database, and a code that was already used is rejected.
- **Administrators**: groundwork for requiring a passkey for system administrators. It is **not enforced by default** (set `sys.auth.admin_passkey_enforce_after` to start enforcing).
- **Dependencies**: `quinn-proto` updated (RUSTSEC-2026-0338 to 0342).

## [0.1.0] - 2026-09-16

First public OSS release of Senn.

### Added

- Community documents: `NOTICE`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`
- Admin / settings / chat integration / notification preferences in the public tree
- `google-auth` crate (Google Workspace service-account JWT helper)

### Changed

- Frontend dependency updates clearing npm audit High/Critical/Moderate findings
- OSS branding and sanitization (demo ticket keys; internal-only crates excluded)
- Local setup examples use database name `senn`
- CONTRIBUTING local CI aligned with `OSSP/scripts/run_local_ci.sh` (`SQLX_OFFLINE=true`, `cargo check|test --workspace`, `npm ci|build|test`)

### Fixed

- Internal-only references removed from the extract tree for public gates
- NOTICE copyright set to MacPlanning Co., Ltd. (2024); `LICENSE` matched
- Security contact documented (`y.yoshikawa@macplanning.com`)

### Known limitations

- Deployment / cloud integration documentation is still minimal
- Cycle 4+ (e.g. SES-related) work is out of scope for this extract
