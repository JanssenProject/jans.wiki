# Requirements Document

## Introduction

This feature extends the Cedarling authorization engine to accept multiple JWT tokens in a single authorization request. Currently, the Cedarling only accepts one token per type (e.g., one access_token or one id_token) per request. This limitation prevents real-world scenarios where users or workloads need to present multiple tokens from different issuers.

The solution introduces a new `authorize_multi_issuer` method that accepts an array of JWT tokens, each with an explicit mapping type (like "Jans::Access_Token" or custom types like "Acme::DolphinToken"). The system validates all tokens, dynamically creates Cedar entities for each token type, and joins tokens of the same type from the same issuer for efficient policy evaluation. This enables complex authorization scenarios involving multiple token sources.

## Requirements

### Requirement 1: Multi-Token Support

**User Story:** As a developer integrating with the Cedarling, I want to send multiple tokens of the same or different types in a single authorization request, so that I can support complex authorization scenarios involving multiple issuers and token types.

#### Acceptance Criteria

1. WHEN a developer calls the new multi-token authorization method THEN the system SHALL accept an array of tokens with their associated types
2. WHEN multiple tokens of the same type are provided THEN the system SHALL process all tokens rather than only the last one
3. WHEN tokens from different issuers are provided THEN the system SHALL validate and process each token according to its issuer's configuration
4. WHEN no tokens are provided in the array THEN the system SHALL return an appropriate error response

### Requirement 2: Dynamic Token Type Mapping

**User Story:** As a policy author, I want to define custom token types beyond the standard ones (access_token, id_token, etc.), so that I can create policies for domain-specific tokens like "dolphin_token" or "healthcare_consent_token".

#### Acceptance Criteria

1. WHEN a custom token type is provided THEN the system SHALL map the token claims to the corresponding Cedar schema defined in the policy store
2. WHEN a token type is not recognized THEN the system SHALL attempt to infer the type from token contents or return an appropriate error
3. WHEN standard token types (id_token, access_token, userinfo_token, tx_token) are used THEN the system SHALL apply their base schema plus any additional claims
4. WHEN token type mapping fails THEN the system SHALL provide clear error messages indicating the mapping failure

### Requirement 3: Enhanced Policy Evaluation with Ergonomic Syntax

**User Story:** As a policy author, I want to write Cedar policies that can reason about multiple tokens using ergonomic syntax, so that I can create complex authorization rules that are easy to read and maintain.

#### Acceptance Criteria

1. WHEN multiple tokens are provided THEN policies SHALL have access to a flattened token collection context with predictable field names
2. WHEN policies reference token-specific attributes THEN the system SHALL provide access via syntax like `context.token_collection.dolphin_sea_access_token.claims.scope`
3. WHEN policies need to validate token combinations THEN the system SHALL support cross-token validation using the flattened structure
4. WHEN policies check for token existence THEN the system SHALL support syntax like `context.token_collection has "google_com_access_token"`

### Requirement 4: Token Array API Design

**User Story:** As a developer, I want a simple and intuitive API for sending multiple tokens with explicit mapping information, so that I can easily integrate multi-token authorization into my applications.

#### Acceptance Criteria

1. WHEN sending tokens THEN the API SHALL accept an array format like `[{"mapping": "Jans::Access_Token", "payload": "eyJhb...."}, {"mapping": "Acme::DolphinToken", "payload": "e3gh3...."}]`
2. WHEN mapping is provided THEN the system SHALL use it to create the appropriate Cedar entity type
3. WHEN arbitrary mapping types are used (e.g., "Acme::DolphinToken") THEN the system SHALL dynamically create entities without requiring pre-defined schemas
4. WHEN issuer information is needed THEN the system SHALL extract it from the `iss` claim in each JWT payload

### Requirement 5: Dynamic Entity Creation and Token Joining

**User Story:** As a policy evaluation engine, I want to dynamically create Cedar entities from any token mapping type and join tokens of the same type from the same issuer, so that policies can efficiently query token information with predictable naming.

#### Acceptance Criteria

