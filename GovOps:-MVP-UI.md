# Agama Lab Frontend - MVP UI Design

## Overview

This document illustrates the user interface controls and workflows for the Agama Lab Frontend MVP. The MVP consists of four main sections:

1. **Policy Designer** - Author and validate Cedar policies with integration to Schema Registry for type-safe policy development
2. **Schema Registry** - Manage Protobuf schemas, versioning, and compatibility checking for structured policy data
3. **Compliance** - Map policies to OSCAL controls and export compliance evidence
4. **Dashboard** - Real-time monitoring of policy decisions, PESR KPI, and enforcement status

The Policy Designer integrates with the Schema Registry to allow users to select schema elements when authoring policies, ensuring type safety and validation throughout the policy development lifecycle.

## UI Navigation Structure

```mermaid
flowchart TD
    Start[Agama Lab Frontend] --> Nav[Navigation Bar]
    
    Nav --> PolicyDesigner[Policy Designer]
    Nav --> SchemaRegistry[Schema Registry]
    Nav --> Compliance[Compliance]
    Nav --> Dashboard[Dashboard]
    Nav --> Settings[Settings]
    
    PolicyDesigner --> PolicyList[Policy List View]
    PolicyDesigner --> CedarSchemaEditor[Cedar Schema Builder]
    PolicyDesigner --> PolicyEditor[Policy Editor]
    PolicyDesigner --> TrustedIssuer[Trusted Issuer Editor]
    PolicyDesigner --> PolicyAnalysis[Cedar Analysis Tools]
    
    SchemaRegistry --> SchemaList[Schema List View]
    SchemaRegistry --> SchemaEditor[Schema Editor]
    SchemaRegistry --> SchemaVersioning[Schema Versioning]
    SchemaRegistry --> SchemaCompatibility[Compatibility Checker]
    
    Compliance --> ControlMapping[Control Mapping Builder]
    Compliance --> EvidenceExport[Evidence Export]
    Compliance --> ComponentDefinitions[Component Definitions]
    
    Dashboard --> DecisionStream[Real-Time Decision Stream]
    Dashboard --> PESRKPI[PESR KPI Display]
    Dashboard --> PolicyStats[Policy Statistics]
    
    Settings --> GitHubConfig[GitHub Configuration]
    Settings --> UserPreferences[User Preferences]
    
    style PolicyDesigner fill:#e1f5ff
    style SchemaRegistry fill:#e3f2fd
    style Compliance fill:#e8f5e9
    style Dashboard fill:#fff4e1
    style Settings fill:#f3e5f5
```

## Policy Designer Integration with Schema Registry

```mermaid
flowchart LR
    A[Policy Designer] --> B[Policy Editor]
    B --> C[Schema Element Selector]
    
    C --> D[Query Schema Registry]
    D --> E[Schema Registry API]
    
    E --> F[Return Available Schemas]
    F --> G[Display Schema Browser]
    
    G --> H[User Selects Schema Element]
    H --> I[Insert into Policy Code]
    
    I --> J[Auto-complete with Schema Types]
    J --> K[Type Validation]
    
    K --> L{Valid?}
    L -->|Yes| M[Policy with Schema Reference]
    L -->|No| N[Show Type Error]
    
    N --> B
    M --> O[Save Policy]
    
    style C fill:#e3f2fd
    style E fill:#e3f2fd
    style M fill:#c8e6c9
    style N fill:#ffcdd2
```

## Policy Designer UI Flow

```mermaid
flowchart LR
    A[Policy List] --> B[Create New Policy]
    A --> C[Edit Existing Policy]
    
    B --> D[Policy Editor]
    C --> D
    
    D --> E[Real-Time Syntax Check]
    D --> F[Cedar Analysis]
    D --> G[Policy Validation]
    
    E --> H{Valid?}
    F --> I{No Conflicts?}
    G --> J{Passes Tests?}
    
    H -->|No| K[Show Syntax Errors]
    I -->|No| L[Show Conflict Warnings]
    J -->|No| M[Show Validation Errors]
    
    H -->|Yes| N[Ready to Save]
    I -->|Yes| N
    J -->|Yes| N
    
    K --> D
    L --> D
    M --> D
    
    N --> O[Save to GitHub]
    O --> P[Create Release]
    P --> Q[Distribute via Hub]
    
    style D fill:#e1f5ff
    style E fill:#fff4e1
    style F fill:#fff4e1
    style G fill:#fff4e1
    style N fill:#c8e6c9
    style O fill:#c8e6c9
```

