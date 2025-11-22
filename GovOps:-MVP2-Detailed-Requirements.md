# Agama GovOps — Minimal Viable Product (MVP)

## Introduction

The Agama GovOps MVP delivers governance at operational speed through declarative artifacts, formal safety checks, and live compliance telemetry. This minimal viable product validates the full GovOps loop on a minimal environment consisting of 1 AI agent (running Cedarling locally), 1 MCP server (tool/proxy), and 1 OpenSearch cluster (data plane target). The system operationalizes governance by shifting from periodic audit-driven compliance to continuous, policy-driven, real-time authorization enforcement.

## Glossary

- **GovOps System**: The complete Agama GovOps platform including frontend services and governed runtime components
- **Agama Lab**: The GovOps frontend platform providing policy authoring, schema management, federation management, and compliance services
- **Hub System**: The GovOps backend component of Agama Lab that aggregates authorization telemetry from Lock Server and provides it to Compliance Service
- **Lock Server**: Network component (Policy Retrieval Point) that collects decision logs from Cedarling instances and forwards them to Hub System
- **Cedarling PDP**: Cedar-based Policy Decision Point embedded in governed components for real-time authorization
- **Policy Authoring Service**: Agama Lab Frontend service for creating and analyzing Cedar policies
- **Schema Management Service**: Agama Lab Frontend service for managing entity, action, and token schemas
- **Federation Management Service**: Agama Lab Frontend service for configuring trusted issuers and claim mappings
- **Compliance Service**: Agama Lab Frontend service for viewing decision streams and exporting evidence
- **AI Agent**: Governed runtime component that executes actions subject to Cedar policy evaluation
- **MCP Server**: Model Context Protocol server/proxy that mediates tool calls subject to Cedar policy evaluation
- **OpenSearch Cluster**: Data plane target for governed read/write operations
- **Cedar Policy**: Declarative authorization rule written in Cedar policy language
- **Formal Analysis**: Automated verification of Cedar policies for conflicts, unreachable statements, and unsafe patterns
- **Trusted Issuer**: JWT token issuer explicitly configured as authorized to mint tokens for governed components
- **Claim Mapping**: Rules that bind JWT claims to Cedar entities for authorization evaluation
- **Decision Log**: Record of a single authorization decision including policy version, issuer, permit/deny outcome, and context
- **OSCAL**: Open Security Controls Assessment Language for compliance evidence mapping
- **OESR**: Operational Enforcement Success Rate - percentage of governed actions returning valid permit or deny (not error)

This MVP is the smallest coherent GovOps slice that still proves the category value: **governance at operational speed** through **declarative artifacts**, **formal safety checks**, and **live compliance telemetry**. It validates the full GovOps loop on a minimal environment:

* **1 AI agent** (running Cedarling locally)
* **1 MCP server** (tool / proxy)
* **1 OpenSearch cluster** (data plane target) 

```mermaid
graph TB
  subgraph AgamaLab["Agama Lab (GovOps Platform)"]
    subgraph Frontend["Frontend Services"]
      PA["Policy Authoring & Analysis<br/>Write It Right"]
      SM["Schema Management<br/>Validate to Navigate"]
      FM["Federation Management<br/>Trust is a Must"]
      CC["Continuous Compliance<br/>Audit 'til You've Caught It"]
      DB["GovOps Dashboard"]
    end
    
    subgraph Backend["Backend Services"]
      Hub["Hub System<br/>(Aggregates & Stores Decision Logs)"]
    end
  end

  subgraph Runtime["Governed Runtime (MVP Testbed)"]
    Agent["AI Agent + Cedarling PDP"]
    MCP["MCP Server/Proxy + Cedarling PDP"]
    OS["OpenSearch + Cedarling PDP"]
  end

  subgraph Network["Network Infrastructure"]
    LockServer["Lock Server<br/>(Policy Retrieval Point<br/>& Log Collector)"]
  end

  PA --> Agent
  SM --> Agent
  FM --> Agent
  PA --> MCP
  SM --> MCP
  FM --> MCP
  PA --> OS
  SM --> OS

  Agent -->|Decision Logs| LockServer
  MCP -->|Decision Logs| LockServer
  OS -->|Decision Logs| LockServer
  
  LockServer -->|Aggregated Logs| Hub
  Hub --> CC
  CC --> DB
```

---

## MVP Feature Set (GovOps Core Services)

### 1. Policy Authoring & Analysis — "Write It Right"

**Scope for MVP**

* Web UI to author **Cedar policies** that govern:

  * the **AI agent's actions** (e.g., `invokeTool`, `executeQuery`, `writeData`),
  * the **MCP server tool calls** (e.g., `forwardToolCall`, `proxyRequest`),
  * and **OpenSearch access** (e.g., `readIndex`, `writeIndex`, `queryIndex`).