1. WHEN tokens are processed THEN the system SHALL create Cedar entities dynamically based on the mapping string without requiring pre-defined entity types
2. WHEN multiple tokens of the same type from the same issuer are provided THEN the system SHALL join them into a single entity with aggregated claims
3. WHEN joining tokens THEN the system SHALL merge compatible claims (like scopes), preserve common claims, use latest expiration time, and use earliest issued time
4. WHEN creating token collections THEN the system SHALL use flattened naming convention like `{issuer_domain}_{token_type_simplified}` (e.g., "dolphin_sea_access_token", "google_com_id_token")

### Requirement 6: Error Handling and Validation

**User Story:** As a developer, I want clear error log messages when token processing fails, so that I can quickly identify and resolve integration issues.

#### Acceptance Criteria

1. WHEN token validation fails THEN the system SHALL provide specific error messages indicating which token and what validation failed
2. WHEN token parsing fails THEN the system SHALL indicate the problematic token and parsing error
3. WHEN issuer validation fails THEN the system SHALL specify which issuer configuration is missing or invalid
4. WHEN policy evaluation encounters token-related errors THEN the system SHALL provide context about which tokens were involved

### Requirement 7: Federation and Multi-Issuer Scenarios

**User Story:** As a developer integrating with the Cedarling in a federated environment, I want to present tokens from multiple identity providers in a single request, so that I can access resources that require validation from multiple sources.

#### Acceptance Criteria

1. WHEN tokens from multiple issuers are provided THEN the system SHALL validate each against its respective issuer configuration
2. WHEN federation scenarios require multiple ID tokens THEN the system SHALL support validation of tokens from different identity providers
3. WHEN cross-issuer validation is needed THEN policies SHALL be able to reference claims from tokens issued by different providers
4. WHEN issuer trust relationships exist THEN the system SHALL respect configured trust policies

### Requirement 8: Performance and Scalability

**User Story:** As a system administrator, I want multi-token authorization to perform efficiently, so that it doesn't significantly impact application response times.

#### Acceptance Criteria

1. WHEN processing multiple tokens THEN the system SHALL validate tokens in parallel where possible
2. WHEN token caching is available THEN the system SHALL leverage caching to avoid redundant validation
3. WHEN large numbers of tokens are provided THEN the system SHALL handle them efficiently without memory issues
4. WHEN performance monitoring is enabled THEN the system SHALL provide metrics on multi-token processing times

### Requirement 9: Token Processing Workflow

**User Story:** As a developer integrating with the Cedarling, I want the Cedarling to follow a consistent three-phase token validation workflow for processing multiple tokens, so that all valid tokens are properly processed while invalid tokens are excluded without blocking execution.

#### Acceptance Criteria

1. WHEN tokens are received THEN the system SHALL perform signature validation to verify JWT cryptographic integrity using existing Cedarling token validation capabilities
2. WHEN signature validation passes THEN the system SHALL perform content validation checking standard JWT claims like `exp`, `nbf`, `iat`, and other time-based constraints
3. WHEN content validation passes THEN the system SHALL perform status check against OAuth Status List JWT to verify the token is active and not revoked
4. WHEN any validation phase fails for a token THEN the system SHALL log the specific validation failure with detailed explanation but SHALL continue processing remaining tokens
5. WHEN a token fails any validation phase THEN the system SHALL NOT include the failed token in Cedar entity mapping or memory
6. WHEN token joining occurs and some tokens fail validation THEN the system SHALL proceed with joining only the valid tokens without blocking execution
7. WHEN extracting claims from valid tokens THEN the system SHALL preserve all JWT claims without interpretation as raw data
8. WHEN creating entities THEN the system SHALL convert all JWT claims to Cedar-compatible attributes in a generic Token entity structure

# Design Document: authorize_multi_issuer Interface

## Overview

The authorize_multi_issuer interface is a Cedar-based authorization system that processes multiple JWT tokens from various issuers and maps them to Cedar entities for policy evaluation. The system is designed to be flexible and extensible, handling arbitrary token mappings (like "Acme::DolphinToken") without pre-defining all possible token types.

