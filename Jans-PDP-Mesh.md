
![cedarling-diagram](https://github.com/JanssenProject/jans/assets/3717101/c56908f4-a6a9-41a6-8d0b-52fe229253ee)

### Cedarling Requirements

1. Listen for messages on the _Lock_ channel for revocations: sessions or tokens.
1. Send health, telemetry, and optionally audit info on the _Audit_ channel
1. On startup and periodically retreive policy updates from Git
1. On startup and periodically retreive latest JWKS keys (to validate JWTs)
1. Eventually... publish an OpenID AuthZEN API interface as a REST alteranative to the cedar SDKs
