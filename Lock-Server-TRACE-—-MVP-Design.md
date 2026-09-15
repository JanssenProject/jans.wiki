# Lock Server TRACE — MVP Design

## 1. Purpose

This document defines the smallest useful implementation of TRACE evidence support in Janssen Lock Server. It is an implementation profile of the full TRACE design, not a replacement for it.

The MVP answers four practical questions about a governed agent action:

1. What capability was authorized?
2. What enforcement point attempted or performed the invocation?
3. What did each evidence producer sign?
4. Which records belong to the same governed execution?

The MVP provides attributable, tamper-evident records and basic correlation. It does **not** claim that an execution's evidence is complete, that a producer reported every event, or that a recorded action caused a claimed real-world effect.

## 2. MVP outcome

At the end of Phase 1, Lock Server can:

- accept a signed TRACE record from an authenticated producer;
- derive the record's evidence-domain partition from the submitting OAuth client;
- verify the producer identity, key, signature, and required schema;
- preserve the producer-signed assertion without modification;
- detect replay, record-ID conflict, producer-chain gaps, and equivocation;
- assign a Lock receipt sequence and append the record to Lock's receipt chain;
- correlate records by governed execution, capability, producer, and token reference; and
- retrieve either one record or the direct records for one execution.

This is sufficient to demonstrate the core evidence path:

`authorization decision → capability invocation → optional runtime effect`

The authorization decision and capability invocation should come from different control points. Cedarling records what was authorized. The PEP, agent gateway, or tool gateway that mediates the action records `CAPABILITY_INVOKED`. An agent's own statement that it invoked a capability is not equivalent to enforcement-point evidence.

## 3. Scope

### Required in the MVP

- OAuth-protected single-record ingestion.
- Per-evidence-domain producer-key registration.
- Ed25519 signatures selected by signed `kid`.
- RFC 8785 JSON Canonicalization Scheme (JCS).
- Immutable storage of accepted producer assertions.
- Lock-derived verification and ingestion metadata.
- Execution correlation using `(evidence_domain_id, execution_authority, trace_execution_id)`.
- Record identity using `(evidence_domain_id, producer_id, record_id)`.
- Producer-local sequence and predecessor-hash checking.
- A Lock receipt hash chain.
- Multiple token references per record, identified by issuer plus `jti`, or by fingerprint when `jti` is absent.
- Retrieval by record and execution.
- Coverage-gap, chain-link-failure, equivocation, and late-arrival flagging (accept-and-flag, never silent).
- Structured errors and idempotent replay.

### Explicitly deferred

The MVP does not implement:

- settlement assessments or Lock-signed settlement receipts;
- execution completeness or assurance profiles;
- lineage checkpoints or claims of complete producer history;
- delegation non-expansion analysis;
- authorization-transition reconstruction;
- user-intent and approval records;
- operation-binding commitments;
- token-claim enrichment or current-state resolution;
- RATS-based attestation assessment or trust tiers;
- cross-domain correlation or import;
- privacy-preserving trust-boundary profiles;
- signed receipt checkpoints or external transparency anchoring;
- Evidence Packet export;
- bulk ingestion; or
- graph traversal beyond direct execution membership.

These features can be added later without changing accepted MVP assertions. Lock-derived assessments and export artifacts must remain separate from the immutable producer assertion.

## 4. Trust boundaries

### 4.1 Evidence domain

`evidence_domain_id` is an opaque Lock-local isolation identifier. Lock derives it from the authenticated OAuth client and the client's configured domain binding.

Lock MUST NOT take `evidence_domain_id` from the submitted assertion. If the body contains that field, Lock MUST ignore it and flag or reject the request according to configuration.

Every key lookup, record lookup, execution lookup, index, chain, and receipt is restricted to the authenticated evidence domain. A producer key registered in one evidence domain grants no access in another. A producer serving multiple domains must be registered separately in each domain.

A single-domain deployment may configure one implicit domain, but it must retain the same internal partition and derivation rule.

### 4.2 Transport authorization and record authorship

OAuth answers whether the submitting client may call the endpoint. The producer signature answers who authored the record. These are separate checks.

Lock MUST authorize the request before processing the record body. It MUST then verify the signed `producer_id` against a key registered in the derived evidence domain. The OAuth client and record producer may differ only where Lock configuration explicitly permits forwarding on behalf of that producer.