The interface accepts an array of token objects, validates them through a three-phase process (signature, content, status), extracts claims, and creates individual Cedar entities for each token. The system then joins tokens of the same type from the same issuer, aggregating compatible claims (like scopes) while preserving common claims, to create a single queryable token entity per issuer/type combination.

### Example Input JSON

Developer sends an Array of all the tokens:

```json
[
  {"mapping": "Jans::Tx_token", "payload": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9..."},
  {"mapping": "Jans::Tx_token", "payload": "ey97df42637ce64a1c9bb38067d3957054..."},
  {"mapping": "Jans::Access_Token", "payload": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."},
  {"mapping": "Jans::Access_Token", "payload": "ey84351930d3504880b4cec36c828ff7d7..."},
  {"mapping": "Jans::Passkey_Authenticator_Attestation", "payload": "ey1b6cfMef21084633a77fae9dT1b6cefe..."},
  {"mapping": "Jans::Id_token", "payload": "eyJhbGciOiJFZERTQSIsInR5cCI6IkpXVCJ9..."},
  {"mapping": "Jans::Userinfo_token", "payload": "eyJhbGciOiJFZERTQSIsInR5cCI6IkpXVCJ9..."}
]
```

## Architecture

### High-Level Flow

```
Input: Array of Token Objects
↓
Three-Phase Token Validation (Signature → Content → Status)
↓
Dynamic Cedar Entity Creation
↓
Token Collection Assembly with Joining
↓
Policy Evaluation
↓
Authorization Decision
```

### Core Components

1. **Token Processor**: Validates tokens through three-phase validation process
2. **Dynamic Entity Factory**: Creates Cedar entities for any token mapping type
3. **Token Collection Builder**: Assembles tokens into queryable collections with joining logic
4. **Policy Engine**: Evaluates Cedar policies against individual and joined tokens
5. **Response Handler**: Formats authorization decisions and error messages

## Components and Interfaces

### Input Interface

```typescript
interface TokenInput {
  mapping: string;  // e.g., "Jans::Access_Token", "Acme::DolphinToken"
  payload: string;  // JWT token string
}

interface AuthorizeMultiIssuerRequest {
  tokens: TokenInput[];
  resource?: ResourceContext;
  action?: string;
  context?: string;
}
```

### Token Processor

**Responsibilities:**
- Perform three-phase token validation
- Handle validation failures gracefully
- Extract raw claims without interpretation

**Three-Phase Validation Process:**

1. **Signature Validation**: Verify JWT cryptographic integrity using existing Cedarling capabilities
2. **Content Validation**: Check standard JWT claims (`exp`, `nbf`, `iat`, time-based constraints)
3. **Status Check**: Validate against OAuth Status List JWT to ensure token is active and not revoked

**Failure Handling:**
- Log specific validation failures with detailed explanations
- Continue processing remaining tokens when individual tokens fail
- Exclude failed tokens from Cedar entity mapping and memory
- Do not block execution due to individual token failures

### Dynamic Entity Factory

**Responsibilities:**
- Create Cedar entities for any token mapping type
- Convert JWT claims to Cedar-compatible attributes
- Handle unknown/custom token types dynamically

**Key Features:**
- No pre-defined entity types - creates entities based on mapping string
- Preserves all JWT claims as entity attributes
- Handles arbitrary claim structures
- Creates joined token entities with predictable field names

### Token Collection Builder

**Responsibilities:**
- Organize tokens into collections by issuer and token type
- Join tokens of the same type from the same issuer
- Create queryable token collections with flattened naming
- Handle validation failures during joining process

**Key Features:**
- Groups tokens by issuer (e.g., all tokens with `iss` "idp.dolphin.sea" together)
- Joins tokens of the same type from the same issuer into single entities
- Aggregates compatible claims (like scopes) while preserving common claims
- Creates flattened field names for ergonomic policy syntax
- Continues joining with valid tokens even if some tokens fail validation
- Supports N tokens of any type

## Data Models

### Dynamic Cedar Entity Approach

