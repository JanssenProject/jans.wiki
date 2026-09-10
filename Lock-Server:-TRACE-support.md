# Design Document: lock-server-trace-records

## Overview

This design adds a **TRACE record ingestion capability** to the Janssen Lock Server. TRACE (per the `agentrust-io` TRACE standard reflected in `trace-standard.txt`) is a signed "Trust Record" that captures a tamper-evident snapshot of policy, runtime, and authorization context at a point in time. Today, Lock Server already collects unsigned audit data (`HealthEntry`, `LogEntry`, `TelemetryEntry`) from Cedarling PDP instances over OAuth-protected REST/gRPC endpoints (`/api/v1/audit/*`). This design extends that same audit-collection subsystem with a new record kind — the TRACE record — produced by three distinct sources: remote **Cedarling** instances (policy decisions), the **Jans Auth Server** (human authentication events), and the **Jans FIDO Server** (WebAuthn registration/authentication ceremonies).

**Core responsibility.** Lock accepts and verifies signed TRACE records and correlates them around a `trace_execution_id`, representing a bounded governed execution by a human, agent, service, or workload. Each record has its own immutable `record_id`. Human `session_id`, workload identity, transaction, token, and capability identifiers are optional indexed correlation dimensions. Lock preserves producer-local ordering and maintains a separate tamper-evident ingestion ledger without claiming a single global event order.

A human OP session is not present for every governed execution — a scheduled agent, a long-running autonomous workload, a service account, or a delegated B2B agent may never authenticate a human at all. `trace_execution_id` is the identifier that exists for every governed execution regardless of principal type; `session_id` is one of several optional dimensions attached to an execution when a human authentication context happens to be present.

TRACE records remain evidence of what a signed claim asserted at a point in time — accepting and correlating a record does not, by itself, certify that the underlying human authentication, agent action, or policy decision was correct; it certifies that the record was produced by a trusted key, has not been altered since signing, and occupies a verifiable position in its producer's chain and in Lock's own ingestion ledger.

## Architecture

### System Context

```mermaid
graph TB
    subgraph "Human Authentication Producers"
        AS["Jans Auth Server<br/>OP / session_id owner"]
        FIDO["Jans FIDO Server<br/>WebAuthn ceremonies"]
    end

    subgraph "Workload and Policy Decision Producers"
        CL1["Cedarling Instance 1<br/>workload_instance_id A"]
        CL2["Cedarling Instance 2<br/>workload_instance_id B"]
        CLN["Cedarling Instance N"]
    end

    subgraph "Lock Server"
        EP["TRACE Ingestion Endpoint<br/>/api/v1/audit/trace"]
        AUTHZ["OAuth + Embedded Cedarling<br/>Authorization Filter"]
        VERIFY["TRACE Verification Service"]
        PKREG["Producer Key Registry"]
        CORR["Execution Correlation Service"]
        STORE[("TRACE Store<br/>(tenant_id, record_id) primary key")]
    end

    AS -- "signed TRACE record<br/>trace_execution_id, session_id" --> EP
    FIDO -- "signed TRACE record<br/>trace_execution_id, session_id" --> EP
    CL1 -- "signed TRACE record<br/>trace_execution_id, capability_id" --> EP
    CL2 --> EP
    CLN --> EP

    EP --> AUTHZ
    AUTHZ --> VERIFY
    VERIFY --> PKREG
    VERIFY -->|"signature valid"| CORR
    CORR --> STORE
    VERIFY -.->|"signature invalid: rejected or quarantined"| EP
```

Lock Server already plays the Policy Retrieval Point (PRP) role and already terminates OAuth-protected audit submissions from Cedarling. This design keeps that role and adds the Auth Server and FIDO Server as new, first-class audit/TRACE producers alongside Cedarling, using the same OAuth client-credential pattern that Cedarling clients already use against Lock Server's `lock.write`-style scopes.

### Producer Roles

```mermaid
graph LR
    subgraph "Jans Auth Server"
        A1[Authentication flow completes]
        A2[Interception script / core AS logic\nemits TRACE record]
        A3[Signs record with AS producer key]
        A1 --> A2 --> A3
    end

    subgraph "Jans FIDO Server"
        F1[Registration or Assertion\nceremony resolves]
        F2[Ceremony outcome + session_id\nassembled into TRACE record]
        F3[Signs record with FIDO producer key]
        F1 --> F2 --> F3
    end

    subgraph "Cedarling"
        C1[authorize_* call evaluated]
        C2[Decision + policy/runtime/execution context\nassembled into TRACE record]
        C3[Signs record with Cedarling producer key]
        C1 --> C2 --> C3
    end

    A3 -->|"HTTPS POST, OAuth token"| LS[Lock Server TRACE endpoint]
    F3 -->|"HTTPS POST, OAuth token"| LS
    C3 -->|"HTTPS POST, OAuth token (existing lock log-forwarding channel)"| LS
```

