# Changelog

All notable changes to this project are recorded here.
Format follows [Keep a Changelog](https://keepachangelog.com/).

## [1.1.0] - 2026-12-09

### Changed
- Replaced `app/index.html` with the supplied
  `sigmahelix_helix_matrix_offline_personal_life_career_os.html` v1.1.0 frontend:
  SigmaHelix × Helix-Matrix offline personal life and career OS, prayer-anchored Today,
  Income & Outreach, Projects (20), Learning (DE/Ops), Audit & Backup, and optional
  Ollama / Live Gemini / n8n connections.
- Bumped `VERSION`, README version, and `server_version` to `1.1.0` / `HelixMatrix/1.1`.
- Corrected security and status documentation: basic mode is offline, but explicitly
  configured cloud/local-network connections can send context; Live Gemini can retain a
  user-supplied API key in browser `localStorage`; web search is optional.
- Updated feature, testing, repo-map, and current-status docs for the replacement UI.

### Archived
- `docs/archive/app-index-v1.0.0.html` — byte-for-byte copy of the previous `app/index.html`
  (SHA-256 `f3204a0185cd4c67eb2279d289fa3cdfb82505947f834f757ec547066f035ca9`);
  retained, not deleted. Source SHA-256 for applied v1.1.0 HTML:
  `a2644e39f9b61804ad67ef5abc5887a4811038ba429cda1e5af035266649486e`.
- Source file `sigmahelix_helix_matrix_offline_personal_life_career_os.html` was moved to
  `app/index.html`; its content was preserved.

## [1.0.0] - 2026-11-26

### Added
- First standalone release of Helix-Matrix, extracted from the interactive glossary that
  ships in the Helix-Solutions master website.
- Professional repository layout: `app/`, `assets/`, `lessons/`, `reference/`, `data/`,
  `server/`, `tests/`, `scripts/`, `deploy/`, `docs/`.
- 20-system problem → tool matrix, including the account portfolio and the master website.
- Day OS: offline Cairo prayer-window task spine, focus card, quick capture, body-double
  timer, Maghrib shutdown ritual.
- Learning path: 24 lessons across four domains with quizzes, homework and one local
  source note each.
- Adaptive loop: quiz-driven lesson choice, 1/3/7/14/30-day spaced glossary repetition,
  competence map, weekly review rolled into a monthly trend.
- German v5 read-only track (12 pilot lessons A1–C2) and its six-term app glossary.
- n8n Production Starter live local health panel.
- Portable history: JSON export/import of answers, quiz, grades, reviews and decisions.
- Sami voice companion with a metacognitive memory that only records a decision when
  approved.
- CI workflow, packaging and verify scripts, systemd unit and desktop entry.

### Changed
- Server path layer rewritten for the new layout; project clones are read from a sibling
  `remotely-active/` folder (overridable via `HELIX_MATRIX_PROJECTS`).
- Server reports its identity as `HelixMatrix/<version>`.

## [0.x] - 2026-11-19 … 2026-11-22

Development history while the app lived inside the Repos_Readmes workspace as the
`cockpit/` day OS and the `Operations___AI_Glossary_Reference_Matrix.html` page: dark
theme, sidebar index, planning control room, Sami panel, the five recommendation loops,
the n8n and German tracks, and the rebrand to Helix-Matrix.
