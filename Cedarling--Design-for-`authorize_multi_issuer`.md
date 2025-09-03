# Design Document: authorize_multi_issuer Interface

## Overview

The `authorize_multi_issuer` interface implements a Cedar-based authorization system that processes multiple JWT tokens from various issuers in a single request. The system addresses the current Cedarling limitation of accepting only one token per type by introducing a flexible, extensible architecture that handles arbitrary token mappings without pre-defining entity types.

**Complete Interface Structure:**
```typescript
interface AuthorizeMultiIssuerRequest {
  tokens: TokenInput[];        // Array of JWT tokens with explicit type mappings
  resource?: ResourceContext;  // Optional resource being accessed
  action?: string;            // Optional action being performed
  context?: string;           // Optional additional context for policy evaluation
}
```

**Key Technical Approach:**
- **Three-Phase Validation**: Signature verification → Content validation → Status checking
- **Dynamic Entity Creation**: Creates Cedar entities based on token mapping strings (e.g., "Acme::DolphinToken")  
- **Set-Based Token Joining**: Combines tokens of the same type from the same issuer using union operations
- **Secure Field Naming**: Uses trusted issuer metadata for predictable, secure token collection naming
- **Schema Flexibility**: Operates schema-less with Set of String defaults, or with enhanced typing when Cedar schema is defined

### Example TokenInput[] JSON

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
- Auto-discover issuer metadata when needed

**Three-Phase Validation Process:**

1. **Signature Validation**: Verify JWT cryptographic integrity using existing Cedarling capabilities
2. **Content Validation**: Check standard JWT claims (`exp`, `nbf`, `iat`, time-based constraints)
3. **Status Check**: Validate against OAuth Status List JWT to ensure token is active and not revoked

**Issuer Auto-Discovery:**
- When encountering a new issuer, automatically fetch OpenID Connect Discovery metadata
- Cache discovered metadata in Trusted Issuer configuration
- Use discovered issuer information for naming and validation

**Failure Handling:**
- Log specific validation failures with detailed explanations
- Continue processing remaining tokens when individual tokens fail
- Exclude failed tokens from Cedar entity mapping and memory
- Do not block execution due to individual token failures
- Gracefully handle discovery failures by falling back to domain-based naming

### Dynamic Entity Factory

**Responsibilities:**
- Create Cedar entities for any token mapping type
- Convert JWT claims to Cedar-compatible attributes
- Handle unknown/custom token types dynamically
- Properly map multi-valued claims to Cedar Sets

**Key Features:**
- No pre-defined entity types - creates entities based on mapping string
- Preserves all JWT claims as entity tags with appropriate types
- Converts multi-valued claims (scope, aud, etc.) to Cedar Sets
- Stores single-valued claims as appropriate primitive types (String, Long, Boolean)
- Handles arbitrary claim structures
- Creates joined token entities with predictable field names

**Claim Type Mapping:**
- **Without Schema**: All claims → Cedar Set of String (provides consistent interface)
- **With Schema**: Claims can use specific types (DateTime, Long, Boolean, etc.) as defined in the schema
- **Conversion**: All JWT claim values are converted to strings and stored in Sets, even single values

### Token Collection Builder

**Responsibilities:**
- Organize tokens into collections by issuer and token type
- Join tokens of the same type from the same issuer
- Create queryable token collections with flattened naming
- Handle validation failures during joining process

**Key Features:**
- Groups tokens by issuer (e.g., all tokens with `iss` "idp.dolphin.sea" together)
- Joins tokens of the same type from the same issuer into single entities
- Combines all claims into Sets using union operations, preserving all values
- Creates flattened field names for ergonomic policy syntax
- Continues joining with valid tokens even if some tokens fail validation
- Supports N tokens of any type

## Data Models

### Dynamic Cedar Entity Approach

The system creates Cedar entities dynamically based on token mapping without requiring predefined entity types. This enables support for arbitrary token types like "Acme::DolphinToken" while maintaining flexibility for different deployment scenarios.

**Schema Flexibility:**
- **Optional Schema**: System operates without predefined schema, storing all claims as Sets of strings
- **Enhanced Schema Mode**: When Cedar schema is defined, enables proper data type casting (DateTime, Long, Boolean)
- **Migration Path**: Start schema-less for rapid development, add schema later for production type safety

