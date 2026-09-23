# Security

Product security page: [codna.ai/security](https://codna.ai/security). If you remember one line: **never report security problems in public issues, PRs, or discussions.**

## Reporting a vulnerability

Report privately through either channel:

1. **GitHub Security Advisories** (preferred) — this repo's **Security → Report a vulnerability** tab.
2. **Email** — `security@algenta.ai` (the shared security contact for all Algenta-family products).

Include where possible: impact description, the affected component (CLI, MCP server, memory layer, installer), reproduction steps or PoC, and the version tested (`codna --version`). What to expect: acknowledgement within 3 business days, initial assessment and severity triage within 7, regular updates, coordinated disclosure with a published advisory once a fix is available, and credit (unless you prefer anonymity).

## Scope

**In scope** — this repository's own code:

- The MCP server (`codna/mcp_server.py`) — tool dispatch, the login gate, error paths
- The login and key-management clients — device-code flow, keychain storage, accidental secret logging
- Evidence-bundle construction and the always-on secret redaction
- Insecure defaults in the package

**Out of scope for this repository** (redirect privately to `security@algenta.ai`):

- The staged agent-runtime binaries and the closed engine behind them
- The accounts portal, license issuance, and control-plane infrastructure
- The hosted GitHub App server (its operator-only `[webhook]` extra is not part of a default install)

## Credential handling

- **Keys are lazy, per call — never at startup.** `codna mcp` boots with nothing loaded; the login artifact is resolved **per tool call** — environment first, then the OS keychain via a non-secret name index (so a clean machine is never prompted) — never the network. Presence proves the login; it is not re-validated against the control plane (offline by design).
- **Provider keys (BYOK)** are set with `codna key set <provider>`, stored in the OS keychain, and never printed. Prefer that over environment variables.
- **No secrets in client configs.** The MCP config is `command: codna, args: [mcp]`; `GITHUB_TOKEN` and provider keys are optional additions you make deliberately.
- **Secret redaction is always on** and cannot be turned off; `codna doctor --diagnostics` reports *which* config sources are set, never their values.
- **Source distributions exclude** runtime binaries, keys, `.env` files, and logs.

## The trust model

What you audit is what you run: the open package in this repo is the same tree the wheel is built from, and the closed pieces arrive as staged binaries inside that wheel (the on-device memory engine comes from the signed Telys runtime bundle). Forking the repo or deleting the login gate changes nothing about what a licensed engine will execute — entitlement is enforced by the platform, not the client. The egress story is equally explicit: offline paths are offline by construction, and `privacy.egress: fail-closed` in `codna.yaml` refuses to run tests without network denial.

## Reporting cheatsheet

- Security vulnerability → private advisory or `security@algenta.ai` (**never** a public issue)
- Ordinary bug → `codna report`, the `codna_report_bug` MCP tool, or [GitHub Issues](https://github.com/thyn-ai/codna-cli/issues)
- Everything else → [docs.codna.ai](https://docs.codna.ai)
