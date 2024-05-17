
![lock-cedarling](https://github.com/JanssenProject/jans/assets/3717101/cf3d2a5d-26d6-43d3-8ffa-21858c28b8a2)


### Cedarling Requirements

1. Websockets: Get updated [Token Status List JWT](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-status-list-02#name-status-list-response)
1. Validate Token Status List JWT with Auth Server Public Key
1. REST call to `/audit` endpoint of Message Hub health to send telemetry, health and logs
1. On startup and periodically retreive policy updates from Git
1. On startup and periodically retreive latest JWKS keys (to validate JWTs)
1. Future: OpenID AuthZEN API REST interface (alteranative Cedar SDK)

### JWT Token Requirements

1. Must contain claim with token UUID
1. Must be valid: `exp`, `nbf`
1. Must have valid signature from trusted JWKS endpoint

### Token Revocation List JWT

This is a new kind of JWT. Not sure if this token should be signed by the AS or the Lock Master. Looks like this:

```
{"revoked_tokens": ["9zRbNR3RZVapfGuAXgzrXWt9", "46ur92TFhHIGyEdK7Q54yzxhH", "4Tk9XzdLI4Kh5gNzA5umiYy1VbZv", ...],
 "iat": "...", 
 "exp": "...",
 "nbf": "...",  
  ...
} `
```



### Sequence Diagrams
* [API Access Control](https://sequencediagram.org/index.html#initialData=C4S2BsFMAIBkHsDGBraBaaBhSATAhgE7ggB2A5tAIICuwAFgF7QDKkAjtZCYjACIh4yBPAFsAUGLyJg8AtAAKkAgGd4JMV1DAAntABCBeAHdlSjSS26Dx03MoAHe+cvQA6pABGysJGdgreCSolPIAkn46WLiExOQRujT0LEoAbmaa-nBIqACyeMrAZmKKKmpoAHzWJkoAXNAAcngpIGR4hQA6FvDQRp7ehWJVthXuXj51AOIAogAqYqP9kBVDtdCDhtUEyxu2VI51pCnwyL4rdo7bNqsEuCA30utX5-YViXTJBGkEdW8k0ABK7E4BWgAAp5ABpTBTACUYjeHy+l02dX4yns4DwugQZFICkEkFByjhJVUJGRthqbwyiDapx2SletHerE+q3hzMRjMqDOedUQ8Bw9Keexe5QRrK+dRmxy4AKBkBB4KhsI5SUl3IlqVWAFV7PhCtAZScSJ1QhYlDx7KA1CxEAQQNa1SztVseSKHPY6lIeMplAB9GQm6AAKVcMzBACJKDNIzCADSdEA4QOyv5hmaJkg62ykABm3QzEjOouWgWCYUms2gAHoPHhMdxIJ03rIQAw2iA1D85npy1QwhVsPgiKQyPyG+BoHhmQxQQBvSM+xUBoNcSM9gC+cOHMTHQ+io-IdQAjAA6aAANQbybpofDLBaJDa1BunQATBfMHRIChoCA82gNc-huI4ThwMRdyPMgyyCAdQh+cBwGMQZ+xCUIKSUUU6mUahEF9ZRULg9CmXVV06kBMCYGNLhnS5N0ED-PIClWep4FAPNtGlNNoFA2UIMY3J8kKN0oNicdoByUhgGgEhICMe8ZhqToaL+SikE7W1YBAApIMPcSDxHcS6mvYgDWotNOnU2kbT+bSQQzIA)
* [Cedarling Startup](https://sequencediagram.org/index.html#initialData=C4S2BsFMAIBkHsDGBraBaaBhSATAhgE7ggB2A5tAMrCHACuADlZAI52QmIwAiIeZBPAFsAUCI6hgATyy5CxcuJKSZAQTrAAFswIA3SASUq4SVAFk8AZ2AGjYGQHEwY+A2Ai8AI3gAPaPH0CaHUtHUCALmgABXhiRBBIS2hEeDpwHGg8cEt4aE8YTUIMlJxcfyCGOk9iS00y+BJoLRgAd0hPEWx8IlIyNAA+J2BIh0hgaNiQeMToESGBrvleyJi4hMslHBFXdy9ff0DZboUySIApAHUAaUpk1PTM7Nz86EKCYvhSrcWe8gGQ7SUAwRaAOACiABVoJcbtAwSQcAx4KRgAAKSwAShEALCBgWcl+p2h11uACVEkiSJZIOisRxvgSTvjjstoABGAB00DIHAMeBs0GQkCkGx+TP6OKBegMkQA8jjuJhSdByWxEsAADokAD0BEgZBA1gMWuglhAZBIAH0hVIALyVTyWs1kE0cRDW4W2t32qomyyWPCWgBWLWAtoA3hyowBfV0+Bi2tmvVKGSXAvH9MWs+UabSK5XkyyU6mdRm9f653EESIQ+BCxqq9jWE0MAggXT8mA24lQvC5kgmgR4ZSW6QMSC2zDECRYPVbNPSgjMpbkSKqRBcf3QWv1nta1EAIlUEIPWKzf36CBQ0AsRur0ORjSvqEwhRIJEg4BEz5vVhsS8zMtV38ZBSxZC8f1vf9Im1PscDAE0AXgNsAC9+RABpIgAIUgQgDGCCFv1MX872XQlIksOgN0SDYgA)
* [Simple Authz in Browser App](https://sequencediagram.org/index.html#initialData=C4S2BsFMAIBkHsDGBraBaaBhSATAhgE7ggB2A5tAMogC2ADlNAIICuwAFgF5WQCOLkEohgAREHjIE8NAFAy8iYPALQACpAIBneCRmDQwAJ7QAQgXgB3TRr0kDxs5esqmdOrftZchYuQ9hjVg4eAgA3Gxl1LR00AD5HKw0ALmgAOTxQkDI8YEgAHTt4aAtIACNNMEgZBOc4mo1mNxTSUPhkKvqXNzrzRIIUglwQQcVq3udGujig9hDw-uY2dhJoACU+AU1gaAAKVQBpTABRAEoZGbmNHqdk6DFNBjxjBDJSNQlIHc0zqO0Sa76SRm+hAiByHXGV1iF0oGnmKXOS0uBABE1cdBSiHgOAhNy6U2hSNhYVuABU2oI1htIFtdgdjmcYXCoUySQsAKp0fC5aDk9okAoASTsGmEdFAOioiAIIHFiOCxPmqIa6JSCmEmk0AH0lPzoAApADqpOgABoCiAcDqKSsjaTzSR2c5SAAzIp2sZ4ybKhaGyDgLE0SAAQmgkQ0fx9KRwRW0QY4pDInr6PsmKXW-Bp2zjkATfk63ti2HwRETmLw4HA0DwS04OwKAG9oAAidU07W6wTNlJMe3QArQFuW6387vQQV9gctljOkhusfs0lT1uKEA6MctzKQCzVxBYlh2ZvLwbaFgEYRj5sACXgQfHJE0Z7wQhgqmf-ubAF8zsWfIm4r+pbkCkACMAB00AAGoVpa4IGsaVBZCQORnjSBQAEwQZg7CQCg0AgC60Cdg+1aDNAgytO0OAFAAzFhOF4fAHANHQ8DEIgIA0jIgG+GQqaqswlaWMmaLdPEkILPcjzGJQwAsC6LpAA)