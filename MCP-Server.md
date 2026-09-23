# MCP Server

`codna mcp` runs Codna as a [Model Context Protocol](https://modelcontextprotocol.io) server over **stdio** — the same engine the CLI uses, inside Cursor, Claude Desktop, or your own agent. Server source: [`codna/mcp_server.py`](https://github.com/thyn-ai/codna-cli/blob/main/codna/mcp_server.py) (built on the official MCP Python SDK, FastMCP). Registry entry: [`io.github.thyn-ai/codna`](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.thyn-ai/codna) on the Official MCP Registry.

## Transport

- **stdio** via the official `mcp` Python SDK (FastMCP) — install with the `codna[mcp]` extra.
- One server, five tools, one resource (`codna://capabilities` — @-mentionable so the client knows what Codna offers), one prompt (`fix_bug` — a templated triage-then-fix workflow).
- The server **never crashes on input**: every tool failure comes back as `codna_<tool> error: …` text.

## The five tools

| Tool | What it does | Needs |
| --- | --- | --- |
| `codna_triage` | Understand a repo and locate the code relevant to an issue. Deterministic, 0 LLM tokens — returns suspect files plus the context-reduction the engine achieved. | free `codna login` |
| `codna_secure` | Prove which SARIF scanner findings (CodeQL, Semgrep, Snyk, Trivy) are reachable — classifies each finding and reports autofix eligibility. Read-only, 0 LLM tokens. `sarif_path` required. | free `codna login` |
| `codna_recall` | Recall code from local on-device memory — semantic + lexical search over the symbols this machine has already indexed. The index builds on first use and lives outside the git checkout. | free `codna login` (which also installs the on-device runtime) |
| `codna_fix` | Root-cause and plan a fix — **read-only by default** (returns root cause, impacted symbols, blast radius, confidence, patch reference). With `open_pr=true` it pushes a fix branch and **opens a real pull request** (needs a git URL for `repo`). | free `codna login` + provider key (BYOK, e.g. `ANTHROPIC_API_KEY`); + `GITHUB_TOKEN` for `open_pr=true` |
| `codna_report_bug` | File a bug, feature, or question to [thyn-ai/feedback](https://github.com/thyn-ai/feedback) — the shared front door for algenta, codna, telys, and sqai. Same submission path as the `codna report` CLI. | free `codna login` + `GITHUB_TOKEN` (else returns a pre-filled URL for a human to submit) |

## Annotations

| Tool | readOnly | destructive | idempotent | openWorld | Why |
| --- | --- | --- | --- | --- | --- |
| `codna_triage` | ✅ | – | ✅ | – | Same repo + same issue → same suspect files; re-triage changes nothing |
| `codna_secure` | ✅ | – | ✅ | ❌ | Same SARIF in → same classification out; reads one local file, no network |
| `codna_recall` | ✅ | – | ✅ | ❌ | On-device memory only: no network, no sidecar, 0 LLM tokens |
| `codna_fix` | ❌ | ❌ | – | ✅ | Default is plan-only (read-only in effect), but `open_pr=true` writes outside this machine: it opens a real PR — additive, never destructive |
| `codna_report_bug` | ❌ | ❌ | – | ✅ | Only ever **creates** a new issue; never modifies or deletes existing state |

## The login gate (uniform, per call)

Every `tools/call` for a registered tool runs the same gate: resolve the Codna account key from the environment first, then the OS keychain via the non-secret name index (a clean machine is never prompted) — **never the network**. Presence of the key proves the login state; it is not validated against the control plane (offline by design). Without it the tool returns:

```
codna_<tool> error: requires the one-time free `codna login` device authorization (free community license); run `codna login` once — fully offline thereafter
```

Introspection (`initialize`/`tools/list`) stays credential-free.

## Error model

Failures are text, never exceptions — the server process survives anything a client sends:

| Situation | What comes back |
| --- | --- |
| Not logged in | `codna_<tool> error: requires the one-time free codna login …` (above) |
| Missing required argument | `codna_<tool> error: query is required` / `sarif_path is required` / `title is required` |
| Domain failure | `codna_<tool> error: <details>` (e.g. SARIF provenance incomplete, naming the errors) |
| `open_pr` misuse | `codna_fix error: open_pr=true needs a GITHUB_TOKEN …` / `… needs a git URL …` / `… needs an issue …` |

## Where next

- Client setup and BYOK: [Getting Started](Getting-Started)
- Why the gate is offline by design: [Architecture](Architecture)