## Policy Editor Interface Layout

```mermaid
graph TB
    subgraph Editor["Policy Editor Screen"]
        Header[Header: Policy Name & Actions]
        Tabs["Tab Bar: Policy, Entities, Schema"]
        LeftPanel[Left Panel: Policy List]
        CenterPanel[Center Panel: Code Editor]
        RightPanel[Right Panel: Validation Results]
        Footer[Footer: Status Bar]
    end
    
    Header --> SaveBtn[Save Button]
    Header --> ValidateBtn[Validate Button]
    Header --> AnalyzeBtn[Analyze Button]
    Header --> CommitBtn[Commit to GitHub]
    
    Tabs --> PolicyTab[Policy Tab]
    Tabs --> EntitiesTab[Entities Tab]
    Tabs --> SchemaTab[Schema Tab]
    
    CenterPanel --> CodeEditor[Cedar Code Editor]
    CodeEditor --> SyntaxHighlight[Syntax Highlighting]
    CodeEditor --> AutoComplete[Auto-complete]
    CodeEditor --> LineNumbers[Line Numbers]
    
    RightPanel --> ValidationStatus[Validation Status]
    RightPanel --> ErrorList[Error List]
    RightPanel --> WarningList[Warning List]
    RightPanel --> AnalysisResults[Analysis Results]
    
    Footer --> PolicyStatus[Policy Status: Valid/Invalid]
    Footer --> LastSaved[Last Saved: Timestamp]
    Footer --> GitHubStatus[GitHub Status: Synced/Unsynced]
    
    style CodeEditor fill:#263238,color:#fff
    style ValidationStatus fill:#c8e6c9
    style ErrorList fill:#ffcdd2
    style WarningList fill:#fff9c4
```

## Real-Time Policy Decisions Dashboard

```mermaid
graph TB
    subgraph Dashboard["Policy Decisions Dashboard"]
        TopBar[Top Bar: Filters & Controls]
        
        subgraph KPISection["KPI Section"]
            PESR[PESR KPI Card]
            PolicyVersion[Policy Version Status]
            EnforcementStatus[Enforcement Status]
        end
        
        subgraph DecisionStream["Decision Stream"]
            StreamHeader[Stream Header: Live Updates Toggle]
            DecisionList[Decision List View]
        end
        
        subgraph SidePanel["Side Panel"]
            TopPolicies[Top Policies Triggered]
            AgentStats[Agent Statistics]
            ActionBreakdown[Action Breakdown]
        end
    end
    
    PESR --> PESRValue[PESR: 98.5%]
    PESR --> PESRTrend[Trend: ↑ 0.2%]
    
    PolicyVersion --> CurrentVersion[Current: v1.2.3]
    PolicyVersion --> LatestVersion[Latest: v1.2.3]
    PolicyVersion --> VersionStatus[Status: Up to date]
    
    EnforcementStatus --> HealthyStatus[Status: Healthy]
    EnforcementStatus --> AgentCount[Active Agents: 12]
    
    DecisionList --> DecisionRow1[Decision Row 1: Permit]
    DecisionList --> DecisionRow2[Decision Row 2: Deny]
    DecisionList --> DecisionRow3[Decision Row 3: Error]
    
    DecisionRow1 --> Timestamp1[Timestamp]
    DecisionRow1 --> Agent1[Agent ID]
    DecisionRow1 --> Action1[Action]
    DecisionRow1 --> Resource1[Resource]
    DecisionRow1 --> Policy1[Policy ID]
    
    TopBar --> FilterAgent[Filter: Agent]
    TopBar --> FilterAction[Filter: Action]
    TopBar --> FilterResource[Filter: Resource]
    TopBar --> FilterDecision[Filter: Decision Type]
    TopBar --> TimeRange[Time Range Selector]
    
    style PESR fill:#c8e6c9
    style DecisionRow2 fill:#ffcdd2
    style DecisionRow3 fill:#fff9c4
    style HealthyStatus fill:#c8e6c9
```

