# Loom StepGraph Tools, Generic Verification Architecture & Modular Bundler Specification

> **Scope**: Defines Loom's zero-SOP-hardcoding built-in toolset (`tool://`), three-layer generic verification architecture (built-in evaluators + domain-agnostic `probe://audit/*` primitives + hash-pinned sandboxed `script://` / `probe://sandbox/script` and standard `mcp://` services), heterogeneous judge panel pools, and the modular `$include` SOP bundler contract.
>
> **Architectural Invariant (OCP / DIP)**: The Loom microkernel and runtime never hardcode any domain-specific SOP field names, enum values, or business oracles. Whether running 3 or 10,000 `.loom` packages, all workflows run on the same generic engine and capability registries.

---

## 1. Modular SOP Source `$include` Expansion Contract

To keep complex SOPs human-readable and maintainable instead of monolithic multi-thousand-line JSON files, SOP packages use a **layered `source/` + self-contained `runtime/`** structure:

```text
definitions/<pkg>/
├── source/
│   ├── sop/
│   │   ├── sop.json                      # Top-level skeleton (inputs, outputs, security, step $include list)
│   │   ├── final-acceptance.json         # Final acceptance contract
│   │   └── steps/
│   │       ├── 01-<step_id>/
│   │       │   ├── step.json             # Step topology (inputs / outputs / next / failure / recovery)
│   │       │   ├── guidance.json         # Model instructions & standards (model steps only)
│   │       │   └── acceptance.json       # Step acceptance contract
│   │       └── ...
│   ├── expert/                           # L1 persona & methodology
│   ├── standards/                        # L2 domain standards
│   ├── templates/                        # L2 output templates
│   ├── schemas/                          # JSON Schema 2020-12 contracts
│   └── validators/                       # Optional hash-pinned read-only validation scripts
└── runtime/
    └── sop.json                          # Expanded canonical single-file JSON (or sealed .loom bundle)
```

### 1.1 `$include` Syntax & Deterministic Expansion Rules

1. **Recognition**: Any JSON object containing **exactly one key `"$include"`** whose value is a non-empty relative path string is treated as an inline inclusion directive.
2. **Path Resolution & Security Boundary**:
   - Relative paths resolve against the **parent directory of the current file**.
   - Absolute paths or `..` traversals escaping the package root are rejected with `BundlePathEscape`.
3. **Recursive Expansion & Cycle Detection**:
   - An expansion stack detects cyclic includes immediately (`CyclicInclude`).
   - The expanded document feeds directly into `step_graph.codec.compileAndSeal` for full static validation and sealing.

---

## 2. Orthogonal Built-In Tools, Sandboxing & Registry Isolation

Loom provides an orthogonal built-in filesystem toolset without overlapping format-specific tools (search uses `fs/glob` + `fs/grep`; writing text, Markdown, or standalone HTML uses `fs/write` + `fs/edit`, constrained per step by `StepCapabilityScope`):

- **Cross-Platform Sandbox**:
  - `FsSandbox`: In-process workspace confinement, per-segment symlink checks, safe directory creation, and atomic writes.
  - `HostSandbox`: OS-level subprocess isolation (macOS `Seatbelt` `/usr/bin/sandbox-exec`, Linux `Bubblewrap` `bwrap`; fails closed if no backend is available).
- **Three-Layer Registry Isolation**:
  1. `CapabilityRegistry`: Top-level URI router for `tool://`, `operator://`, `validator://`, `probe://`, `connector://`, `mcp://`, and `script://` (longest-prefix routing; probes/compensators with `spec == null` are invisible to models).
  2. `ToolRegistry`: Model-visible tool specifications and built-in/MCP shadowing merge.
  3. `SkillRegistry`: Static `SKILL.md` discovery and on-demand loading.

