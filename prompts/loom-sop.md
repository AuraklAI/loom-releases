Use the `loom-sop-author` skill to design, validate, and compile a portable deterministic StepGraph SOP for the following goal:

$@

Follow Track A (pass `workspace_dir` on every `loom_sop_*` call):
1. Author a clean modular `format_version: 1` SOP package under `definitions/` (minimal-scope inputs, strict acceptance contracts, odd pool-driven judge panel size if needed, and write-side compensation).
2. Validate with `loom_sop_check` until zero diagnostics remain.
3. Compile a self-contained portable bundle with `loom_sop_compile` (`sync_script_hashes: true`; omit `plain` to emit an encrypted `.loom` when `~/.loom/kek.key` / KEK is configured, or set `plain: true` for canonical JSON).
4. Summarize the inputs, step graph, acceptance checks, and the exact `loom_exec` / `loom exec` command to run the bundle from any directory.
