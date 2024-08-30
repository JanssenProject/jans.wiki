# Technical Specification Document for `Cedarling`

## Product Scope

The `Cedarling` is a WASM component library which is a performant local authorization service that runs the Rust Cedar Engine. It provides fine-grained and responsive policy management capabilities, allowing developers to create complex, contextual policies without cluttering application code with numerous conditional statements.

Key features of the `Cedarling` include:

- Local caching of policies and schemas
- Deterministic policy evaluation
- Support for RBAC and custom policies
- JWT token validation
- Audit logging of authorization decisions

## Engines

`Cedarling` consists of several engines as summarized below:

- **Init Engine**
  - Read bootstrap properties
  - In Cedar Engine:
    - Load Schema
    - Load policy store
- **Authz Engine**
  - Map JWT and resource to Cedar entities and evaluate policies
  - In Cedar Engine:
    - Evaluate if User allowed
    - Evaluate if Client allowed
- **JWT Engine**
  - Business logic to extract data from JWTs
  - Validate JWT signature and status
- **Log Engine**
  - Log all authz and init events
- **Cedar Engine**
  - AWS Cedar Engine
- **Lock Engine**
  - Dynamic Client Registration
  - Get policy store from `/config`
  - POST logs to `/audit` endpoint
  - POST `/sse` endpoint

## Request structure and Main Models

Sample request sent by JS who calling the `Cedarling` WASM component:

```js
input = {
  access_token: "eyJhbGc....",
  id_token: "eyJjbGc...",
  userinfo_token: "eyJjbGc...",
  tx_token: "eyJjbGc...",
  action: "View",
  resource: {
    Ticket: {
      id: "ticket-10101",
      owner: "bob@acme.com",
      org_id: "Acme",
    },
  },
  context: {
    ip_address: "54.9.21.201",
    network_type: "VPN",
    user_agent: "Chrome 125.0.6422.77 (Official Build) (arm64)",
    time: "1719266610.98636",
  },
};

decision_result = authz(input);
```

![diagram for auth jwt tokens](https://docs.jans.io/head/assets/lock-cedarling-diagram-2.jpg)

Core schema:

```
namespace Jans {
    // ******  TYPES  ******
    type Url = {
        protocol: String,
        host: String,
        path: String,
    };
    type email_address = {
        id: String,
        domain: String,
    };
    type Context = {
            network: ipaddr,
            network_type: String,
            user_agent: String,
            operating_system: String,
            device_health: Set<String>,
            current_time: Long,
            geolocation: Set<String>,
            fraud_indicators: Set<String>,
    };

    // ******  Entities  ******
    entity TrustedIssuer = {
        issuer_entity_id: Url,
    };
    entity Client  = {
        client_id: String,
        iss: TrustedIssuer,
    };
    entity Application = {
        name: String,
        client: Client,
    };
    entity Role;
    entity User in [Role] {
        sub: String,
        username: String,
        email: email_address,
        phone_number: String,
        role: Set<String>,
    };

    entity Access_token  = {
        aud: String,
        exp: Long,
        iat: Long,
        iss: TrustedIssuer,
        jti: String,
        nbf: Long,
        scope: String,
    };
    entity id_token  = {
        acr: Set<String>,
        amr: String,
        aud: String,
        azp: String,
        birthdate: String,
        email: email_address,
        exp: Long,
        iat: Long,
        iss: TrustedIssuer,
        jti: String,
        name: String,
        phone_number: String,
        role: Set<String>,
        sub: String,
    };
    entity Userinfo_token  = {
        aud: String,
        birthdate: String,
        email: email_address,
        exp: Long,
        iat: Long,
        iss: TrustedIssuer,
        jti: String,
        name: String,
        phone_number: String,
        role: Set<String>,
        sub: String,
    };
}

```

### Main Models

- InputRequest
- IdToken
- AccessToken
- UserInfoToken
- TxToken (Transaction Token)
- Action
- Resource
- Context
- User
- Client
