# Changelog

All notable changes to this project by **Umar Tanvir** are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.2.0] - 2026-05-01

### Changed

- Reverted public naming to **WhatsApp N8N Order Automation** (npm package `whatsapp-n8n-automation`).
- Restored workflow path **`n8n-workflows/whatsapp-order-automation.json`** and original workflow metadata.
- README, dashboard copy, and server health strings match the original product name again.

## [2.1.0] - 2026-05-01

### Changed

- Brief rebrand to OrderPulse / `orderpulse-wa` and `workflows/orderpulse-workflow.json` (superseded by 2.2.0).

## [2.0.0] - 2026-05-01

### Added

- `LICENSE` file (MIT), copyright Umar Tanvir.
- `CHANGELOG.md` for version history and upgrade notes.
- Expanded `.gitignore` so local DB, logs, and OS junk are not committed by mistake.

### Changed

- `package.json` version bumped to **2.0.0**; `main` now points at `server.js`.
- `index.js` now starts the same app as `npm start` (`require('./server')`) so `node index.js` works.

### Removed

- Unused `moment` dependency (no code referenced it).

### Notes for pushing to your own GitHub

1. On GitHub, create a **new empty repository** for your copy of the project.
2. Locally: `git remote remove origin` then `git remote add origin https://github.com/<your-username>/<your-repo>.git`
3. `git add -A && git commit -m "Release v2.0.0: packaging, license, changelog"` then `git push -u origin master` (or `main`).
