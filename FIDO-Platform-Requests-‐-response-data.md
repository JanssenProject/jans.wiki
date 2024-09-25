# Platform

### Registration options
```
{
  "rp": {
    "name": "webauthn.io",
    "id": "webauthn.io"
  },
  "user": {
    "id": "s0QY0JEMuqUXlPUREJwc9QFE3MpOfFI2-plJln_S0Bs",
    "name": "mm",
    "displayName": "mm"
  },
  "challenge": "Ee7DKKc19eaE7lZsbTKI9sSK7ZTs1TX-Ymr3uiBYZBJodT4ElsL7EgJbYizLlz5tC71Te0Qx4z7O4oNM4ihAgQ",
  "pubKeyCredParams": [
    {
      "type": "public-key",
      "alg": -7
    },
    {
      "type": "public-key",
      "alg": -257
    }
  ],
  "timeout": 60000,
  "excludeCredentials": [],
  "authenticatorSelection": {
    "authenticatorAttachment": "platform",
    "residentKey": "preferred",
    "requireResidentKey": false,
    "userVerification": "preferred"
  },
  "attestation": "none",
  "hints": [],
  "extensions": {
    "credProps": true
  }
}
```

### Registration response

```
{
  "id": "f41BebMgcmMJ9RcyfwaYEdT7bHf2LfaK_k4JbXdA9fo",
  "rawId": "f41BebMgcmMJ9RcyfwaYEdT7bHf2LfaK_k4JbXdA9fo",
  "response": {
    "attestationObject": "o2NmbXRkbm9uZWdhdHRTdG10oGhhdXRoRGF0YVikdKbqkhPJnC90siSSsyDPQCYqlMGpUKA5fyklC2CEHvBFAAAAAAAAAAAAAAAAAAAAAAAAAAAAIH-NQXmzIHJjCfUXMn8GmBHU-2x39i32iv5OCW13QPX6pQECAyYgASFYIE7mmEipxDsQDI9g58J4B6sgI5zU3ImV-FIWuBNMIBEqIlgg7erW9BKbDFhdp9iTyWDAsza-xo3PB3jRowp0sKDktNo",
    "clientDataJSON": "eyJ0eXBlIjoid2ViYXV0aG4uY3JlYXRlIiwiY2hhbGxlbmdlIjoiRWU3REtLYzE5ZWFFN2xac2JUS0k5c1NLN1pUczFUWC1ZbXIzdWlCWVpCSm9kVDRFbHNMN0VnSmJZaXpMbHo1dEM3MVRlMFF4NHo3TzRvTk00aWhBZ1EiLCJvcmlnaW4iOiJodHRwczovL3dlYmF1dGhuLmlvIiwiY3Jvc3NPcmlnaW4iOmZhbHNlLCJvdGhlcl9rZXlzX2Nhbl9iZV9hZGRlZF9oZXJlIjoiZG8gbm90IGNvbXBhcmUgY2xpZW50RGF0YUpTT04gYWdhaW5zdCBhIHRlbXBsYXRlLiBTZWUgaHR0cHM6Ly9nb28uZ2wveWFiUGV4In0",
    "transports": [
      "internal"
    ],
    "publicKeyAlgorithm": -7,
    "publicKey": "MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAETuaYSKnEOxAMj2DnwngHqyAjnNTciZX4Uha4E0wgESrt6tb0EpsMWF2n2JPJYMCzNr7Gjc8HeNGjCnSwoOS02g",
    "authenticatorData": "dKbqkhPJnC90siSSsyDPQCYqlMGpUKA5fyklC2CEHvBFAAAAAAAAAAAAAAAAAAAAAAAAAAAAIH-NQXmzIHJjCfUXMn8GmBHU-2x39i32iv5OCW13QPX6pQECAyYgASFYIE7mmEipxDsQDI9g58J4B6sgI5zU3ImV-FIWuBNMIBEqIlgg7erW9BKbDFhdp9iTyWDAsza-xo3PB3jRowp0sKDktNo"
  },
  "type": "public-key",
  "clientExtensionResults": {
    "credProps": {
      "rk": true
    }
  },
  "authenticatorAttachment": "platform"
}
```

### Authentication options

```
{
  "challenge": "3jd6jPT-oL5Dw10BT8EAdrxky2QRduqjRBUBeEgeLcC-0NbsRRoSd92Y0Cz7Ah7ISa7CfcXK2pzE8rRGuXwdtQ",
  "timeout": 60000,
  "rpId": "webauthn.io",
  "allowCredentials": [],
  "userVerification": "preferred"
}
```

### Authentication response

