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

1. **No Shared-Key Impersonation:** An agent **MUST** authenticate with a per-agent credential (OIDC workload JWT, timed per-agent HMAC + timestamp + nonce, mTLS, or a revocable per-agent scoped Bearer token). Untimed raw-body HMAC signatures **MUST** be rejected. The control plane **MUST** reject (`403 IDENTITY_OR_SCOPE_DENIED`) any request where `authenticated_caller != agent_key` or where the target resource falls outside the agent's `allowed_resources`.
2. **Zero Direct Cloud Write, Per-Action Bound Grants & Zero Self-Approval:** Level 2+ support agents **MUST NOT** hold standing production write credentials, **MUST NOT** transmit raw shell/CLI strings, and **MUST NOT** approve their own action proposals (`self_approval_permitted` **MUST** be `false`). Mutating actions **MUST NEVER** execute under a run-wide approval flag; every execution (human-approved or policy-approved) **MUST** consume a single-use grant cryptographically bound to the exact `(capability, target_resource, arguments_sha256)`.
3. **100% Fail-Closed Egress Redaction:** Every outbound prompt, webhook, or pull-handover case context leaving the control plane to an external agent **MUST** pass through PII/secret redaction. If redaction fails, the call **MUST** abort.
4. **Untrusted-By-Default Inbound Data:** Every response or finding returned by an external agent **MUST** be treated as untrusted data, scanned for prompt-injection and policy-override patterns, and delimited before entering any downstream LLM context.
5. **No Tier-0 IAM Roles on Operational Runners:** Operational execution runners **MUST NOT** hold tenant-wide IAM/Entra write roles. Containing a legacy agent that still holds direct cloud credentials **MUST** emit a signed P1 SecOps containment event to the customer's separate IAM/SOAR workflow.
6. **Honest Non-Repudiation & Verification:** Every governed incident **MUST** produce a tamper-evident SHA-256 Trust Receipt (explicitly declaring `signed: false, integrity: "sha256_digest_only"` unless accompanied by an asymmetric signature) linking manifest fingerprint, egress redaction count, prompt/response hashes, approver identity, `fence_version`, `write_path` runner-mediation evidence, `rollback_token`, and independent post-action verification outcome. A runner's own completion report or queued job status **MUST NOT** be reported as verified recovery.

### 2.1 Enterprise Governance Topologies & Protocol Baseline

OSAP separates **observation** from **actuation** ("Read anywhere, Write ONLY through the Control Plane") and supports three deployment topologies:

| Mode | Topology | How It Works |
|---|---|---|
| **Mode A** | **Orchestrated** | The control plane dynamically invokes approved read-only specialists via Streamable HTTP MCP, A2A v1, Signed Webhook/REST, or certified cloud adapters under fail-closed egress redaction, drift pinning, and prompt-injection quarantine. |
| **Mode B** | **Federated Propose-Only** | Engineers or upstream triggers (PagerDuty, Slack, Teams, IDE) invoke third-party agents directly for read-only triage; the agent discovers capabilities (`osap_list_capabilities`), pulls redacted context (`osap_get_case_context`), shares findings (`osap_submit_finding`), and proposes changes via `osap_propose_action`. |
| **Mode C** | **Shadow Observe & Contain** | Read-only customer-hosted watchers scan cloud inventory and activity logs for unregistered direct-write agents and emit signed SecOps containment alerts for onboarding or revocation. |

**Protocol Baseline:** Any agent speaking **Streamable HTTP MCP** (JSON-RPC 2.0 with `Mcp-Session-Id`, HTTP `202` notifications, and `405` on unsupported GET SSE), **A2A v1.0**, or **Signed HTTPS Webhook/REST** (`webhook_rest`) is supported out of the box without vendor-specific control-plane code. Provider-specific adapters plug in incrementally on top of this baseline.

---

## 3. Protocol Primitives

### 3.1 Signed Governance Manifest (`GET /.well-known/support-agent.json`)
Every OSAP-compliant agent **MUST** expose (directly or via sidecar) a JSON manifest conforming to [`schemas/support-agent-manifest.schema.json`](../schemas/support-agent-manifest.schema.json).