* Real-time Cedar syntax validation with inline error highlighting.
* Cedar formal analysis for:

  * conflicting rules (policies that contradict each other),
  * unreachable statements (policies that can never be evaluated),
  * unsafe allow/deny patterns (policies that always permit or always deny).
* "Deploy on green": policies **only release** after analysis passes. 

**Detailed Functional Requirements**

1. **Policy Editor Interface**
   - THE Policy Authoring Service SHALL provide a code editor with Cedar syntax highlighting
   - THE Policy Authoring Service SHALL support multiple policies in a single policy store
   - THE Policy Authoring Service SHALL display policy metadata (ID, description, annotations)
   - THE Policy Authoring Service SHALL allow saving policies to local draft state
   - THE Policy Authoring Service SHALL integrate with GitHub for version control

2. **Real-Time Validation**
   - THE Policy Authoring Service SHALL validate Cedar syntax as the user types (debounced, ~500ms)
   - THE Policy Authoring Service SHALL highlight syntax errors with line numbers and descriptions
   - THE Policy Authoring Service SHALL validate entity type and action references against registered schemas
   - THE Policy Authoring Service SHALL display validation errors in a dedicated error panel
   - THE Policy Authoring Service SHALL prevent saving policies with syntax errors

3. **Formal Analysis Integration**
   - THE Policy Authoring Service SHALL integrate with Cedar Analysis Tools for formal verification
   - THE Policy Authoring Service SHALL run formal analysis on policy save or explicit request
   - THE Policy Authoring Service SHALL display analysis results including:
     - List of conflicting policies
     - Unreachable policy statements
     - Always-allow or always-deny patterns
     - Policy equivalence and implication relationships
   - THE Policy Authoring Service SHALL block policy release if analysis detects unsafe patterns
   - THE Policy Authoring Service SHALL provide counterexamples for failed analysis

4. **Release Gating**
   - THE Policy Authoring Service SHALL require all policies to pass formal analysis before release
   - THE Policy Authoring Service SHALL create GitHub releases only after analysis passes
   - THE Policy Authoring Service SHALL tag releases with semantic version numbers
   - THE Policy Authoring Service SHALL maintain release history and allow rollback

**Technical Requirements**

- Policy editor SHALL use Monaco Editor or similar with Cedar language support
- Validation SHALL use Cedar parser and validator
- Formal analysis SHALL use Cedar Analysis Tools with SMT solver (CVC5)
- Policy storage SHALL use GitHub repositories with standard directory structure
- Release process SHALL use GitHub Releases API

**MVP Test Scenario**

* Create a small policy set for:

  1. agent may call MCP tool `search` only on approved topics,
  2. MCP server may only forward `read` queries to OpenSearch,
  3. agent may write to OpenSearch only to a safe index.
* Formal analysis must flag one intentionally unsafe policy (e.g., always-allow pattern) and block release.
* Verify that blocked policies cannot be released to GitHub.
* Verify that passing policies are automatically released and distributed via Lock Server to Cedarling instances.

**Acceptance Criteria**

1. WHEN a GovOps engineer authors a Cedar policy, THE system SHALL provide real-time syntax validation
2. WHEN a GovOps engineer saves a policy, THE system SHALL run formal analysis automatically
3. WHERE formal analysis detects unsafe patterns, THE system SHALL block release and display specific errors
4. WHERE all policies pass analysis, THE system SHALL allow release to GitHub
5. WHEN policies are released, THE system SHALL create a GitHub release and notify Lock Server for distribution to Cedarling instances

> **Value:** Turns governance into engineering: provable safety before runtime. 

---

### 2. Schema Management — "Validate to Navigate"

**Scope for MVP**

* Minimal schema registry to manage:

  * **Cedar entity/action schema** for agent, MCP, OpenSearch resources.
  * **Token/claim schema** for the MVP issuers (see Federation Management).
* Schema validation in authoring UI so policies are always written against the true data shapes. 

**Detailed Functional Requirements**

1. **Schema Registry Interface**
   - THE Schema Management Service SHALL provide a UI for creating and editing Cedar schemas
   - THE Schema Management Service SHALL support defining entity types with attributes
   - THE Schema Management Service SHALL support defining actions with appliesTo constraints
   - THE Schema Management Service SHALL allow specifying entity type hierarchies (memberOf relationships)
   - THE Schema Management Service SHALL support schema versioning

