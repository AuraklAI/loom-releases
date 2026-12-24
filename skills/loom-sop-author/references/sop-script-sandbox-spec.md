# SOP External Script Execution & Per-Script Sandbox Specification

> **Scope**: Defines how a StepGraph SOP declares and invokes external scripts (`script://`) with fine-grained per-script permissions for read/write paths, runtimes, allowlisted outbound network hosts, secrets, and resource limits.
>
> **Core Security Invariants**:
> - Loom contains zero domain-specific SOP code; every script executes through one generic capability provider and OS sandbox runner.
> - Script permissions are strongly typed fields sealed into the SOP content hash; widening permissions changes the hash and is caught by release diffing.
> - An SOP can only **request** permissions; effective permissions are always `SOP request ∩ host policy ceiling`. Any request exceeding host policy fails closed at load time.

---

## 1. Architecture Overview

```mermaid
flowchart TD
    SOP["SOP Definition<br/>Top-level scripts registry<br/>(sealed into SOP hash)"] -->|"script://name"| USE["4 Usage Roles<br/>Operator Step / Compensation / Verifier / Model Tool"]
    SOP --> CHK["loom check / compile / release diff<br/>Static ref, role & permission checks"]
    HOST["Host Sandbox Policy Ceiling<br/>(runtime configuration)"] --> MERGE["Effective = SOP Request ∩ Host Ceiling<br/>Reject on any excess"]
    SOP --> MERGE
    MERGE --> PROV["ScriptCapabilityProvider<br/>(generic, zero business code)"]
    PROV -->|"Register script://name per run"| REG["CapabilityRegistry"]
    REG --> RUN["Verify hash -> SandboxRunner<br/>Execute with per-script policy"]
```

---

## 2. Declaring Scripts in an SOP

### 2.1 Top-Level `scripts` Registry

Keys are script names (same safe identifier charset as step IDs); values are script specs. You may split `scripts` into `source/sop/scripts.json` via `$include`.

Scripts are language-agnostic and use one of two `runner.kind` launch modes:

| `runner.kind` | Suitable Languages | Notes |
| :--- | :--- | :--- |
| `interpreted` | Python, Node.js, Shell (`bash`/`sh`), Deno, Ruby, WASM (`wasmtime`), etc. | Launched via a host-registered interpreter name in `runtimes`. Loom hardcodes no language list; adding a language requires only host config. |
| `binary` | Rust, Go, C/C++, Zig, etc. | Pre-compiled executables bundled per target platform (`<arch>-<os>`), each hash-pinned and executed directly without an interpreter. |

> **Tip**: For cross-platform compiled code without shipping multiple native binaries, compile to `wasm32-wasi` and declare `interpreted` with `runtime: "wasmtime"`. Runtime compilation (e.g. `cargo build`) is unsupported because it conflicts with deterministic hash pinning.

```json
"scripts": {
  "compose_boards": {
    "runner": {
      "kind": "interpreted",
      "runtime": "python3",
      "entry": { "path": "scripts/ops/compose_boards.py", "hash": "blake3:<64hex>" }
    },
    "support": [
      { "path": "scripts/lib/", "hash": "blake3:<64hex>" }
    ],
    "effect_safety": "write_idempotent",
    "sandbox": {
      "read": ["staging/images/", "staging/cards/"],
      "write": ["staging/boards/"],
      "runtimes": ["pillow"],
      "network": { "mode": "none" },
      "limits": { "timeout_ms": 300000, "max_memory_mb": 2048, "max_output_kb": 256 }
    }
  },
  "render_preview": {
    "runner": {
      "kind": "interpreted",
      "runtime": "node",
      "entry": { "path": "scripts/ops/render_preview.mjs", "hash": "blake3:<64hex>" }
    },
    "support": [
      { "path": "scripts/node_modules/", "hash": "blake3:<64hex>" }
    ],
    "effect_safety": "write_idempotent",
    "sandbox": { "read": ["staging/boards/"], "write": ["staging/preview/"] }
  },
  "verify_asset_boards": {
    "runner": {
      "kind": "binary",
      "targets": [
        { "target": "aarch64-macos", "path": "scripts/bin/aarch64-macos/verify_asset_boards", "hash": "blake3:<64hex>" },
        { "target": "x86_64-linux",  "path": "scripts/bin/x86_64-linux/verify_asset_boards",  "hash": "blake3:<64hex>" }
      ]
    },
    "effect_safety": "read_only",
    "sandbox": { "read": ["staging/boards/", "staging/images/"] }
  },
  "generate_image": {
    "runner": {
      "kind": "interpreted",
      "runtime": "python3",
      "entry": { "path": "scripts/ops/generate_image.py", "hash": "blake3:<64hex>" }
    },
    "effect_safety": "write_idempotent",
    "sandbox": {
      "read": ["staging/plan/", "staging/images/"],
      "write": ["staging/images/"],
      "network": { "mode": "allowlist", "hosts": ["api.openai.com:443"] },
      "secrets": ["IMAGE_API_KEY"],
      "limits": { "timeout_ms": 600000 }
    },
    "tool": {
      "name": "card_generate_image",
      "description": "Generate one PNG image for a frozen render job and return its path and SHA-256 digest",
      "parameters": {
        "type": "object",
        "required": ["job_id"],
        "properties": { "job_id": { "type": "string" } }
      }
    }
  }
}
```

