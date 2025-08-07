# Design Document: authorize_multi_issuer Interface

## Overview

The authorize_multi_issuer interface is a Cedar-based authorization system that processes multiple JWT tokens from various issuers and maps them to Cedar entities for policy evaluation. The system is designed to be flexible and extensible, handling arbitrary token mappings (like "Acme::DolphinToken") without pre-defining all possible token types.

The interface accepts an array of token objects, validates them, extracts claims, and creates individual Cedar entities for each token. Rather than aggregating claims (which can lose important context), each token becomes its own entity that policies can query individually or collectively.

* Make collections by issuer
* Join tokens of the same type (by issuer)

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

Use existing Cedarling token validation capabilities to 
- JWT signature validation
- Check contents: `exp`, `nbf` 
- Raw claim extraction (no interpretation)
- Revocation Check (via OAuth Status List JWT index)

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
- Groups tokens by issuer (e.g., all tokens with `iss` "idp.dolphin.sea" together)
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
  "token_type": String,                  // e.g., "Jans::Access_Token", "Acme::DolphinToken"
  "jti": String,                         // Unique identifier for this token instance, hopefully the `jti`
  "issuer": String,                      // JWT issuer claim
  "claims": Record<String, EntityValue>, // All JWT claims as key-value pairs
  "validated_at": Long,                  // Timestamp when token was validated
};
```

### Token Collection Context

The Cedar context contains collections of tokens organized by issuer:

```cedar
entity TokenCollection = {
  "issuer": Record<String, Set<Token>>,          // Tokens grouped by issuer
  "issuer_joined": Record<String, Set<Token>>,   // Join tokens of the same type, e.g. AT1 + AT2 scopes 
  "total_token_count": Long,                    //  Total number of tokens
};
```

## Policy Examples

Here are comprehensive Cedar policy examples that demonstrate how to query tokens by issuer, type, and claims:

### Basic Token Queries

```cedar
// Query tokens from specific issuer
permit(
  principal,
  action == Acme::Action::"GetFood",
  resource in Acme::Resources::"ApprovedDolphinFoods"
) when {
  "dolphin.sea" in context.token_collection.issuer &&
  context.token_collection.issuer["dolphin.sea"].containsAny([
    context.token_collection.issuer["dolphin.sea"]
  ])
};

// Query specific token type from issuer
permit(
  principal,
  action == Jans::Action::"ReadProfile",
  resource
) when {
  "accounts.google.com" in context.token_collection.issuer &&
  context.token_collection.issuer["accounts.google.com"].any(|token|
    token.token_type == "Jans::Access_Token" &&
    token.claims has "scope" &&
    "read:profile" in token.claims.scope
  )
};
```

### Multi-Token Scope Requirements

```cedar
// Require scopes from multiple tokens (A from one, B from another)
permit(
  principal,
  action == Jans::Action::"WriteDocument",
  resource
) when {
  // Check if any token has scope A
  context.token_collection.issuer.values().any(|issuer_tokens|
    issuer_tokens.any(|token|
      token.token_type == "Jans::Access_Token" &&
      token.claims has "scope" &&
      "write:documents" in token.claims.scope
    )
  ) &&
  // Check if any token has scope B
  context.token_collection.issuer.values().any(|issuer_tokens|
    issuer_tokens.any(|token|
      token.token_type == "Jans::Access_Token" &&
      token.claims has "scope" &&
      "admin:documents" in token.claims.scope
    )
  )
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
  "accounts.google.com" in context.token_collection.issuer_joined &&
  context.token_collection.issuer_joined["accounts.google.com"].any(|joined_token|
    joined_token.token_type == "Jans::Access_Token" &&
    joined_token.claims has "scope" &&
    "read:calendar" in joined_token.claims.scope &&
    "write:calendar" in joined_token.claims.scope
  )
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
  context.token_collection.issuer.values().any(|issuer_tokens|
    issuer_tokens.any(|token|
      token.token_type == "Acme::DolphinToken" &&
      token.claims has "dolphin_clearance" &&
      token.claims.dolphin_clearance == "advanced"
    )
  )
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
  // Must have token from corporate IdP
  "corp.example.com" in context.token_collection.issuer &&
  context.token_collection.issuer["corp.example.com"].any(|token|
    token.token_type == "Jans::Id_Token"
  ) &&
  // Must have token from security provider
  "security.example.com" in context.token_collection.issuer &&
  context.token_collection.issuer["security.example.com"].any(|token|
    token.token_type == "Jans::Access_Token" &&
    token.claims has "security_level" &&
    token.claims.security_level == "high"
  )
};
```

### Time-Based and Validation Policies

```cedar
// Ensure all tokens are still valid
forbid(
  principal,
  action,
  resource
) when {
  context.token_collection.issuer.values().any(|issuer_tokens|
    issuer_tokens.any(|token|
      token.claims has "exp" &&
      token.claims.exp <= context.current_time
    )
  )
};