- `manifest_fingerprint` **MUST** be the lowercase hex SHA-256 digest of the canonical JSON tuple `(provider, endpoint, agent_name, agent_version, auth_mode, sorted(capabilities))`.
- A control plane **MUST** pin `approved_fingerprint` upon Tenant Admin approval. If the observed fingerprint changes upstream, the control plane **MUST** freeze invocation (`EXTERNAL_AGENT_DRIFT_FROZEN`) until re-approved.

### 3.2 Per-Agent Identity, Timed HMAC & Resource Scope
- Requests over HTTPS **MUST** reject plain HTTP, raw IP literals, loopback, RFC 1918, and cloud metadata hosts (`169.254.169.254`, `metadata.google.internal`), and **MUST** disable automatic HTTP redirects.
- Per-agent HMAC authentication **MUST** use neutral **`X-OSAP-Agent`**, **`X-OSAP-Timestamp`**, **`X-OSAP-Nonce`**, and **`X-OSAP-Signature`** (`sha256=<hex>`) headers signing `<timestamp>.<raw_body>`. Control planes **MUST** reject missing/expired timestamps (recommended skew window ≤ 300s), replayed nonces, and untimed raw-body signatures (`401 TIMED_HMAC_REQUIRED`).
- For MCP/REST clients that support Bearer authentication without custom HMAC headers, control planes **MAY** issue revocable, tenant- and agent-bound Bearer tokens (`auth_mode: "per_agent_token"`). Shared workspace API keys remain forbidden at Level 2+.
- Each registered agent **MUST** be bound to an explicit `allowed_resources` allow-list (exact resource name or prefix glob such as `orders-*`). Requests targeting resources outside scope **MUST** fail with `403 IDENTITY_OR_SCOPE_DENIED`.
- Control planes **SHOULD** enforce strict request body size limits (returning `413 PAYLOAD_TOO_LARGE` on oversized payloads).
- Tenants **MAY** enforce `data_residency` (`global`, `eu`, `us`); endpoints violating residency **MUST** be rejected (`EGRESS_POLICY_BLOCKED`).

### 3.3 Typed Untrusted Findings (`osap.finding.submit`) & Capability Discovery (`osap.capabilities.list`)
Agents sharing diagnostic findings **MUST** conform to [`schemas/finding.schema.json`](../schemas/finding.schema.json).
- Agents **MAY** supply `case_reference` (to attach to an existing incident) or `target_resource` (to auto-correlate or create a governed case).
- Before proposing an action, agents **SHOULD** call `osap_list_capabilities` to discover the exact allow-listed capability identifiers and JSON argument schemas approved for the workspace.
- Control planes **MUST** cross-verify external findings against live telemetry before taking action and **MUST NEVER** mutate production solely from an unverified external finding.