## 5. Minimal architecture

The MVP has five logical components:

| Component | Responsibility |
|---|---|
| TRACE API | Authenticate, authorize, derive `evidence_domain_id`, and parse requests. |
| Verification service | Validate schema, resolve `(evidence_domain_id, producer_id, kid)`, canonicalize, and verify the signature. |
| Producer key registry | Store trusted Ed25519 public keys and validity/revocation metadata per evidence domain. |
| Correlation service | Validate producer-chain position and create direct execution, capability, producer, and token indexes. |
| TRACE store | Atomically persist the assertion, verification metadata, ingestion metadata, and receipt-chain entry. |

Processing order is fixed:

1. Authenticate and authorize the OAuth client.
2. Derive `evidence_domain_id`.
3. Validate the JSON structure and limits.
4. Resolve the signed producer and `kid` within that domain.
5. Verify the Ed25519 signature over the JCS form of every assertion field except `signature`.
6. Compute `content_digest` over the JCS form of the complete assertion, including `signature`.
7. Apply idempotency, conflict, chain-gap, and equivocation checks.
8. Atomically store the record and append its Lock receipt entry.
9. Return the acceptance result.

Unverified records MUST NOT enter the normal TRACE store or any retrieval index. An implementation may place them in a separately access-controlled quarantine.

## 6. Producer key registration

Each key is identified by:

`(evidence_domain_id, producer_id, kid)`

The minimum key record is:

```json
{
  "producer_id": "cedarling-fleet-1/1.0.0",
  "kid": "cedarling-fleet-1-2026-01",
  "public_key_jwk": {
    "kty": "OKP",
    "crv": "Ed25519",
    "x": "..."
  },
  "valid_from": "2026-01-01T00:00:00Z",
  "valid_until": null,
  "revoked_at": null
}
```

The assertion MUST carry `kid` inside the signed scope. Lock selects the key by `kid`; it must not guess the key from the record timestamp. Key rotation may leave old keys available for historical verification. Revoking a key later must not rewrite a verification result recorded before the revocation.

## 7. Minimal TRACE assertion

The following is the MVP wire shape. Fields shown as `null` may be omitted unless an event-kind rule requires them.

```json
{
  "producer": "cedarling-fleet-1/1.0.0",
  "kid": "cedarling-fleet-1-2026-01",
  "record_id": "9f3e9e2a-6b0e-4b2c-9f6e-3a2f7b0c9d41",
  "trace": {
    "eat_profile": "tag:jans.io,2026:trace-v1",
    "event_kind": "AUTHORIZATION_DECISION",
    "signed_at": 1781138542,
    "trace_execution_id": "exec-01JABCXYZQK8P5N9F2C7R3T4V6",
    "execution_authority": "spiffe://example.org/agent/planner",
    "subject": {
      "workload_id": "spiffe://example.org/agent/planner",
      "workload_instance_id": "04bbe9ef-a853-417c-a2b8-5328b62936e2"
    },
    "event": {
      "outcome": "ALLOW",
      "capability_ids": [
        {
          "capability_id": "invoke:payment-authorization",
          "outcome": "ALLOW"
        }
      ],
      "tokens": [
        {
          "issuer": "https://accounts.example.org",
          "token_type": "access_token",
          "jti": "9c9f2e77-9a3e-4b62-9a2a-2f6e6e2a9f3e"
        }
      ]
    }
  },
  "producer_chain": {
    "producer_id": "cedarling-fleet-1/1.0.0",
    "producer_instance_id": "cedarling-001",
    "producer_chain_id": "chain-01JABC9Z0K",
    "sequence_number": 4821,
    "prev_record_hash": "sha256:..."
  },
  "parent_record_ids": [
    {
      "producer_id": "jans-auth-server/1.0.0",
      "record_id": "R-token-issued-001",
      "relationship_type": "issued_token"
    }
  ],
  "signature": "base64url(...)"
}
```

### 7.1 Required common fields