Instead of pre-defining entity types, the system creates Cedar entities dynamically based on the token mapping. This allows for arbitrary token types like "Acme::DolphinToken" without schema modifications.

### Generic Token Entity Structure

Each token becomes a Cedar entity with this flexible structure:

```cedar
entity Token = {
  "token_type": String,                  // e.g., "Jans::Access_Token", "Acme::DolphinToken"
  "jti": String,                         // Unique identifier for this token instance, hopefully the `jti`
  "issuer": String,                      // JWT issuer claim
  "claims": Record<String, EntityValue>, // All JWT claims as key-value pairs
  "validated_at": Long,                  // Timestamp when token was validated
};
```

### Token Collection Context

The Cedar context contains flattened collections with predictable naming for ergonomic policy syntax:

```cedar
entity TokenCollection = {
  // Format: {issuer_domain}_{token_type_simplified}
  "dolphin_sea_access_token": Token,           // Single joined access token from idp.dolphin.sea
  "dolphin_sea_id_token": Token,               // Single joined ID token from idp.dolphin.sea  
  "google_com_access_token": Token,                // Single joined access token from accounts.google.com
  "acme_dolphin_token": Token,                 // Single joined Acme::DolphinToken from idp.dolphin.sea
  "total_token_count": Long,
};
```

### Field Naming Convention

The Token Collection Builder creates predictable field names using this pattern:
- `{issuer_domain}_{token_type_simplified}`

Examples:
- `idp.dolphin.sea` + `Jans::Access_Token` → `dolphin_sea_access_token`
- `accounts.google.com` + `Jans::Id_Token` → `google_id_token`
- `idp.dolphin.sea` + `Acme::DolphinToken` → `dolphin_sea_acme_dolphin_token`

### Token Joining Logic

When multiple tokens of the same type come from the same issuer, the Token Collection Builder:

1. **Merges compatible claims** (like scopes) by combining arrays or sets
2. **Preserves common claims** (like location, subject) using the most recent value
3. **Uses latest expiration time** (`exp`) from all joined tokens
4. **Uses earliest issued time** (`iat`) from all joined tokens
5. **Creates a single joined token entity** with aggregated information
6. **Handles validation failures** by excluding failed tokens from the join operation

This enables policies to check for combined scopes across multiple tokens while maintaining clean, ergonomic syntax.

## Policy Examples

Here are Cedar policy examples using the flattened structure approach for ergonomic policy syntax:

### Basic Token Queries

```cedar
// Query tokens from specific issuer with claim check
permit(
  principal,
  action == Acme::Action::"GetFood",
  resource in Acme::Resources::"ApprovedDolphinFoods"
) when {
  context.token_collection has "dolphin_sea_access_token" &&
  context.token_collection.dolphin_sea_access_token.claims has "location" &&
  context.token_collection.dolphin_sea_access_token.claims.location == "miami"
};

// Query specific token type with scope
permit(
  principal,
  action == Jans::Action::"ReadProfile",
  resource
) when {
  context.token_collection has "google_com_access_token" &&
  context.token_collection.google_com_access_token.claims has "scope" &&
  "read:profile" in context.token_collection.google_com_access_token.claims.scope
};
```

### Multi-Token Scope Requirements

```cedar
// Require scopes from multiple tokens (can be from different issuers)
permit(
  principal,
  action == Jans::Action::"WriteDocument",
  resource
) when {
  // Check if any access token has write:documents scope
  (context.token_collection has "google_com_access_token" &&
   context.token_collection.google_com_access_token.claims has "scope" &&
   "write:documents" in context.token_collection.google_com_access_token.claims.scope) ||
  (context.token_collection has "corp_access_token" &&
   context.token_collection.corp_access_token.claims has "scope" &&
   "write:documents" in context.token_collection.corp_access_token.claims.scope)
};
```

### Joined Token Queries (Same Type, Same Issuer)