### 2.2 Field Reference

| Field | Required | Meaning | Default |
| :--- | :---: | :--- | :--- |
| `runner.kind` | Yes | `"interpreted"` or `"binary"` | — |
| `runner.runtime` | When `interpreted` | Host-registered interpreter **name** (e.g. `python3`, `node`, `bash`, `wasmtime`), never a host path | — |
| `runner.entry` | When `interpreted` | Entry file `{ "path", "hash" }` | — |
| `runner.targets` | When `binary` | Per-platform array `[{ "target", "path", "hash" }]` (`<arch>-<os>`, e.g. `aarch64-macos`, `x86_64-linux`, `x86_64-windows`; unique targets) | — |
| `support` | No | Extra bundled files or directories `[{ "path", "hash" }]`; trailing `/` denotes a directory tree digest | `[]` |
| `effect_safety` | Yes | `"read_only"` \| `"write_idempotent"` \| `"write_non_idempotent"` | — |
| `sandbox.read` | No | Workspace-relative readable directories (trailing `/`) or files | `[]` (only request file & script itself) |
| `sandbox.write` | No | Workspace-relative writable directories; must be empty when `effect_safety == "read_only"` | `[]` |
| `sandbox.runtimes` | No | Additional named libraries or external executables (e.g. `pillow`, `coreutils`, `zip`); `runner.runtime` is auto-included | `[]` |
| `sandbox.network.mode` | No | `"none"` (offline) or `"allowlist"` (only `hosts`) | `"none"` |
| `sandbox.network.hosts` | When `allowlist` | Explicit `host:port` list (wildcards forbidden) | — |
| `sandbox.secrets` | No | Named secrets resolved from host secret store and injected exclusively to this script | `[]` |
| `sandbox.env` | No | Non-sensitive host environment variable names allowed to pass through | `[]` |
| `sandbox.limits` | No | `timeout_ms`, `max_memory_mb`, `max_output_kb`, `max_processes` | Host defaults |
| `tool` | No | Model-facing tool schema (`name`, `description`, `parameters`); required for inclusion in model step `allowed_uris` | Omitted (hidden from models) |

> All paths must be workspace-relative or package-relative; absolute paths and `..` are strictly forbidden so SOP packages remain portable across hosts.

### 2.3 Hash Pinning Rules

1. `interpreted`: Both `entry` and every `support` file/directory are verified before launch; any mismatch aborts execution.
2. `binary`: Only the binary matching the current host `<arch>-<os>` is verified; missing target rejects loading (`.script_target_unavailable`).
3. Directory tree digest: Regular files sorted by relative path byte order, hashed sequentially as `rel_path + "\0" + decimal_len + "\0" + file_bytes`; symlinks or special device files fail immediately.
4. Host interpreters and system libraries (`python3`, `node`, `pillow`) are governed by host policy rather than SOP hashes.

### 2.4 Four Ways to Reference `script://<name>`

| Role | Usage in SOP | Constraints |
| :--- | :--- | :--- |
| Operator step | `"action": { "kind": "operator", "target_uri": "script://compose_boards", "effect_safety": "write_idempotent", ... }` | Step `effect_safety` must exactly match script declaration |
| SAGA compensation | `"compensation": { "mode": "auto", "target_uri": "script://clean_staged_boards", "input_mapping": {...} }` | Compensation scripts must not access network |
| Acceptance verifier | `"verifier": { "kind": "capability_probe", "capability_uri": "script://verify_asset_boards" }` | Verifier scripts must be `read_only`, empty `write`, `network.mode = "none"` |
| Model tool | `"allowed_uris": ["script://read_unit", "script://generate_image"]` | Script must declare `tool` spec and not exceed step `max_safety` |

---

## 3. Host Sandbox Policy Ceiling

The host configures maximum permitted runtimes, outbound hosts, secret mappings, and resource ceilings:

```json
"sandbox_host_policy": {
  "runtimes": {
    "python3": {
      "exec": "/opt/homebrew/bin/python3",
      "args": ["-I", "-B", "{entry}", "{request}"],
      "read": ["/opt/homebrew/opt/python@3.12"]
    },
    "node": {
      "exec": "/opt/homebrew/bin/node",
      "args": ["--disallow-code-generation-from-strings", "{entry}", "{request}"],
      "read": ["/opt/homebrew/opt/node"]
    },
    "bash": {
      "exec": "/bin/bash",
      "args": ["--noprofile", "--norc", "-e", "-u", "-o", "pipefail", "{entry}", "{request}"],
      "read": ["/bin", "/usr/lib"]
    },
    "wasmtime": {
      "exec": "/opt/homebrew/bin/wasmtime",
      "args": ["run", "--dir=.", "{entry}", "{request}"],
      "read": ["/opt/homebrew/opt/wasmtime"]
    },
    "pillow":    { "read": ["/opt/homebrew/lib/python3.12/site-packages/PIL"] },
    "coreutils": { "read": ["/usr/bin", "/bin"], "executables": ["/bin/cp", "/bin/mkdir", "/usr/bin/sha256sum"] }
  },
  "binary_runner": { "args": ["{request}"] },
  "network": { "allowed_hosts": ["api.openai.com:443", "generativelanguage.googleapis.com:443"] },
  "secrets": { "IMAGE_API_KEY": { "source": "env", "name": "LOOM_IMAGE_API_KEY" } },
  "limits_ceiling": { "timeout_ms": 900000, "max_memory_mb": 8192, "max_output_kb": 1024 },
  "allow_write_non_idempotent_scripts": true
}
```

