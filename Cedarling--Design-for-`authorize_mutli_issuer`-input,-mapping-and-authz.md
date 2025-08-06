# Design Document: authorize_multi_issuer Interface

## Overview

The authorize_multi_issuer interface is a Cedar-based authorization system that processes multiple JWT tokens from various issuers and maps them to Cedar entities for policy evaluation. The system is designed to be flexible and extensible, handling arbitrary token mappings (like "Acme::DolphinToken") without pre-defining all possible token types.

The interface accepts an array of token objects, validates them, extracts claims, and creates individual Cedar entities for each token. Rather than aggregating claims (which can lose important context), each token becomes its own entity that policies can query individually or collectively.

## Architecture

### High-Level Flow

```
Input: Array of Token Objects
    ↓
Token Validation & Parsing
    ↓
Dynamic Cedar Entity Creation
    ↓
Token Collection Assembly
    ↓
Policy Evaluation
    ↓
Authorization Decision
```

### Core Components

1. **Token Processor**: Validates and parses JWT tokens
2. **Dynamic Entity Factory**: Creates Cedar entities for any token mapping type
3. **Token Collection Builder**: Assembles tokens into queryable collections
4. **Policy Engine**: Evaluates Cedar policies against individual tokens
5. **Response Handler**: Formats authorization decisions and error messages

## Components and Interfaces

### Input Interface

```typescript
interface TokenInput {
  mapping: string;  // e.g., "Jans::Access_Token", "Acme::DolphinToken"
  payload: string;  // JWT token string
}

interface AuthorizeRequest {
  tokens: TokenInput[];
  resource?: ResourceContext;
  action?: string;
  context?: string;
}
```

### Token Processor

**Responsibilities:**
- JWT signature validation
- Check contents: `exp`, `nbf` 
- Raw claim extraction (no interpretation)
- Revocation Check (via OAuth Status List JWT index)

**Key Methods:**
```typescript
interface TokenProcessor {
  validateToken(payload: string): Promise<RawJWTClaims>;
  extractAllClaims(payload: string): Record<string, any>;
  verifySignature(payload: string, issuer: string): Promise<boolean>;
}
```

### Dynamic Entity Factory

**Responsibilities:**
- Create Cedar entities for any token mapping type
- Convert JWT claims to Cedar-compatible attributes
- Handle unknown/custom token types dynamically

**Key Features:**
- No pre-defined entity types - creates entities based on mapping string
- Preserves all JWT claims as entity attributes
- Handles arbitrary claim structures
- Assigns unique identifiers to each token entity

### Token Collection Builder

**Responsibilities:**
- Organize tokens into collections by mapping type
- Maintain individual token identity
- Create queryable token sets without aggregation

**Key Features:**
- Groups tokens by their mapping string (e.g., all "Jans::Access_Token" together)
- Each token remains a distinct entity with all its claims
- No claim aggregation or merging
- Supports N tokens of any type

## Data Models

### Dynamic Cedar Entity Approach

Instead of pre-defining entity types, the system creates Cedar entities dynamically based on the token mapping. This allows for arbitrary token types like "Acme::DolphinToken" without schema modifications.

### Generic Token Entity Structure

Each token becomes a Cedar entity with this flexible structure:

```cedar
entity Token = {
  "mapping_type": String,        // e.g., "Jans::Access_Token", "Acme::DolphinToken"
  "token_id": String,           // Unique identifier for this token instance
  "issuer": String,             // JWT issuer claim
  "claims": Record<String, EntityValue>, // All JWT claims as key-value pairs
  "validated_at": Long,         // Timestamp when token was validated
};
```

### Token Collection Context

The Cedar context contains collections of tokens organized by mapping type:

```cedar
entity TokenCollections = {
  "tokens": Set<Token>,                    // All tokens as individual entities
  "tokens_by_mapping": Record<String, Set<Token>>, // Tokens grouped by mapping type
  "total_token_count": Long,               // Total number of tokens
};
```

### Dynamic Entity Creation Process

