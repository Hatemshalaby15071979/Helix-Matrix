# Helix-Matrix — Security

## The security posture in one line

**Offline by default; explicit connections when configured.** The app serves one loopback
address. Basic v1.1.0 use reads no secrets, makes no external request, and keeps personal
state in browser `localStorage`; any repository learning records are local files that
`.gitignore` excludes from publication. Optional Ollama, Google Gemini, and n8n connections
send user-selected context to the configured service only when explicitly enabled.

## Threat model (summary)

| Threat | Mitigation |
|---|---|
| Reaching the app from another machine | `server/os_server.py` binds `127.0.0.1` by default (loopback only). `HELIX_MATRIX_HOST` can override that; setting it to a routable address publishes an **unauthenticated** server, so treat it as a deliberate, temporary act, never a setting to leave behind. |
| A local process reading or changing your records | There is no authentication by design — this is a single-user local app. Any process running as you can already read the same files directly, so the API adds no exposure; it does mean another account on a shared machine should not be given access to this one. |
| Path traversal through the read endpoints | `/file/…`, `/project/…` and the static handler reject `..`, leading-dot names and backslashes, then resolve the target and confirm it stays inside its configured root (`inside()`), and serve only an allowlisted set of suffixes. A request that escapes is answered `404`. |
| Personal data leaking into the repository | v1.1.0 working state stays in browser `localStorage`; any answers, quiz attempts, term grades, day state, day notes and metacognition decisions under `learning-records/` are git-ignored. The single committed record is an intentional format fixture, not personal data. |
| Secrets in the tree | No API key, token or credential is committed to the repository. Optional Live Gemini stores a user-entered API key in browser `localStorage`; it is not written into source files. Basic offline mode reads or transmits no secret. |
| Supply chain | The server and engine use the Python standard library only — no third-party runtime dependency, so there is no dependency tree to poison. The replacement frontend needs no external asset. |
| Outbound calls | Basic offline mode uses no outbound requests. Repo server checks probe loopback `127.0.0.1:8766` / `127.0.0.1:5678`. Optional Ollama sends prompts/context to the configured host. Optional Live Gemini sends prompts, relevant context, checked source text, an API key for authentication, and optional web-search requests to Google; provider terms and retention apply. Optional n8n webhooks receive approved/configured events. No outbound call is claimed to have read a page unless it returned usable content. |
| Eavesdropping on the wire | The server speaks plain HTTP, which is appropriate for loopback and inappropriate beyond it. Do not expose it to a network without putting a TLS-terminating proxy in front. |

## Non-goals (honest)

- This is **not** a hardened multi-user service. It has no accounts, no sessions, no
  authorization layer, and it does not need them for one person on one machine.
- The "live" indicators for sibling services are health probes, not verified integrity:
  a reachable service is reported as reachable, nothing more.
- It is not a backup system. `export_history` writes a portable copy on demand; keeping
  that copy somewhere safe is your job.

## Reporting Security Issues

Please do **not** open a public issue for a security problem.

1. Open the **Security** tab of this repository.
2. Choose **Report a vulnerability** (GitHub Security Advisories).
3. Describe the issue, the endpoint or file affected, and how to reproduce it.

The report is visible only to the maintainers, and you get a reply in the advisory thread
once it has been triaged.

## Supported versions

`main` is the only supported line. Fixes land there; older branches are not maintained.