## Decision Stream Component Detail

```mermaid
flowchart TD
    A[Decision Stream Component] --> B[WebSocket Connection]
    B --> C[Real-Time Updates]
    
    C --> D[Decision Event]
    D --> E{Event Type?}
    
    E -->|Permit| F[Green Indicator]
    E -->|Deny| G[Red Indicator]
    E -->|Error| H[Yellow Indicator]
    
    F --> I[Display Decision Row]
    G --> I
    H --> I
    
    I --> J[Timestamp]
    I --> K[Agent ID]
    I --> L[Action]
    I --> M[Resource]
    I --> N[Policy ID]
    I --> O[Decision Details]
    
    O --> P[Expandable Details Panel]
    P --> Q[Full Context]
    P --> R[Policy Evaluation Trace]
    P --> S[Entity Attributes]
    
    style F fill:#c8e6c9
    style G fill:#ffcdd2
    style H fill:#fff9c4
```

## Compliance Mapping UI Flow

```mermaid
flowchart TD
    A[Compliance Mapping View] --> B[Select Policy]
    B --> C[Policy List]
    
    C --> D[Choose Policy]
    D --> E[Policy Details Panel]
    
    E --> F[Map to OSCAL Control]
    F --> G[Control Selector]
    
    G --> H[Search Controls]
    G --> I[Browse by Framework]
    G --> J[Select from Catalog]
    
    H --> K[Control Selected]
    I --> K
    J --> K
    
    K --> L[Create Mapping]
    L --> M[Mapping Editor]
    
    M --> N[Policy ID]
    M --> O[Control ID]
    M --> P[Implementation Details]
    M --> Q[Evidence Requirements]
    
    P --> R[Save Mapping]
    Q --> R
    
    R --> S[Mapping Saved]
    S --> T[Export Evidence]
    
    T --> U[CSV Export]
    T --> V[JSON Export]
    
    style K fill:#c8e6c9
    style S fill:#c8e6c9
    style T fill:#fff4e1
```

## Compliance Mapping Interface Layout

```mermaid
graph TB
    subgraph ComplianceUI["Compliance Mapping Interface"]
        Header2[Header: Compliance Mappings]
        
        subgraph MainArea["Main Area"]
            LeftSide[Left: Policy List]
            CenterArea[Center: Mapping Editor]
            RightSide[Right: Control Browser]
        end
        
        Footer2[Footer: Export Options]
    end
    
    LeftSide --> PolicyList2[Policy List]
    PolicyList2 --> PolicyItem1[Policy 1: AI Agent Access]
    PolicyList2 --> PolicyItem2[Policy 2: Data Access]
    PolicyList2 --> PolicyItem3[Policy 3: Resource Management]
    
    CenterArea --> MappingForm[Mapping Form]
    MappingForm --> PolicyField[Policy: AI Agent Access]
    MappingForm --> ControlField[OSCAL Control: AC-3]
    MappingForm --> DescriptionField[Description]
    MappingForm --> EvidenceField[Evidence Requirements]
    
    RightSide --> FrameworkSelector[Framework Selector]
    FrameworkSelector --> NIST[NIST 800-53]
    FrameworkSelector --> ISO[ISO 27001]
    FrameworkSelector --> Custom[Custom Framework]
    
    RightSide --> ControlTree[Control Tree]
    ControlTree --> AccessControl[Access Control AC]
    ControlTree --> AuditLogging[Audit Logging AU]
    ControlTree --> SecurityAssessment[Security Assessment CA]
    
    AccessControl --> AC3[AC-3: Access Enforcement]
    AccessControl --> AC4[AC-4: Information Flow]
    
    Footer2 --> ExportCSV[Export CSV]
    Footer2 --> ExportJSON[Export JSON]
    Footer2 --> ViewMappings[View All Mappings]
    
    style MappingForm fill:#e1f5ff
    style ControlTree fill:#fff4e1
    style ExportCSV fill:#c8e6c9
    style ExportJSON fill:#c8e6c9
```

