![cedarling-diagram](https://github.com/JanssenProject/jans/assets/3717101/69b4733a-db95-4b32-821a-4189908b3c52)

### Cedarling Requirements

1. Listens for messages on the _Lock_ channel. These messages will includes events about revocation of: web sessions, oauth tokens, and device sessions. The app using the Cedar SDK will present a session or token as a JWT, but the main Cedar policy in a Cedling is to make sure the token/session is not revoked. This will keep the data small--revocations are relatively uncommon.
1. Retreive any policy updates from Git
1. Retreive latest JWKS keys (to validate JWTs)
1. Log all authz requests and metrics
1. Send health / metrics on PDP channel
1. Eventually... publish an OpenID AuthZEN API interface to Cedar.