2. **Entity Type Schema Definition**
   - THE Schema Management Service SHALL allow defining entity types for:
     - `Agent` (principal)` - AI agent entity with attributes like `id`, `role`, `riskLevel`
     - `ToolCall` (resource)` - MCP tool call resource with attributes like `toolName`, `parameters`
     - `Index` (resource)` - OpenSearch index resource with attributes like `indexName`, `indexType`
     - `Document` (resource)` - OpenSearch document resource with attributes like `documentId`, `contentType`
     - `Query` (resource)` - OpenSearch query resource with attributes like `queryString`, `filters`
   - THE Schema Management Service SHALL support all Cedar primitive types (String, Long, Bool)
   - THE Schema Management Service SHALL support Cedar complex types (Set, Record, Entity reference)
   - THE Schema Management Service SHALL allow marking attributes as required or optional

3. **Action Schema Definition**
   - THE Schema Management Service SHALL allow defining actions:
     - `invokeTool` - appliesTo principal: Agent, resource: ToolCall
     - `forwardToolCall` - appliesTo principal: MCP, resource: ToolCall
     - `readIndex` - appliesTo principal: Agent | MCP, resource: Index
     - `writeIndex` - appliesTo principal: Agent, resource: Index
     - `queryIndex` - appliesTo principal: Agent | MCP, resource: Query
   - THE Schema Management Service SHALL support action hierarchies (actions in actions)
   - THE Schema Management Service SHALL allow specifying context attributes for actions

4. **Token/Claim Schema Definition**
   - THE Schema Management Service SHALL allow defining JWT claim schemas
   - THE Schema Management Service SHALL support mapping JWT claims to Cedar entity attributes
   - THE Schema Management Service SHALL validate claim types (String, Long, Bool, Set, Record)
   - THE Schema Management Service SHALL support required vs. optional claims

5. **Schema Validation in Policy Editor**
   - THE Policy Authoring Service SHALL validate entity type references against registered schemas
   - THE Policy Authoring Service SHALL validate action references against registered schemas
   - THE Policy Authoring Service SHALL validate attribute access against entity type definitions
   - THE Policy Authoring Service SHALL provide auto-completion for entity types and actions
   - THE Policy Authoring Service SHALL block saving policies with invalid schema references

**Technical Requirements**

- Schemas SHALL be stored in Cedar schema format (human-readable or JSON)
- Schemas SHALL be versioned and stored in GitHub repositories
- Schema validation SHALL use Cedar schema validator
- Schema registry SHALL provide REST API for schema CRUD operations
- Policy editor SHALL query schema registry for validation and auto-completion

**MVP Test Scenario**

* Register schemas for:

  * Entity types: `Agent`, `ToolCall`, `Index`, `Document`, `Query`
  * Actions: `invokeTool`, `forwardToolCall`, `readIndex`, `writeIndex`, `queryIndex`
* Attempt to author a policy referencing a non-existent action (e.g., `deleteIndex`) → UI blocks save with error message.
* Attempt to access a non-existent attribute (e.g., `principal.nonExistentField`) → UI highlights error.
* Verify that valid schema references allow policy save.

**Acceptance Criteria**

1. WHEN a GovOps engineer registers a schema, THE system SHALL store it and make it available for validation
2. WHEN a GovOps engineer authors a policy, THE system SHALL validate entity/action references in real-time
3. WHERE a policy references a non-existent entity type or action, THE system SHALL block save and display error
4. WHERE a policy accesses a non-existent attribute, THE system SHALL highlight the error
5. WHEN schemas are updated, THE system SHALL re-validate all policies using those schemas

> **Value:** Prevents policy drift caused by bad assumptions about real data / claims. 

---

### 3. Federation Management — "Trust is a Must"

**Scope for MVP**

* **Trusted issuer editor** that lets you declare:

  * which token issuers are accepted for the AI agent, MCP server, OpenSearch client.
* Claim-to-entity mapping rules (simple UI or YAML) to bind JWT claims into Cedar entities. 

**Detailed Functional Requirements**

1. **Trusted Issuer Configuration**
   - THE Federation Management Service SHALL provide a UI for managing trusted issuers
   - THE Federation Management Service SHALL allow adding issuers with:
     - Issuer identifier (iss claim value or issuer URL)
     - JWKS endpoint URL for public key retrieval
     - Token validation settings (expiration tolerance, clock skew)
     - Component assignment (which components accept tokens from this issuer)
   - THE Federation Management Service SHALL support per-component issuer configuration:
     - AI Agent: accepts tokens from agent identity issuer
     - MCP Proxy: accepts tokens from MCP server issuer
     - MCP Service: accepts tokens from MCP server issuer
     - OpenSearch: accepts tokens from agent or MCP issuers
   - THE Federation Management Service SHALL allow revoking issuers (soft delete with effective date)
   - THE Federation Management Service SHALL validate JWKS endpoint accessibility

2. **Claim Mapping Configuration**
   - THE Federation Management Service SHALL provide a UI for defining claim-to-entity mappings
   - THE Federation Management Service SHALL support mapping JWT claims to Cedar entity attributes:
     - `sub` claim → entity ID
     - `iss` claim → entity namespace or type
     - Custom claims → entity attributes (e.g., `role` → `principal.role`, `permissions` → `principal.permissions`)
   - THE Federation Management Service SHALL support YAML-based mapping configuration
   - THE Federation Management Service SHALL validate claim mappings against token schemas
   - THE Federation Management Service SHALL support required vs. optional claim mappings

3. **Token Validation**
   - THE Cedarling PDP SHALL validate JWT tokens before policy evaluation:
     - Verify token signature using issuer's JWKS
     - Verify token expiration (exp claim)
     - Verify token not-before time (nbf claim)
     - Verify issuer is in trusted issuer list
     - Verify token is not revoked
   - THE Cedarling PDP SHALL map validated claims to Cedar entities using claim mapping rules
   - THE Cedarling PDP SHALL reject tokens from untrusted issuers with clear error messages
   - THE Cedarling PDP SHALL reject expired tokens with clear error messages
   - THE Cedarling PDP SHALL reject tokens missing required claims with clear error messages

4. **Token Schema Validation**
   - THE Federation Management Service SHALL validate token claims against registered token schemas
   - THE Federation Management Service SHALL check that required claims are present
   - THE Federation Management Service SHALL validate claim types match schema definitions
   - THE Federation Management Service SHALL provide clear error messages for schema validation failures

**Technical Requirements**

- Trusted issuer configuration SHALL be stored in structured format (JSON/YAML)
- Issuer configuration SHALL be distributed to Cedarling instances via Lock Server
- Token validation SHALL use standard JWT libraries (jose, jsonwebtoken, etc.)
- JWKS retrieval SHALL support caching with TTL
- Claim mappings SHALL be versioned alongside schemas

**MVP Test Scenario**

* Configure exactly **two issuers**:

  1. one for AI agent identity/attestation (iss: `https://agent-issuer.example.com`),
  2. one for MCP server / tool identity (iss: `https://mcp-issuer.example.com`).
