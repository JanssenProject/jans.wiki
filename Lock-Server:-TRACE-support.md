# Design Document: lock-server-trace-records

## Overview

This design adds a **TRACE record ingestion capability** to the Janssen Lock Server. TRACE (per the `agentrust-io` TRACE standard reflected in `trace-standard.txt`) is a signed "Trust Record" that captures a tamper-evident snapshot of policy, runtime, and authorization context at a point in time. Today, Lock Server already collects unsigned audit data (`HealthEntry`, `LogEntry`, `TelemetryEntry`) from Cedarling PDP instances over OAuth-protected REST/gRPC endpoints (`/api/v1/audit/*`). This design extends that same audit-collection subsystem with a new record kind — the TRACE record — produced by three distinct sources: remote **Cedarling** instances (policy decisions), the **Jans Auth Server** (human authentication events), and the **Jans FIDO Server** (WebAuthn registration/authentication ceremonies).

The new capability has three responsibilities: (1) accept TRACE records pushed from all three producer types, (2) cryptographically verify each record's Ed25519 signature against a registered producer key before it is trusted, and (3) bind every accepted record to a `session_id` so that a chain of evidence can be reconstructed for a single human authentication session across the Auth Server, the FIDO server, and every Cedarling decision made under that session. The design deliberately reuses Lock Server's existing OAuth-scope-per-endpoint model, its embedded-Cedarling authorization pattern for protecting new endpoints, and its existing audit storage abstraction (file / RDBMS / pluggable) rather than introducing a parallel subsystem.

TRACE records remain evidence of what a signed claim asserted at a point in time — accepting and chaining a record does not, by itself, certify that the underlying human authentication or policy decision was correct; it certifies that the record was produced by a trusted key, has not been altered since signing, and occupies a verifiable position in its session's chain.

## Architecture

### System Context

```mermaid
graph TB
    subgraph "Human Authentication Producers"
        AS[Jans Auth Server<br/>OP / session_id owner]
        FIDO[Jans FIDO Server<br/>WebAuthn ceremonies]
    end

    subgraph "Policy Decision Producers"
        CL1[Cedarling Instance 1]
        CL2[Cedarling Instance 2]
        CLN[Cedarling Instance N]
    end

    subgraph "Lock Server"
        EP[TRACE Ingestion Endpoint<br/>/api/v1/audit/trace]
        AUTHZ[OAuth + Embedded Cedarling<br/>Authorization Filter]
        VERIFY[TRACE Verification Service]
        PKREG[Producer Key Registry]
        BIND[Session Binding Service]
        STORE[(TRACE Store)]
    end

    AS -- "signed TRACE record\n(session_id, acr, amr)" --> EP
    FIDO -- "signed TRACE record\n(session_id, ceremony outcome)" --> EP
    CL1 -- "signed TRACE record\n(decision + policy context)" --> EP
    CL2 --> EP
    CLN --> EP

    EP --> AUTHZ
    AUTHZ --> VERIFY
    VERIFY --> PKREG
    VERIFY -->|signature valid| BIND
    BIND --> STORE
    VERIFY -.->|signature invalid, rejected 400| EP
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
        C2[Decision + policy/runtime context\nassembled into TRACE record]
        C3[Signs record with Cedarling producer key]
        C1 --> C2 --> C3
    end

    A3 -->|"HTTPS POST, OAuth token"| LS[Lock Server TRACE endpoint]
    F3 -->|"HTTPS POST, OAuth token"| LS
    C3 -->|"HTTPS POST, OAuth token (existing lock log-forwarding channel)"| LS
```

