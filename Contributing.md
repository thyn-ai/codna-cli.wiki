# Contributing

Contributions are welcome — bug reports first, code by arrangement. The honest model up front: **this repo is a mirror.** The canonical Codna source lives in a private product repo; accepted changes are applied there and the mirror syncs them out. There is no separate public development branch.

## The fastest useful contributions

| You want to… | Do this |
| --- | --- |
| Report a bug | `codna report` (the CLI), the `codna_report_bug` MCP tool, or [open an issue](https://github.com/thyn-ai/codna-cli/issues) — all three land with the same fields. Include `codna --version`, platform, and a minimal repro; `--diagnostics` attaches the redacted `codna doctor` output |
| Report a docs/wiki error | Same trackers — say which page and quote the wrong line |
| Request a capability | Open an issue describing the tool or command you want; accepted requests are implemented in the private source and flow out with the next mirror sync + release |
| Fix code | Open an issue **first** and say you're working on it — the source of truth is private, so maintainers port accepted diffs and the sync republishes them here |

## Pull requests

1. Open the issue, agree the change.
2. Title your PR `[codna-cli] <Title>` (the house convention: `[<package_name>] <Title>`), one concern per PR, [Conventional Commits](https://www.conventionalcommits.org/) for messages.
3. A maintainer ports the accepted diff to the private source; the next mirror sync brings it back with you credited in the PR thread.

Please don't hand-edit the `server.json` version pin — it's bumped by the release train (see [Versioning & Releases](Versioning-and-Releases)).

## Running from source

```bash
git clone https://github.com/thyn-ai/codna-cli
cd codna-cli
pip install -e ".[mcp]"
python -m pytest tests/          # the mirrored test suite
```

Most of the suite runs offline; anything that exercises `fix` needs a provider key, and anything that executes gated paths needs the free `codna login`.

## Ground rules

- Apache-2.0, inbound=outbound per GitHub's Terms of Service §D.6 — no CLA.
- Secret redaction is always on in product code — keep it that way; never add a path that prints keys, tokens, or license material.
- Never commit credentials, `.env` files, logs, or runtime binaries (source distributions exclude them by construction).
- Security issues go through the private channels in [Security](Security), never a public PR.

## Wiki etiquette

This wiki is the long-form companion to the README. Keep pages short and task-focused; every command and tool name must match the repo **today** (check against [`codna/`](https://github.com/thyn-ai/codna-cli/tree/main/codna) before saving); link absolutely to repo files and relatively between wiki pages; update the [sidebar](_Sidebar) when adding a page.
