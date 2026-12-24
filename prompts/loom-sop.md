Use the `loom-sop-author` skill to design, validate, and compile a deterministic StepGraph SOP for the following goal:

$@

Follow the full delivery loop:
1. Author a clean modular `format_version: 1` SOP package under `definitions/` (with minimal-scope inputs, strict acceptance contracts, odd pool-driven judge panel size if needed, and write-side compensation).
2. Validate with `loom_sop_check` until zero diagnostics remain.
3. Compile with `loom_sop_compile` (`plain: true` to `runtime/sop.json`, or encrypted `.loom` if KEK is configured).
4. Summarize the inputs, step graph, acceptance checks, and how to run it via `loom_exec`.