## GitHub Integration Workflow

```mermaid
sequenceDiagram
    participant User
    participant UI as Agama Lab Frontend
    participant API as Agama Lab API
    participant GitHub
    participant Hub as Hub System
    
    User->>UI: Edit Policy
    UI->>API: Validate Policy
    API->>UI: Validation Results
    
    User->>UI: Save Policy
    UI->>API: Save Policy Request
    API->>GitHub: Commit to Repository
    GitHub->>API: Commit Confirmation
    API->>UI: Save Success
    
    User->>UI: Create Release
    UI->>API: Create Release Request
    API->>GitHub: Create GitHub Release
    GitHub->>API: Release Created
    API->>Hub: Notify New Release
    Hub->>API: Release Acknowledged
    API->>UI: Release Created
    
    Hub->>Hub: Distribute to Cedarling
    Hub->>UI: Distribution Status
    UI->>User: Show Status Update
```

## Policy Validation Feedback Flow

```mermaid
flowchart TD
    A[User Types in Editor] --> B[Debounce Timer: 500ms]
    B --> C[Send to Validation API]
    
    C --> D{Validation Result}
    
    D -->|Syntax Error| E[Syntax Error Panel]
    D -->|Semantic Error| F[Semantic Error Panel]
    D -->|Conflict Detected| G[Conflict Warning Panel]
    D -->|Valid| H[Success Indicator]
    
    E --> I[Error List]
    I --> J[Error: Line 5, Column 12]
    I --> K[Error: Missing semicolon]
    J --> L[Click to Navigate]
    K --> L
    
    F --> M[Semantic Error List]
    M --> N[Error: Undefined entity type]
    M --> O[Error: Invalid action]
    
    G --> P[Conflict Warning List]
    P --> Q[Warning: Policy overlap detected]
    P --> R[Warning: Always-allow pattern]
    
    H --> S[Green Checkmark]
    H --> T[Ready to Save]
    
    C --> U[Cedar Analysis]
    U --> V{Analysis Result}
    
    V -->|Always Allow| W[Warning: Policy always permits]
    V -->|Always Deny| X[Warning: Policy always denies]
    V -->|Unreachable| Y[Info: Unreachable rule]
    V -->|Safe| Z[Analysis Passed]
    
    style H fill:#c8e6c9
    style E fill:#ffcdd2
    style F fill:#ffcdd2
    style G fill:#fff9c4
    style W fill:#fff9c4
    style X fill:#fff9c4
```

## Dashboard Filtering and Search

```mermaid
flowchart LR
    A[Dashboard View] --> B[Filter Panel]
    
    B --> C[Agent Filter]
    B --> D[Action Filter]
    B --> E[Resource Filter]
    B --> F[Decision Type Filter]
    B --> G[Time Range Filter]
    
    C --> H[Multi-select Dropdown]
    D --> I[Multi-select Dropdown]
    E --> J[Search Input]
    F --> K[Checkboxes: Permit/Deny/Error]
    G --> L[Date Range Picker]
    
    H --> M[Apply Filters]
    I --> M
    J --> M
    K --> M
    L --> M
    
    M --> N[Filtered Decision Stream]
    N --> O[Update PESR KPI]
    N --> P[Update Statistics]
    
    B --> Q[Clear Filters]
    Q --> R[Reset to Default View]
    
    style M fill:#c8e6c9
    style N fill:#e1f5ff
```

## Policy Store Status Indicators

