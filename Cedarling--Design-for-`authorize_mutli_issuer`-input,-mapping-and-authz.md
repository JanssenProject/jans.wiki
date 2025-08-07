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

Can we make a policy about a certain token claim? 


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
