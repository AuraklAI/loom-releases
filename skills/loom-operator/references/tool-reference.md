# Loom MCP Server Tool Reference (15 Tools) & Verified CLI Syntax

All 15 tools are exposed by `loom mcp serve` (`stdio` and Streamable HTTP `2026-07-28`) through `FacadeBundle`.

> **Workspace Scoping (`workspace_dir` & `data_dir`)**: All 13 workspace-scoped tools below accept optional `workspace_dir` (absolute path, `~/` expanded) and `data_dir`. When supplied, Loom dynamically boots an isolated per-request host for that project directory (`proc_env > target .env > ~/.loom/.env`), re-seals the active license for the target `.loom_data`, and leaves the server's default workspace untouched. Relative `workspace_dir` paths are rejected fail-closed.

## 1. Execution & HITL

| Tool | Required Args | Optional Args | Purpose |
| :--- | :--- | :--- | :--- |
| `loom_exec` | `prompt` or `def_path` | `def_kind`, `input_json`, `session_id`, `idempotency_key`, `start_only`, `workspace_dir`, `data_dir` | Submit and drive a freeform agent prompt (including native desktop operator when enabled) or deterministic StepGraph SOP workflow (JSON, modular package, or self-contained `.loom` bundle). Bridges up to 8 rounds of `elicitation/create` when supported; otherwise returns `suspended` + `hitl_prompt`. |
| `loom_run_approve` | `run_id`, `approved` | `wait_id`, `epoch`, `kind`, `binding_hash`, `comment`, `payload_json`, `no_continue`, `workspace_dir`, `data_dir` | Submit a cryptographically bound human decision for any of the 5 HITL kinds (`ask_user`, `business_confirmation`, `execution_approval`, `human_validation`, `fault_intervention`). |
| `loom_run_resume` | `run_id` | `prompt`, `cancel_inflight`, `workspace_dir`, `data_dir` | Resume an infra-suspended run (no `prompt`) or inject a live steering prompt into a non-terminal run. |
| `loom_run_cancel` | `run_id` | `mode` (`graceful` \| `emergency_stop`), `reason`, `workspace_dir`, `data_dir` | Explicitly cancel a persisted run with an audit reason. |

## 2. Observation, Deliverables & Forking

| Tool | Required Args | Optional Args | Purpose |
| :--- | :--- | :--- | :--- |
| `loom_runs_list` | *(none)* | `status`, `limit` (`1..200`, default `20`), `workspace_dir`, `data_dir` | List active and historical runs in the target or current workspace. |
| `loom_run_show` | `run_id` | `redacted` (`bool`), `workspace_dir`, `data_dir` | Inspect run status, executor ID, phase name, and completed steps (`redacted: true` returns minimal redacted summary). |
| `loom_run_deliverable` | `session_id`, `output_name` | `workspace_dir`, `data_dir` | Read the latest formally accepted deliverable (artifact ID, producer run ID, content digest, and full content bytes) from a session. |
| `loom_run_fork` | `source_run_id` | `session_id`, `idempotency_key`, `start_only`, `workspace_dir`, `data_dir` | Idempotently clone a persisted checkpoint into a new independent run without altering source run history. |

## 3. SOP Authoring, Compilation, QA & Release Governance

