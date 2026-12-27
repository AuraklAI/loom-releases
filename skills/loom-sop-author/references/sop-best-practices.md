# Loom StepGraph SOP Best Practices (`v0.2.3+`)

> Practical rules for authoring runnable, portable StepGraph SOPs (`format_version: 1`) without hitting unregistered `operator://` errors, bloated `device://` allowlists, or runtime `schema not found` surprises.

---

## 1. Capability URI Selection Decision Tree (Fail-Closed Rule)

Loom's `CapabilityGateway` is **fail-closed**: any URI not registered in `CapabilityRegistry` is rejected at runtime. Never invent placeholder URIs like `operator://self_media/...` — there is no config flag to allow unregistered operators.

| Goal | Use This Real URI | Notes |
| :--- | :--- | :--- |
| Local files, search, shell, web fetch/search | `tool://fs/*`, `tool://bash/exec`, `tool://web/search`, `tool://web/fetch` | Built-in; scope via `allowed_uris` |
| Desktop / GUI / browser automation (Computer Use) | **`operator://computer-use`** | Add `operator://computer-use/secrets` only for blind vault fill |
| Custom local logic, data prep, `ffmpeg`, wrappers | **`script://<name>`** | Declare under top-level `scripts` with SHA-256 lock; pack with `--sync-hashes` |
| External SaaS, Drive, Feishu, DB, HTTP APIs | **`mcp://<server>/<tool>`** | Attach via `loom mcp add` or `loom plugin install` |
| Mid-step human clarification | `operator://hitl/ask_user` | Only built-in interactive `operator://` tool |
| Custom native resident plugin | `operator://<custom>` | Only when explicitly registered via `loom_kernel_plugins` |

---

## 2. Computer Use Best Practices (`operator://computer-use`)

Use **`operator://computer-use`** directly instead of listing internal `device://desktop/*` primitives.

### Pattern A — Adaptive `model` Step (Recommended)

```json
"capability_policy": {
  "allowed_uris": ["operator://computer-use"],
  "max_safety": "write_non_idempotent"
}
```

- Expands transparently to the 6 standard desktop primitives (`window`, `observe`, `act`, `batch`, `clipboard`, `realtime`).
- Excludes `device://desktop/fill_secret` by default; add `"operator://computer-use/secrets"` only when blind vault injection is required.

### Pattern B — Deterministic `operator` Step

```json
"action": {
  "kind": "operator",
  "target_uri": "operator://computer-use",
  "effect_safety": "write_non_idempotent",
  "compensation": {
    "mode": "require_intervention",
    "reason": "Review desktop UI side effects manually if interrupted."
  }
},
"inputs": { "app": "CapCut", "goal": "Export rough cut as MP4", "max_duration_ms": 120000 }
```

- Enforces `OperatorSessionLease` + `AppFencePolicy`, launches/focuses the window via `desktop_window`, runs `desktop_realtime`, and never blindly replays UI inputs on retry (`claim_attempts > 1` routes to read-only `reconcile`).
- Host requirements: enable via `--enable-device-operator` or `LOOM_DEVICE_DRIVER=native_os`; verify macOS Accessibility & Screen Recording permissions with `loom probe device`.
- For restricting a step to a single low-level primitive (e.g., read-only `device://desktop/observe`), see the Appendix in [sop-capabilities-and-validators-spec.md](sop-capabilities-and-validators-spec.md).

---

## 3. JSON Schema Layout & Zero Runtime `schema not found`

Loom resolves `schema://<pack>/<name>[/<version>]` automatically in this safe priority order (ASCII alphanumeric, `-`, `_` segments only):

1. `definitions/<pack>/source/schemas/<name>.json`
2. Registered external/grouped pack `source/schemas/<name>.json` or self-contained `.loom` bundle assets (`PackageAssetRegistry`)
3. `source/schemas/<name>.json`, then `schemas/<name>.json`
4. One-level grouped layout `definitions/<group>/<pack>/source/schemas/<name>.json`

Rules:
- **Do NOT put JSON Schemas in `ontology_imports`** — `ontology_imports` is strictly for RDF/OWL ontology IRIs (`ontology_validator`).
- **`loom check` / `loom_sop_check` validates upfront**: every non-inline `schema_conforms` and `progressive.item_schema` reference must exist and parse as valid JSON (`missing_schema_asset` / `invalid_schema_asset`). Inline `{...}` JSON Schemas and query-parameter schemas containing `?` need no disk file.
- **Bundle everything**: always compile with `loom compile <entry> --sync-hashes -o dist/<name>.loom` so schemas, scripts, templates, standards, expert docs, and skills travel inside one portable `.loom` file.

---

## 4. Anti-Patterns vs. Production Replacements

| Anti-Pattern | Runnable Replacement |
| :--- | :--- |
| `operator://<domain>/collect/*` or `research/*` | `model` step with `tool://web/search` + `tool://web/fetch`, or `script://<name>` |
| `operator://<domain>/edit/*` or `render/*` | `script://<name>` (e.g., `ffmpeg`) or `operator://computer-use` |
| `operator://<domain>/publish/*` | `operator://computer-use` or platform `mcp://<server>/<tool>` |
| `operator://<domain>/archive/*` or `writeback/*` | `tool://fs/write` or storage `mcp://<server>/<tool>` |
| Listing 5–7 `device://desktop/*` URIs by hand | `"allowed_uris": ["operator://computer-use"]` |
| Putting `schema://...` inside `ontology_imports` | Place file under `source/schemas/<name>.json` and run `loom check` |

---

## 5. 4-Step Delivery Loop

1. `loom check <entry>` — verify topology, scripts, and all referenced JSON Schema files.
2. `loom compile <entry> --sync-hashes -o dist/<name>.loom` — sync script SHA-256 locks and pack a self-contained bundle.
3. Empty-directory smoke run: `cd <empty-dir> && loom exec --def /abs/path/dist/<name>.loom -i '{...}'`.
4. Shared release governance: independent `loom qa`, compatibility `diff`, then `canary` → `promote`.