Each producer signs independently with its own Ed25519 key, registered ahead of time with Lock Server (mirroring the TRACE standard's producer-key registration model). No producer needs to trust another producer's key; Lock Server is the single party that verifies all three.

## Components and Interfaces

### Component 1: TRACE Ingestion Endpoint

**Purpose**: Accepts TRACE records over HTTPS, following the same shape as the existing `AuditRestWebService` endpoints (`/api/v1/audit/health`, `/log`, `/telemetry`, each with a `/bulk` variant).

**New REST surface** (added to `lock-server.yaml` / `AuditRestWebService`):

| Endpoint | Purpose | OAuth Scope |
|---|---|---|
| `POST /api/v1/audit/trace` | Submit a single signed TRACE record | `https://jans.io/oauth/lock/trace.write` |
| `POST /api/v1/audit/trace/bulk` | Submit a batch of signed TRACE records (one producer per batch) | `https://jans.io/oauth/lock/trace.write` |
| `GET /api/v1/audit/trace/session/{session_id}` | Retrieve the ordered TRACE chain for a session, for audit/investigation | `https://jans.io/oauth/lock/trace.readonly` |

**Responsibilities**:
- Accept the raw signed TRACE record body (JSON) without altering bytes prior to verification — the canonical body bytes are what was signed, so the endpoint must preserve the exact serialization until `TRACE Verification Service` has read it.
- Delegate producer authentication to the existing OAuth + embedded-Cedarling `AuthorizationProcessingFilter` / `CedarlingAuthorizationProcessingFilter` (transport-level identity of the *submitting client*), which is separate from and in addition to the TRACE record's own producer signature (content-level identity of the *record's producer*).
- Return `202 Accepted` for records that pass verification and binding, `400 Bad Request` with a `LockApiError` for malformed or unverifiable records, `401`/`403` for OAuth failures per existing convention.

### Component 2: TRACE Verification Service

**Purpose**: Cryptographically verifies each inbound TRACE record before it is trusted or stored, following the TRACE standard's signing scheme.

**Responsibilities**:
- Resolve the record's `producer_id` (from the signed body, never from an out-of-band header — the standard's rule that "a producer id supplied out of band is an unsigned assertion about who signed" applies here unchanged).
- Look up the producer's registered Ed25519 public key in the **Producer Key Registry**.
- Recompute the canonical body bytes (RFC 8785 / JCS over all fields except `signature`) and verify the Ed25519 signature.
- Reject (do not store) any record whose producer is unknown, whose signature fails, or whose `producer_id` does not match the required `name/semver` pattern.
- Reject a batch (via `/trace/bulk`) in its entirety if any single record's signature fails — matching the TRACE registry pipeline's all-or-nothing batch behavior.

### Component 3: Producer Key Registry

**Purpose**: Holds the set of Ed25519 public keys Lock Server trusts as TRACE producers — one entry per Cedarling instance/fleet, one for the Jans Auth Server, and one for the Jans FIDO Server (a given deployment may register multiple keys per producer type, e.g. one per Cedarling fleet or per Auth Server node).

**Responsibilities**:
- Store `producer_id`, `key_type` (`Ed25519`), `public_key_jwk`, `active_since`, and `contact`, mirroring the TRACE standard's `producer-key.schema.json`.
- Support key rotation: multiple active keys per logical producer, with `active_since` used to disambiguate which key should have been in effect when a record's `iat`/`timestamp` was signed.
- Reuse Lock Server's existing policy-store-adjacent trust configuration pattern (`trusted-issuers/`) as the deployment mechanism — producer keys are distributed the same way trusted OAuth issuers are today, so no new distribution channel is required.

### Component 4: Session Binding Service

**Purpose**: Correlates verified TRACE records from all three producer types into a single ordered chain per human authentication session, using `session_id` as the join key.

