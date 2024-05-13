
![gluu-authz-architecture-05-2024](https://github.com/JanssenProject/jans/assets/3717101/83bd0846-ad9c-4442-a83e-b6f7ef7cb97b)


### Cedarling Requirements

1. Listen for messages on the _Lock_ channel for revocations: sessions or tokens.
1. Send health, telemetry, and optionally audit info on the _Audit_ channel
1. On startup and periodically retreive policy updates from Git
1. On startup and periodically retreive latest JWKS keys (to validate JWTs)
1. Eventually... publish an OpenID AuthZEN API interface as a REST alteranative to the cedar SDKs

### JWT Token Requirements

1. Must contain unique id
1. Must be valid: `exp`, `nbf`, `aud`
1. Must have valid signature from trusted JWKS endpoint

### Web Socket Requirements

1. MTLS
2. Dynamic Client Registration ? 
3. Optional SSA