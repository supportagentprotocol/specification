# Support Agent Protocol — Specification (`OSAP v1.0`)

> **MCP gives agents hands. A2A gives agents a voice. OSAP gives enterprises the brakes, fencing, and black-box audit trail for Support & SRE agents acting on production.**

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/Spec-v1.0-emerald.svg)](spec/OSAP-v1.0.md)

This repository holds the normative **Open Support Agent Protocol (OSAP) v1.0** specification, canonical Draft 2020-12 JSON Schemas, and static documentation site (`docs/`).

## Contents

* [`spec/OSAP-v1.0.md`](spec/OSAP-v1.0.md) — Normative RFC 2119 protocol specification covering all 7 primitives and 6 CISO security invariants.
* [`schemas/`](schemas/) — Canonical JSON Schemas:
  * `support-agent-manifest.schema.json` (`GET /.well-known/support-agent.json`)
  * `finding.schema.json` (`osap.finding.submit`)
  * `action-proposal.schema.json` (`osap.action.propose`)
  * `lease.schema.json` (`osap.lease.*` + monotonic `fence_version`)
  * `continuity-capsule.schema.json` (`osap.capsule.handoff`)
  * `trust-receipt.schema.json` (`osap.receipt.v1`)
* [`docs/index.html`](docs/index.html) — GitHub Pages site for `supportagentprotocol.io`.

## Companion Repositories

* Verifier CLI & GitHub Action: [`supportagentprotocol/conformance`](https://github.com/supportagentprotocol/conformance)
* Python SDK & Drop-In Sidecar: [`supportagentprotocol/python-sdk`](https://github.com/supportagentprotocol/python-sdk)
* Cloud IAM Guardrails & CISO RFP Kit: [`supportagentprotocol/cloud-policies`](https://github.com/supportagentprotocol/cloud-policies)

## Reference Control Plane

Founded and maintained by [**CaseZero**](https://casezero.io) ([`github.com/casezeroio`](https://github.com/casezeroio)) under Apache 2.0.
