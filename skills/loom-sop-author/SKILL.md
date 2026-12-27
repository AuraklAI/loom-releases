---
name: loom-sop-author
description: Design, write, refactor, validate, compile self-contained `.loom` bundles (`--sync-hashes`), blind-QA, and release deterministic Loom StepGraph SOP packages (`format_version: 1`, `$include` modular packages, acceptance contracts, heterogeneous judge panels, sandboxed scripts, and canary/promote/rollback governance). Use whenever the user asks to create or modify a Loom SOP, debug a `loom_sop_check` / `loom_sop_compile` error, pack a portable `.loom` file, add scripts/validators to an SOP, or run QA and release governance via Loom MCP tools or CLI.
---

# Loom StepGraph SOP Author & Release Engineer

StepGraph turns fragile free-text prompts into **deterministic, auditable, sealed workflows**: code controls routing, minimal-scope inputs, acceptance contracts, targeted rework, and reverse Saga rollback; models operate strictly inside bounded step slots.

> **MCP Workspace Rule**: Always pass `"workspace_dir": "<absolute path to project>"` on every `loom_sop_*` and `loom_exec` call so `$include` files, scripts, and outputs resolve strictly inside the target project.

## 1. Reference Library (Load Only What You Need)

Do not guess StepGraph field names, enum values, or sandbox rules — read the specific reference file in `references/` when needed:

1. **Best Practices (`operator://computer-use`, URI Selection, `schema://` & Delivery Loop)**: [references/sop-best-practices.md](references/sop-best-practices.md)
   - Capability URI decision tree (never invent unregistered `operator://`), `operator://computer-use` patterns, schema lookup order, anti-pattern replacements, and 4-step delivery loop
2. **Full StepGraph Schema, Enums, Acceptance Contracts & Templates**: [references/step-graph-sop-guidance.md](references/step-graph-sop-guidance.md)
   - Quick skeleton & mental model (Ch. 1–2)
   - Data types & JSON Pointer selectors including `/*/` array projection (Ch. 3)
   - Complete field reference: top-level, steps, 4 actions (`operator` / `model` / `human` / `subrun`), 4 transitions (`goto` / `branch` / `parallel` / `end`), failure/retry/rollback (Ch. 4)
   - Complete enum dictionary (Ch. 5)
   - Validation & 5-step AcceptanceContract authoring guide (Ch. 6–7)
   - Production templates & pre-launch checklist (Ch. 8)
3. **Modular `$include` Packaging, Built-in Tools & 3-Layer Generic Verifiers**: [references/sop-capabilities-and-validators-spec.md](references/sop-capabilities-and-validators-spec.md)
   - `$include` resolution & security rules, `tool://fs/*`, `probe://audit/*`, `mcp://*`
4. **External Scripts & OS Sandbox Policy**: [references/sop-script-sandbox-spec.md](references/sop-script-sandbox-spec.md)
   - Declaring scripts with `sha256` content lock, `read_only` vs `write_idempotent`, network/env allowlists, host policy ceilings
5. **Independent Blind QA, Canary, Promote & Emergency Rollback**: [references/release-qa-operations-guide.md](references/release-qa-operations-guide.md)
   - Author/QA principal separation, `qa_suite.json` template, canary traffic weights, emergency drain & SAGA rollback

## 2. Recommended Modular Package Layout

For any non-trivial SOP (3+ steps), use the modular `source/` + `dist/` (or `runtime/`) layout:

```text
definitions/<sop-name>/
├── source/
│   ├── sop/
│   │   ├── sop.json                    # Top-level metadata, inputs, final_outputs, step $include list
│   │   ├── scripts.json                # Optional sandboxed scripts (sha256 synced automatically via --sync-hashes)
│   │   ├── final-acceptance.json       # Final acceptance contract
│   │   └── steps/
│   │       └── 01-<step_id>/
│   │           ├── step.json           # Step topology, action, inputs, outputs, next, recovery
│   │           ├── guidance.json       # Model role/instructions (model steps only)
│   │           └── acceptance.json     # Step acceptance checks array
│   ├── schemas/                        # JSON Schema 2020-12 contracts (auto-packed into .loom)
│   ├── standards/                      # Domain quality standards (auto-packed into .loom)
│   ├── templates/                      # Output templates (auto-packed into .loom)
│   ├── expert/                         # Optional persona/rubric JSON assets (auto-packed into .loom)
│   ├── skills/                         # Optional local skills (auto-packed into .loom)
│   ├── scripts/                        # Sandboxed helper scripts (.mjs / .py, auto-packed into .loom)
│   └── qa_suite.json                   # Frozen independent QA suite
└── dist/
    └── <sop-name>.loom                 # Self-contained portable bundle (plain or LEN2-encrypted)
```