```mermaid
graph TB
    subgraph StatusPanel["Policy Store Status Panel"]
        VersionInfo[Version Information]
        DistributionStatus[Distribution Status]
        EnforcementHealth[Enforcement Health]
    end
    
    VersionInfo --> CurrentVer[Current Version: v1.2.3]
    VersionInfo --> LatestVer[Latest Version: v1.2.3]
    VersionInfo --> VersionDiff[Status: Up to date ✓]
    
    DistributionStatus --> AgentsTotal[Total Agents: 12]
    DistributionStatus --> AgentsUpdated[Updated: 12]
    DistributionStatus --> AgentsPending[Pending: 0]
    DistributionStatus --> DistributionHealth[Health: 100% ✓]
    
    EnforcementHealth --> ActiveEnforcement[Active Enforcement: Yes]
    EnforcementHealth --> DecisionRate[Decisions/min: 1,234]
    EnforcementHealth --> ErrorRate[Error Rate: 0.5%]
    EnforcementHealth --> HealthStatus[Status: Healthy ✓]
    
    VersionDiff --> Green1[Green Indicator]
    DistributionHealth --> Green2[Green Indicator]
    HealthStatus --> Green3[Green Indicator]
    
    style Green1 fill:#c8e6c9
    style Green2 fill:#c8e6c9
    style Green3 fill:#c8e6c9
```

## User Interaction States

```mermaid
stateDiagram-v2
    [*] --> Idle
    
    Idle --> Editing: User opens policy editor
    Editing --> Validating: User types (debounced)
    Validating --> Valid: Validation passes
    Validating --> Invalid: Validation fails
    
    Valid --> Saving: User clicks Save
    Invalid --> Editing: User fixes errors
    
    Saving --> Saved: Save successful
    Saving --> SaveError: Save fails
    
    Saved --> Committing: User commits to GitHub
    SaveError --> Editing: User retries
    
    Committing --> Committed: Commit successful
    Committing --> CommitError: Commit fails
    
    Committed --> Releasing: User creates release
    CommitError --> Editing: User retries
    
    Releasing --> Released: Release created
    Releasing --> ReleaseError: Release fails
    
    Released --> Distributing: Hub distributes
    ReleaseError --> Editing: User retries
    
    Distributing --> Distributed: Distribution complete
    Distributed --> Idle
    
    note right of Valid
        Green indicator shown
        Save button enabled
    end note
    
    note right of Invalid
        Red indicator shown
        Error list displayed
        Save button disabled
    end note
```

## Component Hierarchy

```mermaid
graph TD
    A[Agama Lab Frontend App] --> B[Layout Component]
    
    B --> C[Navigation Bar]
    B --> D[Main Content Area]
    B --> E[Status Bar]
    
    C --> F[Policy Designer Link]
    C --> G[Schema Registry Link]
    C --> H[Compliance Link]
    C --> I[Dashboard Link]
    C --> J[Settings Link]
    
    D --> K{Current Route}
    
    K -->|/policies| L[Policy List Component]
    K -->|/policies/:id| M[Policy Editor Component]
    K -->|/schemas| N[Schema List Component]
    K -->|/schemas/:id| O[Schema Editor Component]
    K -->|/compliance| P[Compliance Mapping Component]
    K -->|/dashboard| Q[Dashboard Component]
    
    L --> R[Policy Card Component]
    R --> S[Policy Metadata]
    R --> T[Policy Actions]
    
    M --> U[Code Editor Component]
    M --> V[Validation Panel Component]
    M --> W[Analysis Results Component]
    M --> X[GitHub Actions Component]
    M --> Y[Schema Selector Component]
    
    N --> Z[Schema Card Component]
    Z --> AA[Schema Metadata]
    Z --> AB[Schema Actions]
    
    O --> AC[Protobuf Editor Component]
    O --> AD[Schema Validation Panel]
    O --> AE[Version History Component]
    O --> AF[Compatibility Checker Component]
    
    P --> AG[Policy Selector Component]
    P --> AH[Control Browser Component]
    P --> AI[Mapping Editor Component]
    P --> AJ[Export Component]
    
    Q --> AK[PESR KPI Component]
    Q --> AL[Decision Stream Component]
    Q --> AM[Filter Panel Component]
    Q --> AN[Statistics Panel Component]
    
    U --> AO[Monaco Editor]
    U --> AP[Syntax Highlighter]
    U --> AQ[Schema Auto-complete]
    
    V --> AR[Error List]
    V --> AS[Warning List]
    V --> AT[Success Indicator]
    
    Y --> AU[Schema Browser]
    Y --> AV[Schema Tree View]
    Y --> AW[Schema Field Selector]
    
    AL --> AX[Decision Row Component]
    AX --> AY[Decision Badge]
    AX --> AZ[Decision Details]
    
    style M fill:#e1f5ff
    style O fill:#e3f2fd
    style P fill:#e8f5e9
    style Q fill:#fff4e1
    style Y fill:#e3f2fd
```

