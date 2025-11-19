# Design Document

## Overview

Agama GovOps is a comprehensive continuous governance platform that provides automated oversight, compliance monitoring, and policy enforcement for AI agents and infrastructure systems. The platform is built on a distributed architecture that combines real-time monitoring, policy enforcement, and centralized management capabilities.

The system integrates three core technologies:
- **Cedar-based authorization engine** (via Cedarling) for fine-grained policy enforcement
- **OSCAL compliance framework** for standardized compliance management
- **Hub System integration** for centralized log collection and policy distribution

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Agama Lab Frontend"
        PolicyDesigner[Policy Designer UI]
        SchemaEditor[Protobuf Schema Editor]
        TrustManager[Trust Management UI]
        FormalAnalysis[Cedar Formal Analysis UI]
    end
    
    subgraph "Agama GovOps Platform"
        AgamaLabAPI[Agama Lab API]
        PolicyEngine[Policy Management Engine]
        ComplianceEngine[Compliance Engine]
        AuditEngine[Audit & Analytics Engine]
        APIGateway[API Gateway]
    end
    
    subgraph "Analysis Services"
        CedarAnalyzer[Cedar Analysis Tools]
        ProtobufValidator[Protobuf Schema Validator]
        TrustValidator[Trust Relationship Validator]
    end
    
    subgraph "Version Control & Distribution"
        GitHub[GitHub Repository]
        GitHubReleases[GitHub Releases]
        HubSystem[Hub System]
    end
    
    subgraph "Distributed Infrastructure"
        Agent1[AI Agent 1 + Cedarling]
        Agent2[AI Agent 2 + Cedarling]
        Infra1[Infrastructure Component 1]
        Infra2[Infrastructure Component 2]
    end
    
    subgraph "Enterprise Systems"
        SIEM[Enterprise SIEM]
        CICD[CI/CD Pipelines]
        ExternalSystems[External Compliance Systems]
    end
    
    PolicyDesigner --> AgamaLabAPI
    SchemaEditor --> AgamaLabAPI
    TrustManager --> AgamaLabAPI
    FormalAnalysis --> AgamaLabAPI
    
    AgamaLabAPI --> CedarAnalyzer
    AgamaLabAPI --> ProtobufValidator
    AgamaLabAPI --> TrustValidator
    
    AgamaLabAPI --> GitHub
    AgamaLabAPI --> PolicyEngine
    AgamaLabAPI --> ComplianceEngine
    AgamaLabAPI --> AuditEngine
    
    GitHub --> GitHubReleases
    GitHubReleases --> HubSystem
    PolicyEngine --> HubSystem
    
    HubSystem --> Agent1
    HubSystem --> Agent2
    
    ComplianceEngine --> Infra1
    ComplianceEngine --> Infra2
    
    Agent1 --> SIEM
    Agent2 --> SIEM
    Infra1 --> SIEM
    Infra2 --> SIEM
    HubSystem --> SIEM
    
    APIGateway --> CICD
    APIGateway --> ExternalSystems
