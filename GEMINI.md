# Loom Extension Context for Gemini CLI

You have access to the **Loom (`loom_*`)** MCP server (15 tools) for deterministic StepGraph SOP workflows, persistent checkpointed runs, native desktop/computer-use automation, HITL approvals, run forking, and SOP validation/compilation/QA/release governance.

## Operating Guidelines

- **Execution & Desktop Tasks**: Use `loom_exec` for freeform persistent tasks, local desktop control (enabled via `--enable-device-operator`), and StepGraph SOP workflows (`def_path` + `input_json`). Read detailed usage from `skills/loom-operator/SKILL.md` and `skills/loom-operator/references/tool-reference.md`.
- **SOP Authoring & Governance**: Whenever creating or modifying a StepGraph SOP, follow `skills/loom-sop-author/SKILL.md` and always validate via `loom_sop_check`, compile via `loom_sop_compile`, test via `loom_sop_qa`, and govern rollouts via `loom_sop_release`.
- **License Gate**: If `loom` fails to start with exit code `20`–`23` or returns `license_expired`, instruct the user to get a trial or commercial key at `https://crevo.aurakl.ai/loom/pricing` and run `loom license activate <YOUR_KEY>`.
- **macOS Desktop Permissions**: If desktop control fails, call `loom_probe` with `{"target": "device"}`. If `accessibility=false` or `screen_recording=false`, instruct the user to enable Accessibility and Screen Recording for their Terminal/host app in System Settings → Privacy & Security.