**Responsibilities**:
- Extract `session_id` from each verified record. Jans Auth Server and Jans FIDO Server records carry `session_id` directly (the Auth Server's OP session identifier — the same value already surfaced as the `session_id` cookie, the `sid` ID Token claim, and the FIDO2 `sessionId` metrics field). Cedarling records carry `session_id` when the authorization request being decided was made in the context of an authenticated human session (propagated into Cedarling's evaluation context from the access token or from a pushed context attribute); Cedarling records with no associated human session are stored but are not attached to a session chain.
- Maintain, per `session_id`, an append-only ordered sequence of TRACE record references, analogous to the TRACE sample's `gateway.sequence_number` / `gateway.prev_claim_hash` pattern: each newly bound record stores a hash reference to the previous record in that session's chain, so the chain itself becomes tamper-evident independent of the individual record signatures.
- Detect and flag (but not silently drop) out-of-order or duplicate `sequence_number` values for a session, since these indicate either a replayed submission or a gap in producer coverage.

### Component 5: TRACE Store

**Purpose**: Persists verified, session-bound TRACE records.

**Responsibilities**:
- Reuse Lock Server's existing pluggable audit storage abstraction (file-based and RDBMS options already exist for `AuditService`); TRACE records are a new record kind within that same abstraction rather than a new storage engine.
- Persist the full signed record (so a verifier can be re-run later without contacting the original producer) plus the derived session-chain linkage metadata.
- Support retrieval by `session_id` (chain reconstruction) and by `producer_id` (producer-scoped audit).

## Data Models

### TRACE Record (as received from any producer)

Shape follows the TRACE standard's Trust Record structure, generalized across the three producer types:

```json
{
  "producer": "jans-auth-server/1.0.0",
  "trace": {
    "eat_profile": "tag:jans.io,2026:trace-v1",
    "iat": 1781138542,
    "session_id": "de510ab6-b06c-4393-86d8-12a7c501aafe",
    "subject": "jans-auth://issuer.example.com/session/de510ab6-b06c-4393-86d8-12a7c501aafe",
    "producer_type": "auth-server | fido-server | cedarling",
    "event": {
      "kind": "authentication | ceremony | decision",
      "outcome": "SUCCESS | FAILURE | ABANDONED | ALLOW | DENY",
      "acr": "basic",
      "amr": ["fido2"]
    },
    "policy": {
      "bundle_hash": "sha256:...",
      "policystore_id": "app-policies",
      "policystore_version": "1.2.3"
    },
    "runtime": {
      "pdp_id": "cedarling-001",
      "node_id": "04bbe9ef-a853-417c-a2b8-5328b62936e2"
    }
  },
  "gateway": {
    "sequence_number": 2,
    "prev_claim_hash": "sha256:...",
    "attestation_generated_at": "2026-06-11T00:41:41.751625+00:00"
  },
  "signature": "base64url(Ed25519 signature over RFC 8785 JCS bytes of all fields above except 'signature')"
}
```

**Field notes**:
- `producer_type` and `event.kind` distinguish the three sources without requiring three separate wire formats.
- `session_id` is mandatory for `auth-server` and `fido-server` producers, and optional-but-recommended for `cedarling` producers (present whenever the authorization decision occurred in a human-session context).
- `signature` is computed exactly as in the TRACE standard: RFC 8785 (JCS) canonical bytes of the body, Ed25519, base64url without padding.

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

### Session Chain Entry (internal, derived)