```

### Component Architecture

The platform follows a microservices architecture with the following core components:

1. **Agama Lab Frontend** - The primary user interface and customer experience front door
2. **Agama Lab API** - Backend services supporting the frontend and policy management
3. **Cedar Analysis Tools** - Formal reasoning and policy validation services
4. **Policy Management Engine** - Handles policy authoring, validation, and distribution
5. **Compliance Engine** - OSCAL-based compliance monitoring and reporting
6. **Audit & Analytics Engine** - Log processing, analysis, and reporting
7. **Hub System Integration** - Centralized log collection and policy distribution
8. **Distributed Cedarling Agents** - Embedded policy enforcement points

## Components and Interfaces

### Agama Lab Frontend

**Purpose**: The primary customer experience and front door for all governance operations

**Key Features**:
- **Policy Designer UI**: Visual policy authoring with Cedar syntax support and real-time validation
- **Protobuf Schema Editor**: Schema definition and validation for structured data types
- **Trust Management UI**: Configuration of trusted JWT token issuers and trust relationships
- **Cedar Formal Analysis UI**: Interface for formal reasoning, policy verification, and analysis results
- **Real-time Governance Dashboard**: Monitoring of AI agents, infrastructure, and policy violations

**Interfaces**:
- Modern React-based SPA with TypeScript
- WebSocket connections for real-time policy validation and analysis feedback
- REST API integration with Agama Lab API backend
- Integration with Cedar Analysis Tools for formal verification

### Agama Lab API

**Purpose**: Backend services supporting the frontend and providing policy management capabilities

**Key Features**:
- Policy authoring and validation services with GitHub integration
- Schema management and Protobuf validation
- Trust relationship management and JWT issuer configuration
- Integration with Cedar Analysis Tools for formal reasoning
- Real-time policy validation and syntax checking
- GitHub repository management for policy development
- GitHub Releases integration for versioned policy distribution

**Interfaces**:
- RESTful API for frontend integration
- GitHub API integration for policy storage and version control
- gRPC connections to Cedar Analysis Tools
- WebSocket support for real-time validation feedback
- Integration with Hub System for policy distribution via GitHub Releases

### Cedar Analysis Tools

**Purpose**: Provides formal reasoning and advanced policy verification capabilities

**Key Features**:
- **Formal Policy Verification**: Uses Rust Cedar engine with CVC5 SMT solver for mathematical proofs
- **Policy Error Analysis**: Detects potential runtime errors before deployment
- **Policy Set Behavior Analysis**: Determines if policies always allow/deny access
- **Cross-Policy Analysis**: Policy implication, equivalence, and disjoint detection
- **Multi-Store Analysis**: Strategic analysis across multiple policy stores
- **Symbolic Compilation**: Translates Cedar policies into SMT-friendly mathematical formulas

**Interfaces**:
- Containerized sidecar service to Agama Lab API
- RESTful API endpoints for various analysis operations
- Integration with CVC5 binary for SMT solving
- Support for both real-time and strategic analysis operations

### Policy Management Engine

**Purpose**: Manages the complete lifecycle of governance policies with GitHub and Hub System integration

**Key Features**:
- Cedar policy lifecycle management (create, update, version, deploy) with GitHub storage
- Policy conflict detection and resolution across multiple stores
- Policy testing and simulation against historical data
- GitHub-based version control with automated release management
- Integration with Hub System for policy distribution via GitHub Releases
- Support for multi-policy store operations with GitHub repository organization

**Interfaces**:
- Policy Authoring API (REST) integrated with Agama Lab API
- GitHub API integration for policy storage, versioning, and releases
- Policy Distribution Service (gRPC to Hub System) consuming GitHub Releases
- Policy Validation Engine with Cedar Analysis Tools integration
- Policy Simulation Engine with historical data replay capabilities
- Multi-store policy management using GitHub repository structure

### Compliance Engine

**Purpose**: Handles OSCAL-based compliance monitoring and reporting

**Key Features**:
- Infrastructure discovery and inventory
- OSCAL catalog, profile, and component definition management
- Automated compliance assessment
- Evidence collection and reporting

**Interfaces**:
- Infrastructure Discovery API (REST)
- OSCAL Document Management API (REST)
- Compliance Assessment Engine
- Report Generation Service

### Audit & Analytics Engine

**Purpose**: Processes and analyzes audit data from distributed sources

**Key Features**:
- Real-time log ingestion from Hub System
- Audit trail reconstruction and analysis
- Anomaly detection and alerting
- Compliance reporting and evidence generation

**Interfaces**:
- Log Ingestion API (streaming from Hub System)
- Analytics Query API (GraphQL)
- Alert Management API (REST)
- Report Export API (REST)

### Hub System Integration

**Purpose**: Provides policy distribution and log aggregation with GitHub-based versioning

**Key Features**:
- **GitHub-based Policy Distribution**: Consumes policy releases from GitHub Releases for distribution to Cedarling instances
- **Binary Policy Store Distribution**: Converts GitHub releases into binary policy stores for efficient distribution
- **Policy Version Management**: Manages policy versioning based on GitHub release tags and rollback capabilities
- **Log Aggregation**: Collects logs from Cedarling instances and forwards to enterprise SIEM systems
- **Resilient Communication**: Handles network partitions and connectivity issues gracefully

**Interfaces**:
- GitHub API integration for consuming releases and policy artifacts
- Policy Distribution API (HTTP/gRPC with binary release management)
- Log Forwarding API (integration with enterprise SIEM systems)
- Authentication and Authorization (OAuth 2.0 with JWT validation)
- Real-time Status Monitoring (WebSocket connections for system health)

### Enterprise SIEM Integration

**Purpose**: Provides centralized log collection and security monitoring for enterprise environments

**Key Features**:
- **Centralized Log Collection**: Receives logs from all Cedarling instances, Hub System, and infrastructure components
- **Security Event Correlation**: Correlates governance events with security incidents
- **Compliance Reporting**: Generates compliance reports based on governance audit trails
- **Threat Detection**: Identifies anomalous patterns in AI agent behavior and policy violations
- **Integration with Existing Security Infrastructure**: Works with existing enterprise security tools

**Interfaces**:
- Syslog/CEF integration for standard enterprise log formats
- REST API for custom log ingestion
- STIX/TAXII integration for threat intelligence
- Integration with popular SIEM platforms (Splunk, QRadar, Sentinel, etc.)

## Data Models

### Core Entities

```typescript
interface AIAgent {
  id: string;
  name: string;
  type: string;
  status: 'active' | 'inactive' | 'error';
  cedarlingInstanceId: string;
  lastHeartbeat: Date;
  governancePolicies: string[];
  complianceStatus: ComplianceStatus;
  hubSystemConnection: HubConnectionStatus;
}

