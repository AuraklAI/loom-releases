# Loom MCP Server Tool Reference (15 Tools)

All tools are exposed by `loom mcp serve` (both `stdio` and Streamable HTTP `2026-07-28`) through `FacadeBundle`.

## 1. Execution & HITL

| Tool | Required Args | Optional Args | Purpose |
| :--- | :--- | :--- | :--- |
| `loom_exec` | `prompt` or `def_path` | `def_kind`, `input_json`, `session_id`, `idempotency_key`, `start_only` | Submit and drive a freeform agent prompt (including native desktop operator when enabled) or deterministic StepGraph SOP workflow. Bridges up to 8 rounds of `elicitation/create` if supported by the MCP client; otherwise returns `suspended` + `hitl_prompt`. |
| `loom_run_approve` | `run_id`, `approved` | `wait_id`, `epoch`, `kind`, `binding_hash`, `comment`, `payload_json`, `no_continue` | Submit a cryptographically bound human decision for any of the 5 HITL kinds (`ask_user`, `business_confirmation`, `execution_approval`, `human_validation`, `fault_intervention`). |
| `loom_run_resume` | `run_id` | `prompt`, `cancel_inflight` | Resume an infra-suspended run (no `prompt`) or inject a live steering prompt into a non-terminal run. |
| `loom_run_cancel` | `run_id` | `mode` (`graceful` \| `emergency_stop`), `reason` | Explicitly cancel a persisted run with an audit reason. |

## 2. Observation, Deliverables & Forking

| Tool | Required Args | Optional Args | Purpose |
| :--- | :--- | :--- | :--- |
| `loom_runs_list` | *(none)* | `status`, `limit` (`1..200`, default `20`) | List active and historical runs in the current workspace. |
| `loom_run_show` | `run_id` | `redacted` (`bool`) | Inspect run status, executor ID, phase name, and completed steps (`redacted: true` returns minimal redacted summary). |
| `loom_run_deliverable` | `session_id`, `output_name` | *(none)* | Read the latest formally accepted deliverable (artifact ID, producer run ID, content digest, and full content bytes) from a session. |
| `loom_run_fork` | `source_run_id` | `session_id`, `idempotency_key`, `start_only` | Idempotently clone a persisted checkpoint into a new independent run without altering source run history. |

## 3. SOP Authoring, Compilation, QA & Release Governance

| Tool | Required Args | Optional Args | Purpose |
| :--- | :--- | :--- | :--- |
| `loom_sop_check` | `path` or `source_json` | `definition_kind` (default `step_graph`), `strict_published` | Statically validate a StepGraph SOP file, modular `$include` package, or inline JSON without side effects. |
| `loom_sop_compile` | `path` or `source_json` | `definition_kind`, `cipher` (`aes-128-gcm` \| `sm4-gcm`), `hash` (`blake3` \| `sm3`), `plain`, `strict_published`, `publish`, `channel`, `output_path` | Validate, enumerate dependency closure, and compile/seal a SOP package. Encrypted compilation fails closed (`missing_kek`) unless `--kek-file` or `LOOM_KEK_HEX` is configured; pass `plain: true` for canonical plaintext JSON. |
| `loom_sop_qa` | `candidate`, `suite` | `baseline`, `channel`, `definition_kind`, `author`, `actor` (default `8001`), `output_path` | Run an independent blind QA regression suite enforcing author/evaluator separation and reporting `execution_mode` (`static_check` \| `controlled_replay` \| `live_model_call`). |
| `loom_sop_release` | `action`, `target` | `channel`, `definition_kind`, `baseline_path`/`baseline_json`, `candidate`, `weight` (`20%`/`2000bp`/`2000`), `qa_report_path`/`qa_report_json`, `approval_path`/`approval_json`, `approve_by`, `approve_comment`, `expected_revision`, `to_target`, `reason`, `emergency_drain`, `actor` | Manage release lifecycle actions: `status`, `diff`, `canary`, `promote`, and `rollback`. |

## 4. Read-Only Diagnostics

| Tool | Required Args | Optional Args | Purpose |
| :--- | :--- | :--- | :--- |
| `loom_probe` | *(none)* | `target` (`all` \| `device` \| `desktop` \| specific target), `prompt`, `model` | Read-only connectivity, latency, and native macOS desktop TCC permission probe. |
| `loom_license_status` | *(none)* | *(none)* | Read-only inspection of offline Ed25519 license edition, features, expiration timestamp, and remaining days. |
| `loom_update_check` | *(none)* | *(none)* | Read-only check against the official signed release manifest for newer versions and verified BLAKE3 download digests. |

## 5. Streamable HTTP Observation Endpoint

When running `loom mcp serve --transport http`, in addition to `POST /mcp` and `DELETE /mcp`, clients can open a read-only SSE observation stream:

```http
GET /mcp?run_id=<decimal_run_id>&after=<event_seq> HTTP/1.1
MCP-Session-Id: <session_id>
```

Closing this `GET` stream only unsubscribes from events and never cancels the underlying run.