### Generic Token Entity Structure

Each token becomes a Cedar entity with this flexible structure:

```cedar
entity Token = {
  "token_type": String,                  // e.g., "Jans::Access_Token", "Acme::DolphinToken"
  "jti": String,                         // Unique token identifier for instance
  "issuer": String,                      // JWT issuer claim
  "validated_at": Long,                  // Timestamp when token was validated
} tags String;
```

**Accessing Token Claims:**
JWT claims are stored as tags on the Token entity. **By default, all claims are stored as Sets of strings** to provide a consistent interface for developers, regardless of whether the claim has zero, one, or multiple values:

**All Claims (stored as Set of String):**
- `context.tokens.acme_access_token.hasTag("scope") && context.tokens.acme_access_token.getTag("scope").contains("read:profile")` - Check if scope set contains specific value
- `context.tokens.acme_access_token.hasTag("aud") && context.tokens.acme_access_token.getTag("aud").contains("my-client-id")` - Check if audience set contains client ID
- `context.tokens.acme_access_token.hasTag("sub") && context.tokens.acme_access_token.getTag("sub").contains("user123")` - Check subject (single-value set)
- `context.tokens.acme_access_token.hasTag("location") && context.tokens.acme_access_token.getTag("location").contains("miami")` - Check location claim (single-value set)

**Note:** If a Cedar schema is defined for the Token entity, specific claim type mappings can be used (e.g., DateTime for time-based claims), but without a schema, all claims default to Set of String for consistency.

### Token Collection Context

The Cedar context contains flattened collections using the domain name of the issuer and token type from the Cedar mapping to create predictable naming:

```cedar
entity Tokens = {
  // Format: {trusted_issuer_name}_{token_type_simplified}
  "acme_access_token": Token,                      // Single joined access token from Acme
  "acme_id_token": Token,                          // Single joined ID token from Acme
  "dolphin_access_token": Token,                   // Single joined access token from Dolphin
  "dolphin_acme_dolphin_token": Token,             // Single joined Acme::DolphinToken from Dolphin
  "total_token_count": Long,
};
```

### Field Naming Convention Algorithm

The Token Collection Builder creates predictable field names using a deterministic algorithm that combines issuer domain and token type information:

**Pattern:** `{issuer}_{token_type}`

#### Issuer Name Resolution Algorithm:
1. **Look up issuer in Trusted Issuer metadata.**  The `iss` claim is returned in the `.well-known/openid_configuration` response from the trusted issuer, which is fetched on startup.
2. **If the Issuer is found in the Trusted Issuers metadata, use the `name` field** as the issuer prefix 
   - If not found in Trusted Issuers, use the issuer as specified in the Token exactly. 
3. **Convert to lowercase and replace spaces/special chars with underscores** for Cedar compatibility
   - Remove protocol and path, replace dots with underscores, convert to lowercase

#### Token Type Simplification Algorithm:
1. **Extract from mapping field** (e.g., "Jans::Access_Token", "Acme::DolphinToken")
2. **Split by namespace separator** ("::")
3. **Process each part:**
   - Convert to lowercase
   - Keep underscores in token type names
   - Use only the last entity name

#### Complete Examples:

| JWT Issuer | Trusted Issuer Name | Token Mapping | Issuer Simplified | Type Simplified | Final Key |
|------------|---------------------|---------------|-------------------|-----------------|-----------|
| `https://idp.acme.com/auth` | `"Acme"` | `Jans::Access_Token` | `acme` | `access_token` | `acme_access_token` |
| `https://idp.acme.com/auth` | `"Acme"` | `Jans::Id_Token` | `acme` | `id_token` | `acme_id_token` |
| `https://idp.dolphin.sea/auth` | `"Dolphin"` | `Acme::DolphinToken` | `dolphin` | `acme_dolphin_token` | `dolphin_acme_dolphin_token` |
| `https://login.microsoftonline.com/tenant` | `"Microsoft"` | `Jans::Access_Token` | `microsoft` | `access_token` | `microsoft_access_token` |
| `https://auth.company.internal:8443/oauth` | `"Company"` | `Custom::EmployeeToken` | `company` | `custom_employee_token` | `company_custom_employee_token` |

