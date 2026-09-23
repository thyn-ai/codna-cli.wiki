# Getting Started

Install the CLI, log in once, point your AI client at the MCP server. Five minutes.

## Install

```bash
pip install "codna[mcp]"     # or: pipx install "codna[mcp]" · uv tool install "codna[mcp]"
codna --version
```

Python **3.12–3.13**. Wheels for **macOS on Apple silicon** and **Linux x86_64** (Windows: use **WSL2**). `git` on your `PATH`. No Node, Bun, Docker, or server — the agent runtime ships inside the wheel.

The `[mcp]` extra pulls the MCP server dependencies (the official `mcp` package and its web stack). A plain `pip install codna` gives you the full CLI; `codna mcp` prints an install hint if the extra is missing.

## Log in (once per machine)

```bash
codna login
```

Device authorization (RFC 8628) through the accounts portal → a free **community license** registered to this machine. The resulting account key is stored locally (environment first, then the OS keychain) and everything runs **fully offline thereafter** — repository mapping, triage, recall, and `impact` need no key and no network at all.

Local commands need no Codna key beyond the login. `fix` and `review` use **your own model provider key** (BYOK), stored in the OS keychain and never printed:

```bash
codna key set anthropic    # also: openai, gemini, google, groq, mistral, openrouter, xai, cursor
```

## Run the MCP server

```bash
codna mcp                              # serve over stdio
codna mcp --repo /path/to/repo         # set the default repo for tool calls
codna mcp install --client cursor      # write the client config (or: --client claude; add --project for a project-local file)
```

…or add this block to a client's MCP config yourself:

```json
{
  "mcpServers": {
    "codna": {
      "command": "codna",
      "args": ["mcp"]
    }
  }
}
```

No `env` block is required for the login — the key is resolved from the OS keychain at call time. Optional environment:

| Variable | Purpose |
| --- | --- |
| `CODNA_MCP_DEFAULT_REPO` | Default repo for tool calls (set automatically by `codna mcp --repo`) |
| `ANTHROPIC_API_KEY` (or another provider key) | Only for `codna_fix`'s planner — prefer `codna key set` over env |
| `GITHUB_TOKEN` | Only for `codna_fix` with `open_pr=true` and for auto-filing `codna_report_bug` |

## The licensing model

Introspection (`initialize`/`tools/list`) needs no credentials. Executing tools requires a free community login (`codna login` / device registration) — fully offline thereafter. The gate is uniform across all five tools: the account key is resolved **per call** from the environment or OS keychain — never the network — and its presence alone proves the login state (it is not re-validated against the control plane, offline by design).

On top of that gate, per-tool needs: `codna_fix` needs a BYOK provider key (+ `GITHUB_TOKEN` when `open_pr=true`); `codna_report_bug` needs `GITHUB_TOKEN` or it returns a pre-filled issue URL; `codna_recall` uses the on-device memory runtime the same `codna login` installs.

## The CLI beyond MCP

```bash
codna triage . --issue "checkout total is wrong"     # suspect files. Deterministic. 0 LLM tokens.
codna review . --pr 123 --post                        # findings with a verdict on the pull request
codna fix . --tests --apply --max-iterations 3        # patch, re-run your tests, re-fix until green
codna fix <git url> --ref <sha> --issue "…" --open-pr # push a branch and open a pull request
codna secure . --from-sarif results.sarif             # which scanner findings are reachable. 0 LLM tokens.
```

Other commands: `init`, `status`, `doctor`, `login`, `key`, `impact`, `memory export`, `report`. Full reference: [docs.codna.ai/reference/cli](https://docs.codna.ai/reference/cli).

## Where next

- The five tools, their annotations, and the error model: [MCP Server](MCP-Server)
- What leaves your machine (and what never does): [Architecture](Architecture) · [Security](Security)
- Guides: [docs.codna.ai/guides/mcp](https://docs.codna.ai/guides/mcp)
