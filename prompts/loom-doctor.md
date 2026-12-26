Check my local Loom environment for the current project workspace and report a concise diagnostic summary:
1. Inspect the offline license status via `loom_license_status` (or `loom license status`).
2. Probe model connectivity and local desktop operator permissions via `loom_probe` with `{"target": "all", "workspace_dir": "<current project absolute path>"}` and `{"target": "device", "workspace_dir": "<current project absolute path>"}`.
3. Check global `~/.loom/` configuration readiness (`.env`, `models.yaml`, `kek.key`) and local host daemon status (`loom daemon status`, if shell access is available).
4. Check for newer signed Loom releases via `loom_update_check`.
If the license is missing/expired, `~/.loom/` is incomplete, `NestedSandboxDenied` is likely in a sandboxed client, or macOS Accessibility/Screen Recording permissions are not granted, give me exact copy-paste commands to fix them.