1. **JWT Parsing**: Extract all claims from the JWT payload
2. **Claim Conversion**: Convert JWT claims to Cedar-compatible types:
   - Strings remain strings
   - Numbers become Long or Decimal
   - Arrays become Sets
   - Objects become Records
   - Booleans remain booleans
3. **Entity Assembly**: Create Token entity with:
   - `mapping_type` from input mapping field
   - `token_id` as unique identifier (UUID or index-based)
   - `issuer` from JWT iss claim
   - `claims` containing all JWT claims
4. **Collection Building**: Group tokens by mapping type for efficient querying

### Token Processing Logic

**Multiple Tokens from Same Issuer:**
- Each token remains a distinct entity with unique `token_id`
- No claim aggregation - each token preserves all original claims
- Policies can iterate over tokens to find specific combinations

**Flexible Claim Access:**
- All JWT claims accessible via `token.claims.claim_name`
- Standard claims like `sub`, `exp`, `iat` available directly
- Custom claims preserved in their original structure

**Query Patterns:**
- Find tokens by mapping type: `context.tokens_by_mapping["Jans::Access_Token"]`
- Find tokens by issuer: `context.tokens.filter(|t| t.issuer == "google.com")`
- Find tokens with specific claims: `context.tokens.filter(|t| "scope" in t.claims && "read:calendar" in t.claims.scope)`

## Error Handling

### Validation Errors

**Token Structure Errors:**
- Missing or invalid mapping field
- Malformed JWT payload
- Invalid JSON structure

**JWT Validation Errors:**
- Invalid signature
- Expired tokens
- Invalid issuer
- Missing required claims

**Response Format:**
```typescript
interface ErrorResponse {
  error: string;
  details: {
    token_index?: number;
    validation_errors: string[];
    failed_tokens: number[];
  };
}
```

### Error Handling Strategy

1. **Fail Fast**: If any token fails validation, reject entire request
2. **Detailed Feedback**: Provide specific error information for debugging
3. **Security**: Don't expose sensitive token details in error messages
4. **Logging**: Log validation failures for security monitoring

## Testing Strategy

### Unit Testing

**Token Processor Tests:**
- Valid JWT parsing and validation
- Invalid token handling
- Signature verification
- Expiration checking
- Claim extraction accuracy

**Entity Mapper Tests:**
- Correct mapping for each token type
- Consistent entity structure
- Token index assignment
- Unknown mapping type handling

**Context Builder Tests:**
- Token aggregation by type
- Scope combination logic
- Primary subject determination
- Multiple tokens from same issuer

### Integration Testing

**End-to-End Authorization:**
- Complete request processing flow
- Policy evaluation with real tokens
- Multiple issuer scenarios
- Error response formatting

**Policy Testing:**
- Scope-based authorization
- Issuer-specific policies
- Multi-token requirements
- Time-based validations

### Security Testing

**Token Validation:**
- Signature tampering detection
- Expired token rejection
- Invalid issuer handling
- Malformed token processing

**Policy Bypass Attempts:**
- Scope manipulation attempts
- Subject inconsistency attacks
- Token replay scenarios

## Policy Examples

Based on the dynamic token approach, here are example policies for the system:

