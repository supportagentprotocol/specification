# Open Support Agent Protocol (OSAP) — Specification v1.0

**Status:** Release Candidate v1.0  
**License:** Apache 2.0  
**Transport Layer:** Layered over MCP (JSON-RPC 2.0), A2A v1.0, and HTTPS/REST  
**Normative Language:** The key words `MUST`, `MUST NOT`, `REQUIRED`, `SHOULD`, and `MAY` are to be interpreted as described in RFC 2119.

---

## 1. Scope & Design Philosophy

OSAP defines the **governance, safe-actuation, concurrency-fencing, and incident-continuity contract** between:
- **Support / SRE Agents** (cloud-native SRE agents, third-party AI SRE platforms, ITSM copilots, and internal autonomous agents), and
- **Enterprise Governance Control Planes & Execution Runners** (such as CaseZero, the founding reference implementation).

OSAP does **not** replace MCP (tool transport), A2A (agent-to-agent messaging), or OIDC (workload identity). It defines the **normative safety profile** layered on top of them for live production environments.

---

## 2. Core Security Invariants (Non-Negotiable)

Every Level 2+ OSAP implementation **MUST** uphold six invariants:

1. **No Shared-Key Impersonation:** An agent **MUST** authenticate with a per-agent workload credential (OIDC JWT or per-agent HMAC + timestamp + nonce). The control plane **MUST** reject (`403 IDENTITY_OR_SCOPE_DENIED`) any request where `authenticated_caller != agent_key`.
2. **Zero Direct Cloud Write & Zero Self-Approval:** Level 2+ support agents **MUST NOT** hold standing production write credentials, **MUST NOT** transmit raw shell/CLI strings, and **MUST NOT** approve their own action proposals (`self_approval_permitted` **MUST** be `false`).
3. **100% Fail-Closed Egress Redaction:** Every outbound prompt or webhook leaving the control plane to an external agent **MUST** pass through PII/secret redaction. If redaction fails, the call **MUST** abort.
4. **Untrusted-By-Default Inbound Data:** Every response or finding returned by an external agent **MUST** be treated as untrusted data, scanned for prompt-injection and policy-override patterns, and delimited before entering any downstream LLM context.
5. **No Tier-0 IAM Roles on Operational Runners:** Operational execution runners **MUST NOT** hold tenant-wide IAM/Entra write roles. Containing a legacy agent that still holds direct cloud credentials **MUST** emit a signed P1 SecOps containment event to the customer's separate IAM/SOAR workflow.
6. **Complete Non-Repudiation:** Every governed agent interaction **MUST** record a SHA-256 Trust Receipt linking manifest fingerprint, egress redaction count, prompt/response hashes, approver identity, `fence_version`, `rollback_token`, and independent verification outcome.

---

## 3. Protocol Primitives

### 3.1 Signed Governance Manifest (`GET /.well-known/support-agent.json`)
Every OSAP-compliant agent **MUST** expose (directly or via sidecar) a JSON manifest conforming to [`schemas/support-agent-manifest.schema.json`](../schemas/support-agent-manifest.schema.json).

- `manifest_fingerprint` **MUST** be the lowercase hex SHA-256 digest of the canonical JSON tuple `(provider, endpoint, agent_name, agent_version, auth_mode, sorted(capabilities))`.
- A control plane **MUST** pin `approved_fingerprint` upon Tenant Admin approval. If the observed fingerprint changes upstream, the control plane **MUST** freeze invocation (`EXTERNAL_AGENT_DRIFT_FROZEN`) until re-approved.

### 3.2 Per-Agent Identity & Resource Scope
- Requests over HTTPS **MUST** reject plain HTTP, raw IP literals, loopback, RFC 1918, and cloud metadata hosts (`169.254.169.254`, `metadata.google.internal`), and **MUST** disable automatic HTTP redirects.
- Each registered agent **MUST** be bound to an explicit `allowed_resources` allow-list (exact resource name or prefix glob such as `orders-*`). Requests targeting resources outside scope **MUST** fail with `403`.
- Tenants **MAY** enforce `data_residency` (`global`, `eu`, `us`); endpoints violating residency **MUST** be rejected (`EGRESS_POLICY_BLOCKED`).

