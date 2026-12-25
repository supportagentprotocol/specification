# Open Support Agent Protocol (OSAP) — Specification v1.1

**Status:** Release Candidate v1.1  
**License:** Apache 2.0  
**Normative Language:** The key words `MUST`, `MUST NOT`, `REQUIRED`, `SHOULD`, and `MAY` are to be interpreted as described in RFC 2119.

v1.1 is everything in [v1.0](OSAP-v1.0.md) plus the sections below. Nothing in v1.0 changes: an agent that complies with v1.0 also complies with v1.1. Paths stay under `/osap/v1/`, and manifests keep `osap_version: "1.0"`, because the manifest format is the same.

| New in v1.1 | For whom |
|---|---|
| [1. Permits](#1-permits-an-agent-makes-one-approved-change-itself): an agent makes one approved change itself, without standing write access | Optional. Binding for every agent that asks for a permit |
| [2. Exact service names](#2-exact-service-names) | Every agent that proposes a change |
| [3. Requests belong to a case](#3-requests-belong-to-a-case) | Every agent that proposes a change |
| [4. Delegated requests](#4-delegated-requests) | Only where the control plane asks for a delegation |
| [5. New error codes](#5-new-error-codes) | Every agent |

---

## 1. Permits: an agent makes one approved change itself

In v1.0 an agent proposes a change and the control plane carries it out. Many agents already have good tools of their own. With a permit, such an agent carries out the approved change itself. Its access exists only for this change and only for a few minutes.

This does not weaken *Zero Direct Cloud Write*: the agent still **MUST NOT** hold standing production write credentials. `write_posture` stays `zero_direct_write`.

### 1.1 Asking
- `osap_list_capabilities` marks each entry with `done_by`. `"runner"` means that the control plane carries out the change, `"agent"` means that this agent can do it itself with a permit. Capabilities for permits start with `permit.`.
- The agent asks with `osap.action.propose`, as for any other change. It **MUST** use its own credential. Requests without one are refused with `403 OWN_KEY_NEEDED`.
- The answer carries `permit_id`, `done_by: "agent"` and `minutes`. At this point the agent has **no** access.
- `self_approval_permitted` stays `false`. An agent can never approve its own permit.

### 1.2 Waiting
- The agent reads its permit with `osap_permit_status` or `GET /osap/v1/{tenant_id}/permits/{permit_id}`. The answer conforms to [`schemas/permit-status.schema.json`](../schemas/permit-status.schema.json).
- The agent **MUST NOT** change anything before `may_change_now` is `true`. An approval alone is not enough, because access is opened after it.
- `wait` (REST) or `wait_seconds` (MCP) lets the control plane hold the answer for up to 20 seconds. Without it, an agent **SHOULD** ask at most every 20 seconds.
- Only the agent that asked can read a permit. For everybody else it does not exist (`404 PERMIT_NOT_FOUND`).

### 1.3 Making the change
- The agent **MUST** make only the change named in `change`, `target_resource` and `arguments`, and **MUST** stop at `until`.
- The agent signs in with its own identity. A permit never contains a password, key or token, and an agent **MUST NOT** ask for one.
- When the cloud refuses the agent at first, it **SHOULD** follow `next`. New access can take some time to work.
- An agent gets one permit at a time (`409 ONE_AT_A_TIME`), and a service has at most one open permit (`409 SERVICE_BUSY`).

### 1.4 Finishing
- When the change is made, or when the agent will not make it, the agent **MUST** call `osap_report_done` or `POST /osap/v1/{tenant_id}/permits/{permit_id}/done`. Its access then closes at once and not at the end of its time.
- What the agent says about its change is not proof. The control plane compares the cloud's own log with what was approved, and reports `outcome`:

| `outcome` | Meaning |
|---|---|
| `as_approved` | The log shows exactly the approved change |
| `nothing` | The permit was not used |
| `more` | The log shows more than was approved. The control plane **MUST** treat this as a violation and stop the agent |
| `unclear` | The log does not settle it, so a person decides |

- A kill switch closes an open permit. After `403 CONTAINED` or `403 EXTERNAL_AGENT_BLOCKED` the agent **MUST** stop, also in the middle of its change.

### 1.5 Receipts
A change made with a permit has no runner job. Its proposal is listed in `write_path.executed_proposals_without_runner_job`, and `write_path.all_writes_via_runner` is `false`. A control plane **MUST NOT** report such a change as made by a runner.

## 2. Exact service names

Tickets and questions name a service by its short name, for example `checkout`. A proposal needs the exact one. An agent **SHOULD** call `osap_list_capabilities` with the short name as `target_resource` and use the `target_resource` of the answer in its proposal. Control planes can remove full cloud names from the text that they send to an agent, so an agent **MUST NOT** guess a full name or put a placeholder into a proposal.

## 3. Requests belong to a case

An agent that was asked about a case **SHOULD** send its `case_reference` with every finding and proposal. An agent can work on several cases at once, and approvers need to see for which one it asks.

## 4. Delegated requests

A control plane **MAY** require that a change is requested by one authority and approved by another. The proposal then carries `delegation_token`, a one-time token that the requester got from the control plane.

- The agent **MUST** pass the token on unchanged, in this one proposal, and **MUST NOT** store it, log it or use it again.
- The token fits exactly one capability, target and set of arguments. A proposal that differs is refused with `403`.

## 5. New error codes

| HTTP | Error Code | Meaning | Required Agent Behavior |
|---|---|---|---|
| `400` | `NO_SUCH_PERMIT` | The permit asked for does not exist or has wrong arguments. | Call `osap_list_capabilities` and ask again with a listed permit, or stop. |
| `403` | `OWN_KEY_NEEDED` | A permit was asked for or read without the agent's own credential. | Sign in with the agent's own credential. **DO NOT** use a shared one. |
| `403` | `PERMIT_NOT_ALLOWED` / `PERMIT_REFUSED` | This agent may not get this permit. | Stop and tell a person. **DO NOT** look for another way to make the change. |
| `403` | `EXTERNAL_AGENT_BLOCKED` | The agent is not approved, or it was blocked. | **HALT**, as for `CONTAINED`. |
| `404` | `PERMIT_NOT_FOUND` | The agent has no permit with this number. | Stop. Change nothing. |
| `409` | `ONE_AT_A_TIME` | The agent's last permit is not closed yet. | Finish it with `osap_report_done`, then ask again later. |
| `409` | `SERVICE_BUSY` | Another agent has a permit for this service. | Wait and ask again later. Never change the service at the same time. |
| `409` | `PERMIT_SETUP_NOT_FINISHED` | The limits for this permit are not in place in the cloud yet. | Tell a person, or propose the change for the runner instead. |

## 6. Conformance

Permits are optional at every level. An agent that asks for permits needs Level 2. The [`conformance`](https://github.com/supportagentprotocol/conformance) checks for v1.1 are `OSAP-015` (a permit answer is complete and does not contradict itself) and `OSAP-CP-004` / `OSAP-CP-005` (a control plane refuses strangers on both permit addresses).