| Field | MVP rule |
|---|---|
| `producer` | Required. Stable producer identifier. Must equal `producer_chain.producer_id` byte-for-byte. |
| `kid` | Required and signed. Selects the registered verification key. |
| `record_id` | Required and producer-generated UUID or ULID. |
| `trace.eat_profile` | Required and fixed to the supported TRACE profile version. |
| `trace.event_kind` | Required and limited to the MVP event catalog below. |
| `trace.signed_at` | Required NumericDate. Producer time; not treated as receipt time. |
| `trace.trace_execution_id` | Required for the MVP. |
| `trace.execution_authority` | Required. Scopes the execution ID. |
| `trace.event` | Required; shape depends on `event_kind`. |
| `producer_chain` | Required. Identifies the producer-local chain and position. |
| `parent_record_ids` | Optional array of typed causal references. Empty array is valid. |
| `signature` | Required base64url Ed25519 signature. |

Requiring the execution ID at ingestion deliberately avoids correlation-backfill behavior in Phase 1.

### 7.2 MVP event catalog

The MVP recognizes these event kinds:

| Event kind | Producer | Minimum event data |
|---|---|---|
| `AUTHORIZATION_DECISION` | Cedarling or another PDP | `outcome`, non-empty `capability_ids[]`, and policy identifier or bundle hash. |
| `CAPABILITY_INVOKED` | PEP, agent gateway, or tool gateway | `capability_id`, `enforcement_point_id`, and `outcome`. |
| `RUNTIME_EFFECT` | Target system or trusted observer | `capability_id`, effect/result code, and target identifier. |
| `AUTHENTICATION_EVENT` | Auth Server | authentication outcome and a **required** scoped session reference (`session_id` with its `session_issuer`). |

`AUTHORIZATION_DECISION` and `CAPABILITY_INVOKED` are required for the primary capability-governance flow. The other event kinds are optional deployment integrations.

The MVP catalog is a strict subset of the full TRACE design's event catalog — it introduces no event kind of its own. Two consequences follow deliberately:

- **`AUTHENTICATION_EVENT` requires a non-null scoped session reference**, matching the full design (a session is definitional for that kind); the MVP does not accept a session-less authentication event, so a record the MVP accepts is also valid under the full design.
- **Token issuance is not a separate event kind.** The full design has no `TOKEN_ISSUED` kind; token-issuance causality is expressed as a `parent_record_ids` edge with `relationship_type: "issued_token"` from the issuer's record (see the §7 example), and a token issuer that needs its own record uses an existing kind. The MVP follows that model rather than inventing a kind, so accepted MVP records remain valid when later phases are added.

Lock MUST validate the schema for the declared `event_kind` and reject fields that contradict that kind. Lock records evidence; it does not infer that an authorization caused an invocation merely because their timestamps are close. Producers express causal relationships with `parent_record_ids`.

### 7.3 Token references

`tokens[]` is an array because one decision or action may use several tokens. Each entry MUST contain:

- canonical `issuer` URI;
- `token_type`; and
- either `jti` or `fingerprint`.

The external token identity is `(evidence_domain_id, issuer, jti)`, never bare `jti`. When no `jti` exists, Lock uses `(evidence_domain_id, issuer, fingerprint)`. Raw bearer tokens MUST NOT be stored.

Token claims, decision-time validation details, revocation freshness, token lineage, and later Lock enrichment are deferred. Their omission must be reported as “not captured,” never as “valid.”

## 8. Producer chain

Each producer instance maintains its own chain. Lock does not impose a global order across producers.

- `producer_chain_id` identifies one chain instance.
- `sequence_number` increases by one within that chain.
- `prev_record_hash` is the prior position's `content_digest`.
- The genesis record uses `sequence_number: 1` and the configured all-zero predecessor sentinel.

For the MVP, a chain genesis MUST be pre-registered with Lock. Producer restart creates and registers a new `producer_chain_id`; chain-to-chain restart links are deferred.