* Test cases:
  - Send a token from an untrusted issuer → token validation fails with "Untrusted issuer" error
  - Send a revoked token → token validation fails with "Token revoked" error
  - Send an expired token → token validation fails with "Token expired" error
  - Send a trusted token missing required claim (e.g., `sub`) → schema validation fails with "Missing required claim" error
  - Send a valid trusted token → token validation succeeds and claims are mapped to Cedar entities

**Acceptance Criteria**

1. WHEN a GovOps engineer configures a trusted issuer, THE system SHALL validate JWKS endpoint and store configuration
2. WHEN a GovOps engineer defines claim mappings, THE system SHALL validate against token schemas
3. WHERE a token is from an untrusted issuer, THE Cedarling PDP SHALL reject it with clear error
4. WHERE a token is expired or revoked, THE Cedarling PDP SHALL reject it with clear error
5. WHERE a token is missing required claims, THE Cedarling PDP SHALL reject it with schema validation error
6. WHEN a valid trusted token is received, THE Cedarling PDP SHALL map claims to Cedar entities and evaluate policies

> **Value:** Makes multi-issuer trust explicit and testable even in a tiny environment. 

---

### 4. Continuous Compliance (Minimal Operational Loop)

**Scope for MVP**

* Lock Server collects **batched decision logs** from the following Cedarling instances:

  * AI agent,
  * MCP Proxy 
  * MCP Service 
  * OpenSearch 

* Hub System (GovOps backend) receives aggregated logs from Lock Server and stores them for compliance analysis.

* Minimal OSCAL component-definition builder:

  * map 1–3 controls → relevant policies.
* Export evidence as CSV/JSON. 

**Detailed Functional Requirements**

1. **Decision Log Collection**
   - THE Lock Server SHALL receive batched decision logs from Cedarling instances:
     - AI Agent Cedarling: logs agent action decisions
     - MCP Proxy Cedarling: logs tool call forwarding decisions
     - MCP Service Cedarling: logs service-level decisions
     - OpenSearch Cedarling: logs index access decisions
   - THE Lock Server SHALL buffer logs locally if connectivity is lost
   - THE Lock Server SHALL retry failed log transmissions
   - THE Lock Server SHALL forward aggregated logs to Hub System (GovOps backend)
   - THE Hub System SHALL receive logs from Lock Server and store them for compliance analysis
   - THE Hub System SHALL deduplicate logs if retries succeed
   - Decision logs SHALL include:
     - Timestamp (ISO 8601 format)
     - Component identifier (agent, mcp-proxy, mcp-service, opensearch)
     - Policy version (GitHub release tag)
     - Principal entity (from token claims)
     - Action identifier
     - Resource identifier
     - Decision outcome (permit, deny, error)
     - Error details (if error occurred)
     - Evaluation context (request attributes)