```cedar
// Use joined tokens for combined scope checking
permit(
  principal,
  action == Jans::Action::"ManageCalendar",
  resource
) when {
  context.token_collection has "google_com_access_token" &&
  context.token_collection.google_com_access_token.claims has "scope" &&
  "read:calendar" in context.token_collection.google_com_access_token.claims.scope &&
  "write:calendar" in context.token_collection.google_com_access_token.claims.scope
};
```

### Custom Token Type Handling

```cedar
// Handle arbitrary token mappings like Acme::DolphinToken
permit(
  principal,
  action == Acme::Action::"SwimWithDolphins",
  resource
) when {
  context.token_collection has "dolphin_sea_acme_dolphin_token" &&
  context.token_collection.dolphin_sea_acme_dolphin_token.claims has "clearance" &&
  context.token_collection.dolphin_sea_acme_dolphin_token.claims.clearance == "advanced"
};
```

### Multi-Issuer Validation

```cedar
// Require tokens from multiple specific issuers
permit(
  principal,
  action == Enterprise::Action::"AccessSecureResource",
  resource
) when {
  context.token_collection has "corp_id_token" &&
  context.token_collection has "security_access_token" &&
  context.token_collection.security_access_token.claims has "security_level" &&
  context.token_collection.security_access_token.claims.security_level == "high"
};
```

### Time-Based and Validation Policies

```cedar
// Ensure token is not expired
forbid(
  principal,
  action,
  resource
) when {
  context.token_collection has "dolphin_sea_access_token" &&
  context.token_collection.dolphin_sea_access_token.claims has "exp" &&
  context.token_collection.dolphin_sea_access_token.claims.exp <= context.current_time
};

// Require recent authentication
permit(
  principal,
  action == Sensitive::Action::"ViewPII",
  resource
) when {
  context.token_collection has "corp_id_token" &&
  context.token_collection.corp_id_token.claims has "auth_time" &&
  (context.current_time - context.token_collection.corp_id_token.claims.auth_time) < 300
};
```

## Error Handling

### Validation Failure Logging

The system provides detailed logging for each type of validation failure:

- **Signature Validation Failures**: Log cryptographic verification errors with token identifier
- **Content Validation Failures**: Log specific claim validation issues (expired, not yet valid, etc.)
- **Status Check Failures**: Log OAuth Status List validation results (revoked, inactive, etc.)

### Graceful Degradation

- Individual token failures do not stop processing of other tokens
- Token joining continues with valid tokens when some tokens fail validation
- Policy evaluation proceeds with available valid tokens
- Clear error reporting indicates which tokens were excluded and why

## Testing Strategy

### Unit Testing

1. **Token Processor Tests**
   - Test each phase of validation independently
   - Test failure handling for each validation type
   - Test logging output for various failure scenarios

2. **Dynamic Entity Factory Tests**
   - Test entity creation for standard token types
   - Test entity creation for custom token mappings
   - Test claim conversion to Cedar-compatible attributes

3. **Token Collection Builder Tests**
   - Test token grouping by issuer and type
   - Test joining logic for compatible claims
   - Test flattened naming convention
   - Test handling of validation failures during joining

### Integration Testing

1. **End-to-End Authorization Flow**
   - Test complete flow from token input to authorization decision
   - Test with mixed valid and invalid tokens
   - Test with multiple issuers and token types

2. **Policy Evaluation Tests**
   - Test policy evaluation with flattened token collection structure
   - Test cross-token validation scenarios
   - Test custom token type policy evaluation

### Performance Testing

1. **Scalability Tests**
   - Test with large numbers of tokens
   - Test parallel validation processing
   - Test memory usage with token joining

2. **Validation Performance**
   - Test three-phase validation timing
   - Test impact of validation failures on overall performance

# Implementation Plan

- [ ] 1. Create core interfaces and data structures
  - Define TokenInput interface with mapping and payload fields
  - Define AuthorizeMultiIssuerRequest interface with tokens array
  - Create generic Token entity structure for Cedar compatibility
  - Create TokenCollection entity structure with flattened naming
  - _Requirements: 4.1, 4.2, 5.1, 5.4_