## Data Flow: Policy Authoring to Distribution

```mermaid
flowchart TD
    A[User Input in Editor] --> B[Local State Update]
    B --> C[Debounced Validation Request]
    
    C --> D[Agama Lab API]
    D --> E[Cedar Analysis Tools]
    E --> F[Validation Response]
    
    F --> G{Valid?}
    G -->|Yes| H[Update UI: Valid State]
    G -->|No| I[Update UI: Error State]
    
    H --> J[User Clicks Save]
    J --> K[Save to Local Storage]
    K --> L[Commit to GitHub]
    
    L --> M[GitHub API]
    M --> N{Success?}
    N -->|Yes| O[Update UI: Saved]
    N -->|No| P[Update UI: Error]
    
    O --> Q[User Creates Release]
    Q --> R[GitHub Release API]
    R --> S[Release Created]
    
    S --> T[Hub System Polls GitHub]
    T --> U[Hub Detects New Release]
    U --> V[Hub Downloads Release]
    V --> W[Hub Distributes to Cedarling]
    
    W --> X[Cedarling Updates Policy Store]
    X --> Y[Dashboard Shows New Version]
    
    style H fill:#c8e6c9
    style I fill:#ffcdd2
    style O fill:#c8e6c9
    style P fill:#ffcdd2
    style Y fill:#c8e6c9
```

## Real-Time Dashboard Data Flow

```mermaid
sequenceDiagram
    participant User
    participant Dashboard as Dashboard UI
    participant API as Dashboard API
    participant Hub as Hub System
    participant Cedarling as Cedarling Instances
    
    User->>Dashboard: Open Dashboard
    Dashboard->>API: Request Recent Decisions
    API->>Hub: Query Decision Logs
    Hub->>API: Return Decision Logs
    API->>Dashboard: Return Decisions
    
    Dashboard->>Dashboard: Calculate PESR KPI
    Dashboard->>Dashboard: Render Decision Stream
    
    Dashboard->>API: Establish WebSocket Connection
    API->>Hub: Subscribe to Decision Stream
    
    loop Real-Time Updates
        Cedarling->>Hub: Send Decision Log
        Hub->>API: Push Decision Event
        API->>Dashboard: WebSocket Message
        Dashboard->>Dashboard: Update Decision Stream
        Dashboard->>Dashboard: Recalculate PESR
    end
    
    User->>Dashboard: Apply Filters
    Dashboard->>API: Filtered Query
    API->>Hub: Filtered Log Query
    Hub->>API: Filtered Results
    API->>Dashboard: Filtered Decisions
    Dashboard->>Dashboard: Update Display
```

## Schema Registry Overview

```mermaid
flowchart TD
    A[Schema Registry Main View] --> B[Schema List]
    A --> C[Create New Schema]
    A --> D[Import Schema]
    
    B --> E[Schema Card]
    E --> F[Schema Name]
    E --> G[Version]
    E --> H[Last Updated]
    E --> I[Usage Count]
    
    E --> J[View Schema]
    E --> K[Edit Schema]
    E --> L[Create New Version]
    E --> M[View Compatibility]
    
    C --> N[Schema Editor]
    D --> O[Upload Protobuf File]
    O --> P[Validate Schema]
    P --> Q{Valid?}
    Q -->|Yes| N
    Q -->|No| R[Show Errors]
    
    N --> S[Define Message Types]
    N --> T[Define Fields]
    N --> U[Set Field Types]
    N --> V[Add Documentation]
    
    S --> W[Save Schema]
    T --> W
    U --> W
    V --> W
    
    W --> X[Version Schema]
    X --> Y[Check Compatibility]
    Y --> Z{Compatible?}
    Z -->|Yes| AA[Publish to Registry]
    Z -->|No| AB[Show Breaking Changes]
    
    style N fill:#e3f2fd
    style AA fill:#c8e6c9
    style AB fill:#ffcdd2
```

## Schema Registry Interface Layout

