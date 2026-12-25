# Open Support Agent Protocol (OSAP) — Specification v1.0

**Status:** Release Candidate v1.0  
**License:** Apache 2.0  
**Newer:** [v1.1](OSAP-v1.1.md) adds permits and a few rules. Everything here stays valid.  
**Transport Layer:** Layered over MCP (JSON-RPC 2.0), A2A v1.0, and HTTPS/REST  
**Normative Language:** The key words `MUST`, `MUST NOT`, `REQUIRED`, `SHOULD`, and `MAY` are to be interpreted as described in RFC 2119.

---

## 1. Scope & Design Philosophy

OSAP defines the **governance, safe-actuation, concurrency-fencing, and incident-continuity contract** between:
- **Support / SRE Agents** (cloud-native SRE agents, third-party AI SRE platforms, ITSM copilots, and internal autonomous agents), and
- **Enterprise Governance Control Planes & Execution Runners** (such as CaseZero, the founding reference implementation).

OSAP does **not** replace MCP (tool transport), A2A (agent-to-agent messaging), or OIDC (workload identity). It defines the **normative safety profile** layered on top of them for live production environments.

---

## 2. Core Protocol Principles (Agent Contract)

Every Level 2+ OSAP-compliant agent **MUST** satisfy five wire-level requirements when interacting with an OSAP Control Plane:

1. **Per-Agent Cryptographic Identity:** An agent **MUST** authenticate with a dedicated per-agent credential (OIDC workload JWT, timed per-agent HMAC + timestamp + nonce, mTLS, or a revocable per-agent scoped Bearer token). Shared workspace API keys and untimed raw-body HMAC signatures **MUST NOT** be used. Requests where `authenticated_caller != agent_key` or targeting resources outside `allowed_resources` fail closed with `403 IDENTITY_OR_SCOPE_DENIED`.
2. **Zero Direct Cloud Write & Propose-Only Actuation:** Level 2+ support agents **MUST NOT** hold standing production write credentials, **MUST NOT** transmit raw shell/CLI strings, and **MUST NOT** self-approve proposals (`self_approval_permitted` is always `false`). All requested mutations flow through `osap.action.propose` as typed capability identifiers validated by the control plane.
3. **Fail-Closed Data Handling:** Outbound context provided to an external agent is subject to the control plane's egress redaction and data-residency policies; agents **MUST** respect `403 EGRESS_POLICY_BLOCKED` and **MUST NOT** rely on unredacted secrets.
4. **Untrusted-By-Default Inbound Data:** Findings and text returned by an external agent are treated by the control plane as untrusted data (`trust: "untrusted_external_agent_output"`) and scanned for prompt-injection / policy-override patterns (`403 PROMPT_INJECTION_BLOCKED`).
5. **Kill-Switch Compliance & Verifiable Auditability:** Upon receiving `403 CONTAINED`, an agent **MUST** halt immediately and cease further proposals. Completed incidents expose a tamper-evident SHA-256 audit receipt (`osap.receipt.v1`).

> **Control-Plane Implementation Freedom:** How an OSAP Control Plane implements internal approval workflows, execution runners, credential brokering, rollback storage, and recovery verification is intentionally **out of scope** of this wire specification. OSAP standardizes only the **agent ↔ control-plane boundary**.

---

## 3. Protocol Primitives

### 3.1 Governance Manifest (`GET /.well-known/support-agent.json`)
Every OSAP-compliant agent **MUST** expose (directly or via sidecar) a JSON manifest conforming to [`schemas/support-agent-manifest.schema.json`](../schemas/support-agent-manifest.schema.json).

- `manifest_fingerprint` **MUST** be the lowercase hex SHA-256 digest of the canonical JSON tuple `(provider, endpoint, agent_name, agent_version, auth_mode, sorted(capabilities))`.
- If the observed fingerprint changes upstream after administrative approval, the control plane freezes invocation (`403 EXTERNAL_AGENT_DRIFT_FROZEN`) until re-approved.

### 3.2 Per-Agent Identity, Timed HMAC & Resource Scope
- Agent endpoints **MUST** use HTTPS, **MUST NOT** use raw IP literals, loopback, private RFC 1918 ranges, or cloud metadata hosts (`169.254.169.254`, `metadata.google.internal`), and **MUST** disable automatic HTTP redirects.
- Per-agent HMAC authentication **MUST** use neutral **`X-OSAP-Agent`**, **`X-OSAP-Timestamp`**, **`X-OSAP-Nonce`**, and **`X-OSAP-Signature`** (`sha256=<hex>`) headers signing `<timestamp>.<raw_body>`. Missing/expired timestamps, replayed nonces, and untimed raw-body signatures are rejected (`401 TIMED_HMAC_REQUIRED` / `401 AUTH_REQUIRED`).
- MCP/REST clients that support Bearer authentication without custom HMAC headers **MAY** authenticate with a revocable, per-agent scoped Bearer token (`auth_mode: "per_agent_token"`).
- Each agent **MUST** declare an explicit `allowed_resources` scope (exact resource name or prefix glob such as `orders-*`). Requests outside scope fail with `403 IDENTITY_OR_SCOPE_DENIED`.
- Agents **SHOULD** keep payloads compact; oversized requests may be rejected with `413 PAYLOAD_TOO_LARGE`.