- [ ] 2. Implement three-phase token validation system
  - [ ] 2.1 Create signature validation component
    - Implement JWT signature verification using existing Cedarling capabilities
    - Create validation result structure to track success/failure with details
    - Write unit tests for signature validation with valid and invalid tokens
    - _Requirements: 9.1, 9.4, 6.1_

  - [ ] 2.2 Create content validation component
    - Implement JWT claims validation for exp, nbf, iat, and time-based constraints
    - Create specific error messages for each type of content validation failure
    - Write unit tests for content validation with expired, not-yet-valid, and valid tokens
    - _Requirements: 9.2, 9.4, 6.2_

  - [ ] 2.3 Create status check validation component
    - Implement OAuth Status List JWT validation to check token active status
    - Handle revoked and inactive token scenarios with appropriate logging
    - Write unit tests for status check with active, revoked, and inactive tokens
    - _Requirements: 9.3, 9.4, 6.3_

- [ ] 3. Implement dynamic entity factory
  - [ ] 3.1 Create dynamic Cedar entity creation system
    - Implement entity creation based on arbitrary mapping strings (e.g., "Acme::DolphinToken")
    - Convert JWT claims to Cedar-compatible attributes without pre-defined schemas
    - Create entity with token_type, jti, issuer, claims, and validated_at fields
    - Write unit tests for entity creation with standard and custom token mappings
    - _Requirements: 4.3, 5.2, 9.8_

  - [ ] 3.2 Implement claims extraction and conversion
    - Extract all JWT claims as raw data without interpretation
    - Convert claims to Cedar EntityValue format for policy evaluation
    - Handle nested claims and complex data structures
    - Write unit tests for claims extraction with various JWT structures
    - _Requirements: 9.7, 5.1_

- [ ] 4. Implement token collection builder with joining logic
  - [ ] 4.1 Create token grouping by issuer and type
    - Group tokens by issuer domain extracted from iss claim
    - Group tokens by token type from mapping field
    - Create issuer domain extraction utility for consistent naming
    - Write unit tests for token grouping with multiple issuers and types
    - _Requirements: 5.2, 5.4_

  - [ ] 4.2 Implement token joining for same type/same issuer
    - Merge compatible claims like scopes by combining arrays
    - Preserve common claims using most recent values
    - Use latest expiration time and earliest issued time for joined tokens
    - Handle validation failures by excluding failed tokens from joins
    - Write unit tests for token joining with various claim combinations
    - _Requirements: 5.3, 9.6_

  - [ ] 4.3 Create flattened naming convention system
    - Implement naming pattern: {issuer_domain}_{token_type_simplified}
    - Create domain simplification logic (e.g., "idp.dolphin.sea" → "dolphin_sea")
    - Create token type simplification logic (e.g., "Jans::Access_Token" → "access_token")
    - Write unit tests for naming convention with various issuer and token type combinations
    - _Requirements: 5.4_

- [ ] 5. Implement graceful error handling and logging
  - [ ] 5.1 Create validation failure logging system
    - Log signature validation failures with token identifier and cryptographic details
    - Log content validation failures with specific claim issues
    - Log status check failures with OAuth Status List results
    - Ensure sensitive token information is properly sanitized in logs
    - Write unit tests for logging output with various failure scenarios
    - _Requirements: 9.4, 6.1, 6.2, 10.4_

  - [ ] 5.2 Implement graceful degradation logic
    - Continue processing remaining tokens when individual tokens fail validation
    - Exclude failed tokens from Cedar entity mapping and memory
    - Proceed with token joining using only valid tokens
    - Write unit tests for mixed valid/invalid token scenarios
    - _Requirements: 9.5, 9.6_

- [ ] 6. Create authorize_multi_issuer method implementation
  - [ ] 6.1 Implement main authorization method
    - Accept AuthorizeMultiIssuerRequest with token array
    - Orchestrate three-phase validation for all tokens
    - Create dynamic entities for valid tokens
    - Build token collection with joining logic
    - Write unit tests for complete authorization flow
    - _Requirements: 1.1, 1.2, 1.3_

  - [ ] 6.2 Integrate with Cedar policy evaluation
    - Pass flattened token collection to Cedar policy engine
    - Ensure policies can access tokens via ergonomic syntax
    - Support policy evaluation with mixed token types and issuers
    - Write unit tests for policy evaluation with token collection context
    - _Requirements: 3.1, 3.2, 3.3, 3.4_

