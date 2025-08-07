# Design Document: authorize_multi_issuer Interface

## Overview

The authorize_multi_issuer interface is a Cedar-based authorization system that processes multiple JWT tokens from various issuers and maps them to Cedar entities for policy evaluation. The system is designed to be flexible and extensible, handling arbitrary token mappings (like "Acme::DolphinToken") without pre-defining all possible token types.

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

interface authorize_multi_issuer {
  tokens: TokenInput[];
  resource?: ResourceContext;
  action?: string;
  context?: string;
}
```

### Token Processor

Use existing Cedarling token validation capabilities to 
- JWT signature validation
- Check contents: e.g. `exp`, `nbf` 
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
- Create queryable token sets with aggregated token values

**Key Features:**
- Groups tokens by issuer (e.g., all tokens with `iss` "idp.dolphin.sea" together)
- Groups tokens by token type (e.g., all tokens of type "Jans:Access_token" together)
- Supports N tokens of any type

## Data Models

### Dynamic Cedar Entity Approach

Instead of pre-defining entity types, the system creates Cedar entities dynamically based on the token mapping. This allows for arbitrary token types like "Acme::DolphinToken" without schema modifications.

## Token Structure
Each token becomes a Cedar entity:

```cedar
entity Token = {
  "token_type": String,                  // e.g., "Jans::Userinfo_token"
  "jti": String,                         // Unique identifier
  "issuer": String,                      // JWT issuer claim
  "claims": Record<String, EntityValue>, // All JWT claims as key-value pairs
  "validated_at": Long,                  // Timestamp when token was validated
};
```

## Token Collection Structure
```cedar
entity TokenCollection = {
  "issuer_joined": Record<String, Record<String, Token>>,       // Join tokens by issuer -> token_type -> single joined token
  "total_token_count": Long,                                     // Total number of tokens
};
```

## Example Token Data

### Input JWT Token
```json
{
  "mapping": "Jans::Access_Token",
  "payload": "eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiJ9.eyJpc3MiOiJpZHAuZG9scGhpbi5zZWEiLCJzdWIiOiJkb2xwaGluMTIzIiwibG9jYXRpb24iOiJtaWFtaSIsInNjb3BlIjpbInJlYWQ6cHJvZmlsZSIsIndyaXRlOmNhbGVuZGFyIl0sImV4cCI6MTcwOTg1NjAwMCwiaWF0IjoxNzA5ODUyNDAwLCJqdGkiOiJ0b2tlbi0xMjM0NSJ9..."
}
```

### Decoded JWT Claims
```json
{
  "iss": "idp.dolphin.sea",
  "sub": "dolphin123",
  "location": "miami",
  "scope": ["read:profile", "write:calendar"],
  "exp": 1709856000,
  "iat": 1709852400,
  "jti": "token-12345"
}
```

## How Token Collection Builder Creates the Entity

The Token Collection Builder would create:

### Individual Token Entity
```cedar
Token::"token-12345" = {
  "token_type": "Jans::Access_Token",
  "jti": "token-12345",
  "issuer": "idp.dolphin.sea",
  "claims": {
    "iss": "idp.dolphin.sea",
    "sub": "dolphin123", 
    "location": "miami",
    "scope": ["read:profile", "write:calendar"],
    "exp": 1709856000,
    "iat": 1709852400,
    "jti": "token-12345"
  },
  "validated_at": 1709852500
};
```

### Token Collection Context
```cedar
TokenCollection::"request-context" = {
  "issuer_joined": {
    "idp.dolphin.sea": {
      "Jans::Access_Token": Token::"token-12345"
    }
  },
  "total_token_count": 1
};
```

## Valid Cedar Policy for Access Token with location="miami"

Since `issuer_joined` contains joined tokens (one per issuer/type), we can directly access the single token:

```cedar
permit(
  principal,
  action == Acme::Action::"GetFood",
  resource in Acme::Resources::"ApprovedDolphinFoods"
) when {
  "idp.dolphin.sea" in context.token_collection.issuer_joined &&
  "Jans::Access_Token" in context.token_collection.issuer_joined["idp.dolphin.sea"] &&
  context.token_collection.issuer_joined["idp.dolphin.sea"]["Jans::Access_Token"].claims has "location" &&
  context.token_collection.issuer_joined["idp.dolphin.sea"]["Jans::Access_Token"].claims.location == "miami"
};
```

### How Token Collection Builder Creates This

The Token Collection Builder processes multiple access tokens from the same issuer and joins them:

**Input:** Two access tokens from "idp.dolphin.sea"
- Token 1: `{"location": "miami", "scope": ["read:profile"]}`
- Token 2: `{"location": "miami", "scope": ["write:calendar"]}`

**Output:** Single joined token in `issuer_joined`:

```cedar
TokenCollection::"request-context" = {
  "issuer_joined": {
    "idp.dolphin.sea": {
      "Jans::Access_Token": Token::"joined-token-dolphin-sea"  // Single joined token
    }
  },
  "total_token_count": 2
};

Token::"joined-token-dolphin-sea" = {
  "token_type": "Jans::Access_Token",
  "jti": "joined-token-dolphin-sea",
  "issuer": "idp.dolphin.sea",
  "claims": {
    "iss": "idp.dolphin.sea",
    "sub": "dolphin123",
    "location": "miami",  // Common claim preserved
    "scope": ["read:profile", "write:calendar"],  // Scopes merged
    "exp": 1709856000,  // Latest expiration
    "iat": 1709852400   // Earliest issued time
  },
  "validated_at": 1709852500
};
```

### Alternative Policy for Scope Check

Check if the joined access token has a specific scope:

```cedar
permit(
  principal,
  action == Acme::Action::"ReadProfile",
  resource
) when {
  "idp.dolphin.sea" in context.token_collection.issuer_joined &&
  "Jans::Access_Token" in context.token_collection.issuer_joined["idp.dolphin.sea"] &&
  context.token_collection.issuer_joined["idp.dolphin.sea"]["Jans::Access_Token"].claims has "scope" &&
  "read:profile" in context.token_collection.issuer_joined["idp.dolphin.sea"]["Jans::Access_Token"].claims.scope
};
```

## Conclusion

The `issuer_joined` approach is much better because it limits the explosion to just issuers, not every possible claim combination.

**Key Insights:**
1. **Use `in` operator**: Check if an issuer key exists in the record with `"idp.dolphin.sea" in context.token_collection.issuer_joined`
2. **Avoid pre-filtering explosion**: Don't create specific fields for every claim combination
3. **Test Cedar capabilities**: We need to determine if Cedar supports `record["key"]` syntax for accessing record values
4. **Focus on issuers**: Group tokens by issuer, which is a manageable number compared to all possible claim combinations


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