> **Schema URI & File Resolution (`schema://<pack>/<name>/v1`)**: Loom automatically resolves schema URIs in priority order without requiring `ontology_imports`:
> 1. `definitions/<pack>/source/schemas/<name>.json` (standard flat package layout);
> 2. Registered external/grouped pack `source/schemas/<name>.json` or self-contained `.loom` bundle assets;
> 3. `source/schemas/<name>.json` or `schemas/<name>.json` (package-local or workspace root);
> 4. Grouped layout `definitions/<group>/<pack>/source/schemas/<name>.json` (e.g., `definitions/self-media/<pack>/source/schemas/<name>.json`).
>
> `loom_sop_check` / `loom check` statically verifies that every `schema_conforms` and `progressive.item_schema` file exists and parses as valid JSON (`missing_schema_asset` / `invalid_schema_asset`), eliminating "`loom check` green → runtime `schema not found`" surprises. Inline `{...}` JSON schemas and `schema://...?k=int` query-parameter schemas require no disk file. `ontology_imports` is **only** for RDF/OWL ontology IRIs (`ontology_validator`), not JSON Schema registration.

## 3. Non-Negotiable Authoring Invariants

- **Strict Schema & Zero Unknown Keys**: `format_version` must be `1`. Every unknown key or misspelled enum is rejected at compile time.
- **Minimal Input Visibility**: Each step must explicitly bind only the upstream slots it needs in `inputs`. Never dump unrelated upstream blobs into a model step.
- **Candidate vs. Accepted Isolation**: Every critical `model` or `operator` step should define an `acceptance` contract (`schema_conforms`, `required_fields`, `set_coverage`, `ref_integrity`, `probe://audit/*`, or `verifier://independent_judge`).
- **Heterogeneous Judge Panel Pool Rule**: When configuring `verifier://independent_judge`, prefer pool-driven odd `panel_size` (e.g., `3` or `5`) without hardcoding fragile `panel_members`; even `panel_size` is rejected to prevent ties, and the runtime draws distinct backup judges if a seat hits `429`.
- **Self-Contained Script Integrity (`sync_script_hashes`)**: Whenever scripts under `source/scripts/` change, compile with `sync_script_hashes: true` (CLI: `--sync-hashes`) so Loom recomputes every script's `sha256:<hex>` digest from disk and packs `scripts/`, `resources/`, `schemas/`, `standards/`, `templates/`, `expert/`, and `skills/` directly into one portable `.loom` file that runs in any empty directory.
- **Computer Use Simplicity (`operator://computer-use`)**: For adaptive GUI tasks inside a `model` step, simply set `"allowed_uris": ["operator://computer-use"]` (auto-expands to the 6 standard desktop primitives while keeping `fill_secret` excluded by default; add `"operator://computer-use/secrets"` only when blind vault injection is required). For deterministic desktop steps, use `{"kind": "operator", "target_uri": "operator://computer-use"}` with `{"app": "...", "goal": "..."}`. Never invent unregistered `operator://<custom>/...` URIs.
- **Write-Side Rollback & Reconcile**: Any step with non-read-only external side effects must declare an explicit compensation (`rollback`) or reconciliation strategy; never weaken an acceptance check or drop requirements just to make validation pass.

## 4. Two-Track Delivery Loop

Never hand an unvalidated SOP back to the user. Choose the track matching the user's stage:

### Track A — Fast Authoring & Portable `.loom` Dev Loop (Default for Authoring / Iteration)
1. **Static Check**: Call `loom_sop_check` (`path`, `workspace_dir`, optionally `strict_published: true`). Fix every reported rule violation.
2. **Compile Self-Contained Bundle**: Call `loom_sop_compile` with `workspace_dir`, `path`, `sync_script_hashes: true`, and `output_path`:
   - For portable encrypted `.loom` (requires `~/.loom/kek.key`, `--kek-file`, or `LOOM_KEK_HEX`): omit `plain`, set `output_path: "dist/<name>.loom"`.
   - For readable canonical JSON bundle: set `plain: true`, `output_path: "dist/<name>.json"`.
   - CLI equivalent: `loom compile definitions/<name>/source/sop/sop.json --sync-hashes -o dist/<name>.loom`.
3. **Smoke Run**: Execute the compiled `.loom` via `loom_exec` (`def_path`, `input_json`, `workspace_dir`) and inspect formal outputs with `loom_run_deliverable`.

### Track B — Production Release Governance (Before Publishing / Updating Shared Channels)
1. **Independent Blind QA**: Call `loom_sop_qa` with `candidate`, `suite` (`qa_suite.json`), `workspace_dir`, and a distinct `actor` from `author`. Verify `passed: true` and inspect `execution_mode`.
2. **Compatibility Diff & Controlled Rollout**: Use `loom_sop_release` (with `workspace_dir`):
   - `action: "diff"` against the current baseline to verify backward compatibility;
   - `action: "canary"` (`weight`, `qa_report_path`/`qa_report_json`) → `action: "promote"` (`expected_revision`);
   - `action: "rollback"` (`reason`, optional `emergency_drain: true`) if a regression occurs.
