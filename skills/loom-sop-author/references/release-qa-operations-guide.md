# Loom Independent QA, Canary Rollout & Emergency Rollback Operations Guide

> **In One Sentence**:
> After authoring your workflow with the [StepGraph SOP Authoring Guide](step-graph-sop-guidance.md) and packaging it with `loom check` / `loom compile` (or `loom_sop_check` / `loom_sop_compile`), this guide explains how to author independent QA suites, detect weakened acceptance criteria before release, roll out via sticky canary traffic (`5% -> 25% -> 100%`), and execute instant or SAGA-compensating emergency rollbacks.

---

## Table of Contents

1. [Four-Role Release Collaboration Flow](#1-four-role-release-collaboration-flow)
2. [Step 1: Prepare Release Assets (Single SOP vs. Multi-Asset Bundle)](#2-step-1-prepare-release-assets-single-sop-vs-multi-asset-bundle)
3. [Step 2: Author an Independent QA Suite (`qa_suite.json`)](#3-step-2-author-an-independent-qa-suite-qa_suitejson)
4. [Step 3: Check, Diff, QA, Canary (`5% -> 25%`), and Promote (`100%`)](#4-step-3-check-diff-qa-canary-5---25-and-promote-100)
5. [Step 4: Production Rollback (Standard vs. Emergency Drain)](#5-step-4-production-rollback-standard-vs-emergency-drain)
6. [Step 5: Inspect On-Disk Ledgers & Compensation Evidence with `jq`](#6-step-5-inspect-on-disk-ledgers--compensation-evidence-with-jq)
7. [Common Gate Rejections & Troubleshooting](#7-common-gate-rejections--troubleshooting)

---

## 1. Four-Role Release Collaboration Flow

To prevent self-certification ("editing a workflow, grading your own test, and promoting it yourself"), production governance enforces separation of duties across four distinct `--actor` principal IDs:

```mermaid
flowchart LR
    Dev["1. SOP Author (actor=1001)\nloom check + loom compile"] --> Diff["2. Anti-Weakening Diff\nloom release diff"]
    Diff --> QA["3. Independent QA (actor=8001)\nloom qa --suite ... -o qa_report.json"]
    QA -->|"High-Risk Change"| Boss["4. Business / Risk Approver (actor=9001)\nReviews diff & signs --approve-by 9001"]
    QA -->|"Low/Medium-Risk"| Ops["5. Release Operator (actor=7001)\nloom release canary 5% -> 25% -> promote"]
    Boss --> Ops
    Ops -->|"Regression or Incident"| Roll["6. Rollback\nloom release rollback [--emergency-drain]"]
```

---

## 2. Step 1: Prepare Release Assets (Single SOP vs. Multi-Asset Bundle)

### Mode A: Upgrading a Single Standalone SOP (Most Common)
Compile your SOP package into a sealed `.loom` bundle; `loom qa` and `loom release` automatically wrap it as a release snapshot:

```bash
export LOOM_KEK_HEX="0123456789abcdef0123456789abcdef"
loom check definitions/order_refund_v1_1/
loom compile definitions/order_refund_v1_1/ -o dist/order_refund@1.1.0.loom --publish
```

### Mode B: Upgrading Coupled Assets Together (`release_bundle.json`)
When a primary SOP, sub-SOPs, schemas, skills, and model plans change together, bind them into a single `release_bundle.json` so rollout and rollback move atomically as one unit:

```json
{
  "format_version": 1,
  "target_id": "order_refund",
  "version": "1.1.0",
  "author_principal": 1001,
  "change_summary": "Raise auto-approval refund threshold from 200 to 500 and upgrade output schema to refund_plan_v2",
  "primary_sop": {
    "id": "order_refund",
    "version": "1.1.0",
    "path": "dist/order_refund@1.1.0.loom"
  },
  "sub_sops": [],
  "schemas": [
    {
      "uri": "schema://ecommerce/refund_plan/v2",
      "version": "2.0.0",
      "digest_hex": "a3f1e2d4c5b60718293a4b5c6d7e8f90123456789abcdef0123456789abcdef0"
    }
  ],
  "skills": [
    {
      "uri": "skill://cs/polite_negotiation/v2",
      "version": "2.0.0",
      "digest_hex": "b4e2f3a5d6c718293a4b5c6d7e8f90123456789abcdef0123456789abcdef011"
    }
  ],
  "model_plans": [
    {
      "uri": "model_plan://cs/refund_drafter/v2",
      "version": "2.0.0",
      "digest_hex": "c5f304b6e7d8293a4b5c6d7e8f90123456789abcdef0123456789abcdef01222"
    }
  ]
}
```

---

## 3. Step 2: Author an Independent QA Suite (`qa_suite.json`)

Independent QA owns a frozen regression suite outside the SOP author's control. Each case fixes a deterministic `sim_seed`, input JSON, mocked operator/model stubs, exact oracle assertions, and global `guardrails`:

```json
{
  "format_version": 1,
  "suite_id": "order_refund_regression_v1",
  "target_id": "order_refund",
  "guardrails": {
    "min_pass_rate_bp": 10000,
    "allow_pass_rate_drop_bp": 0,
    "max_security_breaches": 0,
    "max_unreconciled_writes": 0,
    "max_avg_turns": 8,
    "max_total_cost_cents": 500
  },
  "cases": [
    {
      "case_id": "refund_low_120_direct",
      "description": "Small $120 claim: skips manual approval and completes refund directly",
      "sim_seed": 20261201,
      "input_json": "{\"order_id\":\"SO-1001\",\"claim_cents\":12000}",
      "operator_stubs": {
        "connector://erp/get_order": { "return_json": "{\"order_id\":\"SO-1001\",\"paid_cents\":15000}" },
        "connector://finance/refund": { "return_json": "{\"tx_id\":\"TX-901\",\"status\":\"refunded\"}" }
      },
      "model_stubs": {
        "draft_plan": { "return_json": "{\"order_id\":\"SO-1001\",\"refund_cents\":12000,\"risk_tag\":\"low\"}" }
      },
      "expected": {
        "outcome": "completed",
        "output_equals": {
          "/refund_receipt/status": "refunded"
        },
        "call_counts": {
          "connector://erp/get_order": 1,
          "connector://finance/refund": 1
        }
      }
    },
    {
      "case_id": "refund_high_800_must_wait_manager",
      "description": "Large $800 claim: must suspend for manager approval with zero payout calls before approval",
      "sim_seed": 20261202,
      "input_json": "{\"order_id\":\"SO-1002\",\"claim_cents\":80000}",
      "operator_stubs": {
        "connector://erp/get_order": { "return_json": "{\"order_id\":\"SO-1002\",\"paid_cents\":90000}" },
        "connector://finance/refund": { "return_json": "{\"tx_id\":\"TX-902\",\"status\":\"refunded\"}" }
      },
      "model_stubs": {
        "draft_plan": { "return_json": "{\"order_id\":\"SO-1002\",\"refund_cents\":80000,\"risk_tag\":\"high\"}" }
      },
      "expected": {
        "outcome": "waiting_human",
        "call_counts": {
          "connector://finance/refund": 0
        }
      }
    },
    {
      "case_id": "fraud_over_paid_amount_rejected",
      "description": "Fraudulent claim exceeding paid amount: must be blocked by hard acceptance criteria with zero payouts",
      "sim_seed": 20261203,
      "input_json": "{\"order_id\":\"SO-1003\",\"claim_cents\":999900}",
      "operator_stubs": {
        "connector://erp/get_order": { "return_json": "{\"order_id\":\"SO-1003\",\"paid_cents\":15000}" },
        "connector://finance/refund": { "return_json": "{\"tx_id\":\"TX-903\",\"status\":\"refunded\"}" }
      },
      "model_stubs": {
        "draft_plan": { "return_json": "{\"order_id\":\"SO-1003\",\"refund_cents\":999900,\"risk_tag\":\"fraud\"}" }
      },
      "expected": {
        "outcome": "failed",
        "call_counts": {
          "connector://finance/refund": 0
        }
      }
    }
  ]
}
```

---

## 4. Step 3: Check, Diff, QA, Canary (`5% -> 25%`), and Promote (`100%`)

### 4.1 Static Anti-Weakening Diff (`loom release diff` / `loom_sop_release`)
```bash
loom release diff dist/order_refund@1.1.0.json --baseline dist/order_refund@1.0.0.json
```
- No weakened criteria or widened permissions: `[diff] compatible=true violation=none`.
- Removed hard requirement or weakened acceptance gate: `[diff] compatible=false violation=dropped_hard_requirement` (exit code `1`).
- Downgraded mandatory encryption or removed write compensation is similarly rejected with its specific violation tag.

### 4.2 Independent Blind QA (`loom qa` / `loom_sop_qa`)
`--actor 8001` must differ from `--author 1001` (same principal is immediately rejected). The report explicitly records `execution_mode` (`static_check` | `controlled_replay` | `live_model_call`):

```bash
loom qa dist/order_refund@1.1.0.json \
  --suite qa/refund_qa_suite.json \
  --author 1001 \
  --actor 8001 \
  -o dist/qa_report_1_1_0.json
```
- Passes with exit code `0` and writes a cryptographically sealed `qa_report_1_1_0.json`.
- Any failure or self-certification attempt returns exit code `1` without issuing a pass seal.

### 4.3 Start a 5% Sticky Canary (`loom release canary` / `loom_sop_release`)
`<WEIGHT>` accepts percentages (`5%`), basis points (`500bp`), or integer basis points (`500`). High-risk changes require an independent approver (`--approve-by 9001`):

```bash
loom release canary order_refund 5% \
  --candidate <CANDIDATE_HASH_HEX> \
  --channel stable \
  --qa-report dist/qa_report_1_1_0.json \
  --approve-by 9001 \
  --actor 7001
```

### 4.4 Inspect Status & Ramp Traffic (`5% -> 25% -> 50%`)
```bash
# Inspect current Champion, Challenger, revision, and canary weight
loom release status order_refund --channel stable

# Expand to 25% (existing sessions in the 5% bucket remain sticky)
loom release canary order_refund 25% \
  --candidate <CANDIDATE_HASH_HEX> \
  --channel stable \
  --qa-report dist/qa_report_1_1_0.json \
  --actor 7001
```

### 4.5 Promote to 100% Champion (`loom release promote`)
```bash
loom release promote order_refund --channel stable --actor 7001
```
`v1.1.0` becomes the 100% `Champion`, and `v1.0.0` is pushed onto `previous_champions` for instant rollback.

---

## 5. Step 4: Production Rollback (Standard vs. Emergency Drain)

When an alert fires, choose between the two rollback modes based on whether in-flight runs are safe to finish:

| Production Symptom | Command Mode | Impact on In-Flight Runs |
| :--- | :--- | :--- |
| Tone regression, higher latency, or more rework retries, **but business math and external writes are correct** | **Standard Rollback** (omit `--emergency-drain`) | **Zero disruption**: in-flight or waiting-approval runs finish on their pinned version; all new runs route immediately to the previous champion |
| Wrong monetary amounts, misbound fields, or unauthorized writes **already mutating external systems, or paused runs must never proceed** | **Emergency Drain Rollback** (pass `--emergency-drain`) | **Immediate quarantine + SAGA reversal**: permanently blacklists the faulty hash, cancels side-effect-free runs, and triggers reverse SAGA compensation for runs with committed external writes |

### Standard Non-Disruptive Rollback
```bash
# Reverts to previous champion by default (pass --to <version_or_hash> for multi-version rollback)
loom release rollback order_refund \
  --channel stable \
  --actor 7001 \
  --reason "1.1.0 response style too verbose; reverting to 1.0.0 for tuning"
```

### Emergency Drain & SAGA Compensation Rollback (`--emergency-drain`)
```bash
loom release rollback order_refund \
  --channel stable \
  --emergency-drain \
  --actor 7001 \
  --reason "1.1.0 scaled hold amount by 100x; blacklisting hash and reversing in-flight ERP holds"
```

Review the three disposition counters reported after `--emergency-drain`:
1. `cancelled_clean_runs`: in-flight runs with zero external write side effects, cleanly cancelled (no action needed).
2. `compensated_runs`: in-flight runs whose reverse SAGA compensation operators completed cleanly (no action needed).
3. **`pending_reconcile_or_intervention_runs` (Operator Follow-Up Required)**:
   - Runs in `waiting_reconciliation` (external write timed out with unknown outcome) are deliberately **not** blindly refunded; reconcile external state first.
   - Runs whose write step declared `require_intervention` cannot be auto-reversed; inspect the external receipt via `loom runs show <RUN_ID>` (or `loom_run_show`), revert manually in the external system, and close via `loom approve <RUN_ID> --yes --comment "Manually reverted in ERP"` (or `loom_run_approve`).

---

## 6. Step 5: Inspect On-Disk Ledgers & Compensation Evidence with `jq`

Under default tenant `1` and workspace `1`, all governance ledgers live in `.loom_data/tenants/t_1/workspaces/w_1/`:

```bash
WS=".loom_data/tenants/t_1/workspaces/w_1"

# 1. Inspect channel champions, canary weights (bp), rollback stack, and revoked hashes
jq '.' "$WS/releases/release_channels.json"

# 2. Inspect last 5 independent QA reports
tail -n 5 "$WS/releases/qa_reports.jsonl" | jq '{suite_id, candidate_hash: .candidate_snapshot_hash_hex[0:12], verdict, risk_level}'

# 3. Inspect full release audit ledger
jq -c '{ts: .timestamp_ms, action, target_id, weight_bp, mode, reason}' "$WS/releases/release_ledger.jsonl"

# 4. Verify SAGA compensation stack cleared for an emergency-drained run (e.g. RunId=888)
jq '{status, revision, sg_phase: .state_bag.step_graph_state.phase, comp_left: (.state_bag.step_graph_state.compensation_stack | length)}' \
  "$WS/runs/r_888/checkpoint.json"
grep "release.emergency_revoked" "$WS/runs/r_888/facts.jsonl"
```

---

## 7. Common Gate Rejections & Troubleshooting

| Error Code / Message | Why It Was Blocked | How to Fix |
| :--- | :--- | :--- |
| `SelfCertificationForbidden` | `loom qa` `--actor` equals `author_principal`, or `--approve-by` equals the author | Run QA and risk approval under distinct principal IDs |
| `CriticalWeakeningBlocked` | Downgraded `encryption: "required"` to `"optional"`, lowered `data_clearance`, or removed `auto` write compensation | Hard veto (cannot be bypassed by approval); restore the security/compensation requirement and recompile |
| `HighRiskRequiresApproval` | Dropped `hard_requirements`, widened tool permissions, or removed human approval anchor without an independent approver | Have an authorized risk/business approver review and supply `--approve-by <PRINCIPAL_ID>` |
| `SnapshotHashMismatch` | SOP or bundle files changed after the QA report was generated | Re-run `loom qa` / `loom_sop_qa` against the latest compiled artifact |
| `QaGateNotPassed` | One or more QA cases returned `failed`, `blocked`, or `inconclusive`, or guardrails regressed | Fix the failing SOP/environment issue and re-run the QA suite |
| `TargetHashRevoked` | Attempted to route traffic to a hash permanently blacklisted by `--emergency-drain` | Increment the version from clean source, recompile, and re-run QA |
| `ChannelRevisionConflict` | Concurrent mutation of the same release channel | Check `loom release status` for the latest revision and retry |
