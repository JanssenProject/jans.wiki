

Google's Beyond Zero work makes a useful architectural point: an application is often too coarse a boundary for authorization. The decision should concern the action being requested and the resource it would affect, whether the request came through a user interface, an API or MCP.

The OWASP GovOps Working Group uses a related catalog-level unit: an action/resource-type pair. GovOps describes that pair as a capability, such as `refund:customer-order`, `deploy:production-namespace` or `invoke:model`. The draft Authorization Capability Catalog requires a stable identifier and can carry business context such as accountable owner, risk tier, business impact, data sensitivity, third-party exposure, geography and lifecycle stage.

Fine-grained authorization solves only part of the problem. Once decisions move from broad application access to individual capabilities, the enterprise also needs reliable evidence from the components that made and enforced those decisions.

An authorization result says what a policy decision point allowed or denied. It does not show that an enforcement point mediated the same operation. A gateway's success response does not show what changed at the target. An identity token can carry delegated human context, but it does not prove that the person approved each subsequent operation.

Those distinctions matter when automated workloads can issue many requests, cross administrative domains and continue operating after the session that initiated them has ended.

## A Common Evidence Contract

TRACE is an open, developer-preview specification for portable signed evidence. A TRACE signature establishes that a registered producer made a particular assertion and that its signed content has not changed. It does not establish that every relevant event was recorded, that the producer's assertion is true or that the policy was correct.

The proposed GovOps Profile of TRACE applies that signing model to action-level authorization. Its core evidence path separates three event kinds:

- **`AUTHORIZATION_DECISION`**: a PDP signs the action, resource type and `ALLOW` or `DENY` outcome it evaluated, together with the policy-store identity, language, version and exact package digest.
- **`CAPABILITY_INVOKED`**: a PEP or gateway signs the action and resource type it mediated, its own `SUCCESS` or `FAILURE` outcome, and the identity of the enforcement point.
- **`RUNTIME_EFFECT`**: an application or resource-side observer signs what it observed at the effect boundary. A confirmed effect includes a digest of the observed result.

An `ALLOW` is not an invocation. A successful invocation is not a confirmed effect. The profile keeps those statements separate so that a collector does not silently turn one kind of evidence into another.

Each producer signs with its own registered key. Within an evidence domain, a shared `(execution_authority, trace_execution_id)` pair and typed parent references let a collector correlate records while preserving which producer asserted each claim. Where an enterprise needs proof that a decision and invocation concern the exact same operation, the records also need a protected operation-binding digest or equivalent cryptographic reference; correlation alone is not enough.

The profile also separates producer claims from collector interpretation. Producers sign `(action, resource_type)`. Under the proposed GovOps profile, the collector resolves those facts to the enterprise's stable `capability_id` through versioned reference data. It can then add organizational ownership, risk classification, region, jurisdiction and attribution quality without rewriting the signed assertion. Unknown sponsors, missing owners and unmapped capabilities remain visible as unknown or unmapped. They are not converted into a more convenient answer.

The proposed GovOps TRACE Collector API completes the exchange contract. It defines discovery, submission, producer-key verification, durable acceptance, replay handling, conflicts and receipts. Acceptance means that the collector verified and durably stored the signed bytes. It does not mean that the event is true, complete, settled or compliant.

## The Acme–Globex Demonstration

Gluu and Solo.io plan to demonstrate this architecture during the Gartner Identity & Access Management Summit in Las Vegas, December 7–9, 2026.

The scenario crosses an enterprise boundary. Bob works for Acme and asks an agent to use a capability exposed by an MCP server operated by Globex.

The proposed flow has several distinct control points:

1. **Delegated identity context.** Acme authenticates Bob. Acme's identity-provider authorization server issues an ID-JAG whose `aud` names Globex's resource authorization server and whose `client_id` binds it to the requesting client. The client presents the assertion, and Globex's resource authorization server validates it before issuing the downstream access token. This carries authenticated delegation context; it is not evidence that Bob approved every later tool call.
2. **Authorization.** Agentgateway, acting as the PEP, asks Cedarling whether the workload may exercise a specific action on a resource type. Cedarling evaluates the request against its active policy-store release and signs an `AUTHORIZATION_DECISION` record.
3. **Enforcement.** If the decision allows the request, agentgateway mediates the invocation and signs its own `CAPABILITY_INVOKED` record with a different producer key.
4. **Collection.** Janssen Lock is the planned collector. It verifies producer keys and signatures, preserves the original assertions and groups records by the authority-scoped execution context. Capability resolution and richer delegated-identity enrichment are collector-side layers rather than claims made by the producers.
5. **Observed result.** An application-side producer can extend the path with a `RUNTIME_EFFECT` record describing the result observed at the target boundary. Without that record, the evidence stops at gateway mediation.