| Tool | Required Args | Optional Args | Purpose |
| :--- | :--- | :--- | :--- |
| `loom_sop_check` | `path` or `source_json` | `definition_kind` (default `step_graph`), `strict_published`, `workspace_dir`, `data_dir` | Statically validate a StepGraph SOP file, modular `$include` package, or inline JSON without side effects. |
| `loom_sop_compile` | `path` or `source_json` | `definition_kind`, `cipher` (`aes-128-gcm` \| `sm4-gcm`), `hash` (`blake3` \| `sm3`), `plain`, `sync_script_hashes`, `strict_published`, `publish`, `channel`, `output_path`, `workspace_dir`, `data_dir` | Validate, sync script SHA-256 hashes (when `sync_script_hashes: true`), pack all non-`sop/` bundle assets (`scripts/`, `resources/`, `schemas/`, `standards/`, `templates/`, `expert/`, `skills/`), and seal a portable self-contained `.loom` bundle (or canonical plaintext JSON when `plain: true`). Encrypted mode fails closed (`missing_kek`) unless `~/.loom/kek.key`, `--kek-file`, or `LOOM_KEK_HEX` is configured. |
| `loom_sop_qa` | `candidate`, `suite` | `baseline`, `channel`, `definition_kind`, `author`, `actor` (default `8001`), `output_path`, `workspace_dir`, `data_dir` | Run an independent blind QA regression suite enforcing author/evaluator separation and reporting `execution_mode` (`static_check` \| `controlled_replay` \| `live_model_call`). |
| `loom_sop_release` | `action`, `target` | `channel`, `definition_kind`, `baseline_path`/`baseline_json`, `candidate`, `weight` (`20%`/`2000bp`/`2000`), `qa_report_path`/`qa_report_json`, `approval_path`/`approval_json`, `approve_by`, `approve_comment`, `expected_revision`, `to_target`, `reason`, `emergency_drain`, `actor`, `workspace_dir`, `data_dir` | Manage release lifecycle actions: `status`, `diff`, `canary`, `promote`, and `rollback`. |

## 4. Read-Only Diagnostics

| Tool | Required Args | Optional Args | Purpose |
| :--- | :--- | :--- | :--- |
| `loom_probe` | *(none)* | `target` (`all` \| `device` \| `desktop` \| specific target), `prompt`, `model`, `workspace_dir`, `data_dir` | Read-only connectivity, latency, and native macOS desktop TCC permission probe. |
| `loom_license_status` | *(none)* | *(none)* | Read-only inspection of offline Ed25519 license edition, features, expiration timestamp, and remaining days. |
| `loom_update_check` | *(none)* | *(none)* | Read-only check against the official signed release manifest for newer versions and verified BLAKE3 download digests. |

## 5. Streamable HTTP Observation Endpoint

When running `loom mcp serve --transport http`, in addition to `POST /mcp` and `DELETE /mcp`, clients can open a read-only SSE observation stream:

```http
GET /mcp?run_id=<decimal_run_id>&after=<event_seq> HTTP/1.1
MCP-Session-Id: <session_id>
```

Closing this `GET` stream only unsubscribes from events and never cancels the underlying run.

## 6. Verified `loom` CLI Quick Reference

```sh
# Global flags (place before or after subcommand):
#   -C / --cd <dir>          --data-dir <dir>         --kek-file <path>
#   --allow-fake-ip          --enable-device-operator --local

# Execute SOP (.loom / sop.json / package dir) or freeform prompt
loom exec --def ./workflow.loom -i '{"key":"value"}'
loom exec "Inspect local logs and summarize errors"

# Validate & compile self-contained portable .loom bundle (auto-syncing script sha256)
loom check definitions/my-sop/source/sop/sop.json
loom compile definitions/my-sop/source/sop/sop.json --sync-hashes -o dist/my-sop.loom
loom compile definitions/my-sop/source/sop/sop.json --sync-hashes --plain -o dist/my-sop.json

# Local host daemon (solves nested outer sandboxes)
loom daemon start | status | stop | run [--listen 127.0.0.1:18787] | install | uninstall

# External MCP servers & plugins
loom mcp add <name> --url <https://...> [--bearer-token-env ENV]
loom mcp login <name>
loom mcp add <name> -- <cmd> [args...]
loom mcp list | get <name> | tools [name] | probe [name] | remove <name>
loom plugin install <source_uri> [plugin_id]
loom plugin auth <plugin_id> [--server <name>]
loom plugin ls | get <id> | enable <id> | disable <id> | remove <id>

# License & signed release check
loom license activate <LOOM1-... or /path/to/license.lic>
loom license status
loom update check
```