### 3.4 Propose-Only Bounded Actuation (`osap.action.propose`) & Per-Action Bound Grants
Agents proposing production changes **MUST** submit a typed proposal conforming to [`schemas/action-proposal.schema.json`](../schemas/action-proposal.schema.json) via MCP (`osap_propose_action`), A2A (`metadata.osapActionProposal`), or REST (`POST /osap/v1/{tenant_id}/actions/propose`).
- `capability` **MUST** match an allow-listed capability identifier (e.g. `apps.restart_revision`, `aks.scale_deployment`).
- Any shell metacharacters (`;`, `|`, `&`, `` ` ``, `$(`) or raw CLI prefixes (`az `, `kubectl `, `aws `, `gcloud `, `bash `, `rm `) **MUST** be rejected with `403 RAW_SHELL_FORBIDDEN`.
- Arguments **MUST** be validated against the capability's JSON Schema; secret-like environment keys **MUST** be stripped.
- **Per-Action Bound Grants (`arguments_sha256`):** Native and external agents **MUST** propose mutating tool calls outside direct LLM execution. Control planes **MUST** bind every human or autonomy-policy approval to a single-use grant hashing the exact `(capability, target_resource, arguments_sha256)` — where `arguments_sha256` is the lowercase hex SHA-256 of canonical sorted-key compact JSON (`separators=(",", ":")`) — and **MUST** reject argument tampering (`409 GRANT_ARGUMENT_MISMATCH`) or target redirection outside the incident scope.
- Mutating proposals **MUST** enter `pending_approval` (for human Step-Up OBO) unless a database-verified, enabled, non-shadow tenant Autonomy Policy permits auto-approval for that `(service, capability, risk_score)`.

### 3.5 Single-Writer Lease, Monotonic Fencing & Lease Continuity (`osap.lease.*`)
Before any production mutation, the control plane **MUST** acquire a serialized single-writer lease on the target resource/conflict-group conforming to [`schemas/lease.schema.json`](../schemas/lease.schema.json):
- Each lease grant **MUST** increment a strictly monotonic integer `fence_version`.
- If another active holder owns the conflict group, competing requests **MUST** receive `409 LOCK_CONFLICT`.
- Lease release (`POST /osap/v1/{tenant_id}/leases/{lock_id}/release`) **MUST** verify that the authenticated caller owns the active lock (`403 IDENTITY_OR_SCOPE_DENIED` on cross-agent release attempts).
- **Proposal Lease Continuity & TTL:** When approving an external proposal, the control plane **MUST** verify that the proposing agent's lease is still active, non-expired, and matches the proposal's `fence_version` (`409 LEASE_EXPIRED_OR_MISMATCH` otherwise).
- Every downstream runner/executor **MUST** verify `fence_version >= highest_seen_fence_version` before mutating cloud state and **MUST** reject stale fences with `409 STALE_FENCE`.

### 3.6 Kill-Switch, Quarantine Containment & Push/Pull Continuity Capsule Handoff (`osap.capsule.handoff` / `osap.case.context`)
- When a control plane revokes/quarantines an agent, subsequent calls **MUST** return `403 CONTAINED` within `<1s`, per-agent gateway credentials **MUST** be revoked, queued unleased jobs **MUST** be cancelled, already-leased jobs **MUST** be flagged `cancel_requested`, and restoration **SHOULD** require explicit security review (two-key restore).
- A compliant Level 3 agent **MUST** halt immediately upon receiving `403 CONTAINED` and **SHOULD** emit a Continuity Capsule conforming to [`schemas/continuity-capsule.schema.json`](../schemas/continuity-capsule.schema.json) so a backup agent can resume investigation without duplicating mutations.
- **Pull Handover Context (`osap.case.context`):** Backup or collaborating agents **MAY** pull fail-closed egress-redacted incident context, prior findings, proposals, and the active Continuity Capsule via `GET /osap/v1/{tenant_id}/cases/{case_reference}/context` or MCP `osap_get_case_context` conforming to [`schemas/case-context.schema.json`](../schemas/case-context.schema.json). Control planes **MUST** enforce caller scope against the resolved case's actual resource before returning context.

### 3.7 Honest CISO Trust Receipt (`osap.receipt.v1`)
Upon incident completion or containment, the control plane **MUST** produce a tamper-evident Trust Receipt conforming to [`schemas/trust-receipt.schema.json`](../schemas/trust-receipt.schema.json) linking:
- Honest integrity metadata (`signed`, `integrity: "sha256_digest_only"` unless asymmetrically signed, plus `receipt_sha256`),
- Verifiable `write_path` evidence (`all_writes_via_runner`, `runner_jobs_with_fence`, `executed_proposals`, `executed_proposals_without_runner_job`, `agents_with_direct_cloud_credentials`),
- Identity & Step-Up OBO approver (or verified autonomy policy ID) and per-action `approval_grant_id`,
- Every external agent consulted (`fingerprint`, `prompt_sha256`, `response_sha256`, `trustshield_redaction_count`, `injection_flagged`), plus `action_proposals` and `continuity_capsules`,
- Highest `fence_version` and competing writes blocked,
- Runner execution proof and deterministic `rollback_token`,
- Independent post-action verification result (`passed`, `status`, `records`) — never inferred from a queued job or a runner's self-reported completion alone.

---

## 4. Conformance Levels

| Level | Normative Requirements |
|---|---|
| **OSAP Level 1 (Consult-Safe)** | Sections 3.1 (Manifest & Drift Pin), 3.2 (Per-Agent Identity & Egress Policy), 3.3 (Typed Untrusted Findings), Invariants 1, 3, 4. |
| **OSAP Level 2 (Production Propose-Only)** | All of Level 1 + Sections 3.4 (Propose-Only Actuation), 3.5 (Single-Writer Fencing), 3.6 (`403 CONTAINED` Kill-Switch), Invariants 2, 5. |
| **OSAP Level 3 (Mission-Critical Resilient)** | All of Level 2 + Section 3.6 (Continuity Capsule Handoff), Section 3.7 (Signed Trust Receipt), deterministic `rollback_token`, and independent post-action verification. |