- [ ] 7. Implement comprehensive error response handling
  - Create detailed error responses indicating which tokens failed and why
  - Provide context about which tokens were successfully processed
  - Include validation failure details in authorization response
  - Write unit tests for error response formatting with various failure combinations
  - _Requirements: 6.1, 6.2, 6.3, 6.4_

- [ ] 8. Create integration tests for multi-issuer scenarios
  - [ ] 8.1 Test federation scenarios with multiple identity providers
    - Test tokens from different issuers (Google, corporate IDP, etc.)
    - Validate cross-issuer policy evaluation capabilities
    - Test issuer trust relationship handling
    - _Requirements: 7.1, 7.2, 7.3, 7.4_

  - [ ] 8.2 Test custom token type scenarios
    - Test arbitrary token mappings like "Acme::DolphinToken"
    - Validate dynamic entity creation for custom types
    - Test policy evaluation with custom token types
    - _Requirements: 2.1, 4.3_

- [ ] 9. Implement performance optimizations
  - [ ] 9.1 Add parallel token validation processing
    - Implement concurrent validation for multiple tokens where possible
    - Ensure thread safety for validation operations
    - Write performance tests measuring validation timing
    - _Requirements: 8.1_

  - [ ] 9.2 Add token caching capabilities
    - Implement caching for validated tokens to avoid redundant processing
    - Handle cache invalidation for expired or revoked tokens
    - Write tests for caching behavior and performance improvements
    - _Requirements: 8.2_

- [ ] 10. Create policy example test suite
  - [ ] 10.1 Test basic token query policies
    - Create test cases for issuer-specific claim checking policies
    - Test scope-based authorization policies with single tokens
    - Validate token existence checking with "has" operator
    - Write unit tests for basic token query policy evaluation
    - _Requirements: 3.1, 3.2_

  - [ ] 10.2 Test multi-token scope requirement policies
    - Create test scenarios with tokens from different issuers
    - Test OR logic for scope checking across multiple access tokens
    - Validate cross-issuer scope aggregation policies
    - Write unit tests for multi-token scope requirement evaluation
    - _Requirements: 3.3, 7.3_

  - [ ] 10.3 Test joined token query policies
    - Create test cases for combined scope checking within joined tokens
    - Test policies that require multiple scopes from same issuer
    - Validate joined token claim aggregation in policy evaluation
    - Write unit tests for joined token policy scenarios
    - _Requirements: 5.3, 3.2_

  - [ ] 10.4 Test custom token type policies
    - Create test cases for arbitrary token mappings like "Acme::DolphinToken"
    - Test custom claim validation in non-standard token types
    - Validate dynamic entity creation with custom token policies
    - Write unit tests for custom token type policy evaluation
    - _Requirements: 2.1, 4.3_

  - [ ] 10.5 Test multi-issuer validation policies
    - Create test scenarios requiring tokens from multiple specific issuers
    - Test enterprise security policies with issuer combinations
    - Validate cross-issuer claim correlation in policies
    - Write unit tests for multi-issuer validation policy evaluation
    - _Requirements: 7.1, 7.2, 7.4_

  - [ ] 10.6 Test time-based and validation policies
    - Create test cases for token expiration checking policies
    - Test recent authentication requirement policies
    - Validate time-based claim evaluation with current_time context
    - Write unit tests for time-based policy evaluation scenarios
    - _Requirements: 9.2, 3.1_

- [ ] 11. Create comprehensive test suite
  - Write end-to-end integration tests covering complete authorization flows
  - Create performance tests for large numbers of tokens
  - Implement security tests for token tampering and replay attack scenarios
  - Create policy evaluation tests with various token collection structures
  - _Requirements: 8.3, 8.4, 10.1, 10.2, 10.3_