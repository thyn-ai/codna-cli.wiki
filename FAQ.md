# FAQ

## Is Codna free?

The CLI and MCP server are Apache-2.0 open source, and local use runs on the **free community license**: one `codna login` per machine, no payment. `fix`/`review` use your own model provider key (BYOK), so LLM cost is yours and visible. Paid tiers live on the GitHub App / team side. See [codna.ai](https://codna.ai).

## What needs a login, and what doesn't?

- **No login:** `initialize` / `tools/list` — the full tool list, descriptions, and annotations, plus the `codna://capabilities` resource.
- **Login required:** every actual tool call — all five tools sit behind the same uniform gate. `codna login` once per machine; fully offline thereafter.

## Does introspection need credentials?

No. `tools/list` answers with no key, no keychain access, no network. The gate only runs on `tools/call`, and it checks for the locally stored login artifact (environment → OS keychain), never the network.

## Where does the runtime come from? Is it open source?

The CLI, MCP server, memory layer, and policy engine are open source in this repo. The **agent runtime binaries ship inside the wheel** — staged at build time, not compiled on your machine — and the on-device memory engine comes from the signed Telys runtime bundle under an OEM arrangement. Those binaries and the engine behind them are closed; the runtime source is not public. Details: [Architecture](Architecture).

## I'm logged in — what still leaves my machine?

- Triage, recall, secure, impact, repository mapping: **nothing** — fully offline, 0 LLM tokens.
- `codna_fix` / `codna review`: **one issue-specific evidence bundle** to the model provider you chose, under your key. Not the repository. Secret redaction is always on.
- `codna_fix` with `open_pr=true`: pushes a fix branch to your git remote (that's the point) — needs `GITHUB_TOKEN`.
- Set `privacy.egress: fail-closed` in `codna.yaml` to refuse tests without network denial and skip registry lookups during review.

## Is Windows supported?

Wheels are published for **macOS on Apple silicon** and **Linux x86_64**, Python 3.12–3.13. On Windows, use **WSL2** — it presents as Linux x86_64 and the wheel works there unchanged.

## `codna` vs `codna[mcp]` — which do I install?

- `pip install codna` → the full CLI (`triage`, `fix`, `review`, `secure`, …).
- `pip install "codna[mcp]"` → adds the MCP server dependencies (the official `mcp` package's web stack, deliberately kept out of the base install so it can't clash with your starlette/fastapi). `codna mcp` prints a hint if the extra is missing.

## How do I report a bug?

Three routes, same destination — [thyn-ai/feedback](https://github.com/thyn-ai/feedback), the shared front door for algenta, codna, telys, and sqai:

1. `codna report` from the CLI (attach `--diagnostics` for the redacted `codna doctor` output — which config sources are set, never values),
2. the `codna_report_bug` MCP tool from your AI client,
3. or a plain [GitHub issue](https://github.com/thyn-ai/codna-cli/issues).

Security issues: **never** in public — see [Security](Security).