Each producer signs independently with its own Ed25519 key, registered ahead of time with Lock Server (mirroring the TRACE standard's producer-key registration model). No producer needs to trust another producer's key; Lock Server is the single party that verifies all three.

### Correlation Model: Executions, Not Sessions

The primary organizing concept for evidence is the **governed execution** (`trace_execution_id`), not the human session. An execution can spawn child executions (delegation to a subagent, a fan-out to another workload), and any execution or operation within it may — but need not — have a human `session_id` attached.

```mermaid
graph TD
    ROOT["Execution E1<br/>workload_id=spiffe://example.org/agent/planner<br/>parent_execution_id=null"]
    CHILD["Execution E2<br/>parent_execution_id=E1"]
    OP1["Operation OP-100<br/>operation_id"]
    SESS["Session S1<br/>session_id (human sponsor, optional)"]
    REC1["Record R1<br/>kind=EXECUTION_STARTED"]
    REC2["Record R2<br/>kind=AUTHORIZATION_DECISION"]
    REC3["Record R3<br/>kind=CAPABILITY_INVOKED"]
    REC4["Record R4<br/>kind=DELEGATION_CREATED"]

    REC1 -->|"belongs_to_execution"| ROOT
    REC2 -->|"belongs_to_execution"| ROOT
    REC2 -->|"belongs_to_operation"| OP1
    REC4 -->|"belongs_to_execution"| ROOT
    CHILD -->|"parent_execution"| ROOT
    REC3 -->|"belongs_to_execution"| CHILD
    REC3 -->|"caused_by_record"| REC4
    ROOT -.->|"associated_session (optional)"| SESS
```

`E1` is a root execution with no parent — for example, a scheduled agent run or a machine-to-machine workflow that never involves a human. `E2` is a child execution spawned by a delegation event (`DELEGATION_CREATED`, record `R4`) inside `E1`. A human `session_id`, when one exists, attaches to `E1` (or to any operation within it) as an optional edge — it does not have to be defined for the graph to be valid, and its absence does not demote any record to second-class status.

### Producer Chains vs. Lock's Receipt Ledger

Lock Server does **not** assert a single global event order across independent producers — the Auth Server, the FIDO Server, and multiple concurrent Cedarling instances have no shared clock or shared sequence counter, and cannot agree on one global sequence number. Instead, Lock preserves two independent, separately-verifiable orderings:

```mermaid
graph LR
    subgraph "Producer-local order (per producer_id + producer_instance_id)"
        P1["seq=1<br/>record_id=R1"] --> P2["seq=2<br/>record_id=R2"] --> P3["seq=3<br/>record_id=R3"]
    end
    subgraph "Lock ingestion order (receipt ledger)"
        L1["receipt_seq=41<br/>record_id=R2"] --> L2["receipt_seq=42<br/>record_id=R1"] --> L3["receipt_seq=43<br/>record_id=R3"]
    end
```

`R2` was emitted after `R1` by its producer (producer-local order), but arrived at Lock before `R1` (Lock's receipt order) — network delay, retry, or a disconnected-agent upload gap can all produce this. Both orderings are legitimate and both are retained; neither is "corrected" to match the other. See Data Models below for the exact fields each ordering uses.

## Components and Interfaces

### Component 1: TRACE Ingestion Endpoint

**Purpose**: Accepts TRACE records over HTTPS, following the same shape as the existing `AuditRestWebService` endpoints (`/api/v1/audit/health`, `/log`, `/telemetry`, each with a `/bulk` variant).

**New REST surface** (added to `lock-server.yaml` / `AuditRestWebService`):

| Endpoint | Purpose | OAuth Scope |
|---|---|---|
| `POST /api/v1/audit/trace` | Submit a single signed TRACE record | `https://jans.io/oauth/lock/trace.write` |
| `POST /api/v1/audit/trace/bulk` | Submit a batch of signed TRACE records (one producer per batch) | `https://jans.io/oauth/lock/trace.write` |
| `GET /api/v1/audit/trace/executions/{trace_execution_id}` | Retrieve the evidence graph (records, child executions, operations) for a governed execution — **primary retrieval endpoint** | `https://jans.io/oauth/lock/trace.readonly` |
| `GET /api/v1/audit/trace/records/{record_id}` | Retrieve a single TRACE record by its immutable identity | `https://jans.io/oauth/lock/trace.readonly` |
| `GET /api/v1/audit/trace/sessions/{session_id}` | Retrieve the executions and records associated with a human authentication session | `https://jans.io/oauth/lock/trace.readonly` |
| `GET /api/v1/audit/trace/workloads/{workload_id}` | Retrieve the executions attributed to a stable agent/workload identity | `https://jans.io/oauth/lock/trace.readonly` |
| `GET /api/v1/audit/trace/transactions/{transaction_id}` | Retrieve the records/operations sharing a business transaction identifier | `https://jans.io/oauth/lock/trace.readonly` |
| `GET /api/v1/audit/trace/capabilities/{capability_id}` | Retrieve the executions that exercised a given GovOps capability | `https://jans.io/oauth/lock/trace.readonly` |

`GET /api/v1/audit/trace/executions/{trace_execution_id}` is the primary investigative entry point: it returns the execution's own metadata, its records, its child executions (via `parent_execution_id`), and pointers into the other correlation dimensions (session, workload, capability) that apply. The session/workload/transaction/capability endpoints exist because an investigator does not always start from an execution — e.g., "show me everything this human session touched" or "show me every execution that exercised this capability" are equally valid entry points into the same underlying evidence graph.

**Responsibilities**:
- Accept the raw signed TRACE record body (JSON) without altering bytes prior to verification — the canonical body bytes are what was signed, so the endpoint must preserve the exact serialization until `TRACE Verification Service` has read it.
- Delegate producer authentication to the existing OAuth + embedded-Cedarling `AuthorizationProcessingFilter` / `CedarlingAuthorizationProcessingFilter` (transport-level identity of the *submitting client*), which is separate from and in addition to the TRACE record's own producer signature (content-level identity of the *record's producer*).
- Return `202 Accepted` for records that pass verification and correlation (including idempotent replays, equivocation-flagged records, coverage-gap-flagged records, and late-flagged records — see Error Handling), `400 Bad Request` with a `LockApiError` for malformed or unverifiable records, `401`/`403` for OAuth failures per existing convention.

### Component 2: TRACE Verification Service

**Purpose**: Cryptographically verifies each inbound TRACE record before it is trusted or stored, following the TRACE standard's signing scheme.

**Responsibilities**:
- Resolve the record's `producer_id` (from the signed body, never from an out-of-band header — the standard's rule that "a producer id supplied out of band is an unsigned assertion about who signed" applies here unchanged).
- Look up the producer's registered Ed25519 public key in the **Producer Key Registry**.
- Recompute the canonical body bytes (RFC 8785 / JCS over all fields except `signature`) and verify the Ed25519 signature.
- Compute the record's `record_id` (see Data Models) from the verified canonical bytes if the producer did not supply its own UUID-form `record_id`.
- Reject (do not store, or quarantine per configuration) any record whose producer is unknown, whose signature fails, or whose `producer_id` does not match the required `name/semver` pattern.
- Reject a batch (via `/trace/bulk`) in its entirety if any single record's signature fails — matching the TRACE registry pipeline's all-or-nothing batch behavior.