#### Collision Handling:
- If two different issuer/type combinations result in the same key, join the tokens into one
- Log collision events for debugging and monitoring
- Maintain deterministic ordering based on token processing sequence

### Token Joining Logic

When multiple tokens of the same type come from the same issuer, the Token Collection Builder:

1. **Unions all claims** into Sets by combining all values from all tokens
2. **Preserves all claim values** - no replacement, all values from all tokens are included in the Set
3. **Creates comprehensive Sets** - even "single-valued" claims become Sets with multiple values if different across tokens; one single value is a set of one.
4. **Maintains complete information** - no data loss during joining process
5. **Creates a single joined token entity** with aggregated information
6. **Handles validation failures** by excluding failed tokens from the join operation

**Specific Joining Rules:**
- **All claims are Sets**: Union all values from all tokens of the same type and issuer
- **Single-valued claims**: If multiple tokens have the same claim, result in Set with multiple values (no replacement)
- **Multi-valued claims**: Result in Sets with union of all values from all tokens
- **Set union behavior**: All claim values are preserved and combined, maintaining complete information
- **Consistent interface**: Developers always use `.contains()` operation regardless of claim type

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
  context has tokens.dolphin_access_token &&
  context.tokens.dolphin_access_token.hasTag("location") &&
  context.tokens.dolphin_access_token.getTag("location").contains("miami")
};

// Query specific token type with scope
permit(
  principal,
  action == Acme::Action::"ReadProfile",
  resource in Acme::Resource::"WikiPages"
) when {
  context has tokens.acme_access_token &&
  context.tokens.acme_access_token.hasTag("scope") &&
  context.tokens.acme_access_token.getTag("scope").contains("read:wiki")
};
```

### Multi-Token Scope Requirements

```cedar
// Require scopes from multiple tokens (can be from different issuers)
permit(
  principal,
  action == Acme::Action::"VoteTradeAssociation",
  resource
) when {
  // Check if any access token has write:documents scope
  (context has tokens.acme_access_token &&
   context.tokens.acme_access_token.hasTag("scope") &&
   context.tokens.acme_access_token.getTag("scope").contains("write:documents")) ||
  (context has tokens.globex_access_token &&
   context.tokens.globex_access_token.hasTag("scope") &&
   context.tokens.globex_access_token.getTag("scope").contains("write:documents"))
};
```

### Joined Token Queries (Same Type, Same Issuer)

```cedar
// Use joined tokens for combined scope checking
permit(
  principal,
  action == Acme::Action::"ManageCalendar",
  resource
) when {
  context has tokens.acme_access_token &&
  context.tokens.acme_access_token.hasTag("scope") &&
  context.tokens.acme_access_token.getTag("scope").contains("read:calendar") &&
  context.tokens.acme_access_token.getTag("scope").contains("write:calendar")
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
  context has tokens.dolphin_acme_dolphin_token &&
  context.tokens.dolphin_acme_dolphin_token.hasTag("clearance") &&
  context.tokens.dolphin_acme_dolphin_token.getTag("clearance").contains("advanced")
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
  context has tokens.globex_access_token &&
  context.tokens.globex_access_token.hasTag("security_level") &&
  context.tokens.globex_access_token.getTag("security_level").contains("high")
};
```

### Numeric Claims with Set of Long

```cedar
// Check if user has required clearance level (numeric)
permit(
  principal,
  action == Security::Action::"AccessClassifiedData",
  resource
) when {
  context has tokens.gov_access_token &&
  context.tokens.gov_access_token.hasTag("clearance_levels") &&
  context.tokens.gov_access_token.getTag("clearance_levels").containsAny([5, 6, 7])
};

// Verify user ID is in authorized set
permit(
  principal,
  action == Admin::Action::"ModifyUserAccount",
  resource
) when {
  context has tokens.admin_access_token &&
  context.tokens.admin_access_token.hasTag("authorized_user_ids") &&
  context.tokens.admin_access_token.getTag("authorized_user_ids").contains(12345)
};

// Check minimum security score requirement
permit(
  principal,
  action == Finance::Action::"ProcessPayment",
  resource
) when {
  context has tokens.bank_access_token &&
  context.tokens.bank_access_token.hasTag("security_scores") &&
  context.tokens.bank_access_token.getTag("security_scores").containsAny([85, 90, 95, 100])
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
