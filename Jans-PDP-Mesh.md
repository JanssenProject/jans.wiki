
![cedarling-diagram](https://github.com/JanssenProject/jans/assets/3717101/f3777e33-4ed1-46a0-87d5-ccf65e0984c0)


### Cedarling Requirements

1. Listen for messages on the _Lock_ channel for revocations: sessions or tokens.
1. Send health, telemetry, and optionally audit info on the _Audit_ channel
1. On startup and periodically retreive policy updates from Git
1. On startup and periodically retreive latest JWKS keys (to validate JWTs)
1. Eventually... publish an OpenID AuthZEN API interface as a REST alteranative to the cedar SDKs
