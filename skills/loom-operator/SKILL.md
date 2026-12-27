---
name: loom-operator
description: Operate the Loom deterministic agent runtime via MCP tools (`loom_*`) or verified `loom` CLI commands: execute freeform agent prompts, native desktop/computer-use tasks, and portable StepGraph SOP workflows (JSON, modular packages, or self-contained `.loom` bundles); pass `workspace_dir` cleanly across projects; manage 5-type HITL approvals, live steering/resume, checkpoint forking, formal deliverables, local `loom daemon`, external MCP servers/plugins, and deterministic troubleshooting (`NestedSandboxDenied`, Fake-IP proxy, `~/.loom/` global config, license gate, macOS TCC). Use whenever the user asks to run, inspect, approve, resume, fork, or cancel Loom tasks, control local desktop apps through Loom, configure Loom MCP/plugins/daemon, or diagnose Loom runtime errors.
---

# Loom Operator

Use Loom's 15 MCP tools (`loom_*`) — or the verified `loom` CLI when operating in a shell-only client — to run auditable, checkpointed workflows and desktop automations cleanly.

For exact parameter schemas, response fields, and verified CLI syntax, read [references/tool-reference.md](references/tool-reference.md) on demand.

## 1. Golden Rules (Read Before Every Call)

1. **Always pass `workspace_dir` on MCP calls**: For every workspace-scoped tool (`loom_exec`, `loom_runs_list`, `loom_run_*`, `loom_sop_*`, `loom_probe`), explicitly pass `"workspace_dir": "<absolute path to user's active project>"`. This guarantees relative files, sandboxed scripts, and `.loom_data` stay inside the user's project directory and never pollute the plugin install folder.
2. **Global `~/.loom/` config works in any directory**: Loom automatically falls back to `~/.loom/.env` (or `~/.loom/env`), `~/.loom/models.yaml`, and `~/.loom/kek.key` (`~/` expansion supported). Never tell the user to copy or symlink `.env` / `models.yaml` / `kek.key` into every project unless they explicitly want per-project overrides.
3. **Never bypass or inspect Loom internals on sandbox errors**: If running `loom` CLI inside a sandboxed outer agent (e.g., Doubao Workspace or Codex sandbox) fails with `NestedSandboxDenied` or macOS Seatbelt `sandbox_apply: Operation not permitted`, do **not** read Loom source files or weaken sandboxes — instruct the user to run `loom daemon start` (or `loom daemon install` on macOS) once in their native host Terminal. `loom` CLI then transparently proxies via loopback `127.0.0.1:18787` with a `0600` bearer token.

## 2. Core Execution Workflows

### A. Deterministic StepGraph SOP & Portable `.loom` Bundles
- Call `loom_exec` with:
  - `workspace_dir`: absolute path to the target project directory,
  - `def_path`: path to a self-contained `.loom` bundle (plain or `LEN2` encrypted — auto-decrypted via `~/.loom/kek.key`), a compiled `sop.json`, or a modular SOP package directory,
  - `input_json`: JSON-encoded string matching the SOP's top-level `inputs`,
  - optional `def_kind` (defaults to auto-detection, e.g. `"step_graph"`).
- CLI equivalent:
  ```sh
  loom exec --def ./my_workflow.loom -i '{"topic":"..."}'
  ```
- When a run completes with formal deliverables, fetch the accepted output slot via `loom_run_deliverable` (`session_id` + `output_name` + `workspace_dir`) instead of relying only on the short run summary.

### B. Freeform Agent or Native Desktop / Computer-Use Tasks
- Call `loom_exec` with `{"prompt": "<clear instruction>", "workspace_dir": "<project_abs_path>"}`.
- Reuse a conversation/session by passing `session_id` (decimal string returned by a prior `loom_exec`), and supply `idempotency_key` on retries to deduplicate safely.
- When controlling local desktop apps (WeChat, Safari, Finder, etc.):
  1. Loom enables its native desktop plane when launched with `--enable-device-operator` (enabled by default in this plugin) and the active license includes the desktop feature bit.
  2. In StepGraph SOPs, use `"operator://computer-use"` directly (in `model` step `allowed_uris` or as a deterministic `operator` step with `{"app": "...", "goal": "..."}`) — no need to list internal `device://desktop/*` URIs (add `"operator://computer-use/secrets"` only when blind vault injection is required).
  3. If a desktop call fails with a permission error, run `loom_probe` with `{"target": "device", "workspace_dir": "<project_abs_path>"}`.
  4. If macOS reports `accessibility=false` or `screen_recording=false`, instruct the user to enable **Accessibility** and **Screen Recording** for this host app in **System Settings → Privacy & Security** (or run `loom --enable-device-operator mcp serve --transport http --listen 127.0.0.1:8787 --path /mcp` in a granted Terminal).

### C. Long-Running / Asynchronous Runs (`start_only`)
- Pass `"start_only": true` to `loom_exec` for multi-minute SOPs when you want an immediate `run_id` + `session_id` (`stage: "accepted_pending_start"`).
- Closing an MCP request or SSE stream **never** cancels a persisted background run. Monitor via `loom_run_show` / `loom_runs_list`, resume or steer via `loom_run_resume`, and stop only on explicit user request via `loom_run_cancel`.

