
![Gluu_Authz_Archiecture](https://github.com/JanssenProject/jans/assets/3717101/578025f4-923a-4e4c-a5a7-d6666c5dcc96)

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


[Lock - Cedarling Authz Sequence Diagram](https://sequencediagram.org/index.html#initialData=C4S2BsFMAIBkHsDGBraBaaBhSATAhgE7ggB2A5tAIICuwAFgF7QDKkAjtZCYjACIh4yBPAFsAUGLyJg8AtAAKkAgGd4JMV1DAAntABCBeAHdlSjSS26Dx03MoAHe+cvQA6pABGysJGdgreCSolPIAkn46WLiExOQRujT0LEoAbmaa-nBIqACyeMrAZmKKKmpoAHzWJkoAXNAAcngpIGR4hQA6FvDQRp7ehWJVthXuXj51AOIAogAqYqP9kBVDtdCDhtUEyxu2VI51pCnwyL4rdo7bNqsEuCA30utX5-YViXTJBGkEdW8k0ABK7E4BWgAAp5ABpTBTACUYjeHy+l02dX4yns4DwugQZFICkEkFByjhJVUJGRthqbwyiDapx2SletHerE+q3hzMRjMqDOedUQ8Bw9Keexe5QRrK+dRmxy4AKBkBB4KhsI5SUl3IlqVWAFV7PhCtAZScSJ1QhYlDx7KA1CxEAQQNa1SztVseSKHPY6lIeMplAB9GQm6AAKVcMzBACJKDNIzCADSdEA4QOyv5hmaJkg62ykABm3QzEjOouWgWCYUms2gAHoPHhMdxIJ03rIQAw2iA1D85npy1QwhVsPgiKQyPyG+BoHhmQxQQBvSM+xUBoNcSM9gC+cOHMTHQ+io-IdQAjAA6aAANQbybpofDLBaJDa1BunQATBfMHRIChoCA82gNc-huI4ThwMRdyPMgyyCAdQh+cBwGMQZ+xCUIKSUUU6mUahEF9ZRULg9CmXVV06kBMCYGNLhnS5N0ED-PIClWep4FAPNtGlNNoFA2UIMY3J8kKN0oNicdoD1A1qJ4yikE7W1YBAAogA)