2. **Decision Stream Dashboard**
   - THE Compliance Service SHALL provide a real-time decision stream view
   - THE Compliance Service SHALL display decisions in chronological order
   - THE Compliance Service SHALL support filtering by:
     - Component (agent, mcp-proxy, mcp-service, opensearch)
     - Action type (invokeTool, readIndex, writeIndex, etc.)
     - Resource identifier
     - Decision outcome (permit, deny, error)
     - Time range
   - THE Compliance Service SHALL highlight errors with visual indicators
   - THE Compliance Service SHALL support WebSocket connections for real-time updates
   - THE Compliance Service SHALL display decision details in expandable rows

3. **OSCAL Component Definition Builder**
   - THE Compliance Service SHALL provide a minimal UI for creating OSCAL component definitions
   - THE Compliance Service SHALL allow mapping Cedar policies to OSCAL controls:
     - Select a policy from the policy store
     - Select an OSCAL control (e.g., from NIST 800-53)
     - Create a mapping relationship
     - Add implementation description
   - THE Compliance Service SHALL support mapping 1-3 controls per policy for MVP
   - THE Compliance Service SHALL store component definitions in OSCAL JSON format
   - THE Compliance Service SHALL validate component definition structure

4. **Evidence Export**
   - THE Compliance Service SHALL support exporting evidence in CSV format with columns:
     - Timestamp
     - Component
     - Policy ID
     - Policy Version
     - Principal
     - Action
     - Resource
     - Decision
     - Mapped Control IDs (comma-separated)
     - Error Details (if applicable)
   - THE Compliance Service SHALL support exporting evidence in JSON format (OSCAL Assessment Results)
   - THE Compliance Service SHALL allow filtering evidence before export
   - THE Compliance Service SHALL support date range selection for export
   - THE Compliance Service SHALL generate exports as downloadable files

5. **OESR KPI Calculation**
   - THE Compliance Service SHALL calculate OESR in real-time:
     - OESR = (Permit decisions + Deny decisions) / Total decisions × 100
     - Errors are excluded from numerator but included in denominator
   - THE Compliance Service SHALL display OESR as a percentage with trend indicator
   - THE Compliance Service SHALL update OESR as new decisions arrive
   - THE Compliance Service SHALL support OESR calculation for filtered views

**Technical Requirements**

- Decision logs SHALL be stored in time-series database or log aggregation system
- Log ingestion SHALL support at least 1000 decisions/second per component
- Evidence export SHALL be generated server-side for performance
- OSCAL component definitions SHALL follow OSCAL 1.1 specification
- Dashboard SHALL use WebSocket for real-time updates

**MVP Test Scenario**

* Run a scripted workload:

  * agent performs 20 actions (15 permit, 5 deny),
  * MCP proxy forwards 10 tool calls (all permit),
  * 1 malformed token error occurs.
* Verify decision stream displays all 31 decisions in chronological order.
* Verify OESR calculation: (15 + 5 + 10) / 31 = 96.77% (1 error excluded from numerator).
* Create OSCAL component definition mapping:
  - Policy "agent-tool-restriction" → Control AC-3 (Access Enforcement)
  - Policy "opensearch-write-restriction" → Control SC-7 (Boundary Protection)
* Export evidence as CSV and verify it includes:
  - All decision columns
  - Policy version for each decision
  - Issuer identifier
  - Decision outcome
  - Mapped control IDs where applicable

**Acceptance Criteria**

1. WHEN Cedarling instances send decision logs, THE Lock Server SHALL receive and forward them to Hub System
2. WHEN Lock Server forwards logs, THE Hub System SHALL receive and store them
3. WHEN a Compliance Manager views the decision stream, THE system SHALL display decisions in real-time from Hub System
4. WHEN a Compliance Manager filters decisions, THE system SHALL update the stream and recalculate OESR
5. WHEN a Compliance Manager creates a policy-to-control mapping, THE system SHALL store it in OSCAL format
6. WHEN a Compliance Manager exports evidence, THE system SHALL generate CSV/JSON file with all required fields
7. WHERE decision logs are lost, THE system SHALL indicate missing data in the dashboard

> **Value:** Compliance becomes live telemetry, not a quarterly scramble. 

---

## MVP User Stories (GovOps-aligned)

### User Story 1 — Write It Right (Author + Prove Policies)

*As a GovOps engineer, I want to author Cedar policies and run formal analysis so unsafe or conflicting governance rules never reach the agent, MCP server, or OpenSearch.*

**Acceptance Criteria**