```mermaid
graph TB
    subgraph SchemaRegistryUI["Schema Registry Interface"]
        Header3[Header: Schema Registry]
        
        subgraph Toolbar["Toolbar"]
            CreateBtn[Create Schema Button]
            ImportBtn[Import Schema Button]
            SearchBox[Search Schemas]
            FilterBtn[Filter Button]
        end
        
        subgraph MainContent2["Main Content Area"]
            SchemaListPanel[Left: Schema List]
            SchemaEditorPanel[Center: Schema Editor]
            SchemaDetailsPanel[Right: Schema Details]
        end
        
        Footer3[Footer: Status & Actions]
    end
    
    SchemaListPanel --> SchemaCard1[Schema Card 1]
    SchemaListPanel --> SchemaCard2[Schema Card 2]
    SchemaListPanel --> SchemaCard3[Schema Card 3]
    
    SchemaCard1 --> SchemaName1[Schema Name]
    SchemaCard1 --> Version1[Version: v1.0.0]
    SchemaCard1 --> UsageCount1[Used by 5 policies]
    SchemaCard1 --> LastModified1[Modified: 2 days ago]
    
    SchemaEditorPanel --> ProtobufEditor[Protobuf Editor]
    ProtobufEditor --> SyntaxHighlight2[Syntax Highlighting]
    ProtobufEditor --> AutoComplete2[Auto-complete]
    ProtobufEditor --> Validation2[Real-time Validation]
    
    SchemaDetailsPanel --> SchemaInfo[Schema Information]
    SchemaDetailsPanel --> VersionHistory[Version History]
    SchemaDetailsPanel --> CompatibilityStatus[Compatibility Status]
    SchemaDetailsPanel --> UsagePolicies[Policies Using Schema]
    
    Footer3 --> SaveSchemaBtn[Save Schema]
    Footer3 --> ValidateSchemaBtn[Validate]
    Footer3 --> CreateVersionBtn[Create Version]
    Footer3 --> PublishBtn[Publish to Registry]
    
    style ProtobufEditor fill:#263238,color:#fff
    style CompatibilityStatus fill:#fff4e1
    style SaveSchemaBtn fill:#c8e6c9
```

## Schema Versioning and Compatibility

```mermaid
flowchart TD
    A[Schema v1.0.0] --> B[User Creates v1.1.0]
    
    B --> C[Schema Changes]
    C --> D[Add Field]
    C --> E[Remove Field]
    C --> F[Modify Field Type]
    C --> G[Change Field Number]
    
    D --> H[Compatibility Check]
    E --> H
    F --> H
    G --> H
    
    H --> I{Compatible?}
    
    I -->|Yes - Backward Compatible| J[Allow Version Creation]
    I -->|No - Breaking Change| K[Show Breaking Changes]
    
    J --> L[Create v1.1.0]
    L --> M[Update Policies Using Schema]
    
    K --> N[Breaking Changes List]
    N --> O[Field Removed: user.email]
    N --> P[Type Changed: user.id string -> int]
    N --> Q[Field Number Changed: user.name]
    
    O --> R[User Decision]
    P --> R
    Q --> R
    
    R --> S{Proceed?}
    S -->|Yes| T[Create v2.0.0 - Major Version]
    S -->|No| U[Cancel - Keep v1.0.0]
    
    T --> V[Notify Policy Authors]
    V --> W[Update Required Policies]
    
    M --> X[Schema Published]
    W --> X
    
    style J fill:#c8e6c9
    style K fill:#ffcdd2
    style T fill:#fff9c4
    style X fill:#c8e6c9
```

## Policy Designer Schema Selection Flow