// Require recent authentication
permit(
  principal,
  action == Sensitive::Action::"ViewPII",
  resource
) when {
  context.token_collection.issuer.values().any(|issuer_tokens|
    issuer_tokens.any(|token|
      token.token_type == "Jans::Id_Token" &&
      token.claims has "auth_time" &&
      (context.current_time - token.claims.auth_time) < 300 // 5 minutes
    )
  )
};
``` 


# Mike's original starting point

The authorize_multi_issuer interface of the Cedarling is a new authorization method that accepts an array of tokens from multiple issuers and maps them to Cedar entities for policy evaluation. This system needs to handle scenarios where developers may have multiple tokens from the same issuer (e.g., different scopes) and enable policy decisions based on token properties.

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

## Sequence Diagram

```mermaid
sequenceDiagram
    participant Client as Client Application
    participant API as authorize_multi_issuer API
    participant TP as Token Processor
    participant EF as Dynamic Entity Factory
    participant CB as Token Collection Builder
    participant PE as Cedar Policy Engine
    participant RH as Response Handler

    Client->>API: POST /authorize_multi_issuer<br/>[{mapping, payload}, ...]
    
    API->>TP: Validate tokens array
    
    loop For each token
        TP->>TP: Parse JWT payload
        TP->>TP: Validate signature
        TP->>TP: Check expiration (exp, nbf)
        TP->>TP: Check revocation status
        alt Token invalid
            TP->>RH: Token validation error
            RH->>Client: 401 Unauthorized<br/>{error, details}
        end
    end
    
    TP->>EF: Create entities for validated tokens
    
    loop For each validated token
        EF->>EF: Extract all JWT claims
        EF->>EF: Convert claims to Cedar types
        EF->>EF: Create Token entity<br/>{token_type, jti, issuer, claims}
    end
    
    EF->>CB: Build token collections
    CB->>CB: Group tokens by issuer
    CB->>CB: Create issuer_joined collections<br/>(merge same type tokens)
    CB->>CB: Build TokenCollection context
    
    CB->>PE: Evaluate policies with context
    PE->>PE: Query token collections
    PE->>PE: Apply Cedar policies
    PE->>PE: Generate authorization decision
    
    alt Authorization granted
        PE->>RH: Permit decision + context
        RH->>Client: 200 OK<br/>{decision: "permit", context}
    else Authorization denied
        PE->>RH: Deny decision + reasons
        RH->>Client: 403 Forbidden<br/>{decision: "deny", reasons}
    end
```

### Key Sequence Points

1. **Token Validation**: Each token is individually validated for structure, signature, and expiration
2. **Dynamic Entity Creation**: Tokens are converted to Cedar entities without pre-defined schemas
3. **Collection Building**: Tokens are organized by issuer and optionally joined by type
4. **Policy Evaluation**: Cedar policies query the token collections using standard Cedar syntax
5. **Response Formatting**: Results include decision context for debugging and audit trails

### Error Handling Flow

```mermaid
sequenceDiagram
    participant Client as Client Application
    participant API as authorize_multi_issuer API
    participant TP as Token Processor
    participant RH as Response Handler

    Client->>API: POST with invalid tokens
    API->>TP: Validate tokens
    
    alt Malformed token array
        TP->>RH: Structure validation error
        RH->>Client: 400 Bad Request<br/>{error: "invalid_request"}
    else Invalid JWT
        TP->>RH: JWT parsing error
        RH->>Client: 401 Unauthorized<br/>{error: "invalid_token"}
    else Expired token
        TP->>RH: Token expiration error
        RH->>Client: 401 Unauthorized<br/>{error: "token_expired"}
    else Revoked token
        TP->>RH: Revocation check failure
        RH->>Client: 401 Unauthorized<br/>{error: "token_revoked"}
    end
```