1. THE Policy Authoring Service SHALL provide a policy editor UI with Cedar syntax highlighting
2. THE Policy Authoring Service SHALL provide a schema editor UI for defining entity types and actions
3. WHEN a GovOps engineer types in the policy editor, THE system SHALL validate Cedar syntax in real-time (debounced)
4. WHEN a GovOps engineer references entity types or actions, THE system SHALL validate against registered schemas
5. WHEN a GovOps engineer saves a policy, THE system SHALL automatically run formal analysis
6. WHERE formal analysis detects conflicts or unsafe patterns, THE system SHALL block release and display specific errors
7. WHERE all policies pass formal analysis, THE system SHALL allow release to GitHub ("deploy on green")
8. WHEN policies are released, THE system SHALL create a GitHub release and notify Lock Server for distribution to Cedarling instances

---

### User Story 2 — Validate to Navigate (Manage Schemas)

*As a GovOps engineer, I want to register and version schemas for tokens, actions, and resources so policy meaning stays consistent as the environment changes.*

**Acceptance Criteria**

1. THE Schema Management Service SHALL provide a UI for creating and editing Cedar schemas
2. THE Schema Management Service SHALL support defining entity types with attributes and types
3. THE Schema Management Service SHALL support defining actions with appliesTo constraints
4. THE Schema Management Service SHALL support defining token/claim schemas for JWT validation
5. WHEN a GovOps engineer saves a schema, THE system SHALL validate Cedar schema syntax
6. WHEN a GovOps engineer authors a policy, THE system SHALL validate entity/action references against registered schemas
7. WHERE a policy references a non-existent entity type or action, THE system SHALL block save and display error
8. THE Schema Management Service SHALL version schemas and link them to policy releases
9. WHEN schemas are updated, THE system SHALL re-validate all policies using those schemas

---

### User Story 3 — Trust is a Must (Configure Issuers + Mappings)

*As a GovOps engineer, I want to define trusted issuers and claim mappings so only attested agent/MCP identities can exercise their capabilities.*

**Acceptance Criteria**

1. THE Federation Management Service SHALL provide a UI for managing trusted issuers
2. THE Federation Management Service SHALL allow configuring issuers per governed component (agent, MCP proxy, MCP service, OpenSearch)
3. WHEN a GovOps engineer adds an issuer, THE system SHALL validate JWKS endpoint accessibility
4. THE Federation Management Service SHALL provide a UI for defining claim-to-entity mapping rules
5. WHEN a GovOps engineer defines claim mappings, THE system SHALL validate against registered token schemas
6. THE Cedarling PDP SHALL validate JWT tokens against trusted issuer list before policy evaluation
7. WHERE a token is from an untrusted issuer, THE Cedarling PDP SHALL reject it and log error
8. WHERE a token is expired or revoked, THE Cedarling PDP SHALL reject it and log error
9. WHERE a token is missing required claims, THE Cedarling PDP SHALL reject it with schema validation error
10. WHEN a valid trusted token is received, THE Cedarling PDP SHALL map claims to Cedar entities using mapping rules

---

### User Story 4 — Real-Time Governance Enforcement

*As a Governance Officer, I want the agent, MCP server, and OpenSearch access governed in real time by Cedarling so behavior is constrained at machine speed.*

**Acceptance Criteria**

1. THE Cedarling PDP SHALL be embedded in each governed component (AI agent, MCP proxy, MCP service, OpenSearch client)
2. WHEN a governed component attempts an action, THE Cedarling PDP SHALL evaluate policies in real-time (< 100ms P99)
3. THE Cedarling PDP SHALL return permit, deny, or error decisions to the component
4. THE Cedarling PDP SHALL log all decisions locally with full context
5. THE Cedarling PDP SHALL batch decision logs and send them to Lock Server periodically (every 5 seconds or 100 logs, whichever comes first)
6. WHERE Lock Server is offline, THE Cedarling PDP SHALL continue enforcing policies using cached policy store
7. WHERE Lock Server connectivity is restored, THE Cedarling PDP SHALL resume sending buffered logs
8. THE Cedarling PDP SHALL automatically fetch policy store updates from Lock Server when new releases are available
9. WHERE policy evaluation fails (e.g., schema mismatch), THE Cedarling PDP SHALL return error decision and log details

---

### User Story 5 — Audit 'til You've Caught It (View Decisions + Evidence)

*As a Compliance Manager, I want a live decision stream and exportable evidence mapped to controls so I can demonstrate continuous compliance.*

**Acceptance Criteria**

1. THE Compliance Service SHALL provide a real-time decision stream dashboard
2. THE Compliance Service SHALL display decisions from all components (agent, MCP proxy, MCP service, OpenSearch) in unified timeline
3. THE Compliance Service SHALL support filtering decisions by:
   - Component (agent, mcp-proxy, mcp-service, opensearch)
   - Action type (invokeTool, readIndex, writeIndex, etc.)
   - Resource identifier
   - Decision outcome (permit, deny, error)
   - Time range (last hour, last day, custom range)