interface InfrastructureComponent {
  id: string;
  name: string;
  type: 'compute' | 'network' | 'storage' | 'database';
  location: string;
  configuration: Record<string, any>;
  complianceFrameworks: string[];
  lastAssessment: Date;
  cedarlingInstances: string[];
}

interface GovernancePolicy {
  id: string;
  name: string;
  description: string;
  cedarPolicy: string;
  protobufSchema?: string;
  version: string;
  status: 'draft' | 'active' | 'deprecated';
  applicableAgents: string[];
  trustedIssuers: TrustedIssuer[];
  formalAnalysisResults?: FormalAnalysisResult;
  createdBy: string;
  createdAt: Date;
  lastModified: Date;
}

interface TrustedIssuer {
  id: string;
  name: string;
  issuerUrl: string;
  jwksEndpoint: string;
  supportedTokenTypes: string[];
  trustLevel: 'high' | 'medium' | 'low';
  validationRules: ValidationRule[];
}

interface FormalAnalysisResult {
  analysisId: string;
  timestamp: Date;
  analysisType: 'error_check' | 'always_allow' | 'always_deny' | 'implication' | 'equivalence';
  result: 'pass' | 'fail' | 'warning';
  details: string;
  counterexamples?: any[];
  suggestions?: string[];
}

interface PolicyStore {
  id: string;
  name: string;
  namespace: string;
  version: string;
  policies: GovernancePolicy[];
  schema: string;
  trustedIssuers: TrustedIssuer[];
  binaryHash: string;
  distributionStatus: 'pending' | 'distributed' | 'failed';
}

interface HubConnectionStatus {
  connected: boolean;
  lastSync: Date;
  logBufferSize: number;
  policyVersion: string;
  connectionHealth: 'healthy' | 'degraded' | 'disconnected';
}

interface AuditEvent {
  id: string;
  timestamp: Date;
  source: 'ai_agent' | 'infrastructure' | 'system';
  sourceId: string;
  eventType: string;
  decision?: 'allow' | 'deny';
  context: Record<string, any>;
  policyEvaluations: PolicyEvaluation[];
  hubSystemId?: string;
  cedarlingInstanceId: string;
}

interface ComplianceStatus {
  framework: string;
  status: 'compliant' | 'non_compliant' | 'unknown';
  lastAssessment: Date;
  violations: ComplianceViolation[];
  evidence: ComplianceEvidence[];
  oscalArtifacts: OSCALArtifact[];
}
```

### Policy Store Schema with Trust Management

```json
{
  "schema": {
    "entities": {
      "AIAgent": {
        "attributes": {
          "id": "String",
          "type": "String",
          "capabilities": "Set<String>",
          "riskLevel": "String",
          "certificationLevel": "String",
          "deploymentEnvironment": "String"
        }
      },
      "InfrastructureComponent": {
        "attributes": {
          "id": "String",
          "type": "String",
          "location": "String",
          "securityLevel": "String",
          "complianceFrameworks": "Set<String>",
          "dataClassification": "String"
        }
      },
      "GovernanceOfficer": {
        "memberOf": ["Role"],
        "attributes": {
          "clearanceLevel": "String",
          "department": "String",
          "certifications": "Set<String>"
        }
      },
      "TrustedIssuer": {
        "attributes": {
          "issuerUrl": "String",
          "trustLevel": "String",
          "supportedTokenTypes": "Set<String>",
          "validationRules": "Set<String>"
        }
      },
      "Role": {
        "attributes": {
          "permissions": "Set<String>",
          "restrictions": "Set<String>"
        }
      }
    },
    "actions": {
      "Execute": {
        "appliesTo": {
          "principal": ["AIAgent", "GovernanceOfficer"],
          "resource": ["InfrastructureComponent"],
          "context": {
            "trustedIssuer": "TrustedIssuer",
            "tokenValidation": "Boolean",
            "riskAssessment": "String"
          }
        }
      },
      "Access": {
        "appliesTo": {
          "principal": ["AIAgent"],
          "resource": ["InfrastructureComponent"],
          "context": {
            "dataClassification": "String",
            "complianceRequired": "Boolean"
          }
        }
      },
      "Govern": {
        "appliesTo": {
          "principal": ["GovernanceOfficer"],
          "resource": ["AIAgent", "InfrastructureComponent"],
          "context": {
            "policyVersion": "String",
            "analysisResults": "String"
          }
        }
      }
    }
  },
  "trustedIssuers": {
    "corporate_idp": {
      "name": "Corporate Identity Provider",
      "openid_configuration_endpoint": "https://idp.company.com/.well-known/openid-configuration",
      "token_metadata": {
        "access_token": {
          "entity_type_name": "AccessToken",
          "token_id": "jti",
          "workload_id": "client_id",
          "required_claims": ["exp", "iss", "aud"]
        },
        "id_token": {
          "entity_type_name": "IdToken", 
          "token_id": "jti",
          "user_id": "sub",
          "required_claims": ["exp", "iss", "sub"]
        }
      }
    }
  }
}
```

## Error Handling

### Error Categories

1. **Policy Errors**
   - Syntax errors in Cedar policies
   - Policy conflicts and contradictions
   - Policy deployment failures

2. **Compliance Errors**
   - OSCAL schema validation failures
   - Compliance framework mismatches
   - Evidence collection failures

3. **System Errors**
   - Hub System connectivity issues
   - Cedarling instance failures
   - Database connectivity problems

4. **Authorization Errors**
   - Invalid user permissions
   - Token validation failures
   - Policy evaluation errors

### Error Handling Strategy

```typescript
interface ErrorResponse {
  code: string;
  message: string;
  details?: Record<string, any>;
  timestamp: Date;
  requestId: string;
  remediation?: string;
}