| Field | Description |
|---|---|
| `session_id` | Join key; the Jans Auth Server OP session identifier. |
| `sequence_number` | Position within this session's chain, per producer-reported ordering. |
| `record_ref` | Reference/pointer to the stored TRACE record. |
| `producer_id` | Which producer contributed this entry. |
| `prev_hash` | Hash of the previous chain entry for this session (chain integrity, independent of the record's own signature). |
| `verified_at` | Timestamp the Verification Service accepted the record. |

## Correctness Properties

### Property 1: Acceptance requires registered producer and valid signature

For every TRACE record `r` accepted by the Lock Server, `r` is persisted only if `producer_id(r)` resolves to a registered key **and** the Ed25519 signature over the canonical (RFC 8785) body bytes of `r` verifies against that key.

**Validates: Requirements 2.2, 2.3, 2.4**

### Property 2: Rejected records are excluded from session chains

For every TRACE record `r` rejected by verification, `r` is not added to any session chain and is not returned by session-chain retrieval.

**Validates: Requirements 1.6, 4.6**

### Property 3: Bulk batches are all-or-nothing

For every batch submitted via `/trace/bulk`, either all records in the batch are persisted or none are — a single invalid signature in a batch rejects the whole batch.

**Validates: Requirements 1.7**

### Property 4: Session chain ordering and hash-linkage integrity

For every session `s` with two or more bound records, the records are retrievable in an order consistent with their `sequence_number`, and each non-initial entry's `prev_hash` matches the hash of the entry immediately preceding it in that order.

**Validates: Requirements 4.6, 4.7**

### Property 5: Session-scoped records map to exactly one chain

For every TRACE record `r` carrying a `session_id`, `r` appears in exactly one session's chain (the one identified by that `session_id`); Cedarling records with no `session_id` never appear in any session chain.

**Validates: Requirements 4.3, 4.4**

### Property 6: Re-verification is stable and storage-preserving

Re-verifying any previously accepted record `r` against the stored bytes and the (possibly rotated) producer key set active at `r`'s `iat` always reproduces the same verification result Lock Server recorded at ingestion time — storage does not alter the bytes that were signed.

**Validates: Requirements 2.6**

## Error Handling

### Unknown or untrusted producer

**Condition**: `producer_id` in the record body has no corresponding entry in the Producer Key Registry.
**Response**: `400 Bad Request` with `LockApiError` describing the unresolvable producer; record is not stored.
**Recovery**: Operator registers the producer's key (via the same distribution mechanism as trusted OAuth issuers) and the producer resubmits.

### Signature verification failure

**Condition**: Recomputed canonical bytes do not validate against the registered key's signature.
**Response**: `400 Bad Request`; record is not stored; event is logged at `WARN`/`ERROR` in the existing JWT/config-style status log so repeated failures are visible to operators (mirrors the existing `lock_server_jwt_status.log` pattern).
**Recovery**: Investigate whether the producer's signing key rotated without the registry being updated, or whether the record was tampered with in transit.

### Missing or malformed `session_id` on a human-session producer

**Condition**: An `auth-server` or `fido-server` record omits `session_id`.
**Response**: `400 Bad Request` — these producer types are required to bind to a session.
**Recovery**: Producer-side defect; the record is not retried automatically since resubmission would still lack the required field.

### Out-of-order or duplicate `sequence_number` within a session

**Condition**: A newly verified record's `sequence_number` for a `session_id` does not immediately follow the last bound entry.
**Response**: Record is still persisted (it passed cryptographic verification) but is flagged as `out-of-order` in the session chain rather than silently inserted as if contiguous; retrieval surfaces the flag.
**Recovery**: Operator/investigator reviews flagged sessions; a genuine gap may indicate a producer outage or a replayed/duplicated submission.

### Storage failure

**Condition**: The underlying audit storage backend (file/RDBMS) is unavailable.
**Response**: `500 Internal Server Error`; the record is not acknowledged, so a well-behaved producer retries.
**Recovery**: Standard operational recovery of the storage backend; no partial-write state should be observable (a record is either fully stored with its chain linkage or not stored at all).

## Testing Strategy

### Unit Testing Approach
- TRACE Verification Service: valid signature accepted; tampered body rejected; unknown producer rejected; wrong-key-for-producer rejected; ASCII and non-ASCII body canonicalization parity (the TRACE standard's own history includes a canonicalization defect class worth guarding against explicitly).
- Session Binding Service: correct chain construction for in-order records; correct flagging of out-of-order/duplicate `sequence_number`; correct exclusion of session-less Cedarling records from any chain.

### Property-Based Testing Approach
- Generate randomized valid TRACE record bodies (varying producer type, field presence, Unicode content) and assert: sign-then-verify round-trips always succeed; any single-bit mutation of the signed body always fails verification; batches with exactly one mutated record are always rejected in full.
- Generate randomized session submission orders (including reordering and duplication) and assert the resulting chain's `prev_hash` linkage is always internally consistent for whichever records were accepted, and that out-of-order entries are always flagged, never silently reordered into false contiguity.

**Property Test Library**: Suggested `jqwik` or plain JUnit-based generators for the Java codebase (matching the existing `lock-server` test stack, e.g. `CedarlingProtectionServiceTest`, `AuditServiceTest`).

### Integration Testing Approach
- End-to-end test per producer type: a simulated Cedarling instance, a simulated Auth Server, and a simulated FIDO server each submit signed TRACE records for a shared `session_id`, and the test asserts the Lock Server's session-chain retrieval endpoint returns all three in a consistent, correctly ordered chain.
- OAuth-scope enforcement test: submissions without `trace.write` scope are rejected by the existing authorization filter before ever reaching the Verification Service.

## Security Considerations

- **Two independent trust boundaries**: OAuth token validation (transport-level: is this an authorized *client*?) and TRACE signature verification (content-level: is this record genuinely from the claimed *producer*?) are enforced separately, matching the TRACE standard's own separation of concerns. Neither substitutes for the other — a validly-authenticated OAuth client could still submit a record signed by (or forged as) a different producer, which is exactly what signature verification catches.
- **Producer key compromise**: key rotation must be supported without a service restart, since a compromised Cedarling, Auth Server, or FIDO Server producer key needs to be revocable quickly; the Producer Key Registry's `active_since` mechanism combined with an explicit revocation list (not yet detailed at this design level) should be addressed during detailed design.
- **Session correlation as a sensitive operation**: the ability to reconstruct a full cross-system chain for a `session_id` is itself sensitive (it aggregates authentication, ceremony, and authorization decision evidence for a real person); the `trace.readonly` scope for chain retrieval should be tightly restricted, separately from `trace.write`.
- **Non-repudiation vs. completeness**: per the TRACE standard's own stated limitation, a verified signature proves a record existed in that form at that time — it does not prove every relevant event was captured, nor that an authorized action's effects matched what was authorized. This design should not be presented as a compliance certification on its own.
- **Replay of old TRACE records**: because Cedarling already supports periodic push of decision logs to Lock Server, the ingestion endpoint should reject records whose `iat`/`timestamp` is implausibly old relative to server receipt time, in addition to sequence-number-based replay detection within a session.

## Dependencies

- **Existing Lock Server audit subsystem**: `AuditRestWebService`, `AuditService`, `AuditForwarderService`, and the file/RDBMS audit storage backends are extended, not replaced.
- **Existing OAuth/Cedarling protection layer**: `AuthorizationProcessingFilter`, `CedarlingAuthorizationProcessingFilter`, and the embedded `CedarlingProtectionService` continue to gate all new endpoints; new scopes (`lock/trace.write`, `lock/trace.readonly`) are added alongside the existing `log.write`/`health.write`/`telemetry.write` scopes.
- **Cryptographic primitives**: Ed25519 signing/verification and RFC 8785 (JCS) canonicalization, matching the TRACE standard's reference implementation (`trace-verify`) exactly, so records verified independently against the public TRACE tooling and records verified by Lock Server agree.
- **Jans Auth Server**: must be extended to act as a TRACE producer (new responsibility — no such capability exists in the reviewed documentation today) and to expose the session identifier it already maintains (`session_id`/`sid`) to the new TRACE-emitting logic, most plausibly via an interception script or new core hook.
- **Jans FIDO Server**: must be extended to act as a TRACE producer at ceremony resolution (`SUCCESS`/`FAILURE`/`ABANDONED`), reusing the `session_id` it already captures for its existing passkey telemetry.
- **Cedarling**: already has a `lock` log-forwarding channel and already produces structured Decision logs; this design assumes that channel is extended to emit TRACE-formatted, signed records in addition to (or instead of) its current unsigned Decision log format when a Lock Server target is configured for TRACE ingestion.