4. THE Compliance Service SHALL highlight error decisions with visual indicators (yellow/red badges)
5. THE Compliance Service SHALL display OESR KPI prominently on the dashboard
6. THE Compliance Service SHALL provide a UI for creating policy-to-control mappings (OSCAL component definitions)
7. THE Compliance Service SHALL allow selecting policies and mapping them to OSCAL controls (e.g., NIST 800-53)
8. THE Compliance Service SHALL support exporting evidence in CSV format with all decision details and mapped control IDs
9. THE Compliance Service SHALL support exporting evidence in JSON format (OSCAL Assessment Results)
10. WHEN evidence is exported, THE system SHALL include policy version, issuer, decision outcome, and mapped control IDs for each decision

---

## MVP KPI (GovOps-style)

### **Operational Enforcement Success Rate (OESR)**

**Definition:**
Percentage of governed actions across the agent, MCP server, and OpenSearch that return a valid **permit or deny** (not error).

**Calculation:**
```
OESR = (Number of Permit Decisions + Number of Deny Decisions) / Total Decisions × 100
```

Where:
- **Total Decisions** = Permit + Deny + Error decisions
- **Error decisions** are excluded from numerator but included in denominator
- Errors include: token validation failures, schema mismatches, policy evaluation errors, network errors

**Target:**
- OESR ≥ 95% for healthy system
- OESR < 90% triggers investigation
- OESR < 85% triggers critical alert

**Measurement:**
- Calculated in real-time as decisions arrive
- Updated every 5 seconds or when new batch of decisions is received
- Displayed on dashboard with trend indicator (↑ improving, ↓ degrading)
- Historical OESR tracked over time (1 hour, 24 hours, 7 days)

**Why it matters:**

* Direct operational health signal - indicates whether governance is working correctly
* Detects policy defects (policies that cause evaluation errors)
* Detects schema drift (policies referencing non-existent entities/actions)
* Detects issuer misconfig (tokens failing validation)
* Detects rollout faults (policy distribution failures)
* Simple enough for MVP, powerful enough for execs

**Error Categories Tracked:**
- Token validation errors (untrusted issuer, expired, revoked, missing claims)
- Schema validation errors (invalid entity type, invalid action, missing attributes)
- Policy evaluation errors (policy syntax errors, runtime errors)
- Network/connectivity errors (Lock Server unreachable, policy store fetch failures, Hub System unreachable) 

---

## MVP Dashboard (Minimal GovOps Console)

### **Real-Time Governance Loop Dashboard**

**Components**

1. **Live Decision Stream**

   * Unified timeline from: agent, MCP proxy, MCP service, OpenSearch
   * Display format: chronological list with expandable rows
   * Each decision row shows:
     - Timestamp (relative and absolute)
     - Component badge (color-coded)
     - Action icon/name
     - Resource identifier
     - Decision badge (green=permit, red=deny, yellow=error)
     - Expandable details panel with full context
   * Real-time updates via WebSocket connection
   * Auto-scroll to latest decisions (toggleable)

2. **OESR KPI Card**

   * Large display of current OESR percentage
   * Trend indicator (↑/↓) with change amount
   * Mini chart showing OESR over last hour
   * Color coding: green (≥95%), yellow (90-95%), red (<90%)
   * Click to expand detailed breakdown by component

3. **Error Hotspots Panel**

   * Which component is generating errors and why:
     - Component breakdown (agent: 2 errors, mcp-proxy: 1 error, etc.)
     - Error type breakdown (token validation: 1, schema mismatch: 2, etc.)
     - Recent error list with timestamps
     - Click error to filter decision stream to that error type
   * Visual indicators: error count badges, severity levels

4. **Top Capabilities Exercised**

   * Most-used action/resource pairs (capability view)
   * Display format: table or bar chart
   * Shows:
     - Action name
     - Resource type/identifier
     - Count of decisions
     - Permit/deny ratio
   * Sortable by count, action, or resource
   * Click capability to filter decision stream

5. **Filters Panel**

   * Filter by component (agent / MCP proxy / MCP service / OpenSearch) - multi-select
   * Filter by action type - multi-select dropdown
   * Filter by resource identifier - search input
   * Filter by decision outcome (permit/deny/error) - checkboxes
   * Filter by time range - date/time picker
   * Clear all filters button
   * Active filter count badge

6. **Status Indicators Panel**

   * Policy version deployed vs latest:
     - Current deployed version (from each Cedarling instance)
     - Latest available version (from GitHub Releases)
     - Version status (up to date / update available / drift detected)
     - Last update timestamp
   * Trusted issuer set loaded (yes/no per component):
     - Component name
     - Issuer count
     - Last refresh timestamp
     - Status indicator (green=loaded, red=not loaded)
   * Lock Server connection health:
     - Connection status from Cedarling instances (connected/disconnected)
     - Log ingestion rate from Cedarling instances (decisions/second)
     - Buffer status (if buffering due to connectivity issues)
     - Last successful log receipt timestamp
   * Hub System ingestion health:
     - Connection status to Lock Server (connected/disconnected)
     - Log ingestion rate from Lock Server (decisions/second)
     - Last successful ingestion timestamp