### Component 3: Producer Key Registry

**Purpose**: Holds the set of Ed25519 public keys Lock Server trusts as TRACE producers — one entry per Cedarling instance/fleet, one for the Jans Auth Server, and one for the Jans FIDO Server (a given deployment may register multiple keys per producer type, e.g. one per Cedarling fleet or per Auth Server node).

**Responsibilities**:
- Store `producer_id`, `key_type` (`Ed25519`), `public_key_jwk`, `active_since`, and `contact`, mirroring the TRACE standard's `producer-key.schema.json`.
- Support key rotation: multiple active keys per logical producer, with `active_since` used to disambiguate which key should have been in effect when a record's `signed_at` was signed. Rotation is itself recorded as an `IDENTITY_ROTATED` lifecycle event (see Data Models) so the evidence graph shows exactly when a producer's signing identity changed.
- Reuse Lock Server's existing policy-store-adjacent trust configuration pattern (`trusted-issuers/`) as the deployment mechanism — producer keys are distributed the same way trusted OAuth issuers are today, so no new distribution channel is required.

### Component 4: Execution Correlation Service

**Purpose**: Correlates verified TRACE records into **governed executions**, using `trace_execution_id` as the primary correlation key. Human authentication sessions, workload identities, business transactions, tokens, and capabilities are additional, independently-indexed correlation dimensions layered onto the same records — none of them is required for a record to be correlated, and none of them is the sole organizing structure.

This component replaces the session-centric "Session Binding Service" from the earlier draft of this design. The distinction matters: a session-binding service treats `session_id` as mandatory for two of the three producer types and treats records without one as second-class ("stored but not attached to any chain"). An execution-correlation service treats `trace_execution_id` as the thing every governed execution has, and `session_id` as one optional attribute an execution may or may not carry — a scheduled agent execution with no human sponsor is exactly as first-class as one with a human sponsor.

**Responsibilities**:
- Extract `trace_execution_id` from each verified record and attach the record to that execution node in the evidence graph (creating the execution node on first reference if it does not yet exist, e.g. from an `EXECUTION_STARTED` record).
- Extract and index, when present, `parent_execution_id` (linking a child execution to its parent), `operation_id`/`transaction_id` (linking a record to a business operation within the execution), `session_id` (linking the execution or operation to a human authentication session), `workload_id`/`workload_instance_id` (attributing the execution to a stable agent/workload identity and its attested runtime instance), `capability_id` (attributing the record to a GovOps action-resource capability), and `jti` (attributing a decision to the token that authorized it).
- Record causal edges (`caused_by_record_id` / `parent_record_ids`) between records that are causally related across producers — e.g., a Cedarling `AUTHORIZATION_DECISION` caused by an Auth Server token issuance, or a `CAPABILITY_INVOKED` record caused by a `DELEGATION_CREATED` record from a parent execution.
- Maintain the **producer chain** for each `(producer_id, producer_instance_id)` pair: an append-only, hash-linked sequence ordered by that producer's own `sequence_number`, independent of any other producer's chain.
- Maintain Lock's own **receipt ledger**: an append-only, hash-linked sequence ordered by `receipt_sequence` (assigned by Lock at ingestion time), independent of producer-reported ordering.
- Apply the idempotency, equivocation, coverage-gap, and lateness rules described in Error Handling — none of which is a session-chain concept, since they apply equally to sessionless executions.
- Roll executions over into a new `trace_execution_id` at configurable epoch boundaries (time window, policy version change, runtime restart, identity rotation, or an explicit business boundary), since a long-running agent may never have a clean "session end" the way a human OP session does.

### Component 5: TRACE Store

**Purpose**: Persists verified TRACE records and the evidence-graph relationships derived from them.

**Responsibilities**:
- Reuse Lock Server's existing pluggable audit storage abstraction (file-based and RDBMS options already exist for `AuditService`); TRACE records are a new record kind within that same abstraction rather than a new storage engine.
- Persist the full signed record (so a verifier can be re-run later without contacting the original producer), keyed physically by `(tenant_id, record_id)` — **not** by `session_id` or `trace_execution_id`. `record_id` is the only field that uniquely and immutably identifies one signed record; `trace_execution_id`, `session_id`, `workload_id`, `capability_id`, `jti`, and the various timestamps are indexed correlation fields used for lookup, not primary keys, because many records legitimately share the same value for each of them.
- Persist the derived evidence-graph edges (`belongs_to_execution`, `belongs_to_operation`, `caused_by_record`, `parent_execution`, `used_identity`, `exercised_capability`, `associated_session`) alongside the record.
- Support retrieval by `record_id`, by `trace_execution_id` (with child-execution traversal via `parent_execution_id`), by `session_id`, by `workload_id`, by `transaction_id`/`operation_id`, by `capability_id`, and by `producer_id`.

## Data Models

### Identifier Reference

