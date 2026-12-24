# Changelog

All notable user-facing changes to Loom CLI releases are documented here.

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