```cedar
// Find tokens from specific issuer with required scope
permit (
  principal,
  action == Jans::Action::"UpdateCalendar",
  resource
) when {
  context.token_collections.tokens.any(|token|
    token.issuer == "https://accounts.google.com" &&
    token.mapping_type == "Jans::Access_Token" &&
    "scope" in token.claims &&
    "update:calendar" in token.claims.scope
  )
};

// Require any access token with specific scope (regardless of issuer)
permit (
  principal,
  action == Jans::Action::"ReadResource",
  resource
) when {
  context.token_collections.tokens_by_mapping["Jans::Access_Token"].any(|token|
    "scope" in token.claims &&
    "read:profile" in token.claims.scope
  )
};

// Require multiple scopes that can come from different tokens
permit (
  principal,
  action == Jans::Action::"WriteResource",
  resource
) when {
  context.token_collections.tokens.any(|token|
    "scope" in token.claims && "read:profile" in token.claims.scope
  ) &&
  context.token_collections.tokens.any(|token|
    "scope" in token.claims && "read:email" in token.claims.scope
  )
};

// Handle custom token types (like Acme::DolphinToken)
permit (
  principal,
  action == Acme::Action::"SwimWithDolphins",
  resource
) when {
  context.token_collections.tokens_by_mapping["Acme::DolphinToken"].any(|token|
    "dolphin_clearance" in token.claims &&
    token.claims.dolphin_clearance == "advanced"
  )
};

// Require consistent subject across multiple token types
permit (
  principal,
  action == Jans::Action::"ReadResource",
  resource
) when {
  context.token_collections.tokens_by_mapping["Jans::Access_Token"].size() > 0 &&
  context.token_collections.tokens_by_mapping["Jans::Id_Token"].size() > 0 &&
  context.token_collections.tokens_by_mapping["Jans::Access_Token"].any(|access_token|
    context.token_collections.tokens_by_mapping["Jans::Id_Token"].any(|id_token|
      access_token.claims.sub == id_token.claims.sub
    )
  )
};

// Time-based validation using token claims
permit (
  principal,
  action,
  resource
) when {
  context.token_collections.tokens.all(|token|
    "exp" in token.claims &&
    token.claims.exp > context.current_time
  )
};
```

## Performance Considerations

**Token Processing:**
- Parallel validation of independent tokens
- Caching of issuer public keys
- Efficient JWT parsing libraries

**Cedar Evaluation:**
- Minimize entity creation overhead
- Optimize policy evaluation order
- Cache policy compilation results

**Memory Management:**
- Limit maximum number of tokens per request
- Efficient string handling for large token payloads
- Cleanup of temporary validation data





# Mike's original starting point

The authorize_multi_issuer interface of the Cedarling is a new authorization method that accepts an array of tokens from multiple issuers and maps them to Cedar entities for policy evaluation. This system needs to handle scenarios where developers may have multiple tokens from the same issuer (e.g., different scopes) and enable policy decisions based on token properties like issuer domain and scopes.

### See Also
* https://github.com/JanssenProject/jans/issues/11834

## Input JSON 

Developer sends an Array of all the tokens: 

```
[
  {
    "mapping": "Jans::Tx_token",
    "payload": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9..."
  },
  {
    "mapping": "Jans::Tx_token",
    "payload": "ey97df42637ce64a1c9bb38067d3957054..."
  },
  {
    "mapping": "Jans::Access_Token", 
    "payload": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  },
  {
    "mapping": "Jans::Access_Token", 
    "payload": "ey84351930d3504880b4cec36c828ff7d7..."
  },
  {
    "mapping": "Jans::Passkey_Authenticator_Attestation", 
    "payload": "ey1b6cfMef21084633a77fae9dT1b6cefe..."
  },
  {
    "mapping": "Jans::Id_token", 
    "payload": "eyJhbGciOiJFZERTQSIsInR5cCI6IkpXVCJ9..."
  },
  {
    "mapping": "Jans::Userinfo_token"
    "payload": "eyJhbGciOiJFZERTQSIsInR5cCI6IkpXVCJ9..."
  }
]
```

#### Mapping questions

1. The Cedarling could iterate the tokens put them in the context, but how so they could be referenced in Cedar policies? Also, what if two access tokens are needed to satisfy a policy, like you need scopes [A,B] and one token has scope A and a second token has scope B. 
2. How would the Cedarling create User, Role and Workload entities if there is more then one id_token or access token? Or maybe it wouldn't. 

### Policy 

```
permit(
  principal,
  action == Acme::Action::"GetFood",
  resource in Acme::Resources::"ApprovedDolphinFoods",
  context
)
when {
  context.Userinfo_token.iss == "dolphine.sea" &&
  context.Userinfo_token.role.contains("Dolphin Feeder")
};


```

### Sequence Diagram

Link to sequencediagram.org diagrams.