This is deliberately not one combined audit event. The identity system, PDP, PEP and target each have a different observation boundary. Keeping their claims separate exposes contradictions. Configured completeness expectations and stated coverage denominators are needed to characterize missing evidence and changes in coverage.

The demonstration brings together ID-JAG, MCP, the OpenID AuthZEN authorization-request shape, Cedar policies, Cedarling, agentgateway, Lock, TRACE and the GovOps evidence profile. It is intended as an integration preview: a selected set of components implementing one designed path.

## Why March Should Be a Formal Interop

A joint integration and a formal interoperability event answer different questions.

An integration shows that one team can connect a chosen stack. An interop tests whether independently implemented producers and collectors agree on the contract without private knowledge of one another's internals.

A formal interop proposed for the Gartner IAM Summit in London in March 2027 would give the Working Group a practical way to settle the profile and API at the points that matter to enterprise adopters. The test should freeze the profile identifier, Collector API revision, canonicalization rules, signature suite, canonical action and resource-type forms, and expected results before participants arrive.

The core matrix should include:

- more than one independently implemented producer and collector;
- each producer submitting to more than one collector, and each collector accepting records from more than one producer;
- independent signature and content-digest computation rather than every participant relying on one shared library;
- profile discovery and compatible-profile selection;
- producer-key and event-kind authorization;
- evidence-domain isolation;
- first acceptance, idempotent replay and record-ID conflict;
- bulk partial failure and retry;
- missing execution context, chain gaps and equivocation;
- mapped and unmapped action/resource pairs;
- an allowed decision with no invocation, which must remain “authorized but not evidenced as invoked”;
- an invocation with no observed effect, which must not be reported as completed;
- tampered records, unauthorized keys, mismatched operation bindings and malformed confirmed effects.

Negative cases matter as much as the successful path. A useful interop result says which checks passed, failed, were not evaluated or were outside the participant's declared scope. It should publish the profile and implementation versions, input digests, expected outputs and enough information for another verifier to reproduce the result.

The event should make two separate claims. Collector API conformance shows that a collector implements submission, verification, durable acceptance, replay and error behavior. Cross-producer semantic interoperability shows that independent systems interpret the decision, invocation and effect records consistently. Passing one does not imply the other.

## What Enterprises Gain

The immediate enterprise benefit is not another dashboard. It is a stable boundary between runtime controls and governance systems.

A PDP can change without forcing the enterprise to replace its evidence collector. A gateway can produce the same event profile whether it mediates MCP, HTTP or another protocol. A collector can resolve records to a capability catalog without requiring the producer to know the enterprise's current organization chart or risk taxonomy.

That separation supports concrete questions:

- Which high-risk capabilities are being allowed, denied and invoked?
- Which policy-store release did the PDP report using for each decision?
- Which allowed decisions have no correlated invocation evidence?
- Which successful invocations have no observed-effect evidence?
- Which capabilities are deprecated, retired or unmapped?
- Which records cannot be attributed to a human, workload, business unit or third party at the required confidence?
- Where is evidence coverage improving or declining?

The answers must state their denominator and coverage. Authorization counts, invocation counts and observed-effect counts are different populations. Signed evidence supports control testing and audit review; it does not by itself establish regulatory compliance or prove that unobserved events did not occur.

That is why a March interop would be useful now. Enterprises need more than agreement that action-level authorization is the right direction. They need a testable way to obtain evidence from identity systems, PDPs, gateways and applications without commissioning a custom integration for every product pair.

The GovOps Profile of TRACE is a proposal for that evidence contract. A formal interop would show where the contract is already precise, where independent implementations disagree and what the Working Group must resolve before enterprises can make it part of their governance architecture.

Organizations building identity systems, policy decision points, gateways, agent runtimes, application observers and evidence collectors are invited to participate in the OWASP GovOps work and the proposed March interoperability event.