## 3. Human-in-the-Loop (HITL) Approvals

If `loom_exec` returns `status: "suspended"` with a `hitl_prompt` object:
1. Present the exact prompt details (`hitl_kind`, `payload_json`, `run_id`, `wait_id`) to the user — **never fabricate user approval** for `business_confirmation`, `execution_approval`, or `human_validation`.
2. After the user decides, call `loom_run_approve` passing **all bound fields verbatim** from `hitl_prompt` (plus `workspace_dir`):
   - `run_id`, `wait_id`, `epoch`, `kind` (`hitl_kind`), `binding_hash`, `approved` (`true` / `false`),
   - optional `comment` and/or `payload_json` (for structured decisions).
3. By default `loom_run_approve` persists the decision and immediately drives the next turn; pass `"no_continue": true` only to record without resuming.

## 4. Recovery, Steering, Forking & Cancellation

- **Resume / Live Steer (`loom_run_resume`)**: Omit `prompt` to resume an infra-suspended run; provide `prompt` to inject a live steering instruction (`cancel_inflight` defaults to `true`).
- **Checkpoint Forking (`loom_run_fork`)**: Clone a persisted run checkpoint into a new independent run without mutating source audit history (`start_only: true` persists without driving).
- **Explicit Cancellation (`loom_run_cancel`)**: Use `mode: "graceful"` (default) or `mode: "emergency_stop"` with a clear audit `reason`.

## 5. Local Daemon, External MCP & Plugin CLI (Exact Verified Syntax)

- **Host Daemon (eliminates nested outer sandbox errors)**:
  ```sh
  loom daemon start          # start background host daemon (127.0.0.1:18787, 0600 token in ~/.loom/run/loomd.json)
  loom daemon status         # verify running PID, listen address & health
  loom daemon stop           # gracefully stop host daemon
  loom daemon install        # macOS: install & load user LaunchAgent for auto-start
  loom --local <cmd> ...     # bypass daemon and force in-process execution
  ```
- **External MCP Servers (`loom mcp`)** *(note: do NOT pass `--transport`; HTTP uses `--url`, stdio uses `-- <cmd> [args...]`)*:
  ```sh
  loom mcp add <name> --url https://example.com/mcp [--bearer-token-env API_TOKEN]
  loom mcp login <name>      # OAuth 2.1 PKCE login for HTTP MCP server
  loom mcp add <name> -- npx -y @modelcontextprotocol/server-filesystem .
  loom mcp list | get <name> | tools [name] | probe [name] | remove <name>
  ```
- **Loom Plugins (`loom plugin`)**:
  ```sh
  loom plugin install <source_uri> [plugin_id]
  loom plugin auth <plugin_id> [--server <name>]
  loom plugin ls | get <id> | enable <id> | disable <id> | upgrade <id> <uri> | remove <id>
  ```

## 6. Deterministic Troubleshooting Matrix

| Symptom / Error | Exact Root Cause & User Action |
| :--- | :--- |
| `NestedSandboxDenied` or Seatbelt `sandbox_apply: Operation not permitted` (exit `71`) | Outer AI client already runs inside a macOS sandbox. Instruct user to run `loom daemon start` (or `loom daemon install`) once in native Terminal, then retry. |
| `license_expired` or exit codes `20`–`23` | Missing/expired/invalid offline license. Direct user to `https://aurakl.ai/loom/pricing` and run `loom license activate <YOUR_KEY>`, then verify with `loom_license_status`. |
| `missing_kek` when compiling/running encrypted `.loom` | No KEK configured. Ask user to save their 32-hex KEK into `~/.loom/kek.key` (`chmod 600`) or pass `--kek-file` / `LOOM_KEK_HEX` (or pass `plain: true` when compiling plaintext). |
| Public web/model egress blocked on `198.18.x.x` | Local proxy Fake-IP DNS active (e.g., Clash/Surge). Set `LOOM_ALLOW_FAKE_IP=1` in `~/.loom/.env` or pass `--allow-fake-ip`. |
| `accessibility=false` or `screen_recording=false` from `loom_probe(target="device")` | Missing macOS TCC permissions. Guide user to grant Accessibility & Screen Recording in System Settings → Privacy & Security, or run `loom --enable-device-operator mcp serve --transport http` from a granted Terminal. |
| `missing_schema_asset` or `schema not found` | Referenced `schema://<pack>/<name>/v1` file is missing from lookup paths (do **not** use `ontology_imports` for JSON Schemas). Place the file at `definitions/<pack>/source/schemas/<name>.json`, grouped `definitions/<group>/<pack>/source/schemas/<name>.json`, or `schemas/<name>.json` (or run `loom compile --sync-hashes` to bundle all schemas into a self-contained `.loom` file). |
| Model / provider not found in a new directory | Global `~/.loom/models.yaml` or `~/.loom/.env` not configured yet. Ask user to configure `~/.loom/models.yaml` and `~/.loom/.env` once so every workspace inherits them automatically. |