| Capability URI | Model Tool Name | Channel | `EffectSafety` | Compensation / Reconcile | Input Contract | Description |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `tool://fs/read` | `fs_read` | `local_operator` | `read_only` | `none` | `path: string`, `offset?: u32`, `limit?: u32` | Read reference files or source slices inside `FsSandbox`. |
| `tool://fs/list` | `fs_list` | `local_operator` | `read_only` | `none` | `path?: string` | List files and subdirectories within a relative workspace path. |
| `tool://fs/glob` | `fs_glob` | `local_operator` | `read_only` | `none` | `pattern: string`, `path?: string` | Find workspace-relative paths matching glob patterns (e.g. `**/*.md`). |
| `tool://fs/grep` | `fs_grep` | `local_operator` | `read_only` | `none` | `pattern: string`, `path?: string`, `glob?: string`, `case_insensitive?: bool` | Search workspace text files and return `path:line:text` matches. |
| `tool://fs/write` | `fs_write` | `local_operator` | `write_idempotent` | `reconcile` (`SHA-256`) | `path: string`, `content: string` | Create parent directories and atomically write files inside the workspace sandbox. |
| `tool://fs/edit` | `fs_edit` | `local_operator` | `write_idempotent` | `reconcile` (`SHA-256`) | `path: string`, `old_string: string`, `new_string: string`, `expected_version?: string`, `replace_all?: bool` | Targeted replacement with optional `expected_version` SHA-256 optimistic lock. |
| `mcp://<server>/<tool>` | `<tool>` | `connector` | As declared | As declared | Dynamic JSON Schema from MCP `tools/list` | Standard JSON-RPC 2.0 MCP client bridge to external domain tools or verifiers. |

---

## 3. Three-Layer Generic Verification Architecture

All step-level and final acceptance contracts compose across three generic layers:

### 3.1 Layer 1: Built-In Deterministic Evaluators (`verifier.kind = "builtin"`)

Evaluated in memory with zero I/O:
- **Wildcard Array Projection (`/*/`)**: `SelectorSpec` JSON Pointers support `*` to project and flatten arrays (e.g. `/scenarios/*/verifies_invariant_id`, `/stories/*/implements_requirement_ids/*`), enabling cross-step lineage checks with `set_coverage`, `ref_integrity`, and `count_between`.
- **Built-In Predicates**: `schema_conforms`, `required_fields`, `field_equals`, `field_compare`, `count_between`, `text_excludes`, `set_coverage`, `ref_integrity`, `hash_matches`, plus `all` / `any` boolean combinations.

### 3.2 Layer 2: Parameterized Domain-Agnostic Audit Primitives (`probe://audit/*`)

Four read-only, model-invisible probes handle graph theory and file-integrity properties via URI query parameters.

#### Standard Verdict Envelope
Every `probe://` verifier returns structured JSON echoing `candidate_hash` to prevent stale-evidence replay:
```json
{
  "candidate_hash": "<64-hex-blake3>",
  "verdict": "passed",
  "passed": true,
  "summary": "DAG acyclicity verified: 12 nodes, 18 edges, 0 cycles.",
  "mismatches": []
}
```
On failure, `"verdict": "failed"`, `"passed": false`, and `"summary"` + `"mismatches"` feed directly into StepGraph rework prompts.

#### The Four Generic Audit Primitives

1. **`probe://audit/dag` (DAG Acyclicity & Critical-Path Reachability)**
   - Query params:
     - `slot` (optional; defaults to current `candidate`, else reads `committed_outputs[slot]` or `graph_inputs[slot]`),
     - `nodes` (pointer to node array, e.g. `/dependency_nodes`), `node_id` (key name, default `id`),
     - `edges` (pointer to edge array, e.g. `/dependency_edges`), `from` (default `from_node`), `to` (default `to_node`),
     - `path` (optional pointer to critical-path node list, verifying consecutive directed edges exist).
   - Algorithm: node existence check + Kahn topological cycle detection + critical-path edge verification.