Records may arrive out of order. A missing predecessor does not cause rejection: Lock accepts the record with `coverage_gap_flag: true` and clears that derived condition when the missing position arrives and links correctly. A present but nonmatching predecessor is a different case — a genuine chain-link break, surfaced as `chain_link_failure_flag: true` and **not** cleared by later arrival (the conflicting predecessor is already present); it remains visible as an integrity finding. The two are never conflated (see the full design's Error Handling: Coverage gap vs. Chain-link mismatch).

If different records claim the same `(evidence_domain_id, producer_id, producer_instance_id, producer_chain_id, sequence_number)`, Lock stores the first accepted record normally, preserves or quarantines the conflicting evidence according to implementation policy, and surfaces `equivocation_flag`. It never silently selects a winner or overwrites an accepted assertion.

Producer order, Lock receipt order, and causal relationships are separate:

- producer order says what one producer signed in sequence;
- receipt order says when Lock accepted records; and
- `parent_record_ids` says which causal relationship a producer asserted.

None is a global event clock.

## 9. Lock receipt chain

For every accepted record, Lock atomically assigns:

- `receipt_sequence`: monotonically increasing within the evidence domain;
- `received_at`: Lock's receipt timestamp; and
- `prev_receipt_hash`: hash of the preceding receipt entry.

The receipt-entry hash MUST bind at least:

`evidence_domain_id`, `receipt_sequence`, `received_at`, `producer_id`, `record_id`, `content_digest`, and `prev_receipt_hash`.

This chain makes local insertion, deletion, and rewriting detectable during verification. Without signed checkpoints or an independent external anchor, it does not prove integrity against a Lock operator able to rewrite the entire chain. The API and documentation must not overstate that guarantee.

## 10. Stored envelope

Lock stores three clearly separated parts:

```json
{
  "assertion": {
    "...": "the complete producer-signed record, unchanged"
  },
  "content_digest": "sha256:...",
  "verification": {
    "signature_valid": true,
    "key_id": "cedarling-fleet-1-2026-01",
    "verified_at": "2026-06-11T00:41:02Z",
    "algorithm": "Ed25519"
  },
  "ingestion": {
    "receipt_sequence": 108422,
    "received_at": "2026-06-11T00:41:02Z",
    "prev_receipt_hash": "sha256:...",
    "coverage_gap_flag": false,
    "chain_link_failure_flag": false,
    "equivocation_flag": false,
    "late_flag": false
  }
}
```

`assertion` is byte-immutable after acceptance. Lock MUST NOT insert resolved claims, status, trust, corrections, or receipt data into it. Future assessments must be stored beside the assertion as new Lock-authored artifacts.

`content_digest` is a **top-level** envelope value, not a member of `verification`, because it is identity-adjacent (used for conflict/reuse detection) and is **not a signature-verification input** — placing it beside `verification` rather than inside it keeps that distinction clear, matching the full design's model. The producer signature is verified over JCS canonical bytes of every assertion field except `signature`. `content_digest` is SHA-256 over JCS canonical bytes of the full assertion including `signature`. These scopes are intentionally different, and neither is the other: the signature scope excludes `signature`; the `content_digest` scope includes it.

## 11. API

### 11.1 Submit one record

```http
POST /api/v1/audit/trace
Authorization: Bearer <access-token>
Content-Type: application/json
```

Required scope:

`https://jans.io/oauth/lock/trace.write`

Success response:

```json
{
  "accepted": true,
  "producer_id": "cedarling-fleet-1/1.0.0",
  "record_id": "9f3e9e2a-6b0e-4b2c-9f6e-3a2f7b0c9d41",
  "content_digest": "sha256:...",
  "receipt_sequence": 108422,
  "idempotent_replay": false,
  "coverage_gap_flag": false,
  "chain_link_failure_flag": false,
  "equivocation_flag": false
}
```

Return `202 Accepted` only after verification and atomic persistence succeed. Use `400` for malformed or invalid signed content, `401`/`403` for OAuth failures, `409` for reuse of the same record identity with different content, and `503` when durable storage cannot complete.

### 11.2 Retrieve one record

```http
GET /api/v1/audit/trace/records/{record_id}?producer_id={producer_id}
```

Required scope:

`https://jans.io/oauth/lock/trace.readonly`

`producer_id` SHOULD be supplied. If omitted, Lock may return the record only when the bare ID resolves to exactly one producer within the authenticated evidence domain; otherwise it returns an ambiguity error.

### 11.3 Retrieve one execution

```http
GET /api/v1/audit/trace/executions/{trace_execution_id}?execution_authority={execution_authority}
```

The MVP response contains the execution identity and its directly associated records, ordered by Lock receipt sequence. It does not claim global event order, traverse child executions, or compute completeness.

`execution_authority` SHOULD be supplied. If omitted, Lock may return the execution only when the bare ID resolves uniquely within the authenticated evidence domain.

## 12. Idempotency and errors

| Condition | Required behavior |
|---|---|
| Same composite record identity and same `content_digest` | Return the original acceptance result with `idempotent_replay: true`; do not append a second receipt. |
| Same composite record identity and different `content_digest` | Return `409`; never overwrite the first record. |
| Unknown producer or `kid` | Reject or quarantine; do not index. |
| Invalid signature | Reject or quarantine; do not index. |
| `producer` differs from `producer_chain.producer_id` | Reject. |
| Missing required execution scope | Reject in the MVP. |
| Missing predecessor | Accept and flag a coverage gap. |
| Present predecessor with wrong digest | Accept with `chain_link_failure_flag: true` (a genuine chain-link break, distinct from a coverage gap — see the full design's Error Handling: Chain-link mismatch), or quarantine according to policy; never report the chain as intact. Unlike a coverage gap, this flag is not cleared by later arrival, since the conflicting predecessor is already present. |
| Duplicate chain position with different content | Surface equivocation; never overwrite. |
| Record accepted substantially later than its `signed_at` | Accept and set `late_flag: true` under a configurable lateness policy; lateness alone is never a rejection reason (long-running or intermittently-connected producers legitimately upload late). |
| Storage or receipt append failure | Fail the request; no partial record or index entry may remain visible. |

## 13. Minimum storage keys and indexes

The implementation needs only these keys and indexes:

- primary record key: `(evidence_domain_id, producer_id, record_id)`;
- execution index: `(evidence_domain_id, execution_authority, trace_execution_id)`;
- producer-chain position: `(evidence_domain_id, producer_id, producer_instance_id, producer_chain_id, sequence_number)`;
- capability index: `(evidence_domain_id, capability_id)`;
- token index: `(evidence_domain_id, issuer, jti-or-fingerprint)`; and
- receipt-chain position: `(evidence_domain_id, receipt_sequence)`.

Session, workload, transaction, assessment, checkpoint, and graph-traversal indexes may be added in later phases.

## 14. Security requirements

- Enforce TLS and OAuth on every TRACE endpoint.
- Derive the evidence domain before any key lookup or content-based routing.
- Apply maximum request size, nesting depth, string length, and array length before expensive cryptographic processing.
- Use constant-time cryptographic implementations and approved Ed25519 libraries.
- Never log raw bearer tokens or sensitive token claims.
- Preserve the original assertion and the exact verifying `kid` for historical verification.
- Treat producer timestamps as claims. Use `received_at` for Lock receipt order.
- Authorize reads within the same evidence domain as writes; never perform cross-domain fallback searches.
- Do not equate a valid signature with truth, completeness, independent observation, or successful enforcement.
- Do not label the MVP evidence as `settled`, `complete`, or externally anchored.

## 15. MVP acceptance criteria

The MVP is complete when all of the following tests pass:

1. A valid, authorized record is verified, stored unchanged, indexed, and assigned exactly one receipt sequence.
2. An invalid signature, unknown key, or mismatched producer identity never appears in normal retrieval.
3. Replaying identical content returns the original receipt without creating another entry.
4. Reusing a record identity with changed content cannot overwrite the accepted record.
5. Two producers may use the same `record_id` without collision because `producer_id` scopes identity.
6. Two issuers may use the same `jti` without collision because `issuer` scopes token identity.
7. A record may reference multiple tokens and all references are indexed.
8. A producer-chain gap is visible, and out-of-order arrival can resolve the gap without rewriting assertions.
9. Equivocation at one producer-chain position is visible and no conflicting record is silently preferred.
10. Execution retrieval never crosses an evidence domain and never silently guesses among ambiguous authorities.
11. The authorization decision and enforcement-point invocation can be retrieved under the same execution.
12. A failed atomic write leaves neither a visible record, receipt entry, nor index entry.
13. Record retrieval never crosses an evidence domain: a `record_id` present in another domain is not returned to a caller authorized only for this domain.
14. A bare-ID lookup (record or execution) that resolves to more than one candidate within the authenticated evidence domain returns an ambiguity error rather than silently guessing a single result.

## 16. Later phases

Phase 2 can add signed settlement assessments, receipt checkpoints, richer retrieval, token claims captured at decision time, and operation-binding commitments. Phase 3 can add completeness and assurance profiles, delegation and authorization-state analysis, lineage validation, external transparency, and Evidence Packets for offline verification.

All later features should remain additive: they may assess, correlate, checkpoint, or package an accepted assertion, but must never rewrite it.
