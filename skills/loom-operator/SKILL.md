---
name: loom-operator
description: Operate the Loom deterministic agent runtime via MCP tools (`loom_*`): execute agent prompts, native desktop/computer-use tasks, and StepGraph SOP workflows; handle 5-type HITL approvals, live steering/resume, checkpoint forking, formal deliverable retrieval, and read-only health/license/update diagnostics. Use whenever the user asks to run, inspect, approve, resume, fork, or cancel Loom tasks, control local desktop apps through Loom, or troubleshoot Loom connectivity, license status, or macOS desktop permissions.
---

# Loom Operator

Use Loom's 15 MCP tools (`loom_*`) to run auditable, checkpointed tasks and desktop automations cleanly without leaking unverified state.

For exact parameter schemas and response fields for every tool, read [references/tool-reference.md](references/tool-reference.md) on demand.

## 1. Core Execution Workflows

### A. Freeform Agent or Desktop / Computer-Use Tasks
- Call `loom_exec` with `{"prompt": "<clear user instruction>"}`.
- When the user wants Loom to operate local desktop applications (e.g., WeChat, Safari, Finder, Calculator):
  1. Loom automatically uses its native desktop operator plane when the MCP server is started with `--enable-device-operator` (enabled by default in this plugin) and the active license includes the desktop feature bit.
  2. If a desktop task fails with a permission or backend error, run `loom_probe` with `{"target": "device"}`.
  3. If macOS returns `accessibility=false` or `screen_recording=false`, instruct the user to grant **Accessibility** and **Screen Recording** permissions to this host app in **System Settings → Privacy & Security** (or launch `loom --enable-device-operator mcp serve --transport http --listen 127.0.0.1:8787 --path /mcp` in a Terminal that already holds TCC permissions).
- Reuse an existing conversation/session by passing `session_id` (decimal string returned by a prior `loom_exec`).
- Provide `idempotency_key` whenever retrying a submission so Loom deduplicates instead of creating a duplicate run.

### B. Deterministic StepGraph SOP Execution
- Call `loom_exec` with:
  - `def_path`: workspace path to the SOP file or package directory (e.g. `definitions/my-sop/runtime/sop.json`),
  - `input_json`: JSON-encoded string matching the SOP's top-level `inputs`,
  - optional `def_kind` (defaults to auto-detection, e.g. `"step_graph"`).
- When a run completes with formal deliverables, fetch the accepted output slot via `loom_run_deliverable` (`session_id` + `output_name`) instead of relying only on the short run summary.

### C. Long-Running / Asynchronous Runs (`start_only`)
- For long SOPs or multi-minute tasks where you want an immediate handle, pass `"start_only": true` to `loom_exec`.
- Loom persists the run and returns `run_id` and `session_id` immediately (`stage: "accepted_pending_start"`).
- Disconnecting an MCP request or closing a stream **never** kills a persisted background run; use `loom_run_show` / `loom_runs_list` to monitor, `loom_run_resume` to drive or steer, and `loom_run_cancel` only when the user explicitly wants to stop it.

## 2. Human-in-the-Loop (HITL) Approvals

If `loom_exec` returns `status: "suspended"` with a `hitl_prompt` object:
1. Present the exact prompt details (`hitl_kind`, `payload_json`, `run_id`, `wait_id`) to the user — **never fabricate user approval** for `business_confirmation`, `execution_approval`, or `human_validation`.
2. Once the user decides, call `loom_run_approve` passing **all bound fields verbatim** from `hitl_prompt`:
   - `run_id`, `wait_id`, `epoch`, `kind` (`hitl_kind`), `binding_hash`,
   - `approved` (`true` / `false`),
   - `comment` (human reply or review note) and/or `payload_json` (required for structured `human_validation` / `execution_approval` decisions when specified).
3. By default `loom_run_approve` persists the decision and immediately drives the run forward; pass `"no_continue": true` only if you want to record the decision without resuming yet.

## 3. Recovery, Live Steering, Forking & Cancellation

- **Resume / Live Steer (`loom_run_resume`)**:
  - Omit `prompt` to resume an infrastructure-suspended run.
  - Provide `prompt` to inject a live steering instruction into a non-terminal run (`cancel_inflight` defaults to `true`).
- **Checkpoint Forking (`loom_run_fork`)**:
  - Clone a persisted run checkpoint into a new independent run without mutating the source run's audit history.
  - Useful for A/B branching, retrying from a safe milestone, or exploring alternatives (`start_only: true` persists the fork without driving immediately).
- **Explicit Cancellation (`loom_run_cancel`)**:
  - Use `mode: "graceful"` (default) for normal stop or `mode: "emergency_stop"` for urgent halt, and always supply a clear audit `reason`.

## 4. Diagnostics, License & Update Checks

- **Connectivity & Device Probe**: `loom_probe` (`target`: `"all"`, `"device"`, or a specific target name).
- **License Status**: `loom_license_status` (read-only edition, expiration date, remaining days).
  - If status is `missing` / `expired` or a call fails with `license_expired` (exit codes `20`–`23`), guide the user to get a trial or paid key at `https://crevo.aurakl.ai/loom/pricing` and activate it via `loom license activate <YOUR_KEY>`.
- **Version Check**: `loom_update_check` (read-only check against the official Ed25519-signed release manifest; never modifies the local binary).
