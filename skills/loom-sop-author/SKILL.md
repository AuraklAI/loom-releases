---
name: loom-sop-author
description: Design, write, refactor, validate, compile, blind-QA, and release deterministic Loom StepGraph SOP packages (`format_version: 1`, `$include` modular packages, acceptance contracts, heterogeneous judge panels, sandboxed scripts, and canary/promote/rollback governance). Use whenever the user asks to create or modify a Loom SOP, debug a `loom_sop_check` / `loom_sop_compile` error, add scripts/validators to an SOP, or run QA and release governance via Loom MCP tools.
---

# Loom StepGraph SOP Author & Release Engineer

StepGraph turns fragile free-text prompts into **deterministic, auditable, sealed workflows**: code controls routing, minimal-scope inputs, acceptance contracts, targeted rework, and reverse Saga rollback; models operate strictly inside bounded step slots.

## 1. Reference Library (Load Only What You Need)

Do not guess StepGraph field names, enum values, or sandbox rules — read the specific reference file in `references/` when needed:

1. **Full StepGraph Schema, Enums, Acceptance Contracts & Templates**: [references/step-graph-sop-guidance.md](references/step-graph-sop-guidance.md)
   - Quick skeleton & mental model (Ch. 1–2)
   - Data types & JSON Pointer selectors including `/*/` array projection (Ch. 3)
   - Complete field reference: top-level, steps, 4 actions (`operator` / `model` / `human` / `subrun`), 4 transitions (`goto` / `branch` / `parallel` / `end`), failure/retry/rollback (Ch. 4)
   - Complete enum dictionary (Ch. 5)
   - Validation & 5-step AcceptanceContract authoring guide (Ch. 6–7)
   - Production templates & pre-launch checklist (Ch. 8)
2. **Modular `$include` Packaging, Built-in Tools & 3-Layer Generic Verifiers**: [references/sop-capabilities-and-validators-spec.md](references/sop-capabilities-and-validators-spec.md)
   - `$include` resolution & security rules, `tool://fs/*`, `probe://audit/*`, `mcp://*`
3. **External Scripts & OS Sandbox Policy**: [references/sop-script-sandbox-spec.md](references/sop-script-sandbox-spec.md)
   - Declaring scripts with `sha256` content lock, `read_only` vs `write_idempotent`, network/env allowlists, host policy ceilings
4. **Independent Blind QA, Canary, Promote & Emergency Rollback**: [references/release-qa-operations-guide.md](references/release-qa-operations-guide.md)
   - Author/QA principal separation, `qa_suite.json` template, canary traffic weights, emergency drain & SAGA rollback

## 2. Recommended Modular Package Layout

For any non-trivial SOP (3+ steps), use the modular `source/` + `runtime/` package layout instead of one giant JSON file:

```text
definitions/<sop-name>/
├── source/
│   ├── sop/
│   │   ├── sop.json                    # Top-level metadata, inputs, final_outputs, step $include list
│   │   ├── scripts.json                # Optional sandboxed scripts (each locked with sha256)
│   │   ├── final-acceptance.json       # Final acceptance contract
│   │   └── steps/
│   │       └── 01-<step_id>/
│   │           ├── step.json           # Step topology, action, inputs, outputs, next, recovery
│   │           ├── guidance.json       # Model role/instructions (model steps only)
│   │           └── acceptance.json     # Step acceptance checks array
│   ├── schemas/                        # JSON Schema 2020-12 contracts
│   ├── standards/                      # Domain quality standards
│   ├── templates/                      # Output templates
│   ├── scripts/                        # Sandboxed helper scripts (.mjs / .py)
│   └── qa_suite.json                   # Frozen independent QA suite
└── runtime/
    └── sop.json                        # Compiled/expanded single-file canonical JSON (or .loom)
```

## 3. Non-Negotiable Authoring Invariants

- **Strict Schema & Zero Unknown Keys**: `format_version` must be `1`. Every unknown key or misspelled enum is rejected at compile time.
- **Minimal Input Visibility**: Each step must explicitly bind only the upstream slots it needs in `inputs`. Never dump unrelated upstream blobs into a model step.
- **Candidate vs. Accepted Isolation**: Every critical `model` or `operator` step should define an `acceptance` contract (`schema_conforms`, `required_fields`, `set_coverage`, `ref_integrity`, `probe://audit/*`, or `verifier://independent_judge`).
- **Heterogeneous Judge Panel Pool Rule**: When configuring `verifier://independent_judge`, prefer pool-driven odd `panel_size` (e.g., `3` or `5`) without hardcoding fragile `panel_members`; even `panel_size` is rejected to prevent ties, and the runtime automatically draws distinct backup judges if a seat hits rate limits (`429`).
- **Script Hash Integrity**: Whenever a script under `source/scripts/` is created or modified, recompute its `sha256:<hex>` digest and update `source/sop/scripts.json` before validating or compiling.
- **Write-Side Rollback & Reconcile**: Any step with non-read-only external side effects must declare an explicit compensation (`rollback`) or reconciliation strategy; never weaken an acceptance check or drop requirements just to make validation pass.

## 4. Mandatory MCP Delivery Loop (Always Execute via Loom Tools)

Never hand an unvalidated SOP back to the user. Always close the loop with Loom's MCP tools:

1. **Static Check**: Call `loom_sop_check` (`path` or `source_json`, optionally `strict_published: true`). Fix every reported rule violation before continuing.
2. **Compile & Expand**: Call `loom_sop_compile`:
   - Pass `plain: true` and `output_path: "definitions/<name>/runtime/sop.json"` to materialize the expanded canonical JSON (or omit `plain` when `LOOM_KEK_HEX` / `--kek-file` is configured to produce an encrypted `.loom` bundle).
   - Optionally set `publish: true` and `channel: "stable"` (or staging channel) to register in the local catalog.
3. **Independent Blind QA**: Call `loom_sop_qa` with `candidate`, `suite` (`qa_suite.json`), and a distinct `actor` from `author`. Verify `passed: true` and check `execution_mode`.
4. **Release Governance**: Use `loom_sop_release`:
   - Run `action: "diff"` against the current baseline to verify backward compatibility;
   - Run `action: "canary"` (with `weight`, `qa_report_path`/`qa_report_json`) → `action: "promote"` (with `expected_revision`);
   - Use `action: "rollback"` (with `reason` and optional `emergency_drain: true`) if a regression occurs.
5. **Dry / Live Run Verification**: When appropriate, run the compiled SOP via `loom_exec` (`def_path` + `input_json`) and inspect formal outputs with `loom_run_deliverable`.