// Example error handling for policy deployment
async function deployPolicy(policy: GovernancePolicy): Promise<DeploymentResult> {
  try {
    // Validate policy syntax
    await validateCedarPolicy(policy.cedarPolicy);
    
    // Check for conflicts
    await checkPolicyConflicts(policy);
    
    // Deploy to Hub System
    const result = await hubSystem.deployPolicy(policy);
    
    return { success: true, policyId: policy.id };
  } catch (error) {
    if (error instanceof PolicySyntaxError) {
      return {
        success: false,
        error: {
          code: 'POLICY_SYNTAX_ERROR',
          message: 'Invalid Cedar policy syntax',
          details: { line: error.line, column: error.column },
          remediation: 'Review Cedar policy syntax documentation'
        }
      };
    }
    // Handle other error types...
  }
}
```

## Testing Strategy

### Unit Testing

- **Policy Engine**: Test Cedar policy validation, conflict detection, and simulation
- **Compliance Engine**: Test OSCAL document processing and compliance assessment
- **Audit Engine**: Test log processing, analysis, and reporting functions
- **API Layer**: Test all REST and GraphQL endpoints

### Integration Testing

- **Hub System Integration**: Test policy distribution and log collection
- **Cedarling Integration**: Test policy enforcement and audit logging
- **External System Integration**: Test CI/CD pipeline integration and external APIs

### End-to-End Testing

- **Governance Workflows**: Test complete policy lifecycle from authoring to enforcement
- **Compliance Workflows**: Test infrastructure assessment and reporting
- **Incident Response**: Test alert generation and investigation workflows

### Performance Testing

- **Policy Evaluation**: Ensure sub-second response times for policy decisions
- **Log Processing**: Test high-volume log ingestion and processing
- **Dashboard Responsiveness**: Test real-time updates and query performance

### Security Testing

- **Authentication/Authorization**: Test user access controls and token validation
- **Policy Enforcement**: Test that policies cannot be bypassed
- **Audit Integrity**: Test that audit logs cannot be tampered with

### Test Data Management

```typescript
// Test policy store for development and testing
const testPolicyStore = {
  policies: [
    {
      id: "test-policy-1",
      cedar: `
        permit (
          principal == AIAgent::"test-agent",
          action == Action::"Execute",
          resource == InfrastructureComponent::"test-resource"
        ) when {
          principal.riskLevel == "low" &&
          resource.securityLevel == "standard"
        };
      `
    }
  ],
  entities: [
    {
      uid: { type: "AIAgent", id: "test-agent" },
      attrs: { riskLevel: "low", type: "classifier" }
    }
  ]
};
```

### Continuous Testing

- **Policy Regression Testing**: Automated testing of policy changes against historical decisions
- **Compliance Drift Detection**: Continuous monitoring of infrastructure compliance
- **Performance Monitoring**: Real-time monitoring of system performance metrics