# StepGraph SOP Authoring, Validation & Acceptance Contract Guide

> **In One Sentence**:
> Free-text prompts let LLMs skip steps, hallucinate numbers, report success without verification, or leave external systems corrupted on failure.
> **StepGraph** compiles enterprise SOPs into a **sealed, deterministic JSON workflow graph** (`format_version = 1`): code strictly controls routing, minimal-scope inputs, acceptance gates, targeted rework with dirty-state cleanup, and reverse SAGA rollback—models operate strictly inside bounded step slots.

---

## Table of Contents

1. [5-Minute Quickstart: Minimal Valid SOP](#1-5-minute-quickstart-minimal-valid-sop)
2. [Core Design Principles](#2-core-design-principles)
3. [Data Types & JSON Pointer Selectors](#3-data-types--json-pointer-selectors)
4. [Complete Field Reference (Top-Level, Steps, 4 Actions, 4 Transitions, Policies)](#4-complete-field-reference)
5. [Complete Enum Dictionary](#5-complete-enum-dictionary)
6. [Validation Gates & CLI / MCP Workflow](#6-validation-gates--cli--mcp-workflow)
7. [Five-Step Guide to Writing Acceptance Contracts](#7-five-step-guide-to-writing-acceptance-contracts)
8. [Ready-to-Use Templates & 10-Point Pre-Launch Checklist](#8-ready-to-use-templates--10-point-pre-launch-checklist)

---

## 1. 5-Minute Quickstart: Minimal Valid SOP

A minimal single-step SOP that reads a workspace file and returns its contents (0 LLM tokens):

```json
{
  "@id": "urn:aurakl:step_graph:demo:read_file_sop:1.0.0",
  "format_version": 1,
  "id": "read_file_sop",
  "version": "1.0.0",
  "name": "Read Workspace File",
  "entry": "step_read",
  "inputs": {
    "doc_path": { "kind": "unstructured_text", "required": true }
  },
  "steps": [
    {
      "id": "step_read",
      "objective": "Read text contents of the requested workspace file path",
      "action": { "kind": "operator", "target_uri": "tool://fs/read" },
      "inputs": {
        "path": { "source": { "input": "doc_path" } }
      },
      "outputs": {
        "file_content": { "kind": "unstructured_text" }
      },
      "next": { "kind": "end" }
    }
  ],
  "final_outputs": {
    "result_text": { "step": "step_read", "slot": "file_content" }
  }
}
```

Execution flow:
1. Caller supplies `{"doc_path": "readme.txt"}` matching top-level `inputs`.
2. Engine starts at `entry` (`"step_read"`).
3. Engine assembles `{"step_id": "step_read", "objective": "...", "inputs": {"path": "readme.txt"}}` and calls `tool://fs/read`.
4. Output is stored into `step_read.file_content`.
5. `next: {"kind": "end"}` triggers `final_outputs` assembly, returning `{"result_text": "..."}`.

---

## 2. Core Design Principles

```mermaid
flowchart TB
    Draft["Authored SOP JSON"] -->|"1. Static Check + Tamper-Evident Seal"| Sealed["SealedStepGraph"]
    Sealed -->|"2. Minimal-Scope Inputs"| Step["Execute Step\noperator / model / human / subrun"]
    Step -->|"Candidate Draft (Not Committed)"| Check{"3. AcceptanceContract"}
    Check -->|"Passed"| Save["Commit Accepted Output\nRegister SAGA Compensation if Write"]
    Save -->|"4. Deterministic Routing"| Next["goto / branch / parallel / end"]
    Check -->|"Failed Within Budget"| Rework["5. Targeted Rework\nArchive Dirty Downstream, Keep Clean Upstream\nInject repair_feedback"]
    Rework --> Step
    Check -->|"Exhausted or Terminal"| Rollback["6. Reverse LIFO SAGA Rollback"]
```

1. **Compile & Seal Before Execution**: Unknown keys, duplicate keys, dangling transitions, unguarded inputs, or missing write compensations are rejected before launch. Valid graphs are canonicalized, hashed (`content_hash`), and sealed (`SealedStepGraph`).
2. **Four Orthogonal Action Kinds**: Deterministic `operator` (0 tokens), bounded `model`, persistent zero-memory `human` HITL pauses, and `subrun` delegation (`step_graph`, `agent_loop`, `dynamic_dag`, `role_team`).
3. **Minimal Visibility Isolation**: A step sees only the inputs explicitly bound in its `inputs` map.
4. **Candidate vs. Committed Isolation**: Model/operator outputs remain isolated drafts until `acceptance` passes.
5. **Targeted Rework with Dirty-State Cleanup**: Rolling back to an earlier step archives dirty downstream outputs while keeping clean upstream snapshots intact and injecting `repair_feedback`.
6. **Separation of Transport Retries vs. Business Rework + Reverse SAGA Rollback**: Network/502 retries use `recovery_policy` without burning `max_attempts`; write failures unwind committed writes in reverse LIFO order; `OutcomeUnknown` locks into reconciliation instead of blindly retrying or refunding.

---

## 3. Data Types & JSON Pointer Selectors

### 3.1 Strict Schema Types (Zero Implicit Coercion)

| Type | Valid Example | Invalid Example | Where Used |
| :--- | :--- | :--- | :--- |
| Required non-empty `string` | `"prepare_order"` | `""`, `null`, `123` | `@id`, `id`, `version`, `name`, `entry`, step `id`, `objective`, URIs |
| Optional `string` (default `""`) | `"Monthly audit"` or omit | `null`, `123` | `description`, `title`, `change_summary`, `guidance.instructions` |
| Nullable `?string` | `"schema://x/v1"`, `null`, or omit | `123`, `false` | `schema`, `ontology_type`, `rework_target`, `repair_step`, `assignee_role` |
| `bool` | `true`, `false` | `"true"`, `1`, `0` | `required`, `preflight_required`, `on_failure.terminal` |
| `u32` | `0`, `1`, `3`, `100` | `-1`, `1.5`, `"2"` | `format_version`, `max_attempts` (`1..=100`), retry/rework limits |
| `i64` | `0`, `500`, `-10` | `12.5`, `"500"` | `budget_cap_cents`, integer branch/acceptance literals |
| `f64` | `0.85`, `99.99` | `"0.85"` | Float comparison literals |
| `string[]` | `["a", "b"]`, `[]` | `"a,b"`, `[1, 2]` | `branches`, `hard_requirements`, `required_evidence`, `task_kinds` |
| Named object map | `{ "order": { ... } }` | `[ { "name": "order" } ]` | `inputs`, `outputs`, `final_outputs`, `criteria`, `scripts` |

### 3.2 Scalar Comparison Rules (Branch & Acceptance)

- **Integers & Floats**: Support all 6 operators (`eq`, `ne`, `gt`, `gte`, `lt`, `lte`) and can compare across int/float safely.
- **Strings / Booleans / `null`**: Support **only `eq` and `ne`** against the exact same type. Comparing `"25"` with `25` triggers `TypeMismatch`; use `exists` to test field presence.

### 3.3 RFC 6901 JSON Pointer Rules (Plus `/*/` Projection in Selectors)

- Root document: `""` (empty string or omitted `pointer`).
- Any non-empty pointer **must begin with `/`**, e.g. `"/order_no"`, `"/buyer/company"`, `"/items/0/sku"`.
- Zero-indexed arrays; leading zeros like `"/items/01/sku"` are invalid.
- Escape `/` in key names as `~1`, and `~` as `~0`.
- `SelectorSpec` in acceptance criteria also supports wildcard array projection `/*/` (e.g. `"/scenarios/*/verifies_invariant_id"`).

---

## 4. Complete Field Reference

> **Strict Allowlist Gate**: Top-level objects accept **only** the 19 allowed fields below (plus optional `"scripts"` when using `script://`), and step objects accept **only** the 10 allowed fields below. Any unknown or duplicate key fails decoding immediately (`UnknownField` / `DuplicateField`).

### 4.1 Top-Level Fields

| Field | Type | Required | Default | Purpose |
| :--- | :--- | :---: | :--- | :--- |
| `@context` | `string` | Optional | `"https://aurakl.ai/ns/step-graph/v1"` | JSON-LD context IRI (offline recognized) |
| `@id` | `string` | **Yes** | — | Globally unique versioned IRI (`urn:aurakl:step_graph:<domain>:<id>:<ver>`) |
| `@type` | `string` | Optional | `"loom:StepGraph"` | Asset type marker |
| `format_version` | `u32` | **Yes** | — (`1`) | Syntax version; must be integer `1` |
| `id` | `string` | **Yes** | — | Stable workflow business ID (`snake_case`) |
| `version` | `string` | **Yes** | — | Semantic version (`"1.0.0"`) |
| `name` | `string` | **Yes** | — | Human-readable title |
| `description` | `string` | Optional | `""` | Concise summary |
| `profile` | enum | Optional | `"lightweight"` | `"lightweight"` or `"professional"` (mandatory `final_acceptance`, 5D `verification_plan`, no `unstructured_text`) |
| `lineage` | `object` | Optional | See 4.2 | `supersedes_id`, `supersedes_hash`, `compatibility` (`backward_compatible` \| `breaking`), `change_summary` |
| `ontology_imports` | `array` | Optional | `[]` | `[{ "iri", "version", "digest" }]` (all 3 non-empty when present) |
| `applicability` | `object` | Optional | See 4.2 | `task_kinds`, `required_inputs`, `excludes` |
| `security` | `object` | Optional | See 4.2 | `data_clearance` (`public` \| `internal` \| `confidential` \| `restricted`), `encryption` (`optional` \| `required`) |
| `scripts` | `object` | Optional | `{}` | Top-level hash-pinned sandboxed script registry (`script://<name>`) |
| `inputs` | `object` | Optional | `{}` | Map of slot name -> `{ kind, schema?, ontology_type?, required? }` |
| `entry` | `string` | **Yes** | — | Step ID executed first |
| `steps` | `array` | **Yes** | — (>= 1) | Array of step definitions |
| `final_outputs` | `object` | **Yes** | — (>= 1) | Map of output name -> `{ "step": "<id>", "slot": "<slot>" }` (must be produced on every path to `end`) |
| `final_acceptance` | `object\|null` | Conditional | `null` | Required under `professional`, optional under `lightweight` |
| `failure_policy` | `object` | Optional | See 4.6 | Graph-wide rework and intervention caps |

### 4.2 Input & Output Slot Contracts

- `structured_record` or `effect_receipt`: **`schema` is required non-empty**.
- `ontology_snapshot`: **`ontology_type` is required non-empty**.
- `unstructured_text`: allowed only under `profile: "lightweight"`.
- **Single Primary Output Slot Convention**: Each step should declare **1 primary output slot** (e.g. `"result"` or `"request"`) holding a structured JSON object with all fields produced by that step.
- **JSON Schema Resolution (`schema://<pack>/<name>/v1`)**: Schemas resolve automatically from `definitions/<pack>/source/schemas/<name>.json`, registered external/grouped pack `source/schemas/<name>.json` or packed `.loom` bundles, `source/schemas/<name>.json` / `schemas/<name>.json`, and grouped `definitions/<group>/<pack>/source/schemas/<name>.json`. Do **not** put JSON Schemas in `ontology_imports`. `loom check` statically verifies every non-inline `schema_conforms` and `progressive.item_schema` file exists and is valid JSON (`missing_schema_asset` / `invalid_schema_asset`).

### 4.3 Step Fields (Exactly 10 Allowed Keys)

| Field | Type | Required | Default | Purpose |
| :--- | :--- | :---: | :--- | :--- |
| `id` | `string` | **Yes** | — | Graph-unique step ID (keep stable across versions) |
| `title` | `string` | Optional | `""` | Human-readable label |
| `objective` | `string` | **Yes** | — | Concrete deliverable objective injected into step payload |
| `action` | `object` | **Yes** | — | One of `operator`, `model`, `human`, `subrun` |
| `inputs` | `object` | Optional | `{}` | Map of param name -> `{ "source": {"input": "..."} \| {"step": "...", "slot": "..."}, "usage"?: "must_use" \| "optional" \| "reference_only" }` |
| `outputs` | `object` | **Yes** | — (>= 1) | Output slot contract map |
| `acceptance` | `object\|null` | Optional | `null` | Step exit acceptance contract |
| `failure_policy` | `object` | Optional | See 4.6 | `max_attempts`, `rework_target`, `on_exhausted`, `on_inconclusive` |
| `recovery_policy` | `object` | Optional | See 4.6 | `model_transport_retries`, `response_repair_retries`, `capability_retries` |
| `next` | `object` | **Yes** | — | One of `goto`, `end`, `branch`, `parallel` |

> Every upstream `{ "step", "slot" }` bound in `inputs` must be **dominated** (guaranteed executed on every path from `entry` to this step); otherwise compilation fails with `.unguarded_upstream_input`.

### 4.4 The Four Action Kinds (`action.kind`)

#### 1) `"operator"` (Deterministic Tool / Script / Connector — 0 LLM Tokens)
```json
"action": {
  "kind": "operator",
  "target_uri": "mcp://erp/create_material_request",
  "effect_safety": "write_non_idempotent",
  "ontology_action": "urn:aurakl:ont:supply_chain:CreateMaterialRequest",
  "preflight_required": true,
  "compensation": {
    "mode": "auto",
    "target_uri": "mcp://erp/cancel_material_request",
    "input_mapping": { "cancel_id": { "receipt_pointer": "/external_id" } }
  }
}
```
- Any `effect_safety` other than `"read_only"` **must** declare `compensation` with `"mode": "auto"` (plus `target_uri`) or `"mode": "require_intervention"` (plus non-empty `reason`), else `.missing_write_compensation`.

> **URI Selection Rule (Fail-Closed)**: Do **not** invent custom `operator://<domain>/<action>` URIs unless backed by a registered host/kernel plugin — Loom's `CapabilityGateway` rejects unregistered URIs fail-closed. Use **`operator://computer-use`** for one-line deterministic desktop automation (`{"app": "...", "goal": "..."}`, enabled via `--enable-device-operator` or `LOOM_DEVICE_DRIVER=native_os`), `script://<name>` for custom local logic (declared under top-level `scripts` and sealed with `loom compile --sync-hashes`), `mcp://<server>/<tool>` for external services (registered via `loom mcp add <server> ...` or an enabled plugin), and `tool://...` for built-in fs/web/bash tools.

#### 2) `"model"` (Bounded LLM Step)
```json
"action": {
  "kind": "model",
  "model_plan": "model://work.reasoning.primary",
  "guidance": {
    "instructions": "Draft the material request JSON strictly matching source order fields.",
    "standards": ["standard://supply_chain/material_rules/v1"]
  },
  "required_skills": ["skill://warehouse_allocation"],
  "capability_policy": {
    "allowed_uris": [],
    "denied_uris": [],
    "max_safety": "read_only",
    "approval_min_safety": null
  },
  "work_mode": { "kind": "single_submission" }
}
```
- `capability_policy.allowed_uris`:
  - `[]` (recommended default): model cannot call any external tools.
  - `["tool://..."]`: allowlisted tools intersected with run-level permissions.
  - `null` / omitted: inherits run-level allowlist without narrowing.
- `work_mode`: `"single_submission"` (default) or `"progressive"` (`source`, `manifest_schema`, `item_schema`, `items_path`, `item_id_path`—`source` must also be bound in step `inputs`).
- **Computer Use Best Practice**: For adaptive GUI/desktop steps (requires `--enable-device-operator` or `LOOM_DEVICE_DRIVER=native_os`), simply use the 1-line alias instead of listing internal primitives:
  ```json
  "capability_policy": {
    "allowed_uris": ["operator://computer-use"],
    "max_safety": "write_non_idempotent"
  }
  ```
  `"operator://computer-use"` expands to the 6 standard desktop primitives (`window`, `observe`, `act`, `batch`, `clipboard`, `realtime`) while excluding `fill_secret` by default; add `"operator://computer-use/secrets"` only when blind vault injection is required. Guide the step to merge consecutive deterministic clicks/inputs into `desktop_batch` and pair with a step-level `acceptance` contract. For advanced per-primitive `device://desktop/*` scoping, see [Capabilities & Validators Spec §2.2 Appendix](sop-capabilities-and-validators-spec.md#22-native-computer-use-operatorcomputer-use).

#### 3) `"human"` (Persistent Zero-Memory HITL Pause)
```json
"action": {
  "kind": "human",
  "purpose": "approval",
  "form_schema": "schema://hitl/manager_approval_form/v1",
  "assignee_role": "supply_chain_manager",
  "anchor_from": { "step": "draft_request", "slot": "request" }
}
```
- `purpose`: `"ask_user"` | `"approval"` | `"human_validation"` | `"intervention"`.
- On rejection (`approved = false`): if `failure_policy.rework_target` is set, engine reworks that upstream step with the human's `comment`; otherwise runs reverse SAGA compensation and terminates.

#### 4) `"subrun"` (Delegated Sub-Executor)
```json
"action": {
  "kind": "subrun",
  "executor_kind": "dynamic_dag",
  "definition_ref": "urn:aurakl:dynamic_dag:legal:batch_clause_audit:1.0.0",
  "budget_cap_cents": 500
}
```
- `executor_kind`: `"step_graph"` | `"agent_loop"` | `"dynamic_dag"` | `"role_team"`.

### 4.5 The Four Transitions (`next.kind`) & Branch Expressions

1. **Direct**: `{"kind": "goto", "step": "submit_erp"}`
2. **Terminal**: `{"kind": "end"}`
3. **Conditional Branch**:
   ```json
   "next": {
     "kind": "branch",
     "cases": [
       {
         "when": { "op": "gt", "left": { "slot": "request", "pointer": "/requested_units" }, "right": { "literal": 20 } },
         "to": { "kind": "goto", "step": "manager_approval" }
       }
     ],
     "default": { "kind": "goto", "step": "submit_erp" }
   }
   ```
   Supported `when` predicates (read strictly from the current step's committed output):
   - Comparison: `{"op": "eq"|"ne"|"gt"|"gte"|"lt"|"lte", "left": {"slot", "pointer"}, "right": {"literal": ...}}`
   - Membership: `{"op": "in", "left": {"slot", "pointer"}, "values": [...]}`
   - Presence: `{"op": "exists", "left": {"slot", "pointer"}}`
   - Logical AND: `{"all": [cond1, cond2]}` (use `"all"`, never `"and"`)
   - Logical OR: `{"any": [cond1, cond2]}` (use `"any"`, never `"or"`)
   - Negation: `{"not": cond}`
4. **Parallel Fork/Join**:
   ```json
   "next": {
     "kind": "parallel",
     "branches": ["fetch_ledger", "fetch_risk"],
     "join": "draft_proposal",
     "on_branch_failure": "wait_all_then_fail"
   }
   ```
   Rules (`.invalid_parallel_group` if violated): >= 2 distinct branches; `join` not in `branches`; every branch must converge to `join` without early `end`; no nested `parallel`; sibling branches cannot read each other's outputs before `join`.

### 4.6 Failure & Recovery Policies

- **Step `failure_policy`**: `max_attempts` (default `1`, range `1..=100`, **includes first execution**—set `>= 2` for any reworkable step!), `rework_target` (`?string`), `on_exhausted` (`"fail"` | `"request_intervention"`), `on_inconclusive` (`"fail"` | `"retry"` | `"request_intervention"`).
- **Step `recovery_policy`**: `model_transport_retries`, `response_repair_retries`, `capability_retries` (technical retries; do NOT burn `max_attempts`).
- **Top-level `failure_policy`**: `max_cross_step_reworks` (default `0`—raise to `>= 1` whenever cross-step rework is used!), `max_final_reworks` (default `0`—raise whenever `final_acceptance` repairs an earlier step!), `max_interventions_per_step`, `max_total_interventions`.

---

## 5. Complete Enum Dictionary

| Field | Allowed Values (`lower_snake_case`) | Default |
| :--- | :--- | :--- |
| `profile` | `"lightweight"`, `"professional"` | `"lightweight"` |
| `lineage.compatibility` | `"backward_compatible"`, `"breaking"` | `"backward_compatible"` |
| `security.data_clearance` | `"public"`, `"internal"`, `"confidential"`, `"restricted"` | `"internal"` |
| `security.encryption` | `"optional"`, `"required"` | `"optional"` |
| `inputs/outputs.*.kind` | `"structured_record"`, `"ontology_snapshot"`, `"effect_receipt"`, `"unstructured_text"` | `"structured_record"` |
| `steps[].inputs.*.usage` | `"must_use"`, `"optional"`, `"reference_only"` | `"must_use"` |
| `action.kind` | `"operator"`, `"model"`, `"human"`, `"subrun"` | — |
| `effect_safety` / `max_safety` | `"read_only"`, `"write_idempotent"`, `"write_non_idempotent"` | `"read_only"` |
| `compensation.mode` | `"record_only"`, `"auto"`, `"require_intervention"` | `"record_only"` |
| `work_mode.kind` | `"single_submission"`, `"progressive"` | `"single_submission"` |
| `human.purpose` | `"ask_user"`, `"approval"`, `"human_validation"`, `"intervention"` | — |
| `subrun.executor_kind` | `"step_graph"`, `"agent_loop"`, `"dynamic_dag"`, `"role_team"` | — |
| `next.kind` | `"goto"`, `"end"`, `"branch"`, `"parallel"` | — |
| `op` | `"eq"`, `"ne"`, `"gt"`, `"gte"`, `"lt"`, `"lte"`, `"in"`, `"exists"` | — |
| `on_branch_failure` | `"wait_all_then_fail"`, `"fail_fast"` | `"wait_all_then_fail"` |
| `criterion.dimension` | `"conformance"`, `"grounding"`, `"coverage"`, `"consistency"`, `"effectiveness"` | — |
| `verifier.kind` | `"builtin"`, `"capability_probe"`, `"ontology_validator"`, `"independent_judge"` | `"builtin"` |
| `on_exhausted` | `"fail"`, `"request_intervention"` | `"fail"` |
| `on_inconclusive` | `"fail"`, `"retry"`, `"request_intervention"` | `"fail"` |
| Definition lifecycle | `"draft"`, `"published"`, `"needs_revalidation"`, `"deprecated"`, `"archived"` | — |

---

## 6. Validation Gates & CLI / MCP Workflow

### 6.1 Static Diagnostic Codes Reference

| Code | Cause & Fix |
| :--- | :--- |
| `.unsupported_format_version` | `format_version` is not `1` |
| `.empty_required_value` | Required string (`@id`, `id`, `version`, `name`, `entry`, `objective`, URI) is empty |
| `.duplicate_identifier` | Duplicate or empty input, step ID, output slot, or final output key |
| `.missing_entry_step` | `entry` does not match any step ID |
| `.invalid_artifact_contract` | Missing `outputs`, missing `schema` for `structured_record`/`effect_receipt`, missing `ontology_type` for `ontology_snapshot`, `unstructured_text` under `professional`, or unbound `progressive.source` |
| `.missing_write_compensation` | Non-`read_only` operator missing `auto` or `require_intervention` compensation |
| `.invalid_field_or_pointer` | Branch cites missing slot or invalid RFC 6901 pointer |
| `.attempts_out_of_range` | `max_attempts` outside `1..=100` |
| `.dangling_edge_target` | `goto`/`branch`/`parallel` references unknown step ID |
| `.unreachable_step` | Step unreachable from `entry` |
| `.dead_end_step` | Step has no path to any `end` |
| `.invalid_parallel_group` | < 2 branches, nested parallel, early `end`, non-convergent branch, or sibling cross-read |
| `unbounded_cycle` | Cycle edge step has `max_attempts < 2` |
| `.non_dominating_rework_target` | `rework_target`/`repair_step` is neither current step nor a strict dominator |
| `.unguarded_upstream_input` | Step input reads non-existent, self, or non-dominating upstream step |
| `.unguarded_final_output` | Some path to `end` does not execute the step producing a `final_outputs` entry |
| `.invalid_verification_plan` | Missing `final_acceptance` or 5D plan under `professional`, mismatched dimension, empty `not_applicable.reason`, or `deferred_to_evaluation` outside `effectiveness` |
| `.invalid_acceptance_contract` | Empty `hard_requirements`, unknown criterion ref, overlap with `advisory`, hard requirement placed inside `expression.any`, or empty `required_evidence` |
| `.selector_out_of_scope` | Step acceptance reads unbound upstream slot or `step_report`; final acceptance reads slot not exposed in `final_outputs` |
| `.invalid_external_reference` | Empty `iri`, `version`, or `digest` in `ontology_imports` |
| `missing_schema_asset` | Non-inline `schema_conforms` or `progressive.item_schema` file is missing from lookup paths (`definitions/<pack>/source/schemas/<name>.json`, grouped `definitions/<group>/<pack>/source/schemas/<name>.json`, `source/schemas/<name>.json`, `schemas/<name>.json`, or `.loom` bundle) |
| `invalid_schema_asset` | Loaded JSON Schema file failed to parse or root is not an object/boolean |

#### Compliant vs. Non-Compliant Authoring Summary

| Dimension | Compliant (Standard) | Non-Compliant (Rejected or Fails at Runtime) |
| :--- | :--- | :--- |
| Format & strict keys | `"format_version": 1`; allowlisted keys only | Version `2`, extra comment keys, or duplicate keys |
| Capability URIs | `tool://fs/*`, `tool://web/*`, `tool://bash/exec`, `operator://computer-use` (opt-in `/secrets`), `operator://hitl/ask_user`, `script://<name>`, `mcp://<server>/<tool>` | Invented unregistered `operator://<domain>/<action>` (e.g., `operator://self_media/...`) |
| `model_plan` | Configured slot such as `"model://work.reasoning.primary"` | Nonexistent `"model_plan://default/..."` |
| JSON Schema layout | Place at `source/schemas/<name>.json` and run `loom check` | Putting `schema://...` in `ontology_imports` or skipping `loom check` |
| Side effects & rework | `compensation` for non-`read_only` `operator`; `max_attempts >= 2` for rework/cycles; odd `panel_size` for `independent_judge` | Missing write compensation, `max_attempts: 1` on cycles, even judge `panel_size` |
| Dataflow dominance | All bound `inputs` are dominated; `final_outputs` produced on every path to `end` | Reading bypassed branch outputs or missing a final output on one path |

### 6.2 CLI & MCP Verification Commands

```bash
# Static check via CLI (or MCP tool: loom_sop_check)
loom check ./definitions/my_sop/ --json

# Compile canonical plaintext or encrypted .loom bundle (or MCP tool: loom_sop_compile)
export LOOM_KEK_HEX="00112233445566778899aabbccddeeff"
loom compile ./definitions/my_sop/ --sync-hashes -o my_sop@1.0.0.loom
loom compile ./definitions/my_sop/ --sync-hashes --cipher sm4-gcm --hash sm3 --kek-file ./tenant.kek --publish --channel stable
```

---

## 7. Five-Step Guide to Writing Acceptance Contracts

Both `steps[].acceptance` and top-level `final_acceptance` share the exact same 5-part schema: `verification_plan`, `criteria`, `hard_requirements`, optional `expression`, and optional `advisory`.

### Step 1: Fill the 5-Dimension `verification_plan` (Required under `professional`)
Every dimension (`conformance`, `grounding`, `coverage`, `consistency`, `effectiveness`) must be one of:
- `{"checked_by": ["criterion_id"]}` (each criterion's `dimension` must match!),
- `{"not_applicable": {"reason": "explicit non-empty rationale"}}`,
- (`effectiveness` only) `{"deferred_to_evaluation": {"reason": "...", "outcome_signal": "csat_score_7d"}}`.

### Step 2: Choose `target` Selector Within Scope
- `{"step_output": {"step": "<id>", "slot": "<slot>", "pointer": "/field"}}`: current step output, or bound upstream step input (in `final_acceptance`, must be exposed in `final_outputs`).
- `{"input": {"slot": "<graph_input>", "pointer": "/field"}}`: allowed everywhere.
- `{"effect_receipt": {"step": "<write_step>", "slot": "<slot>", "pointer": "/status"}}`: allowed everywhere.
- `{"step_report": {"step": "<id>", "pointer": "/summary"}}`: `final_acceptance` only.
- `{"relations": {"relation": "<name>"}}`: for external verifiers.

### Step 3: Specify `expectation`
- `{"core": {"schema_conforms": {"schema": "schema://..."}}}`
- `{"core": {"required_fields": {"pointers": ["/order_no", "/requested_units"]}}}`
- `{"core": {"field_equals": {"expected": "committed"}}}`
- `{"core": {"field_compare": {"op": "lte", "against": {"step_output": {"step": "fetch_risk", "slot": "risk", "pointer": "/max_allowed_limit"}}}}}`
- `{"core": {"hash_matches": {"expected_hash": "blake3:..."}}}`
- `{"capability_result": {"verdict_pointer": "/verdict", "passed_value": "passed", "failed_value": "failed", "observation_pointer": "/summary"}}`
- `{"rubric": {"instructions": "Clear grading instructions for independent_judge"}}`

### Step 4: Configure `verifier` & Non-Empty `required_evidence`
- Built-in (default, fastest): `{"kind": "builtin"}`
- Probe / script: `{"kind": "capability_probe", "capability_uri": "script://verify_xxx"}` (or `probe://audit/*`)
- Ontology: `{"kind": "ontology_validator", "ontology_iri": "...", "object_type_iri": "..."}`
- Independent Judge Panel (recommended pool-driven odd seat count, zero hardcoded models):
  ```json
  "verifier": {
    "kind": "independent_judge",
    "panel_size": 3,
    "agreement": "majority",
    "fallback": ["rejudge", "return_inconclusive"],
    "max_rounds": 2
  },
  "required_evidence": ["/votes"]
  ```
  `panel_size` must be an odd integer (`1..=15`, default `3`; even sizes are rejected at compile time). Omit `panel_members` to draw distinct cross-provider models automatically from `config/models.yaml`'s `allow_as_judge: true` pool with automatic failover on `429`/`401`/`402`/timeouts.
- Always supply at least 1 pointer in `required_evidence` (e.g. `["/actual", "/expected"]`).

### Step 5: Configure `on_failure` & `hard_requirements`
- Write actionable `on_failure.message` strings (fed directly into `repair_feedback`).
- Set `repair_step: null` for in-place step rework, or a dominating upstream step ID (required for repairable failures in `final_acceptance`).
- Set `terminal: true` only for unrecoverable violations that must abort and trigger reverse SAGA compensation immediately.
- List all mandatory criterion IDs in `hard_requirements` (never put a hard requirement inside `expression.any` or `advisory`).

---

## 8. Ready-to-Use Templates & 10-Point Pre-Launch Checklist

### 8.1 Template 1: Lightweight SOP (Read -> Draft -> Verify & Auto-Rework)

```json
{
  "@id": "urn:aurakl:step_graph:supply:quick_restock:1.0.0",
  "format_version": 1,
  "id": "quick_restock",
  "version": "1.0.0",
  "name": "Quick Restock Draft & Verification",
  "profile": "lightweight",
  "entry": "read_order",
  "inputs": {
    "order_key": {
      "kind": "structured_record",
      "schema": "schema://supply/order_key/v1",
      "required": true
    }
  },
  "steps": [
    {
      "id": "read_order",
      "title": "Read Source Order",
      "objective": "Fetch source sales order snapshot by order key",
      "action": {
        "kind": "operator",
        "target_uri": "mcp://erp/get_order",
        "effect_safety": "read_only"
      },
      "inputs": {
        "key": { "source": { "input": "order_key" } }
      },
      "outputs": {
        "order": {
          "kind": "ontology_snapshot",
          "ontology_type": "urn:aurakl:ont:SalesOrder"
        }
      },
      "next": { "kind": "goto", "step": "draft_restock" }
    },
    {
      "id": "draft_restock",
      "title": "Draft Restock Request",
      "objective": "Produce restock JSON containing order_no and requested_units equal to source order units",
      "action": {
        "kind": "model",
        "model_plan": "model://work.reasoning.primary",
        "guidance": {
          "instructions": "Generate restock request JSON from input order; requested_units must equal order.units."
        },
        "capability_policy": { "allowed_uris": [] }
      },
      "inputs": {
        "order": { "source": { "step": "read_order", "slot": "order" } }
      },
      "outputs": {
        "req": {
          "kind": "structured_record",
          "schema": "schema://supply/restock_req/v1"
        }
      },
      "acceptance": {
        "criteria": {
          "fields_complete": {
            "dimension": "conformance",
            "target": { "step_output": { "step": "draft_restock", "slot": "req" } },
            "expectation": {
              "core": { "required_fields": { "pointers": ["/order_no", "/requested_units"] } }
            },
            "required_evidence": ["/missing"],
            "on_failure": { "message": "Output JSON must contain both /order_no and /requested_units." }
          },
          "qty_equals_order": {
            "dimension": "consistency",
            "target": { "step_output": { "step": "draft_restock", "slot": "req", "pointer": "/requested_units" } },
            "expectation": {
              "core": {
                "field_compare": {
                  "op": "eq",
                  "against": { "step_output": { "step": "read_order", "slot": "order", "pointer": "/units" } }
                }
              }
            },
            "required_evidence": ["/actual", "/expected"],
            "on_failure": { "message": "requested_units must exactly match source order /units." }
          }
        },
        "hard_requirements": ["fields_complete", "qty_equals_order"]
      },
      "failure_policy": { "max_attempts": 2, "on_exhausted": "fail" },
      "next": { "kind": "end" }
    }
  ],
  "final_outputs": {
    "restock_request": { "step": "draft_restock", "slot": "req" }
  }
}
```

### 8.2 Template 2: Professional Production SOP (Parallel -> 5D Gate -> Branch HITL -> Auto-Compensated Write -> Final Acceptance)

```json
{
  "@context": "https://aurakl.ai/ns/step-graph/v1",
  "@id": "urn:aurakl:step_graph:finance:credit_limit_adjust:1.0.0",
  "@type": "loom:StepGraph",
  "format_version": 1,
  "id": "credit_limit_adjust",
  "version": "1.0.0",
  "name": "Customer Credit Limit Evaluation & Update",
  "description": "Fetch ledger and risk snapshots in parallel, validate proposal under 5D acceptance, require director approval above 500k, and commit with automatic SAGA rollback.",
  "profile": "professional",
  "lineage": {
    "supersedes_id": null,
    "supersedes_hash": null,
    "compatibility": "backward_compatible",
    "change_summary": "Initial production release"
  },
  "ontology_imports": [
    {
      "iri": "urn:aurakl:ontology:finance",
      "version": "1.0.0",
      "digest": "blake3:1111111111111111111111111111111111111111111111111111111111111111"
    }
  ],
  "applicability": {
    "task_kinds": ["credit_adjustment"],
    "required_inputs": ["customer_req"],
    "excludes": []
  },
  "security": {
    "data_clearance": "confidential",
    "encryption": "required"
  },
  "inputs": {
    "customer_req": {
      "kind": "structured_record",
      "schema": "schema://finance/customer_req/v1",
      "required": true
    }
  },
  "entry": "load_customer",
  "steps": [
    {
      "id": "load_customer",
      "title": "Freeze Customer Snapshot",
      "objective": "Load frozen customer master profile for the requested customer",
      "action": {
        "kind": "operator",
        "target_uri": "mcp://crm/get_customer",
        "effect_safety": "read_only"
      },
      "inputs": {
        "req": { "source": { "input": "customer_req" }, "usage": "must_use" }
      },
      "outputs": {
        "customer": {
          "kind": "ontology_snapshot",
          "ontology_type": "urn:aurakl:ont:finance:Customer",
          "schema": "schema://finance/customer/v1"
        }
      },
      "next": {
        "kind": "parallel",
        "branches": ["fetch_ledger", "fetch_risk"],
        "join": "draft_proposal",
        "on_branch_failure": "wait_all_then_fail"
      }
    },
    {
      "id": "fetch_ledger",
      "title": "Query Payment Ledger",
      "objective": "Query 12-month payment history for the customer",
      "action": {
        "kind": "operator",
        "target_uri": "mcp://erp/query_ledger",
        "effect_safety": "read_only"
      },
      "inputs": {
        "customer": { "source": { "step": "load_customer", "slot": "customer" }, "usage": "must_use" }
      },
      "outputs": {
        "ledger": { "kind": "structured_record", "schema": "schema://finance/ledger/v1" }
      },
      "next": { "kind": "goto", "step": "draft_proposal" }
    },
    {
      "id": "fetch_risk",
      "title": "Query Risk Ceiling",
      "objective": "Query customer risk tier and max_allowed_limit",
      "action": {
        "kind": "operator",
        "target_uri": "mcp://risk/eval_customer",
        "effect_safety": "read_only"
      },
      "inputs": {
        "customer": { "source": { "step": "load_customer", "slot": "customer" }, "usage": "must_use" }
      },
      "outputs": {
        "risk": { "kind": "structured_record", "schema": "schema://finance/risk/v1" }
      },
      "next": { "kind": "goto", "step": "draft_proposal" }
    },
    {
      "id": "draft_proposal",
      "title": "Draft Credit Limit Proposal",
      "objective": "Produce customer_id, proposed_limit, and rationale respecting risk max_allowed_limit",
      "action": {
        "kind": "model",
        "model_plan": "model://work.reasoning.primary",
        "guidance": {
          "instructions": "Synthesize customer, ledger, and risk into credit proposal JSON; proposed_limit must not exceed risk.max_allowed_limit.",
          "standards": ["standard://finance/credit_policy/v1"]
        },
        "capability_policy": { "allowed_uris": [], "max_safety": "read_only" },
        "work_mode": { "kind": "single_submission" }
      },
      "inputs": {
        "customer": { "source": { "step": "load_customer", "slot": "customer" }, "usage": "must_use" },
        "ledger": { "source": { "step": "fetch_ledger", "slot": "ledger" }, "usage": "must_use" },
        "risk": { "source": { "step": "fetch_risk", "slot": "risk" }, "usage": "must_use" }
      },
      "outputs": {
        "proposal": { "kind": "structured_record", "schema": "schema://finance/credit_proposal/v1" }
      },
      "acceptance": {
        "verification_plan": {
          "conformance": { "checked_by": ["proposal_required_fields"] },
          "grounding": { "checked_by": ["customer_id_grounded"] },
          "coverage": { "not_applicable": { "reason": "Single customer proposal with no itemized list" } },
          "consistency": { "checked_by": ["limit_within_risk_cap"] },
          "effectiveness": { "not_applicable": { "reason": "Verified on billing commit receipt in final_acceptance" } }
        },
        "criteria": {
          "proposal_required_fields": {
            "dimension": "conformance",
            "target": { "step_output": { "step": "draft_proposal", "slot": "proposal" } },
            "expectation": {
              "core": { "required_fields": { "pointers": ["/customer_id", "/proposed_limit", "/rationale"] } }
            },
            "verifier": { "kind": "builtin" },
            "required_evidence": ["/missing_fields"],
            "on_failure": { "message": "Proposal must include /customer_id, /proposed_limit, and /rationale.", "terminal": false }
          },
          "customer_id_grounded": {
            "dimension": "grounding",
            "target": { "step_output": { "step": "draft_proposal", "slot": "proposal", "pointer": "/customer_id" } },
            "expectation": {
              "core": {
                "field_compare": {
                  "op": "eq",
                  "against": { "step_output": { "step": "load_customer", "slot": "customer", "pointer": "/customer_id" } }
                }
              }
            },
            "verifier": { "kind": "builtin" },
            "required_evidence": ["/actual", "/expected"],
            "on_failure": { "message": "customer_id must exactly match frozen customer snapshot /customer_id.", "terminal": false }
          },
          "limit_within_risk_cap": {
            "dimension": "consistency",
            "target": { "step_output": { "step": "draft_proposal", "slot": "proposal", "pointer": "/proposed_limit" } },
            "expectation": {
              "core": {
                "field_compare": {
                  "op": "lte",
                  "against": { "step_output": { "step": "fetch_risk", "slot": "risk", "pointer": "/max_allowed_limit" } }
                }
              }
            },
            "verifier": { "kind": "builtin" },
            "required_evidence": ["/actual", "/cap"],
            "on_failure": { "message": "proposed_limit exceeds risk /max_allowed_limit; reduce proposed_limit.", "terminal": false }
          }
        },
        "hard_requirements": ["proposal_required_fields", "customer_id_grounded", "limit_within_risk_cap"]
      },
      "failure_policy": { "max_attempts": 3, "on_exhausted": "request_intervention", "on_inconclusive": "fail" },
      "recovery_policy": { "model_transport_retries": 2, "response_repair_retries": 1, "capability_retries": 0 },
      "next": {
        "kind": "branch",
        "cases": [
          {
            "when": { "op": "gt", "left": { "slot": "proposal", "pointer": "/proposed_limit" }, "right": { "literal": 500000 } },
            "to": { "kind": "goto", "step": "director_approval" }
          }
        ],
        "default": { "kind": "goto", "step": "apply_credit_limit" }
      }
    },
    {
      "id": "director_approval",
      "title": "Risk Director Approval (> 500k)",
      "objective": "Obtain risk director approval for credit limit proposals above 500,000",
      "action": {
        "kind": "human",
        "purpose": "approval",
        "form_schema": "schema://hitl/credit_approval/v1",
        "assignee_role": "risk_director",
        "anchor_from": { "step": "draft_proposal", "slot": "proposal" }
      },
      "inputs": {
        "proposal": { "source": { "step": "draft_proposal", "slot": "proposal" }, "usage": "must_use" }
      },
      "outputs": {
        "approval_receipt": { "kind": "effect_receipt", "schema": "schema://hitl/approval_receipt/v1" }
      },
      "failure_policy": { "max_attempts": 1, "rework_target": "draft_proposal", "on_exhausted": "fail" },
      "next": { "kind": "goto", "step": "apply_credit_limit" }
    },
    {
      "id": "apply_credit_limit",
      "title": "Commit to Billing System",
      "objective": "Update customer credit limit in core billing system and return commit receipt",
      "action": {
        "kind": "operator",
        "target_uri": "mcp://billing/update_credit_limit",
        "effect_safety": "write_idempotent",
        "ontology_action": "urn:aurakl:ont:finance:UpdateCreditLimit",
        "preflight_required": true,
        "compensation": {
          "mode": "auto",
          "target_uri": "mcp://billing/rollback_credit_limit",
          "input_mapping": { "change_tx_id": { "receipt_pointer": "/tx_id" } }
        }
      },
      "inputs": {
        "proposal": { "source": { "step": "draft_proposal", "slot": "proposal" }, "usage": "must_use" }
      },
      "outputs": {
        "tx_receipt": { "kind": "effect_receipt", "schema": "schema://finance/tx_receipt/v1" }
      },
      "next": { "kind": "end" }
    }
  ],
  "final_outputs": {
    "customer": { "step": "load_customer", "slot": "customer" },
    "proposal": { "step": "draft_proposal", "slot": "proposal" },
    "tx_receipt": { "step": "apply_credit_limit", "slot": "tx_receipt" }
  },
  "final_acceptance": {
    "verification_plan": {
      "conformance": { "not_applicable": { "reason": "Validated per step" } },
      "grounding": { "checked_by": ["final_customer_grounded"] },
      "coverage": { "not_applicable": { "reason": "Single credit limit adjustment" } },
      "consistency": { "checked_by": ["final_matches_request"] },
      "effectiveness": { "checked_by": ["billing_tx_committed"] }
    },
    "criteria": {
      "final_customer_grounded": {
        "dimension": "grounding",
        "target": { "step_output": { "step": "draft_proposal", "slot": "proposal", "pointer": "/customer_id" } },
        "expectation": {
          "core": {
            "field_compare": {
              "op": "eq",
              "against": { "step_output": { "step": "load_customer", "slot": "customer", "pointer": "/customer_id" } }
            }
          }
        },
        "verifier": { "kind": "builtin" },
        "required_evidence": ["/actual", "/expected"],
        "on_failure": { "repair_step": "draft_proposal", "message": "Final proposal customer_id mismatches frozen customer snapshot.", "terminal": false }
      },
      "final_matches_request": {
        "dimension": "consistency",
        "target": { "step_output": { "step": "draft_proposal", "slot": "proposal", "pointer": "/customer_id" } },
        "expectation": {
          "core": {
            "field_compare": {
              "op": "eq",
              "against": { "input": { "slot": "customer_req", "pointer": "/customer_id" } }
            }
          }
        },
        "verifier": { "kind": "builtin" },
        "required_evidence": ["/actual", "/expected"],
        "on_failure": { "repair_step": "draft_proposal", "message": "Final proposal customer_id mismatches initial customer_req.", "terminal": false }
      },
      "billing_tx_committed": {
        "dimension": "effectiveness",
        "target": { "step_output": { "step": "apply_credit_limit", "slot": "tx_receipt", "pointer": "/status" } },
        "expectation": { "core": { "field_equals": { "expected": "committed" } } },
        "verifier": { "kind": "builtin" },
        "required_evidence": ["/status"],
        "on_failure": { "message": "Billing receipt status is not committed; aborting and rolling back.", "terminal": true }
      }
    },
    "hard_requirements": ["final_customer_grounded", "final_matches_request", "billing_tx_committed"]
  },
  "failure_policy": {
    "max_cross_step_reworks": 2,
    "max_final_reworks": 1,
    "max_interventions_per_step": 3
  }
}
```

### 8.3 10-Point Pre-Launch Self-Check

1. `format_version` is integer `1`; `@id`, `id`, `version`, `name`, `entry` are non-empty.
2. Zero unknown or duplicate keys in top-level or step objects.
3. One primary output slot per step; `schema` set for `structured_record`/`effect_receipt`, `ontology_type` set for `ontology_snapshot`.
4. Every non-`read_only` operator declares `auto` or `require_intervention` compensation.
5. Model steps without tool needs lock `"capability_policy": { "allowed_uris": [] }`.
6. Branch logic uses `"all"` / `"any"` (not `"and"` / `"or"`), wraps constants in `{"literal": ...}`, and uses `/`-prefixed pointers.
7. Every upstream slot bound in `inputs` or `final_outputs` is produced on **every** path (no bypass branches).
8. `parallel` branches never cross-read siblings and all converge to `join`.
9. Step acceptance only reads bound inputs/own outputs; `final_acceptance` only reads `final_outputs`.
10. Reworkable steps have `max_attempts >= 2`, and graphs using cross-step or final rework raise top-level `max_cross_step_reworks` / `max_final_reworks > 0`.

After passing `loom_sop_check` and `loom_sop_compile`, follow the [Independent QA, Canary & Rollback Operations Guide](release-qa-operations-guide.md) for safe production rollout.
