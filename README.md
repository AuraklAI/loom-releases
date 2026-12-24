# Loom Releases & Official Multi-Client Agent Plugin

Public binary distribution and official multi-ecosystem Agent Plugin repository for **Loom** — compatible with **Antigravity**, **Claude Code**, **Cursor**, **Codex**, and **Agent Plugins 1.0** hosts.

The Loom implementation repository remains private. **No source code or large binaries are committed to Git history.**

## Repository Layout (Root = Standard Multi-Client Plugin)

```text
.
├── plugin.json                    # Antigravity / Agent Plugins 1.0 manifest
├── mcp_config.json                # Antigravity MCP server config
├── .mcp.json                      # Claude Code / Cursor / Codex MCP config
├── .claude-plugin/
│   ├── plugin.json                # Claude Code plugin manifest
│   └── marketplace.json           # Claude Code marketplace catalog
├── .cursor-plugin/
│   └── plugin.json                # Cursor plugin manifest
├── .codex-plugin/
│   └── plugin.json                # Codex plugin manifest
├── assets/logo.svg
├── rules/AGENTS.md
├── skills/
│   ├── loom-operator/             # Execution, desktop, HITL & diagnostics skill
│   └── loom-sop-author/           # StepGraph SOP authoring, QA & release skill
├── CHANGELOG.md                   # User-facing release log
├── EULA.md                        # End-user license agreement
└── PRIVACY.md                     # Privacy statement
```

## Quick Install (CLI Binary)

```sh
curl -fsSL https://crevo.aurakl.ai/install.sh | sh
```

Verify installation:

```sh
loom --version
loom license status
```

## GitHub Releases Assets (Not Committed to Git)

Each version tag (e.g. `v0.2.0`) attaches:
- `loom-macos-aarch64.tar.gz`
- `loom-macos-x86_64.tar.gz`
- `loom-linux-x86_64.tar.gz`
- `loom-linux-aarch64.tar.gz`
- `BLAKE3SUMS`

## Documentation & Licensing

- Changelog: [CHANGELOG.md](./CHANGELOG.md)
- License Agreement: [EULA.md](./EULA.md)
- Privacy Statement: [PRIVACY.md](./PRIVACY.md)
- Manual: <https://crevo.aurakl.ai/docs>
- Plugin Integration Guide: <https://crevo.aurakl.ai/docs/agent-integration>
- Download & Checksums: <https://crevo.aurakl.ai/download>
- License & Pricing: <https://crevo.aurakl.ai/loom/pricing>
