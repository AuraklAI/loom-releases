# Changelog

All notable user-facing changes to Loom CLI releases are documented here.

## [v0.2.2] - 2026-12-27

### Added
- Global `~/.loom/` 3-tier fallback for `.env`/`env`, `models.yaml`, `kek.key`, and shared `~/.loom/global-plugins/` (with `--local-workspace` opt-in isolation).
- Self-contained single-file `.loom` SOP bundles (`loom compile --sync-hashes`, transparent encrypted/plain portable execution in any empty workspace).
- Native local background daemon `loom daemon` (`loomd`) with `0600` bearer token auth, `--local` bypass, and explicit `NestedSandboxDenied` diagnostics.
- Universal 4-channel MCP/plugin authentication: explicit `--client-id`, RFC 7591 DCR, MCP 2025-11-25 CIMD, stateless OAuth Broker (`https://loomauth.aurakl.ai` for Google Drive & non-DCR providers), plus encrypted static token login (`--token-stdin` / `--token-env` / hidden-echo TTY).
- Scoped `workspace_dir` / `data_dir` routing across all `loom mcp serve` tools and updated multi-client `plugin/` skills and docs (including native Computer Use `device://desktop/*` primitives).

### Fixed
- Auto-namespace colliding MCP tool names (`mcp__<server>__<tool>`) instead of failing with `DuplicateToolName` (e.g., Google Drive `search_files`).
- Normalize remote MCP `inputSchema` (`$defs`/`$ref` inlining, `format`/`deprecated`/`x-*` stripping, nullable `anyOf` unwrapping) and respect `annotations.readOnlyHint`.
- Fix `McpClient.registerTools` double-free on duplicate registration error.
- Raise `AgentLoop` inline tool-result budget from 96 KB to 256 KB (4 bytes/token) with UTF-8-safe head+tail fallback while keeping checkpoints lightweight via `ArtifactStore`.
- Show step-by-step OAuth progress, always-visible clickable browser URL, exact HTTP status/body on MCP connect failure, and pause diagnostics in `loom exec`.

## [v0.2.1] - 2026-12-24

### Changed
- Translated CLI, runtime, OAuth, and license issuer outputs to English and vendored `tools/build-manifest.mjs` for self-contained publishing.

## [v0.2.0] - 2026-12-24

Initial public preview release.

### Added
- Prebuilt CLI archives for `macos-aarch64`, `macos-x86_64`, `linux-x86_64`, and `linux-aarch64`.
- Durable checkpointed execution and deterministic StepGraph SOP workflows (`loom exec`, `loom run`, `loom resume`, `loom approve`, `loom compile`, `loom probe`).
- Offline Ed25519 license verification with 4-level lookup precedence (`--license` > `LOOM_LICENSE_PATH` > `data_dir/license.lic` > `exe_dir/loom.lic`), 30-day trial support, in-place upgrades via `loom license activate <KEY>`, and dedicated exit codes (`20..23`).
- Non-blocking signed update check against `https://releases.aurakl.ai/loom/manifest.json` (`12h` cache throttle, `<= 1.5s` timeout, `stderr`-only notice) plus manual `loom update check`.
- One-line POSIX installer (`curl -fsSL https://crevo.aurakl.ai/install.sh | sh`) with optional `LOOM_MIRROR_URL` override and BLAKE3 verification via `b3sum`.
- Lightweight Agent Skill wrapper (`skills/loom/SKILL.md`).

### Notes
- Upgrading replaces only the `loom` binary (and any bundled `loom.lic` in the install directory). Existing `~/.loom_data` history and `license.lic` are preserved.