```mermaid
sequenceDiagram
    participant User
    participant PolicyEditor as Policy Editor
    participant SchemaSelector as Schema Selector
    participant SchemaAPI as Schema Registry API
    participant PolicyValidator as Policy Validator
    
    User->>PolicyEditor: Open Policy Editor
    PolicyEditor->>SchemaSelector: Load Available Schemas
    SchemaSelector->>SchemaAPI: Fetch Schema List
    SchemaAPI->>SchemaSelector: Return Schema List
    
    User->>PolicyEditor: Type entity reference
    PolicyEditor->>SchemaSelector: Show Schema Browser
    SchemaSelector->>User: Display Schema Tree
    
    User->>SchemaSelector: Select Schema Element
    SchemaSelector->>SchemaAPI: Get Schema Details
    SchemaAPI->>SchemaSelector: Return Schema Definition
    
    SchemaSelector->>PolicyEditor: Insert Schema Reference
    PolicyEditor->>PolicyEditor: Update Code with Type Info
    
    User->>PolicyEditor: Continue Editing
    PolicyEditor->>PolicyValidator: Validate with Schema
    PolicyValidator->>SchemaAPI: Verify Schema Types
    SchemaAPI->>PolicyValidator: Type Validation Result
    
    PolicyValidator->>PolicyEditor: Show Type Errors (if any)
    PolicyEditor->>User: Display Validation Status
```

## Schema Registry - Schema Browser Component

```mermaid
graph TB
    subgraph SchemaBrowser["Schema Browser Panel"]
        SearchBar[Search Bar]
        SchemaTree[Schema Tree View]
        SchemaDetails[Schema Details Panel]
    end
    
    SearchBar --> SearchInput[Search Input]
    SearchBar --> FilterType[Filter by Type]
    SearchBar --> FilterVersion[Filter by Version]
    
    SchemaTree --> RootNode[Schemas Root]
    RootNode --> Schema1[User Schema]
    RootNode --> Schema2[Resource Schema]
    RootNode --> Schema3[Action Schema]
    
    Schema1 --> UserV1[User v1.0.0]
    Schema1 --> UserV2[User v2.0.0]
    
    UserV1 --> UserFields1[User Fields]
    UserFields1 --> UserId1[id: string]
    UserFields1 --> UserName1[name: string]
    UserFields1 --> UserEmail1[email: string]
    
    UserV2 --> UserFields2[User Fields]
    UserFields2 --> UserId2[id: string]
    UserFields2 --> UserName2[name: string]
    UserFields2 --> UserEmail2[email: string]
    UserFields2 --> UserRole2[role: string - NEW]
    
    SchemaDetails --> SchemaName[Schema Name]
    SchemaDetails --> SchemaVersion[Version]
    SchemaDetails --> FieldList[Field List]
    SchemaDetails --> TypeInfo[Type Information]
    SchemaDetails --> Documentation[Documentation]
    SchemaDetails --> InsertBtn[Insert into Policy]
    
    InsertBtn --> PolicyEditor[Policy Editor]
    
    style SchemaTree fill:#e3f2fd
    style InsertBtn fill:#c8e6c9
    style UserRole2 fill:#fff9c4
```

## Schema Registry - Policy Integration

```mermaid
flowchart TD
    A[Policy Editor] --> B[User Types Entity Reference]
    
    B --> C{Entity Type?}
    C -->|Known Type| D[Auto-complete from Schema]
    C -->|Unknown Type| E[Show Schema Selector]
    
    D --> F[Suggest Schema Fields]
    F --> G[User Selects Field]
    G --> H[Insert into Policy]
    
    E --> I[Open Schema Browser]
    I --> J[User Browses Schemas]
    J --> K[User Selects Schema]
    K --> L[Load Schema Definition]
    
    L --> M[Display Schema Fields]
    M --> N[User Selects Field]
    N --> H
    
    H --> O[Update Policy Code]
    O --> P[Validate Policy with Schema]
    
    P --> Q{Valid?}
    Q -->|Yes| R[Policy Valid]
    Q -->|No| S[Show Type Error]
    
    S --> T[Highlight Error Location]
    T --> U[Suggest Schema Fix]
    U --> B
    
    R --> V[Save Policy]
    V --> W[Policy References Schema]
    
    style E fill:#e3f2fd
    style I fill:#e3f2fd
    style R fill:#c8e6c9
    style S fill:#ffcdd2
```

## Complete Application Structure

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
        
        FooterBar[Application Footer]
    end
    
    PolicySection --> PolicyListPage[Policy List Page]
    PolicySection --> PolicyEditorPage[Policy Editor Page]
    PolicySection --> PolicyEditorPage2[Schema Integration in Editor]
    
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

