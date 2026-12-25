# Support Agent Protocol — Specification (`OSAP v1.1`)

> **MCP gives agents hands. A2A gives agents a voice. OSAP gives enterprises the brakes, fencing, and black-box audit trail for Support & SRE agents acting on production.**

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/Spec-v1.1-emerald.svg)](spec/OSAP-v1.1.md)

This repository holds the normative **Open Support Agent Protocol (OSAP)** specification, canonical Draft 2020-12 JSON Schemas, and static documentation site (`docs/`).

## New in v1.1

An agent can now make **one approved change itself**, without standing write access. It asks for a permit, a person approves, its access opens for a few minutes and closes again, and the control plane compares the cloud's own log with what was approved. v1.1 also says how agents get exact service names, how requests stay with their case, and how delegated requests work.

v1.0 agents stay compliant. Nothing was removed or renamed.

## Contents

* [`spec/OSAP-v1.1.md`](spec/OSAP-v1.1.md) — What v1.1 adds to v1.0, with its error codes.
* [`spec/openapi-v1.1.yaml`](spec/openapi-v1.1.yaml) and [`spec/mcp-tools-v1.1.json`](spec/mcp-tools-v1.1.json) — The complete API and tool definitions with the additions (`osap_permit_status`, `osap_report_done`).

* [`spec/OSAP-v1.0.md`](spec/OSAP-v1.0.md) — Normative RFC 2119 **agent-side wire specification** covering manifests, per-agent auth, typed findings, propose-only actions, leases, kill-switch compliance, Continuity Capsules, and audit receipts.
* [`spec/openapi-v1.0.yaml`](spec/openapi-v1.0.yaml) — Machine-readable **OpenAPI 3.1** specification for generating OSAP agent clients in any language.
* [`spec/mcp-tools-v1.0.json`](spec/mcp-tools-v1.0.json) — Canonical **Streamable HTTP MCP `tools/list`** definitions (`osap_list_capabilities`, `osap_submit_finding`, `osap_propose_action`, `osap_acquire_lease`, `osap_handoff_capsule`).
* [`spec/error-codes.md`](spec/error-codes.md) — Normative HTTP/error-code semantics (`401 TIMED_HMAC_REQUIRED`, `403 CONTAINED`, `409 STALE_FENCE`, `403 RAW_SHELL_FORBIDDEN`, `413 PAYLOAD_TOO_LARGE`, etc.).
* [`schemas/`](schemas/) — Canonical Draft 2020-12 JSON Schemas:
  * `support-agent-manifest.schema.json` (`GET /.well-known/support-agent.json`)
  * `finding.schema.json` (`osap.finding.submit`)
  * `action-proposal.schema.json` (`osap.action.propose`)
  * `permit-status.schema.json` (`osap_permit_status`, v1.1)
  * `lease.schema.json` (`osap.lease.*` + monotonic `fence_version`)
  * `continuity-capsule.schema.json` (`osap.capsule.handoff`)
  * `trust-receipt.schema.json` (`osap.receipt.v1` tamper-evident audit receipt)
* [`docs/index.html`](docs/index.html) — GitHub Pages site for `supportagentprotocol.io`.

## Companion Repositories

* Verifier CLI & GitHub Action: [`supportagentprotocol/conformance`](https://github.com/supportagentprotocol/conformance)
* Python SDK & Sidecar: [`supportagentprotocol/python-sdk`](https://github.com/supportagentprotocol/python-sdk)
* TypeScript / Node.js SDK: [`supportagentprotocol/typescript-sdk`](https://github.com/supportagentprotocol/typescript-sdk)
* C# / .NET SDK: [`supportagentprotocol/csharp-sdk`](https://github.com/supportagentprotocol/csharp-sdk)
* Agent Examples: [`supportagentprotocol/examples`](https://github.com/supportagentprotocol/examples)

## Try It Live Against the Reference Control Plane

```bash
git clone https://github.com/supportagentprotocol/conformance.git
python conformance/osap_verify.py control-plane https://casezero.io --level 3
```

## Reference Control Plane

Founded and maintained by [**CaseZero**](https://casezero.io) ([`github.com/casezeroio`](https://github.com/casezeroio)) under Apache 2.0.
