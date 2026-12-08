# AGENTS.md — Agent Charter & Ledger for Helix-Matrix

> **Read order (mandatory, every landing):** `AGENTS.md` → `CONSTITUTION.md` →
> `GOVERNANCE.md` → `README.md`. Then **sign in** to the ledger below, do the work,
> **sign out**. No entry, no trust: an unlogged session's work is treated as unverified
> until someone checks it.

## 1. Who agents are here

An "agent" is any entity that reads or writes this repository — an AI model, an
automation script, or a human acting as operator. There is exactly **one supreme
authority**: the repository owner (**Hatem Shalaby**). An agent acts only on the
owner's instruction and records every landing.

## 2. The mandatory sign-in / sign-out rule

Every agent, on **every landing** (a landing = one session that ends with the agent
stopping, whether the task is finished or not), must:

1. **SIGN IN** before any write action — who, why, what will be touched, sensitive or
   network actions planned, and the **date and time from the system clock**.
2. **SIGN OUT** when the landing's work is complete or stopped — what changed, why,
   the files touched, evidence of verification, and **the current status when leaving**,
   written so the next agent can continue without re-discovery.

Fail closed: if a task cannot be completed, still sign out and state exactly what is
incomplete. Never claim verification that did not happen.

### Entry format

```
## [YYYY-MM-DD HH:MM TZ] — <agent name / model>
Task: <what was assigned>
Touched: <files created / modified / deleted / moved>
Why: <the reasoning, not just the diff>
Verification: <what was actually checked and the observed result>
Left undone: <what is incomplete, needs review, or is deferred — or "nothing">
Sensitive: <any remote writes, secrets, or destructive actions, or "none">
```

## 3. Environment facts

- **Repo:** Helix-Matrix — local-first, offline, loopback-only operations & AI portfolio
  matrix: 20 mapped systems, day OS, 24-lesson learning path, portable learning history.
- **Owner account:** https://github.com/Hatemshalaby15071979
- **Default branch:** main
- **Where it runs:** `python3 server/os_server.py` → http://127.0.0.1:8765/ (loopback only)
- **Verification command:** `./scripts/verify.sh` (28 tests + compile + JS + JSON + version consistency)

## 4. Rules this agent must follow

- Read and obey **CONSTITUTION.md** (philosophy + clean-code policy). On conflict, it
  wins over this file.
- Follow **GOVERNANCE.md** for the repo map, documentation policy, and archiving rules.
- Keep `README.md` the single source of truth; landing pages and dashboards mirror it.
- Keep local and remote in harmony: after a sanctioned change, commit and push so the
  GitHub copy matches the working copy.
- Sign in and sign out every landing, with the real clock time.

## 5. Ledger (sign-in / sign-out)

**STATUS WHEN LAST LEFT:** v1.0.0 shipped 2026-11-26, CI green, tag v1.0.0;
learning-records/ is personal and git-ignored; project clones are read from a
sibling remotely-active/ folder.

## 2026-11-26 20:39 EET — CODEX subagent (uniform governance pass)
Task: apply the owner's uniform governance pass to this repository — add CONSTITUTION.md
at the root, create this AGENTS.md and a GOVERNANCE.md from the house templates, bring
README.md to the house README style (logo embed + section order) and app/index.html to
the house index style (brand bar sub-line, footer line, single-source logo URL).
Touched: CONSTITUTION.md (new), AGENTS.md (new), GOVERNANCE.md (new), README.md
(logo embed, house section order, repo-layout line corrected for the single-source logo),
app/index.html (.side-brand "by Hatem Shalaby" sub-line, .hs-brand logo switched to the
master-site raw URL, house footer line added, one stale brand data line corrected),
and the pre-existing uncommitted deletion of assets/img/helix-solutions-logo.svg was
staged (the master site is now the single image source).
Why: owner instruction 2026-11-26 — one unified governance text and one house style
across every repository.
Verification: `./scripts/verify.sh` green (28 tests + compile + JS syntax + JSON +
version consistency); CONSTITUTION.md md5-identical to the canonical template; plain
push to origin main.
Left undone: nothing.
Sensitive: plain `git push origin main` (explicitly authorised by the owner's
"Push all repos now" instruction); no force push, no PR/issue writes.

## 2026-11-27 04:58 EET — sami (Claude), portfolio governance subagent
STATUS: SIGN-IN

Task: Mirror the root-document assertion the owner approved in Assay on 2026-11-27
(`scripts/check-scaffold.py`) across the governance repositories, then fix what it finds.
Sign in before any write to Helix-Matrix.

Touched (planned): `scripts/check_root_docs.py` (new); `LICENSE` (new — the GOVERNANCE.md
section 2 table lists it, README.md already links to it, and the link is currently broken);
`SECURITY.md` (new — same table); `scripts/verify.sh` and `.github/workflows/ci.yml` (the
gate runs in both, so local and CI agree); `AGENTS.md` (this entry and the sign-out).

