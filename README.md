<div align="center">
<img src="https://raw.githubusercontent.com/Hatemshalaby15071979/Helix-Solutions/main/assets/helix-solutions-logo.png"
     alt="Helix Solutions" width="72" height="72" style="margin-bottom:0.5rem">

# Helix-Matrix


<!-- badges:start -->

[![CI](https://github.com/Hatemshalaby15071979/Helix-Matrix/actions/workflows/.github/workflows/ci.yml/badge.svg)](https://github.com/Hatemshalaby15071979/Helix-Matrix/actions)
![licence](https://img.shields.io/badge/licence-MIT-blue)
[![last commit](https://img.shields.io/github/last-commit/Hatemshalaby15071979/Helix-Matrix)](https://github.com/Hatemshalaby15071979/Helix-Matrix/commits/main)
![status](https://img.shields.io/badge/ci-success-brightgreen?label=success%20(2026-12-09))

*Measured 2026-12-10 — CI **success**; head `cc4109d` (2026-12-09); HTML.*

<!-- No static test or coverage count is shown here: a frozen
     number decays silently. Run the suite for a current figure;
     the CI badge above is the live status. -->
<!-- badges:end -->

**Offline Personal Life & Career OS — Helix-Matrix's SigmaHelix control room.**

Helix-Matrix is a local-first, loopback-only web application. Version 1.1.0 replaces the
previous dashboard with **SigmaHelix × Helix-Matrix**: a prayer-anchored daily plan,
income and outreach tracker, 20-system portfolio view, learning studio, and a local
SHA-256 audit ledger. Basic use is offline; optional Ollama, Google Gemini, and n8n
connections are available only when you configure them.

*by Helix Solutions*

[![CI](https://github.com/Hatemshalaby15071979/Helix-Matrix/actions/workflows/ci.yml/badge.svg)](https://github.com/Hatemshalaby15071979/Helix-Matrix/actions/workflows/ci.yml)
[![version](https://img.shields.io/badge/version-1.1.0-blue)](VERSION)
[![python](https://img.shields.io/badge/python-3.9%2B-green)](https://www.python.org)
[![licence](https://img.shields.io/badge/licence-MIT-blue)](LICENSE)
</div>

---

## What this is and why it's here

A clear operating view should show what needs attention today, which projects are moving,
where income or learning can advance, and what has actually happened. Version 1.1.0
replaces the earlier interface with a simpler offline personal life and career OS while
keeping the same local, fail-closed standard.

The previous dashboard is preserved unchanged at
[`docs/archive/app-index-v1.0.0.html`](docs/archive/app-index-v1.0.0.html). No old
frontend file was deleted.

> Local-first. The v1.1.0 interface stores its working state in browser `localStorage`.
> Basic use makes no external request. The server binds `127.0.0.1` only.

## What you get

A single-page dashboard served by a dependency-free Python server:

| Area | What it does |
|---|---|
| **Today · control room** | Five prayer anchors; energy filtering; task-as-question prompts; concrete questions; daily progress; new-day reset. |
| **Income & Outreach** | Remote WFH application pipeline; paid-pilot tracking for five operations leads; target roles; stage tracking; email approval queue and reply tracking. Nothing sends without approval. |
| **Projects (20)** | Helix ecosystem matrix with search and domain filtering; one active wedge; verified-readiness context where supplied. |
| **Learning (DE/Ops)** | German A1–C2 listening progress; core competence; floor symptom triage; multi-source Notebook Studio; eight local generators; optional Ollama or Live Gemini enhancement. |
| **Audit & Backup** | Append-only SHA-256 ledger; SHA-256 chain verification; JSON export; JSON import; local recorded events. |
| **Mentor** | Offline rule mentor by default; optional local Ollama; optional Live Gemini with web search when explicitly configured. No cloud mode is needed for basic use. |
| **Optional n8n** | User-configured send and replies webhooks; used only when supplied; email sends remain behind the approval queue. |

## How to use it

```bash
python3 server/os_server.py
# then open http://127.0.0.1:8765/ — the whole dashboard, on your machine only
```

Or:

```bash
./scripts/serve.sh    # start the server detached, with its own log file
./scripts/launch.sh   # start it and open the browser for you
./scripts/verify.sh   # run repo checks
```

No dependencies are required for basic use. The Python server uses only the standard
library; the replacement frontend is one self-contained HTML file. Optional Ollama,
Google Gemini, or n8n connections require those services and explicit configuration.
When the user chooses Live Gemini, prompts, conversation context, checked source text,
and any enabled web search request can leave your machine under Google's terms; an API
key entered in the page is retained in that browser's `localStorage`.

## The rules we build by

This project obeys [CONSTITUTION.md](CONSTITUTION.md): fail closed (a missing input or
a missing authority is a refusal, never a guess), evidence before claims (every
published number carries a command, a date and an artifact), local-first and
loopback-only, a human always in charge, and honest about limits — simulated things are
labelled simulated, and nothing here pretends to be something it is not.

## Current status

**v1.1.0 shipped on `main` 2026-12-09; previous v1.0.0 frontend archived.**
The supplied v1.1.0 interface is applied. `./scripts/verify.sh` passes **28 tests**,
byte-compile, client JS, JSON, root-document, version `1.1` / `1.1.0`, and `ALL CHECKS
PASSED`; separate inline-JS syntax check passes; served bytes match source; Chromium
rendered **N=20 projects + N=5 prayers + N=5 questions + N=8 Studio**. Hosted CI is green
for `cba78c4` (CI `48171946104`) and `7576e1e` (CI `48172191542`); verification checked
those pushed commits, not a production claim. Exact commands + outputs are recorded in
`AGENTS.md`. The previous v1.0.0 page remains at `docs/archive/app-index-v1.0.0.html`;
its historical v1.0.0 status does not describe v1.1.0. Current repo-level verification
does not prove unrelated repos or production readiness.

Personal data in `learning-records/` and browser `localStorage` stays local in offline
mode. Optional cloud/local-network connections receive data only when explicitly
configured; nothing is claimed to remain on your machine in those modes.

## Where things live

```
app/index.html            v1.1.0 SigmaHelix × Helix-Matrix self-contained frontend
docs/archive/app-index-v1.0.0.html
                          archived previous dashboard; retained, not deleted
assets/                   repository assets retained for existing local pages/tools
lessons/                  24 interactive lessons + INDEX.md (repository content)
reference/                glossary + local source notes (repository content)
data/metacognition.json   existing server-side memory fixture/state format
learning-records/         local server records where used (local, git-ignored)
server/                   os_engine.py (day logic) + os_server.py (loopback server)
tests/                    repository tests
scripts/                  serve.sh, launch.sh, verify.sh, check_root_docs.py, other tools
deploy/                   systemd unit + desktop entry
docs/                     quickstart, architecture, deployment, release, archive
.github/workflows/        ci.yml
```

The Helix Solutions logo is embedded from the
[Helix-Solutions master site](https://github.com/Hatemshalaby15071979/Helix-Solutions)
raw URL — one image source for every repository and page on the account.

## Testing

```bash
./scripts/verify.sh
```

The repo checks include tests, byte-compilation, client JS syntax, JSON, root-document
hygiene, version consistency, and separate inline-JS syntax verification for the
replacement frontend when run with `node`. The supplied v1.1.0 interface itself does not
remove or replace repository tests.

## Security posture

- Binds `127.0.0.1` only by default; there is no public endpoint.
- Basic offline mode reads no secrets and makes no external request.
- Optional Live Gemini stores a user-supplied API key in browser `localStorage`; it sends
  prompts, relevant context, checked source text, and any enabled web-search request to
  Google. Optional Ollama sends prompts/context to the configured Ollama host. Optional
  n8n webhooks receive only actions you configure and approve.
- No secrets or credentials are committed to this repository. Optional cloud use shifts
  trust to the selected provider under that provider's terms.
- Personal data in `learning-records/` and browser `localStorage` is not published;
  repository learning records are excluded from publication by `.gitignore`.
- Web search is enabled only for explicitly configured Live Gemini mode; it is not a claim
  that any particular web page was read.

## Licence & contact

MIT — see [LICENSE](LICENSE).

© 2026 Hatem Shalaby / Helix Solutions ·
[github.com/Hatemshalaby15071979](https://github.com/Hatemshalaby15071979) ·
[LinkedIn: Hatem Shalaby](https://www.linkedin.com/in/hatem-shalaby-202902127)
