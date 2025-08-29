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
  "claims": Record,                      // All JWT claims as a Record (dynamic key-value pairs)
  "validated_at": Long,                  // Timestamp when token was validated
};
```

**Accessing Token Claims:**
JWT claims are stored in the claims Record and can be accessed directly:
- `context.tokens.google_access_token.claims.scope` - Access scope claim
- `context.tokens.google_access_token.claims.exp` - Access expiration claim
- `context.tokens.google_access_token.claims.location` - Access location claim

### Token Collection Context

The Cedar context contains flattened collections with predictable naming for ergonomic policy syntax:

```cedar
entity Tokens = {
  // Format: {issuer_domain}_{token_type_simplified}
  "dolphin_sea_access_token": Token,           // Single joined access token from idp.dolphin.sea
  "dolphin_sea_id_token": Token,               // Single joined ID token from idp.dolphin.sea  
  "google_com_access_token": Token,            // Single joined access token from accounts.google.com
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
  context has tokens.dolphin_sea_access_token.claims.location &&
  context.tokens.dolphin_sea_access_token.claims.location == "miami"
};

// Query specific token type with scope
permit(
  principal,
  action == Jans::Action::"ReadProfile",
  resource
) when {
  context has tokens.google_access_token.claims.scope &&
  context.tokens.google_access_token.claims.scope.contains("read:profile")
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
  (context has tokens.google_access_token.claims.scope &&
   context.tokens.google_access_token.claims.scope.contains("write:documents")) ||
  (context has tokens.corp_access_token.claims.scope &&
   context.tokens.corp_access_token.claims.scope.contains("write:documents"))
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
  context has tokens.google_access_token.claims.scope &&
  context.tokens.google_access_token.claims.scope.contains("read:calendar") &&
  context.tokens.google_access_token.claims.scope.contains("write:calendar")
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
  context has tokens.dolphin_sea_acme_dolphin_token.claims.clearance &&
  context.tokens.dolphin_sea_acme_dolphin_token.claims.clearance == "advanced"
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
  context has tokens.security_access_token.claims.security_level &&
  context.tokens.security_access_token.claims.security_level == "high"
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
  context has tokens.dolphin_sea_access_token.claims.exp &&
  context.tokens.dolphin_sea_access_token.claims.exp <= context.current_time
};

// Require recent authentication
permit(
  principal,
  action == Sensitive::Action::"ViewPII",
  resource
) when {
  context has tokens.corp_id_token.claims.auth_time &&
  (context.current_time - context.tokens.corp_id_token.claims.auth_time) < 300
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