### 3.3 Typed Untrusted Findings (`osap.finding.submit`) & Capability Discovery (`osap.capabilities.list`)
Agents sharing diagnostic findings **MUST** conform to [`schemas/finding.schema.json`](../schemas/finding.schema.json).
- Agents **MAY** supply `case_reference` or `target_resource` alongside `summary` and supporting observations.
- Before proposing an action, MCP agents **SHOULD** call `osap_list_capabilities` to discover the allow-listed typed capability identifiers and JSON argument schemas approved for the workspace.
- Findings are advisory and never trigger production mutations on their own.

### 3.4 Propose-Only Bounded Actuation (`osap.action.propose`)
Agents proposing production changes **MUST** submit a typed proposal conforming to [`schemas/action-proposal.schema.json`](../schemas/action-proposal.schema.json) via MCP (`osap_propose_action`), A2A (`metadata.osapActionProposal`), or REST (`POST /osap/v1/{tenant_id}/actions/propose`).
- `capability` **MUST** match an allow-listed dot-namespaced capability identifier (e.g. `apps.restart_revision`, `aks.scale_deployment`).
- Any shell metacharacters (`;`, `|`, `&`, `` ` ``, `$(`) or raw CLI prefixes (`az `, `kubectl `, `aws `, `gcloud `, `bash `, `rm `) are rejected with `403 RAW_SHELL_FORBIDDEN`.
- Arguments **MUST** conform to the capability's JSON Schema; secret-like keys are stripped.
- Accepted mutating proposals return `self_approval_permitted: false` and enter `pending_approval` (or `policy_approved` where permitted by tenant policy). Execution, approval mechanics, and verification are enforced by the control plane.

### 3.5 Single-Writer Lease & Monotonic Fencing (`osap.lease.*`)
Before proposing production mutations on a shared resource, an agent **SHOULD** acquire a single-writer lease conforming to [`schemas/lease.schema.json`](../schemas/lease.schema.json):
- Each granted lease carries a monotonically increasing integer `fence_version`.
- If another agent currently holds the conflict group, competing requests receive `409 LOCK_CONFLICT`.
- Lease release (`POST /osap/v1/{tenant_id}/leases/{lock_id}/release`) is restricted to the active lease holder (`403 IDENTITY_OR_SCOPE_DENIED` otherwise).
- Any operation referencing a superseded fence is rejected with `409 STALE_FENCE`; agents **MUST** discard stale plans immediately.

### 3.6 Kill-Switch & Continuity Capsule Handoff (`osap.capsule.handoff`)
- When a control plane revokes or quarantines an agent, subsequent calls return `403 CONTAINED`.
- A compliant Level 2+ agent **MUST** halt immediately upon receiving `403 CONTAINED` and **MUST NOT** retry mutations.
- A Level 3 agent **SHOULD** yield a Continuity Capsule conforming to [`schemas/continuity-capsule.schema.json`](../schemas/continuity-capsule.schema.json) containing checked evidence, active hypothesis, and `must_verify_before_write: true` so another agent can continue without duplicating work.

### 3.7 Audit Trust Receipt (`osap.receipt.v1`)
Authorized callers **MAY** retrieve a tamper-evident SHA-256 incident audit receipt (`GET /osap/v1/{tenant_id}/receipts/{case_reference}`) conforming to [`schemas/trust-receipt.schema.json`](../schemas/trust-receipt.schema.json). Receipts explicitly declare their integrity mode (`signed: false, integrity: "sha256_digest_only"` unless accompanied by an asymmetric signature) and expose `receipt_sha256` for client-side tamper verification.

---

## 4. Conformance Levels

| Level | Normative Agent Requirements |
|---|---|
| **OSAP Level 1 (Consult-Safe)** | Sections 3.1 (Manifest & Drift Pin), 3.2 (Per-Agent Identity & HTTPS/SSRF rules), 3.3 (Typed Untrusted Findings). |
| **OSAP Level 2 (Production Propose-Only)** | All of Level 1 + Sections 3.4 (Zero Direct Write & Typed `osap.action.propose`), 3.5 (Single-Writer Lease & `409` Handling), 3.6 (`403 CONTAINED` Kill-Switch Halt). |
| **OSAP Level 3 (Resilient Continuity)** | All of Level 2 + Section 3.6 (Continuity Capsule Handoff) and Section 3.7 (`osap.receipt.v1` Audit Receipt support). |