- `exec`: Absolute path to interpreter (required for use as `runner.runtime`).
- `args`: Argv template recognizing only `{entry}` and `{request}`; host should enable isolation flags (e.g. Python `-I -B`, bash `--noprofile --norc`).
- `read`: Host directories mounted read-only for this runtime.
- `executables`: Subprocess executables permitted inside the sandbox (primarily for shell scripts).
- Any undeclared runtime, host, or secret is denied at load time (`.unknown_script_runtime`, `.script_target_unavailable`, `.script_permission_exceeds_host_policy`).

---

## 4. Script Execution Protocol

| Aspect | Contract |
| :--- | :--- |
| Launch | Direct `argv` execution without `/bin/sh -c`, eliminating shell-injection risks from paths or spaces |
| Staging | Entry, `support`, and target binary are extracted to a read-only script directory and hash-verified before launch |
| Request file | Written read-only to `.loom_tmp/<idempotency_key_hex>.json` to avoid OS command-line length limits |
| Request payload | `{ "script", "role": "step_operator" \| "compensation" \| "verifier" \| "model_tool", "idempotency_key", "inputs": {...}, "args": {...}, "candidate"?, "candidate_hash"? }` |
| Working dir | Current run workspace root; only `sandbox.read` / `sandbox.write` paths are accessible |
| Operator output | Single JSON object on `stdout` keyed by the step's declared output slot names |
| Compensation / Tool output | Single JSON object on `stdout`, returned verbatim |
| Verifier output | `{"verdict":"passed"\|"failed","passed":bool,"summary":"...","mismatches":[{"code","pointer","detail"}]}` |
| Failure & Replay | Non-zero exit code fails; `write_idempotent` scripts must use `idempotency_key` so retries safely return existing verified outputs |
| Secrets | Injected strictly as env vars to declaring scripts; runtime scans output and fails + redacts if any secret value leaks |

---

## 5. OS Sandbox Enforcement

- **Path & Exec Isolation**:
  - `read_paths`, `write_paths`, and `executable_paths` are enforced per script across macOS Seatbelt (`file-read*`, `file-write*`, explicit `process-exec (literal ...)`), Linux Bubblewrap (`--ro-bind`, `--bind` with `noexec`), and Windows AppContainer ACLs.
  - Writable directories are strictly **non-executable** so a script cannot write and run an unpinned binary.
- **Allowlist Outbound Networking (`allowlist_only`)**:
  - Host launches a per-session local HTTP `CONNECT` proxy permitting only `script.hosts ∩ host.allowed_hosts`, reusing public-IP egress guards to block private networks and cloud metadata endpoints.
  - Every allowed/denied connection emits an observer audit event.

---

## 6. Static Diagnostics & Anti-Weakening Diff Rules

### 6.1 Static Diagnostic Rules (`DiagRule`)

| Rule | Trigger Condition |
| :--- | :--- |
| `.unknown_script_reference` | Referenced `script://<name>` is missing from top-level `scripts` |
| `.script_role_mismatch` | Verifier declares write paths or network; compensator declares network; model tool lacks `tool` schema |
| `.script_safety_mismatch` | Step `effect_safety` differs from script declaration, or model tool exceeds step `max_safety` |
| `.invalid_script_sandbox` | Absolute path or `..`, `allowlist` without `hosts`, wildcard in `hosts`, invalid runtime name, out-of-range limits, or `read_only` with `write` paths |
| `.invalid_script_runner` | `interpreted` missing `runtime`/`entry`; `binary` empty/malformed/duplicate `targets`; escaping `support` path |
| `.script_hash_mismatch` | Packaged entry, `support`, or binary digest does not match declared hash |
| `.unknown_script_runtime` | Runtime name not registered on host or missing `exec` for interpreter role |
| `.script_target_unavailable` | `binary` script has no entry for the current host platform |
| `.script_permission_exceeds_host_policy` | Any requested permission exceeds host sandbox ceiling |

### 6.2 Release Evolution Anti-Weakening Rules

| Change | Rule | Risk Level |
| :--- | :--- | :--- |
| Added read/write paths, raised timeout/memory limits, widened `effect_safety`, added `runtimes` | `capability_scope_widened` | `high` |
| Changed `network` from `none` to `allowlist`, added `hosts`, or added `secrets` | `security_posture_downgraded` | `critical` (hard veto) |
| Changed entry/`support`/binary `hash`, switched `runtime`, or changed binary targets | Behavioral change | >= `medium` |