2. **`probe://audit/state_machine` (FSM Liveness & Terminal Reachability)**
   - Query params: `slot`, `machines` (default `/state_machines`), `states` (default `states`), `state_id` (default `state_id`), `initial_flag` (default `is_initial`), `terminal_flag` (default `is_terminal`), `transitions` (default `transitions`), `from` (default `from_state`), `to` (default `to_state`).
   - Algorithm: verifies each machine has >= 1 initial state and >= 1 terminal state, all transition endpoints exist, and every non-terminal state has an outgoing path reaching a terminal state (zero dead ends).

3. **`probe://audit/coverage` (Cross-Slot Union Coverage, Required Enums & Conditional Ratios)**
   - Query params:
     - `slot`, `items` (projected set pointer, e.g. `/scenarios/*/verifies_invariant_id`),
     - `universe` (cross-slot union `slotA:/ptr1+slotB:/ptr2`) and `cov_min_bp` (default `10000` = 100%),
     - `required` (pipe-separated mandatory enum values `val1|val2|...`),
     - `ratio_items` + `filter_field` + (`eq` or `not_eq`) + `min_bp` (e.g. non-`happy_path` scenarios >= `3000` bp).

4. **`probe://audit/file_integrity` (Sandboxed Output File Integrity & Full-Text Reference Closure)**
   - Query params:
     - `path_ptr` (pointer extracting relative file path from `candidate`, e.g. `/report_path`) and optional `ext` fallback (e.g. `.html`),
     - `forbid_external` (`true` blocks external `<script src="http...">` / `<link href="http...">` dependencies for offline self-containment),
     - `must_contain` (`slotA:/ptr1+slotB:/ptr2` verifying 100% of upstream entity IDs appear in the written file).

### 3.3 Layer 3: Hash-Pinned Sandboxed Scripts & MCP Extensions

1. **`script://<name>` (Top-Level SOP Script Registry — Recommended)**:
   - Declare script path, hash, `effect_safety`, and per-script sandbox policy once under top-level `scripts`, then reference via `script://<name>` from operator steps, compensations, verifiers, or model tools. Permissions are sealed into the SOP hash and bounded by host policy. See [SOP Script & Sandbox Spec](sop-script-sandbox-spec.md).
2. **`probe://sandbox/script` (Legacy Read-Only Validation Script — Supported)**:
   ```json
   {
     "kind": "capability_probe",
     "capability_uri": "probe://sandbox/script",
     "script_path": "validators/check_custom.py",
     "script_hash": "blake3:<64-hex>"
   }
   ```
   Verified against `script_hash` before running in a read-only, network-disabled OS sandbox.
3. **`mcp://<server>/<tool>`**: Connect any out-of-process domain service over standard JSON-RPC 2.0 MCP.

### 3.4 Heterogeneous Independent Blind Judge Panel (`verifier://independent_judge`)

For open-ended semantic quality or visual/architectural consistency checks, `verifier: { "kind": "independent_judge" }` decouples **odd seat quorum policy in the SOP** from **host judge model pools**:
1. **Odd Panel Size Anti-Tie Gate (`panel_size`)**:
   - `panel_size` must be an odd integer in `1..=15` (default `3` for `2:1` majority; high-stakes steps may use `5` or `7`). Even values (e.g. `2`, `4`) are rejected at compile/`loom_sop_check` time.
2. **Pool-Driven Selection & Spare Failover (`panel_members` Optional)**:
   - **Pure Pool Mode (Recommended)**: Omit `panel_members` and specify only `"panel_size": 3`. The runtime automatically draws 3 distinct models marked `allow_as_judge: true` in `config/models.yaml` whose `provider_family` differs from the producer model and whose `canonical_model_id` values are unique.
   - **Preferred Roster + Hot Standby Mode**: If `panel_members` is supplied, preferred seats run first; on `429` rate limits, `401/402` circuit trips (`DeadJudgeRegistry`), or timeouts, spare judges are drawn automatically without overlapping reserved seats until `panel_size` votes are collected.
3. **Actionable Dissent Feedback Loop**:
   - When a panel rejects a candidate, dissenting judges' `reason` and `issues` (strings or structured objects, safely UTF-8 truncated to 4096 B) are aggregated into `[repair_feedback]` for targeted rework on the next attempt.