| Identifier | Cardinality | Purpose |
|---|---|---|
| `record_id` | One per signed TRACE record | Immutable identity of a single record. Computed as `sha256(JCS(signed_record))`, or supplied by the producer as a UUID that the signature covers (with the content digest additionally stored separately for tamper detection independent of the producer's own UUID generation). |
| `trace_execution_id` | Many records per execution | **Primary correlation key.** Identifies one bounded governed execution — the unit of work a human, agent, service account, scheduled workload, device, or delegated B2B agent is performing. |
| `parent_execution_id` | Optional, one per child execution | Connects a delegated or spawned child execution to the execution that created it. |
| `operation_id` / `transaction_id` | Optional, many records per operation | Identifies a business operation or transaction within an execution (an execution may contain many operations). |
| `session_id` | Optional, many records per session | Connects records to a human authentication session, when one is present. One of several optional correlation dimensions — never required. |
| `workload_id` | Many executions per workload | Stable identity of the agent/service performing the work (e.g. a SPIFFE URI), independent of any single execution or runtime instance. |
| `workload_instance_id` | Many executions per instance | Identifies the particular attested runtime instance (a specific process/container/TEE instance) that carried out the execution. |
| `capability_id` | Many records per capability | The GovOps action-resource capability being exercised (e.g. `read:customer-pii`, `invoke:payment-authorization`). |
| `jti` | Many records per token | Identifies the token used to authorize a decision. |

The **physical storage primary key** is `(tenant_id, record_id)`. `trace_execution_id`, `session_id`, `workload_id`, `capability_id`, `jti`, and the record's timestamps (`event_time`, `signed_at`, `received_at`) are indexed correlation fields, not primary keys — each of them legitimately maps to many records, and none of them is guaranteed unique the way `record_id` is.

### TRACE Record (as received from any producer)

Shape follows the TRACE standard's Trust Record structure, generalized across producer types and across human/agent/workload principals:

```json
{
  "producer": "cedarling-fleet-1/1.0.0",
  "record_id": "9f3e9e2a-6b0e-4b2c-9f6e-3a2f7b0c9d41",
  "trace": {
    "eat_profile": "tag:jans.io,2026:trace-v1",
    "event_kind": "AUTHORIZATION_DECISION",
    "signed_at": 1781138542,
    "trace_execution_id": "exec-01JABCXYZQK8P5N9F2C7R3T4V6",
    "parent_execution_id": null,
    "operation_id": "op-payment-authorization-8842",
    "session_id": null,
    "subject": {
      "workload_id": "spiffe://example.org/agent/planner",
      "workload_instance_id": "04bbe9ef-a853-417c-a2b8-5328b62936e2",
      "delegating_org": null,
      "human_sponsor": null
    },
    "event": {
      "outcome": "ALLOW",
      "capability_id": "invoke:payment-authorization",
      "jti": "9c9f2e77-9a3e-4b62-9a2a-2f6e6e2a9f3e"
    },
    "policy": {
      "bundle_hash": "sha256:...",
      "policy_store_id": "app-policies",
      "policy_version": "1.2.3"
    },
    "runtime": {
      "pdp_id": "cedarling-001"
    }
  },
  "producer_chain": {
    "producer_id": "cedarling-fleet-1/1.0.0",
    "producer_instance_id": "cedarling-001",
    "sequence_number": 4821,
    "prev_record_hash": "sha256:..."
  },
  "signature": "base64url(Ed25519 signature over RFC 8785 JCS bytes of all fields above except 'signature')"
}
```

This is a fully agentic, sessionless example: `session_id` is explicitly `null`, `workload_id` is a SPIFFE URI, `workload_instance_id` identifies the attested Cedarling instance that made the decision, and `trace_execution_id`/`operation_id` carry the correlation instead. `trace_execution_id` is defined without any human-specific semantics — it is created when the governed execution starts (by whichever producer or workload-local execution context first observes the start of work) and is then propagated forward through:

- OAuth/OIDC token claims (so a token minted for an execution carries its `trace_execution_id`),
- Cedarling's evaluation context (so every `authorize_*` call within the execution can stamp records with the same id),
- OpenTelemetry baggage (so distributed tracing and TRACE evidence share one correlation id across service hops),
- workload-local execution context (in-process propagation for a single long-running agent), and
- child-agent delegation (a `DELEGATION_CREATED` record carries both the parent's `trace_execution_id` and the new child's `trace_execution_id`, becoming that child's `parent_execution_id`).

A human-session example — the same record shape, populated for an Auth Server authentication event — carries a non-null `session_id` and a `human_sponsor` under `subject`, but is otherwise the same schema; there is no separate wire format for the human-present case.

### Execution Hierarchy Example

A long-running agent execution that spawns a subagent produces two execution nodes, not one flat chain:

```json
{
  "trace_execution_id": "exec-01JABCXYZQK8P5N9F2C7R3T4V6",
  "parent_execution_id": null,
  "workload_id": "spiffe://example.org/agent/planner",
  "started_at": "2026-06-11T00:40:00Z",
  "operations": ["op-payment-authorization-8842", "op-refund-lookup-1190"]
}
```

```json
{
  "trace_execution_id": "exec-01JABDAAAQK8P5N9F2C7R3T4V7",
  "parent_execution_id": "exec-01JABCXYZQK8P5N9F2C7R3T4V6",
  "workload_id": "spiffe://example.org/agent/refund-worker",
  "started_at": "2026-06-11T00:41:10Z",
  "operations": ["op-refund-lookup-1190"]
}
```

The child execution (`refund-worker`) shares `operation_id` `op-refund-lookup-1190` with its parent (the same business operation spans both executions) but has its own `trace_execution_id`, its own `workload_id`, and its own record stream. A long-running agent handling many unrelated business transactions therefore produces a forest of executions rooted at the top-level agent run, each scoped to one transaction/operation, rather than one ever-growing flat chain. A human `session_id`, when present, can be attached to any node in this graph — the root execution, a child execution, or a single operation — without requiring the whole graph to be defined in advance or to share one session.

### Identity Fields (modeled separately from execution)

Identity is recorded on the record/execution, not folded into `trace_execution_id` itself, because the same execution can involve multiple identity facets simultaneously:

| Field | Description |
|---|---|
| `workload_id` | Stable agent/workload identity (e.g. SPIFFE URI), independent of any one runtime instance. |
| `workload_instance_id` | The attested runtime instance (specific process/container/TEE) that produced the record. |
| `producer_id` (signing-key identity) | Which registered key signed this specific record — may rotate independently of `workload_id`. |
| `delegating_org` | The organization on whose behalf a B2B-delegated agent is acting, when applicable. |
| `credential_id` / `jti` | The credential or token identifier that authorized the action recorded. |
| `human_sponsor` | The human owner/sponsor of the execution, when a human is accountable for a non-human workload's actions (distinct from `session_id`, which identifies a live authentication session rather than an accountable owner). |

This generalizes beyond a human-OP-session-centric identity model to support hardware-attested workload identity (per `beacon-strategy.txt`'s workload-identity and B2B-delegation use cases) without losing the ability to answer purely human-session questions when a session is present.

### Lifecycle and Checkpoint Event Kinds

`event_kind` on a TRACE record distinguishes structural lifecycle/checkpoint events from the decision/ceremony records already described:

| `event_kind` | Meaning |
|---|---|
| `EXECUTION_STARTED` | A new governed execution began. |
| `EXECUTION_CHECKPOINT` | A periodic checkpoint within a long-running execution (used for epoch rollover; see below). |
| `AUTHORIZATION_DECISION` | A Cedarling policy decision (the existing decision-log case). |
| `CAPABILITY_INVOKED` | A GovOps-tracked capability was exercised. |
| `DELEGATION_CREATED` | An execution spawned a child execution (carries both `trace_execution_id` and the child's new id). |
| `IDENTITY_ROTATED` | A producer's signing key, or a workload's attested identity, rotated mid-execution. |
| `POLICY_CHANGED` | The policy bundle/version governing the execution changed. |
| `EXECUTION_SUSPENDED` | The execution paused (e.g. awaiting human approval) without completing. |
| `EXECUTION_COMPLETED` | The execution reached a normal end. |
| `EXECUTION_ABANDONED` | The execution ended without completing normally (crash, timeout, operator termination). |

Executions roll over into a new `trace_execution_id` at a configurable **epoch boundary** — a time window, a policy-version change, a runtime restart, an identity rotation, or an explicit business boundary — rather than growing without bound. This matters because a long-running agent may never produce a clean "session end" analogous to a human logout; epoch rollover gives operators a way to bound the size of any one execution's evidence graph regardless of principal type.

### Producer Chain vs. Lock Receipt Ledger

Two independent hash-linked orderings are maintained per record, plus explicit causal links. Lock does **not** assert a single global event order across multiple independent producers — the Auth Server, the FIDO Server, and any number of concurrent Cedarling instances have no shared sequence counter and cannot be forced to agree on one.

**Producer chain** (what a producer independently observed and signed, in its own local order):

| Field | Description |
|---|---|
| `producer_id` | The signing producer's identity. |
| `producer_instance_id` | The specific instance of that producer (e.g. one Cedarling pod) maintaining this chain. |
| `sequence_number` | This instance's own monotonically increasing counter. |
| `prev_record_hash` | Hash of the previous record in this `(producer_id, producer_instance_id)` chain. |

**Lock receipt ledger** (Lock's own tamper-evident ingestion order, independent of producer ordering):

| Field | Description |
|---|---|
| `receipt_sequence` | Lock-assigned, globally monotonic within Lock's own ledger. |
| `received_at` | The timestamp Lock accepted the record. |
| `prev_receipt_hash` | Hash of the previous entry in Lock's receipt ledger (across all producers). |

**Causal links** (explicit, not inferred from either chain):

| Field | Description |
|---|---|
| `caused_by_record_id` | A single record that causally preceded this one (e.g. a decision caused by a token issuance). |
| `parent_record_ids` | A set of records that jointly caused this one, when more than one contributing record is relevant. |

### Three Timestamps

Every record carries three independently meaningful timestamps rather than one:

| Field | Meaning |
|---|---|
| `event_time` | When the underlying real-world event (the decision, the ceremony, the authentication) actually occurred. |
| `signed_at` | When the producer signed the record (may be later than `event_time` for a disconnected/batched producer). |
| `received_at` | When Lock accepted the record (may be much later than `signed_at` for a long-running or disconnected agent uploading evidence hours or days later). |

### Evidence Graph Relationships

Internally, Lock stores immutable records plus typed relationships forming a graph rather than a single chain:

| Relationship | Meaning |
|---|---|
| `record → belongs_to_execution` | Which execution a record's evidence belongs to. |
| `record → belongs_to_operation` | Which business operation/transaction a record's evidence belongs to, if any. |
| `record → caused_by_record` | Causal link to another record, possibly from a different producer. |
| `execution → parent_execution` | Links a child execution to the execution that spawned it. |
| `execution → used_identity` | Links an execution to the workload/human identities involved. |
| `execution → exercised_capability` | Links an execution to the GovOps capabilities it invoked. |
| `execution → associated_session` | Optional link to a human authentication session. |

The producer chain and the receipt ledger remain useful for tamper evidence (each is independently hash-linked and verifiable without trusting Lock or any single producer), but the investigation and retrieval model presented to operators is the **evidence graph** described above. A session chain — the ordered set of records reachable from one `session_id` — is simply one path through that graph for the human-authentication case; it is no longer the graph's organizing structure.

### Producer Key Record

```json
{
  "producer_id": "cedarling-fleet-1/1.0.0",
  "key_type": "Ed25519",
  "public_key_jwk": { "kty": "OKP", "crv": "Ed25519", "x": "...", "kid": "..." },
  "active_since": "2026-01-01T00:00:00Z",
  "contact": "security@example.com"
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system-essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Acceptance requires registered producer and valid signature

For every TRACE record `r` submitted to the Lock Server, `r` is accepted with HTTP 202 and persisted if and only if `producer_id(r)` resolves to a registered key in the Producer Key Registry **and** the Ed25519 signature over the canonical (RFC 8785) body bytes of `r` verifies against that key. Any single-bit mutation of a previously valid signed body always causes verification to fail.

**Validates: Requirements 1.5, 1.6, 3.2, 3.3, 3.4**

### Property 2: Unverified records are excluded from the evidence graph and every retrieval endpoint

For every TRACE record `r` that fails signature verification, `r` is not linked to any execution, operation, session, workload, or capability node in the evidence graph, and is not returned by any of the six retrieval endpoints (executions, records, sessions, workloads, transactions, capabilities).

**Validates: Requirements 1.6, 2.8**

### Property 3: Bulk batches are all-or-nothing

For every batch submitted via `/trace/bulk`, either all records in the batch are persisted or none are — a single invalid signature anywhere in the batch rejects the whole batch.

**Validates: Requirements 1.7**

### Property 4: Authorization precedes content processing

For every request to a `/api/v1/audit/trace/*` write or read endpoint that lacks a valid OAuth token or the required scope (`trace.write` for submission, `trace.readonly` for retrieval), the request is rejected with HTTP 401 or 403 before the TRACE Verification Service or Execution Correlation Service is invoked, regardless of what the record or query body contains.

**Validates: Requirements 1.3, 2.7**

### Property 5: Retrieval by any correlation dimension returns exactly the matching records, and absence never blocks lookup by identity

For every optional correlation dimension `d` in `{session_id, workload_id, transaction_id/operation_id, capability_id, jti}` and every value `v` of `d`, retrieving by `v` returns exactly the set of records and executions that carry `v` for dimension `d` — no more, no fewer. For every record lacking a value for `d`, the absence of `d` never prevents that record from being retrieved by `record_id` or by `trace_execution_id`.

**Validates: Requirements 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 5.3, 5.4, 5.5, 8.3**

### Property 6: Canonicalization and record identity are deterministic, and out-of-band producer identity is ignored

For every TRACE record body, recomputing the canonical (RFC 8785/JCS) bytes and the derived `record_id` from those bytes always produces the same result for the same signed content, and the `producer_id` used for key resolution is always the value in the signed body, never a value supplied only in a header or URL parameter, even when the two differ.

**Validates: Requirements 3.1, 3.6**

### Property 7: Re-verification is deterministic

For every previously accepted TRACE record, re-verifying it against its stored bytes and the producer key that was active at its `signed_at` always reproduces the same verification result that was recorded at ingestion time.

**Validates: Requirements 3.7**

### Property 8: Key selection respects `active_since` relative to signing time

For every producer with multiple registered keys, verifying a record signed at time `t` always selects the key whose `active_since` places it as the key in effect at `t`, regardless of how many other keys are registered for that producer or the order in which they were registered.

**Validates: Requirements 4.3**

### Property 9: Key rotation is recorded as a lifecycle event

For every producer key rotation, an `IDENTITY_ROTATED` lifecycle event is created in the evidence graph reflecting that rotation.

**Validates: Requirements 4.5**

### Property 10: Execution correlation is complete and independent of optional dimensions

For every verified TRACE record that carries a `trace_execution_id`, the record is attached to exactly one execution node — the one identified by that `trace_execution_id`, created on first reference if necessary. For every verified TRACE record that lacks a `trace_execution_id`, the record is rejected and not stored. This holds regardless of whether any optional dimension (`session_id`, `workload_id`, `workload_instance_id`, `operation_id`/`transaction_id`, `capability_id`, `jti`) is present — a record with none of them set is correlated exactly as completely as one with all of them set.

**Validates: Requirements 5.1, 5.2, 5.5, 6.1**

### Property 11: The execution hierarchy is an acyclic forest, correctly linked by delegation and rollover

For every set of executions and their `parent_execution_id` links, following `parent_execution_id` references from any execution never revisits that execution, so the set forms a forest rooted at executions with no parent. For every `DELEGATION_CREATED` record, the named child execution's `parent_execution_id` is set to the parent's `trace_execution_id`. For every epoch rollover, the new execution's `parent_execution_id` is set to the prior execution's `trace_execution_id`. Any attempted assignment that would introduce a cycle is rejected.

**Validates: Requirements 6.2, 6.3, 6.4, 14.2, 14.3**

### Property 12: Asserted causal edges are preserved

For every pair of records where a producer asserts a causal relationship via `caused_by_record_id` or `parent_record_ids`, that edge is stored and is retrievable alongside either record.

**Validates: Requirements 5.6**

### Property 13: Producer-chain and receipt-ledger integrity are independently verifiable

For every producer instance `(producer_id, producer_instance_id)`, the accepted records sharing that pair form a hash chain via `prev_record_hash` consistent with `sequence_number` order. Independently, Lock's own accepted records form a hash chain via `prev_receipt_hash` consistent with `receipt_sequence` order. Neither chain's ordering is required to agree with the other's, regardless of how submissions from different producers are interleaved or reordered on arrival.

**Validates: Requirements 7.1, 7.2, 7.3**

### Property 14: Storage is atomic

For every submission that is accepted, either the full signed record and all of its derived evidence-graph edges are persisted together, or neither is persisted — no interruption point leaves a record stored without its edges or edges stored without their record.

**Validates: Requirements 8.1, 8.5**

### Property 15: Idempotent replay is stable

For every accepted TRACE record, resubmitting the exact same `record_id` and signed bytes any number of times always yields the same HTTP 202 acceptance result and never creates a duplicate stored record or duplicate evidence-graph edges.

**Validates: Requirements 10.1, 10.2, 8.2**

### Property 16: Equivocating records are stored and flagged

For every pair of differing record bodies that share the same `(producer_id, producer_instance_id, sequence_number)` position, both records are accepted and stored, both are flagged as an equivocation on that producer chain, and the flag is surfaced on every retrieval endpoint that returns either record and in operator-facing logs at `WARN` level or higher.

**Validates: Requirements 11.1, 11.2**

### Property 17: Coverage gaps are flagged, never silently dropped or closed

For every accepted record whose `sequence_number` does not immediately follow the last accepted `sequence_number` on its `(producer_id, producer_instance_id)` chain, the gap is flagged on that chain, the record is still stored and linked into the evidence graph, and the flag persists across subsequent unrelated submissions until the missing sequence numbers actually arrive.

**Validates: Requirements 12.1, 12.2**

### Property 18: Late arrival is flagged but never causes rejection on that basis alone

For every accepted record whose `received_at` exceeds the configured lateness threshold relative to its `event_time`/`signed_at`, the record is marked late and still accepted with HTTP 202, regardless of how large the lateness duration is.

**Validates: Requirements 13.1, 13.2**

### Property 19: Producer identity separation from transport authorization

For every record submitted with a valid OAuth token but a signature that does not match the record's declared `producer_id`, or that otherwise fails verification, the record is rejected regardless of the OAuth token's validity.

**Validates: Requirements 9.2**

## Error Handling

### Unknown or untrusted producer

**Condition**: `producer_id` in the record body has no corresponding entry in the Producer Key Registry.
**Response**: `400 Bad Request` with `LockApiError` describing the unresolvable producer; record is not stored.
**Recovery**: Operator registers the producer's key (via the same distribution mechanism as trusted OAuth issuers) and the producer resubmits.

### Signature verification failure

**Condition**: Recomputed canonical bytes do not validate against the registered key's signature.
**Response**: `400 Bad Request`, or — per configuration — the record is quarantined (stored in an unverified holding area, not linked into the evidence graph, pending manual review) rather than discarded outright; either way it is never treated as accepted. Event is logged at `WARN`/`ERROR` in the existing JWT/config-style status log so repeated failures are visible to operators (mirrors the existing `lock_server_jwt_status.log` pattern).
**Recovery**: Investigate whether the producer's signing key rotated without the registry being updated, or whether the record was tampered with in transit.

### Missing required correlation identity

**Condition**: A verified record carries no `trace_execution_id` at all (every record must belong to some execution; unlike `session_id`, `trace_execution_id` is not optional).
**Response**: `400 Bad Request` — the record is not stored, since it cannot be placed in the evidence graph.
**Recovery**: Producer-side defect in execution-context propagation; the producer should attach the execution's `trace_execution_id` (from token claims, Cedarling context, OTel baggage, or workload-local context) before resubmitting.

### Idempotent replay

**Condition**: A record arrives whose `record_id` and signed bytes exactly match a record already accepted.
**Response**: `202 Accepted`, returning the original acceptance result. This is treated as a successful idempotent replay, **not** an error — a well-behaved producer retrying after a timeout should not receive a failure.
**Recovery**: None needed; no duplicate is stored and no additional evidence-graph edges are created.

### Equivocation

**Condition**: A record arrives whose `(producer_id, producer_instance_id, sequence_number)` matches an already-accepted record, but whose content differs (the same producer instance appears to have signed two different records at the same position in its own chain).
**Response**: `202 Accepted` for the new record (it is independently verified and stored), but both records are flagged as an **equivocation** on that producer chain, and the flag is surfaced on retrieval and in operator-facing logs at `WARN` or higher.
**Recovery**: Operator investigates whether the producer instance was compromised, forked, or misconfigured (e.g. two processes sharing one signing key and one sequence counter).

### Coverage gap

**Condition**: A newly accepted record's `sequence_number` for its `(producer_id, producer_instance_id)` chain does not immediately follow the last accepted `sequence_number` for that same chain (a gap, not a duplicate).
**Response**: `202 Accepted` — the record is stored and linked into the evidence graph normally, but the gap is flagged as a **possible coverage gap** on that producer chain rather than being silently ignored or hard-rejected.
**Recovery**: Operator/investigator reviews flagged chains; a genuine gap may indicate a producer outage, a dropped submission, or evidence still in flight from a disconnected agent that has not yet uploaded (see Late arrival, below) — the gap may close itself once the missing record eventually arrives.

### Late arrival

**Condition**: A record's `received_at` is substantially later than its `event_time`/`signed_at`, beyond what recent submissions from the same producer would suggest — but the record is otherwise valid.
**Response**: `202 Accepted`. The record is accepted and marked `late` according to a **configurable lateness policy** (not a hard staleness rejection), because long-running or intermittently-connected agents may legitimately upload evidence hours or days after the fact.
**Recovery**: None required for acceptance; operators may configure alerting thresholds on lateness for operational visibility without that threshold ever causing a rejection.

### Storage failure

**Condition**: The underlying audit storage backend (file/RDBMS) is unavailable.
**Response**: `500 Internal Server Error`; the record is not acknowledged, so a well-behaved producer retries (and, per Idempotent replay above, a retry after a transient storage failure is always safe).
**Recovery**: Standard operational recovery of the storage backend; no partial-write state should be observable (a record is either fully stored with its evidence-graph edges or not stored at all).

## Testing Strategy

### Unit Testing Approach
- TRACE Verification Service: valid signature accepted; tampered body rejected; unknown producer rejected; wrong-key-for-producer rejected; ASCII and non-ASCII body canonicalization parity (the TRACE standard's own history includes a canonicalization defect class worth guarding against explicitly); `record_id` computation is deterministic given the same signed bytes.
- Execution Correlation Service: correct execution-node creation and record attachment via `trace_execution_id`; correct parent/child linkage via `parent_execution_id` with cycle rejection; correct indexing of optional dimensions (`session_id`, `workload_id`, `operation_id`/`transaction_id`, `capability_id`, `jti`) without requiring any of them; correct idempotent-replay detection; correct equivocation flagging; correct coverage-gap flagging; correct lateness flagging under a configurable policy.

### Property-Based Testing Approach
- Generate randomized valid TRACE record bodies (varying producer type, optional-field presence including all-absent, Unicode content) and assert: sign-then-verify round-trips always succeed; any single-bit mutation of the signed body always fails verification; batches with exactly one mutated record are always rejected in full; resubmitting an accepted record's exact bytes is always accepted as an idempotent replay and never duplicates storage.
- Generate randomized execution hierarchies (random `parent_execution_id` graphs, including attempts to introduce a cycle) and assert: valid forests are always accepted; any attempted cycle is always rejected; a record's `trace_execution_id` always resolves to exactly one execution node.
- Generate randomized producer-chain submission orders (including reordering, duplication, and induced gaps across multiple simulated producer instances) and assert: each producer's own hash chain is always internally consistent for accepted entries; Lock's receipt ledger is always internally consistent independent of producer order; gaps are always flagged, never silently dropped or silently closed; equivocating records are always flagged, never silently overwritten.

**Property Test Library**: Suggested `jqwik` or plain JUnit-based generators for the Java codebase (matching the existing `lock-server` test stack, e.g. `CedarlingProtectionServiceTest`, `AuditServiceTest`).

### Integration Testing Approach
- End-to-end test per producer type: a simulated Cedarling instance, a simulated Auth Server, and a simulated FIDO server each submit signed TRACE records under a shared `trace_execution_id` (with only the Auth Server and FIDO Server records additionally carrying a shared `session_id`), and the test asserts `GET /api/v1/audit/trace/executions/{trace_execution_id}` returns all three, correctly linked, and that `GET /api/v1/audit/trace/sessions/{session_id}` returns the subset that actually carries that session.
- Delegation test: a simulated agent execution emits a `DELEGATION_CREATED` record and a child execution submits records under the resulting `trace_execution_id`; the test asserts the parent execution's retrieval includes the child as a linked execution.
- Sessionless workload test: a simulated Cedarling-only execution (no Auth Server or FIDO Server involvement, `session_id` absent throughout) submits a full record stream; the test asserts full retrieval via `trace_execution_id`, `workload_id`, and `capability_id` with no degradation relative to a session-bearing execution.
- OAuth-scope enforcement test: submissions without `trace.write` scope, and retrievals without `trace.readonly` scope, are rejected by the existing authorization filter before ever reaching the Verification Service or Execution Correlation Service.

## Security Considerations

- **Two independent trust boundaries**: OAuth token validation (transport-level: is this an authorized *client*?) and TRACE signature verification (content-level: is this record genuinely from the claimed *producer*?) are enforced separately, matching the TRACE standard's own separation of concerns. Neither substitutes for the other — a validly-authenticated OAuth client could still submit a record signed by (or forged as) a different producer, which is exactly what signature verification catches.
- **Producer key compromise**: key rotation must be supported without a service restart, since a compromised Cedarling, Auth Server, or FIDO Server producer key needs to be revocable quickly; the Producer Key Registry's `active_since` mechanism combined with an explicit revocation list (not yet detailed at this design level) should be addressed during detailed design. A rotation is itself recorded as an `IDENTITY_ROTATED` lifecycle event so investigators can see exactly when a producer's signing identity changed relative to the executions it was attesting.
- **Evidence-graph traversal as a sensitive operation**: the ability to reconstruct the full evidence graph for a `trace_execution_id`, a `session_id`, or a `workload_id` is itself sensitive — it aggregates identity, authorization-decision, and (when present) human-authentication evidence for a real principal. The `trace.readonly` scope should be tightly restricted for all of the retrieval endpoints (executions, records, sessions, workloads, transactions, capabilities), separately from `trace.write`, and this restriction is not limited to the session-retrieval case the way it was in the earlier session-centric draft.
- **Workload identity and B2B delegation**: because `workload_id`/`workload_instance_id` generalize identity beyond a human-OP-session model, the design must not assume every principal has an Auth Server session to anchor to; hardware-attested workload identity (SPIFFE/SVID-style, per `beacon-strategy.txt`) and delegated B2B agent identity are first-class inputs to the Execution Correlation Service, not a fallback path.
- **Non-repudiation vs. completeness**: per the TRACE standard's own stated limitation, a verified signature proves a record existed in that form at that time — it does not prove every relevant event was captured, nor that an authorized action's effects matched what was authorized. This design should not be presented as a compliance certification on its own.
- **Idempotency as a security property, not just a convenience**: accepting an exact-byte replay of an already-accepted record as an idempotent success (rather than an error) is deliberate — it removes the incentive for a producer to avoid retrying on timeout, which would otherwise risk silent evidence loss. Equivocation detection (same producer sequence position, different content) is the control that actually matters for detecting a compromised or misbehaving producer instance; a plain staleness/replay rejection on timestamps alone would not catch it.

## Dependencies

- **Existing Lock Server audit subsystem**: `AuditRestWebService`, `AuditService`, `AuditForwarderService`, and the file/RDBMS audit storage backends are extended, not replaced.
- **Existing OAuth/Cedarling protection layer**: `AuthorizationProcessingFilter`, `CedarlingAuthorizationProcessingFilter`, and the embedded `CedarlingProtectionService` continue to gate all new endpoints; new scopes (`lock/trace.write`, `lock/trace.readonly`) are added alongside the existing `log.write`/`health.write`/`telemetry.write` scopes.
- **Cryptographic primitives**: Ed25519 signing/verification and RFC 8785 (JCS) canonicalization, matching the TRACE standard's reference implementation (`trace-verify`) exactly, so records verified independently against the public TRACE tooling and records verified by Lock Server agree.
- **`trace_execution_id` propagation**: requires coordinated support across producers and the surrounding platform — OAuth/OIDC token claims, Cedarling's evaluation context, OpenTelemetry baggage propagation, and workload-local execution context — so that one execution's `trace_execution_id` survives every hop (including delegation to a child execution) rather than being reconstructed after the fact from timestamps or session heuristics.
- **Workload identity infrastructure**: `workload_id`/`workload_instance_id` are most directly populated from SPIFFE/SVID-style hardware-attested identity where available (per `beacon-strategy.txt` and the existing `spiffe_id` fields already present in Cedarling's context and the Jans Auth Server's SPIFFE-based client authentication), but the schema does not require SPIFFE specifically — any stable workload identifier and any attested-instance identifier satisfy the model.
- **Jans Auth Server**: must be extended to act as a TRACE producer (new responsibility — no such capability exists in the reviewed documentation today), to expose the session identifier it already maintains (`session_id`/`sid`) as an optional field, and to propagate or mint `trace_execution_id` for the authentication flow it is participating in, most plausibly via an interception script or new core hook.
- **Jans FIDO Server**: must be extended to act as a TRACE producer at ceremony resolution (`SUCCESS`/`FAILURE`/`ABANDONED`), reusing the `session_id` it already captures for its existing passkey telemetry, and carrying the `trace_execution_id` of the execution the ceremony is part of.
- **Cedarling**: already has a `lock` log-forwarding channel and already produces structured Decision logs, and already carries `spiffe_id` in its evaluation context; this design assumes that channel is extended to emit TRACE-formatted, signed records — including `trace_execution_id`, `capability_id`, and producer-chain fields — in addition to (or instead of) its current unsigned Decision log format when a Lock Server target is configured for TRACE ingestion.