### 3.3 Typed Untrusted Findings (`osap.finding.submit`)
Agents sharing diagnostic findings **MUST** conform to [`schemas/finding.schema.json`](../schemas/finding.schema.json).
- Control planes **MUST** cross-verify external findings against live telemetry before taking action and **MUST NEVER** mutate production solely from an unverified external finding.

### 3.4 Propose-Only Bounded Actuation (`osap.action.propose`)
Agents proposing production changes **MUST** submit a typed proposal conforming to [`schemas/action-proposal.schema.json`](../schemas/action-proposal.schema.json) via MCP (`osap_propose_action`), A2A (`metadata.osapActionProposal`), or REST (`POST /osap/v1/{tenant_id}/actions/propose`).
- All per-agent HMAC-authenticated HTTP requests **MUST** use neutral **`X-OSAP-Agent`**, **`X-OSAP-Timestamp`**, **`X-OSAP-Nonce`**, and **`X-OSAP-Signature`** (`sha256=<hex>`) headers (control planes **MAY** accept vendor legacy aliases during migration).
- `capability` **MUST** match an allow-listed capability identifier (e.g. `apps.restart_revision`, `aks.scale_deployment`).
- Any shell metacharacters (`;`, `|`, `&`, `` ` ``, `$(`) or raw CLI prefixes (`az `, `kubectl `, `aws `, `gcloud `, `bash `, `rm `) **MUST** be rejected with `403 RAW_SHELL_FORBIDDEN`.
- Arguments **MUST** be validated against the capability's JSON Schema; secret-like environment keys **MUST** be stripped.
- Mutating proposals **MUST** enter `pending_approval` (for human Step-Up OBO) unless an explicit tenant-configured bounded Autonomy Policy permits auto-approval for that `(service, capability)`.

### 3.5 Single-Writer Lease & Monotonic Fencing (`osap.lease.*`)
Before any production mutation, the control plane **MUST** acquire a serialized single-writer lease on the target resource/conflict-group conforming to [`schemas/lease.schema.json`](../schemas/lease.schema.json):
- Each lease grant **MUST** increment a strictly monotonic integer `fence_version`.
- If another active holder owns the conflict group, competing requests **MUST** receive `409 LOCK_CONFLICT`.
- Every downstream runner/executor **MUST** verify `fence_version >= highest_seen_fence_version` before mutating cloud state and **MUST** reject stale fences with `409 STALE_FENCE`.

### 3.6 Kill-Switch & Continuity Capsule Handoff (`osap.capsule.handoff`)
- When a control plane revokes/quarantines an agent, subsequent calls **MUST** return `403 CONTAINED` within `<1s`.
- A compliant Level 3 agent **MUST** halt immediately upon receiving `403 CONTAINED` and **SHOULD** emit a Continuity Capsule conforming to [`schemas/continuity-capsule.schema.json`](../schemas/continuity-capsule.schema.json) so a backup agent can resume investigation without duplicating mutations.

### 3.7 CISO Trust Receipt (`osap.receipt.v1`)
Upon incident completion or containment, the control plane **MUST** produce a signed SHA-256 receipt conforming to [`schemas/trust-receipt.schema.json`](../schemas/trust-receipt.schema.json) linking:
- Identity & Step-Up OBO approver (or bounded autonomy policy ID),
- Every external agent consulted (`fingerprint`, `prompt_sha256`, `response_sha256`, `trustshield_redaction_count`, `injection_flagged`),
- Highest `fence_version` and competing writes blocked,
- Runner execution proof and deterministic `rollback_token`,
- Independent post-action verification result.

---

## 4. Conformance Levels

| Level | Normative Requirements |
|---|---|
| **OSAP Level 1 (Consult-Safe)** | Sections 3.1 (Manifest & Drift Pin), 3.2 (Per-Agent Identity & Egress Policy), 3.3 (Typed Untrusted Findings), Invariants 1, 3, 4. |
| **OSAP Level 2 (Production Propose-Only)** | All of Level 1 + Sections 3.4 (Propose-Only Actuation), 3.5 (Single-Writer Fencing), 3.6 (`403 CONTAINED` Kill-Switch), Invariants 2, 5. |
| **OSAP Level 3 (Mission-Critical Resilient)** | All of Level 2 + Section 3.6 (Continuity Capsule Handoff), Section 3.7 (Signed Trust Receipt), deterministic `rollback_token`, and independent post-action verification. |
