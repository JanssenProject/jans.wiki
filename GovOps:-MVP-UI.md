# Agama Lab Frontend - MVP UI Design

## Overview

This document illustrates the user interface controls and workflows for the Agama Lab Frontend MVP. The MVP consists of four main sections:

1. **Policy Designer** - Author and validate Cedar policies with integration to Schema Registry for type-safe policy development
2. **Schema Registry** - Manage Protobuf schemas, versioning, and compatibility checking for structured policy data
3. **Compliance** - Map policies to OSCAL controls and export compliance evidence
4. **Dashboard** - Real-time monitoring of policy decisions, PESR KPI, and enforcement status

The Policy Designer integrates with the Schema Registry to allow users to select schema elements when authoring policies, ensuring type safety and validation throughout the policy development lifecycle.

```mermaid
graph TB
    subgraph App["Agama Lab Frontend Application"]
        NavBar[Navigation Bar]
        
        subgraph Sections["Main Sections"]
            PolicySection[Policy Designer Section]
            SchemaSection[Schema Registry Section]
            ComplianceSection[Compliance Section]
            DashboardSection[Dashboard Section]
        end
        
    end
    
    PolicySection --> PolicyListPage[Policy List Page]
    PolicySection --> PolicyEditorPage[Policy Editor Page]
    PolicySection --> CedarSchemaEditor[Cedar Schema Editor]
    PolicySection --> TrustEditor[Trusted Issuer Editor]
    PolicySection --> CedarAnalysis[Cedar Analysis Tools]

    
    SchemaSection --> SchemaListPage[Schema List Page]
    SchemaSection --> SchemaEditorPage[Schema Editor Page]
    SchemaSection --> SchemaVersionPage[Version Management Page]
    
    ComplianceSection --> ComplianceMappingPage[Control Mapping Page]
    ComplianceSection --> EvidencePage[Evidence Export Page]
    
    DashboardSection --> DashboardPage[Dashboard Page]
    DashboardPage --> DecisionView[Decision Stream View]
    DashboardPage --> KPIView[KPI View]
    
    PolicyEditorPage2 --> SchemaBrowser2[Schema Browser Component]
    SchemaBrowser2 --> SchemaAPI2[Schema Registry API]
    
    style PolicySection fill:#e1f5ff
    style SchemaSection fill:#e3f2fd
    style ComplianceSection fill:#e8f5e9
    style DashboardSection fill:#fff4e1
```