```
{
  "id": "f41BebMgcmMJ9RcyfwaYEdT7bHf2LfaK_k4JbXdA9fo",
  "rawId": "f41BebMgcmMJ9RcyfwaYEdT7bHf2LfaK_k4JbXdA9fo",
  "response": {
    "authenticatorData": "dKbqkhPJnC90siSSsyDPQCYqlMGpUKA5fyklC2CEHvAFAAAAAg",
    "clientDataJSON": "eyJ0eXBlIjoid2ViYXV0aG4uZ2V0IiwiY2hhbGxlbmdlIjoiM2pkNmpQVC1vTDVEdzEwQlQ4RUFkcnhreTJRUmR1cWpSQlVCZUVnZUxjQy0wTmJzUlJvU2Q5MlkwQ3o3QWg3SVNhN0NmY1hLMnB6RThyUkd1WHdkdFEiLCJvcmlnaW4iOiJodHRwczovL3dlYmF1dGhuLmlvIiwiY3Jvc3NPcmlnaW4iOmZhbHNlfQ",
    "signature": "MEUCIQC_Hcrt63OZ6xzaYm4M8_H0jGRO3fSy_Q4QXPsjjqGiWAIgEQy2MwRHTqNoT-WPGYKSq_kWZR76PqzGDC3ejxp7iKA",
    "userHandle": "s0QY0JEMuqUXlPUREJwc9QFE3MpOfFI2-plJln_S0Bs"
  },
  "type": "public-key",
  "clientExtensionResults": {},
  "authenticatorAttachment": "platform"
}
```
_______________________________________________________

### Registration data 

```

{
    "createdDate": 1726852159277,
    "updatedDate": 1726852192567,
    "createdBy": "madhu2",
    "updatedBy": "madhu2",
    "username": "madhu2",
    "domain": "maduvena-topical-pup.gluu.info",
    "userId": "v_7YelfpNCniposniazbrvNRf1Pb8yCfkzDGIaB8HfE",
    "challenge": "unjGtyCg8MMZrTKnEv9OJYbntbouUUDXqxKrnbIqoDY",
    "attestationRequest": "{\"username\":\"madhu2\",\"displayName\":\"madhu2\",\"attestation\":\"direct\"}",
    "attestationResponse": "{\"id\":\"-uWSj_4MYugebEExfiQJYF9xLeE\",\"type\":\"public-key\",\"response\":{\"attestationObject\":\"o2NmbXRkbm9uZWdhdHRTdG10oGhhdXRoRGF0YViYY3AxIf3SgxC0l1umI-jcikMaqN52IrkWj_GolqVIhepdAAAAAPv8MAcVTk7MjAtuAgVX170AFPrlko_-DGLoHmxBMX4kCWBfcS3hpQECAyYgASFYICv4sbCe0rV28WqxRGCAGRuia-YOQdrRE1ypPUSQ0huUIlggKLiNgTmoFOlYdzKMVBZHfoEry4-lMmVJYuJslk9Cumw\",\"clientDataJSON\":\"eyJ0eXBlIjoid2ViYXV0aG4uY3JlYXRlIiwiY2hhbGxlbmdlIjoidW5qR3R5Q2c4TU1aclRLbkV2OU9KWWJudGJvdVVVRFhxeEtybmJJcW9EWSIsIm9yaWdpbiI6Imh0dHBzOi8vbWFkdXZlbmEtdG9waWNhbC1wdXAuZ2x1dS5pbmZvIiwiY3Jvc3NPcmlnaW4iOmZhbHNlfQ\",\"clientExtensionResults\":null,\"deviceData\":null}}",
    "uncompressedECPoint": "pQECAyYgASFYICv4sbCe0rV28WqxRGCAGRuia-YOQdrRE1ypPUSQ0huUIlggKLiNgTmoFOlYdzKMVBZHfoEry4-lMmVJYuJslk9Cumw",
    "publicKeyId": "-uWSj_4MYugebEExfiQJYF9xLeE",
    "type": "public-key",
    "status": "registered",
    "counter": 0,
    "attestationType": "none",
    "signatureAlgorithm": 0,
    "applicationId": "maduvena-topical-pup.gluu.info",
    "backupStateFlag": true,
    "backupEligibilityFlag": true
}
```
________________________________________________________

[[(https://github.com/user-attachments/assets/c8befae4-6b94-4e56-86a6-7af6e466c667)]]

![](https://github.com/user-attachments/assets/c8befae4-6b94-4e56-86a6-7af6e466c667)
____________________________________________________________
![](https://github.com/user-attachments/assets/8cea4ae1-2a05-450d-b702-06048a17dca5)

