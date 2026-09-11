## Phased Implementation Approach

TRACE should be implemented incrementally. Each phase builds on the same signed-record model, allowing an MVP to deliver useful evidence without requiring every assurance feature at launch.

### Phase 1 — MVP Evidence Collection

Implement the essential TRACE foundation:

* Signed record ingestion and producer key registration.
* Lock-derived evidence-domain isolation.
* Signature, identity, and schema validation.
* Immutable preservation of producer assertions.
* Basic producer-chain sequencing and predecessor validation.
* Correlation by `trace_execution_id`.
* Retrieval by record, execution, producer, capability, workload, session, transaction, and token.

This phase provides attributable, tamper-evident evidence that can be correlated across producers.

### Phase 2 — Settlement and Ledger Integrity

Add Lock-signed settlement assessments, asynchronous re-settlement, the tamper-evident receipt ledger, signed receipt checkpoints, key rotation and revocation handling, equivocation detection, and explicit coverage-gap and late-arrival reporting.

This phase enables Lock to distinguish a submitted claim from evidence it has independently validated and settled.

### Phase 3 — Completeness and Context

Add evidence-expectation profiles, execution completeness assessments, token enrichment, decision-time token validation evidence, operation-binding commitments, evidence-origin classification, and disconnected candidate-record handling.

This phase makes missing evidence visible and connects authorization decisions to capability invocations and runtime effects.

### Phase 4 — Full Assurance

Implement delegation non-expansion validation, trust-boundary crossing records, execution-continuity bootstrap, authenticated lineage checkpoints, full-history validation, high-risk assurance profiles, independent checkpoint signing, and optional external anchoring.

This phase enables end-to-end provenance across agents and trust domains, with explicit residual trust assumptions and independently verifiable assurance for highly confidential or regulated operations.

Each phase should preserve backward compatibility with previously accepted records. Advanced features strengthen the evidence and its assurance level; they do not change or rewrite the original signed assertions.
