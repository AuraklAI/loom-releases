# Loom Extension Context for Gemini CLI

You have access to the **Loom (`loom_*`)** MCP server (15 tools) for deterministic StepGraph SOP workflows (including self-contained `.loom` bundles), persistent checkpointed runs, native desktop/computer-use automation, HITL approvals, run forking, and SOP validation/compilation/QA/release governance.

## Operating Guidelines

- **Always pass `workspace_dir`**: On every workspace-scoped `loom_*` call (`loom_exec`, `loom_runs_list`, `loom_run_*`, `loom_sop_*`, `loom_probe`), explicitly pass `"workspace_dir": "<absolute path to current project>"` so `.loom_data` and relative files stay in the user's project workspace.
- **Execution & Desktop Tasks**: Use `loom_exec` for freeform persistent tasks, local desktop control (enabled via `--enable-device-operator`), and StepGraph SOP workflows (`def_path` + `input_json`). Read detailed usage from `skills/loom-operator/SKILL.md` and `skills/loom-operator/references/tool-reference.md`.
- **SOP Authoring & Governance**: Whenever creating or modifying a StepGraph SOP, follow `skills/loom-sop-author/SKILL.md`: run `loom_sop_check`, compile portable bundles via `loom_sop_compile` (`sync_script_hashes: true`), and use `loom_sop_qa` + `loom_sop_release` for production rollouts.
- **Nested Sandbox / Local Daemon**: If `loom` CLI fails inside a sandboxed outer client with `NestedSandboxDenied` or `sandbox_apply: Operation not permitted`, instruct the user to run `loom daemon start` (or `loom daemon install`) once in their native host Terminal.
- **License Gate**: If `loom` fails to start with exit code `20`–`23` or returns `license_expired`, instruct the user to get a trial or commercial key at `https://aurakl.ai/loom/pricing` and run `loom license activate <YOUR_KEY>`.
- **macOS Desktop Permissions**: If desktop control fails, call `loom_probe` with `{"target": "device", "workspace_dir": "<project_abs_path>"}`. If `accessibility=false` or `screen_recording=false`, instruct the user to enable Accessibility and Screen Recording for their Terminal/host app in System Settings → Privacy & Security.
