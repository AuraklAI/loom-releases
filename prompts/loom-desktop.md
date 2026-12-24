Use the `loom-operator` skill to execute the following local desktop/computer-use task via `loom_exec`:

$@

If `loom_exec` reports a desktop permission error, run `loom_probe` with `{"target": "device"}` and guide me on granting Accessibility and Screen Recording permissions (or running `loom --enable-device-operator mcp serve --transport http`). If Loom pauses for HITL confirmation, show me the bound `hitl_prompt` details and wait for my approval before calling `loom_run_approve`.