7. **Component Health Summary**

   * Quick view of each component's health:
     - Component name
     - Decision rate (decisions/minute)
     - Error rate (errors/total decisions)
     - Last decision timestamp
     - Health status indicator

---

## Technical Architecture Details

### Component Integration

```mermaid
sequenceDiagram
    participant User
    participant AgamaLab as Agama Lab Frontend
    participant API as Agama Lab API
    participant GitHub as GitHub
    participant LockServer as Lock Server
    participant Hub as Hub System
    participant Cedarling as Cedarling Instances
    
    User->>AgamaLab: Author Policy
    AgamaLab->>API: Validate Policy
    API->>API: Run Formal Analysis
    API->>AgamaLab: Analysis Results
    
    User->>AgamaLab: Release Policy
    AgamaLab->>API: Create Release
    API->>GitHub: Create GitHub Release
    GitHub->>LockServer: Notify New Release
    LockServer->>Cedarling: Distribute Policy Store
    
    Cedarling->>Cedarling: Evaluate Action
    Cedarling->>LockServer: Send Decision Log
    LockServer->>Hub: Forward Aggregated Logs
    Hub->>API: Store Logs
    API->>AgamaLab: Update Dashboard
```

### Data Flow

1. **Policy Authoring Flow**
   - User authors policy in Agama Lab Frontend
   - Real-time validation against Cedar syntax and schemas
   - Formal analysis on save
   - Release to GitHub after analysis passes
   - Lock Server fetches policy store from GitHub and distributes to Cedarling instances

2. **Decision Logging Flow**
   - Cedarling evaluates action and makes decision
   - Decision logged locally with full context
   - Batched logs sent to Lock Server (every 5s or 100 logs)
   - Lock Server forwards aggregated logs to Hub System (GovOps backend)
   - Hub System stores logs for compliance analysis
   - Dashboard queries Hub System for real-time display

3. **Token Validation Flow**
   - Component receives JWT token
   - Cedarling validates token against trusted issuer list
   - Claims mapped to Cedar entities using mapping rules
   - Policy evaluation using mapped entities
   - Decision returned to component

### Performance Requirements

- Policy evaluation latency: P99 < 100ms
- Decision log ingestion: ≥ 1000 decisions/second per component
- Dashboard load time: < 3 seconds
- Real-time update latency: < 5 seconds
- Schema validation: < 500ms
- Formal analysis: < 10 seconds for typical policy sets

### Error Handling

- **Policy Evaluation Errors**: Logged with full context, returned as error decision
- **Token Validation Errors**: Logged with error type, returned as error decision
- **Schema Mismatch Errors**: Logged with missing entity/action details, returned as error decision
- **Network Errors**: Logs buffered locally in Cedarling, retried when connectivity restored
- **Lock Server Errors**: Cedarling continues with cached policies, retries log transmission
- **Hub System Errors**: Lock Server buffers logs, retries forwarding when connectivity restored

### Security Requirements

- Trusted issuer configuration SHALL be stored securely
- JWKS endpoints SHALL be validated before use
- Token validation SHALL use secure JWT libraries
- Decision logs SHALL not contain sensitive data
- Access to Agama Lab Frontend SHALL require authentication

## Summary: Minimum Valuable Agama GovOps (MVP)

**Included**

* **Write It Right:** Cedar policy authoring + formal analysis + gated release
* **Validate to Navigate:** minimal schema registry for entities/actions/tokens
* **Trust is a Must:** trusted issuer + claim-mapping management
* **Audit 'til You've Caught It:** live decision stream + minimal OSCAL mapping + evidence export
* A single KPI (OESR) + a single dashboard (Real-Time Governance Loop Dashboard)
* Proven against **1 AI agent, 1 MCP server, 1 OpenSearch DB**

**MVP Success Criteria**

1. ✅ Policies can be authored, validated, and released with formal analysis gating
2. ✅ Schemas can be registered and used for policy validation
3. ✅ Trusted issuers can be configured and tokens validated
4. ✅ Real-time policy enforcement works across all components
5. ✅ Decision logs are collected, displayed, and exportable
6. ✅ OESR KPI is calculated and displayed accurately
7. ✅ Evidence can be mapped to OSCAL controls and exported

**Out of Scope for MVP**

* Multi-tenant support
* Advanced analytics and reporting
* Automated remediation workflows
* Policy simulation and testing
* Advanced compliance frameworks beyond basic OSCAL mapping
* Multi-region deployment
* High availability and disaster recovery
* Advanced alerting and notification systems 