Why: GOVERNANCE.md section 2 says "No stray `.md`/`.txt` at the root", but nothing asserted
the *absence* direction — only that the known documents were present. A one-way check
cannot enforce a "nothing else at the root" rule, which is how the 2026-11-26 pass could
archive reports while the root set still looked satisfied.

Sensitive: `git push origin main` (owner's instruction in chat, 2026-11-27). No force push,
no PR or issue writes, no secrets.

## 2026-11-27 05:06 EET — sami (Claude), portfolio governance subagent
STATUS: SIGN-OUT (landing complete)

Task: Mirror Assay's root-document assertion (approved by the owner 2026-11-27) into
Helix-Matrix, then fix what it found. Done.

Touched: `scripts/check_root_docs.py` (new — byte-identical to the copy landed in Assay,
createlee, Helix-Codex and Helix-Solutions); `LICENSE` (new, MIT, byte-identical to
Assay's); `SECURITY.md` (new); `scripts/verify.sh` (new "root-document hygiene" step);
`.github/workflows/ci.yml` (same step, so local and CI agree); `AGENTS.md` (this entry and
the sign-in above). No file moved, renamed or deleted.

Why: GOVERNANCE.md section 2 says "No stray `.md`/`.txt` at the root", but nothing asserted
the *absence* direction — only that the known documents were present, which is how the
2026-11-26 pass could archive reports while the root set still looked satisfied. The gate
now asserts both directions: every root document the section 2 table names exists, and
nothing unlisted sits beside them. The allowed set is parsed out of GOVERNANCE.md, so the
policy keeps one source of truth.

The gate found two real gaps, both now closed. The section 2 table lists `LICENSE` and
`SECURITY.md`; neither existed, and `README.md` has linked to `LICENSE` since the house
README landed — that link was broken on GitHub until this landing. `LICENSE` is the MIT
text the repository already declares in README.md and in the GOVERNANCE.md section 1 repo
map, so nothing new is being asserted here. `SECURITY.md` states the posture, the threat
model (including that `HELIX_MATRIX_HOST` can widen the loopback default and that the
server is unauthenticated by design), the containment guards on `/file/`, `/project/` and
the static handler, and the honest non-goals.

Verification: `bash scripts/verify.sh` → ALL CHECKS PASSED: 27 tests passed, 1 skipped;
byte-compile, JS syntax, JSON and version-consistency all green; and the new step prints
"check_root_docs: OK -- Helix-Matrix/ holds only the GOVERNANCE.md section 2 set" followed
by "check_root_docs: self-test OK -- 7/7 cases behaved" (a planted `STRAY-NOTE.md` and a
planted `NOTES.txt` each stop the gate; a missing required document stops it;
`requirements.txt` at the root is acknowledged as a non-document; a stray under `docs/` is
ignored; an unparsable section 2 fails closed). CI on the pushed commits is the record of
the same steps on a clean runner.

Left undone: nothing failing.

Sensitive: plain `git push origin main` (owner's instruction in chat, 2026-11-27); no force
push, no PR/issue writes, no secrets.

## 2026-12-08 23:56 EET — Seaglass Alpha Free
STATUS: SIGN-IN

Task: Hatem requested replacing Helix-Matrix's built frontend with
`sigmahelix_helix_matrix_offline_personal_life_career_os.html`, archiving the current
version, applying the supplied file as a new version, syncing docs, verifying, committing,
and pushing. Parent workspace checkpoint is `agents.md`; phase P4.

Touched (planned): `app/index.html` (archive + replace); `docs/archive/` (old UI; no
delete); `VERSION`, `README.md`, `CHANGELOG.md`, `AGENTS.md`; source file
`sigmahelix_helix_matrix_offline_personal_life_career_os.html` (move into `app/index.html`
after archiving current UI, preserving content); verification only unless tests reveal a
necessary minimal fix.

Why: explicit owner instruction; current server serves `app/index.html`; reversible archive;
no unrelated pre-existing work. The untracked supplied HTML at repo root is owner work
required for this task, not unrelated. Pre-existing scan already captured; checkout `main`;
remote `origin/main` fast-forwarded `f0a961c`→`156bc59`; no other dirty paths.

Sensitive / network planned: `git push origin main` after local verification; no force push,
no secrets, no history rewrite, no delete; commit only this task's files. Baseline
`./scripts/verify.sh` on `156bc59` passed 28 tests + compile + JS + JSON + root-doc +
version checks. Planned version `1.1.0` unless version policy checks require otherwise.

## 2026-12-09 00:02 EET — Seaglass Alpha Free
STATUS: PHASE-END (P4 frontend replacement committed + pushed; session may continue)

Task: replace `app/index.html`, archive previous UI, apply supplied v1.1.0 HTML, bump
version, correct docs/security, verify, commit, push.

Touched: `app/index.html`; `docs/archive/app-index-v1.0.0.html` (new archive; old content
retained); source root `sigmahelix_helix_matrix_offline_personal_life_career_os.html`
(moved into `app/index.html`, content SHA-256
`a2644e39f9b61804ad67ef5abc5887a4811038ba429cda1e5af035266649486e`); `VERSION` →
`1.1.0`; `server/os_server.py` `server_version` → `HelixMatrix/1.1`; `README.md`;
`CHANGELOG.md`; `SECURITY.md`; `AGENTS.md`. Pre-existing scan found no other dirty
paths; nothing unrelated staged or committed. Root workspace `agents.md` checkpoint
updated separately. No secrets. No force push/history rewrite/delete.

Why: owner instruction 2026-12-08/09; current server serves `app/index.html`; reversible
archive; keep docs truthful. **Conflict reported:** supplied UI has optional browser-stored
Gemini key + external Gemini/Ollama/n8n connections; canonical C24 says secrets never in
client code and house copy said no external calls. Owner instruction applies supplied file
verbatim; source was not silently rewritten; docs corrected; no secret value entered or
committed. Basic mode remains offline.

Verification: `./scripts/verify.sh` → 28 passed + byte-compile + client JS + JSON +
root-doc + version `1.1` from `1.1.0`, ALL CHECKS PASSED; `python3 -m pytest tests/ -q`
→ 28 passed; `node --check /tmp/opencode/helix-matrix-inline.js` extracted from applied
inline `<script>` → syntax OK; `git diff --check` → clean. Server smoke `GET /` on
127.0.0.1 port 8877 → HTTP 200, 112202 bytes, byte match `app/index.html`, new title,
old title absent. Chromium headless rendered DOM → repo-grid N=20; prayer N=5; initial
questions N=5; Studio N=8; Chromium exit 0; Snap stderr mount warnings are environmental
and did not block rendering. Old SHA-256 `f3204a0185cd4c67eb2279d289fa3cdfb82505947f834f757ec547066f035ca9`;
archive match; applied SHA-256 `a2644e39f9b61804ad67ef5abc5887a4811038ba429cda1e5af035266649486e`.
Pushed plain `git push origin main`: `156bc59..cba78c4 main → main`. Initial commit
`cba78c4c2aaeb4424d6f8f0529a8bf692aa2d41d`. Hosted CI on this commit **not checked**
(`gh` auth/API unavailable); no CI-green claim. `git status --porcelain` after pushed P4
clean; this ledger checkpoint itself is appended after P4 push and will be synced in P6
or a final ledger commit.

Left undone: P3 shared governance + README sweep; P5 Helix-CX verification; P6 readme-sync
full repo remote/local matching; P7 final. Hosted CI not verified; no production claim.
Sensitive: owner-authorised commit + plain push to `origin/main`; no force push, secrets,
remote deletion, history rewrite, unrelated commits.

## [2026-12-09 00:46 EET] — Seaglass Alpha Free
STATUS: CORRECTION + PHASE-END (P4 CI verified; README current status corrected)

Task: Replace stale v1.1.0 `in progress` README status with verified local + hosted CI
status; append correction; push. Correct earlier `hosted CI not checked` in appended P4
history by appending, not rewriting.
Touched: `README.md` `Current status`; `AGENTS.md`. No app/index change, no VERSION change,
no archived version change, no unrelated repo content. Workspace `agents.md` P4/P7 records
remain accurate; final root checkpoint will note latest README commit.
Why: Hatem requires README actual status; P4 commits `cba78c4` + `7576e1e` CI checked.
Verification before README-only change: `./scripts/verify.sh` ALL CHECKS PASSED; 28 passed
+ compile + JS + JSON + root-doc + version; `node --check`; server byte match; Chromium
N=20 projects + N=5 prayers + N=5 questions + N=8 Studio. Hosted CI verified:
- `cba78c4` run `48171946104` `feat(frontend): replace dashboard with Helix-Matrix v1.1.0`
  `WORKFLOW_RUN_STATUS_COMPLETED` + `WORKFLOW_RUN_CONCLUSION_SUCCESS`.
- `7576e1e` run `48172191542` `docs(agents): record Helix-Matrix v1.1.0 verification`
  completed + success.
- applied sha256 `a2644e39f9b61804ad67ef5abc5887a4811038ba429cda1e5af035266649486e`;
  archived old sha256 `f3204a0185cd4c67eb2279d289fa3cdfb82505947f834f757ec547066f035ca9`.
After README change rerun `./scripts/verify.sh`, `git diff --check`, remote matching;
hosted CI for this README-only commit checked if obtained; result recorded in workspace.
Left undone: full workspace P3/P6 canonical matching; production claims not made.
Sensitive: plain `git push origin main`; no force push/reset/rebase rewrite/secrets/delete.
