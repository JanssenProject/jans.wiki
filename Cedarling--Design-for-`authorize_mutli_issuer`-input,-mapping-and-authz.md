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

#### Mapping

1. Cedarling processes tokens and puts them in the context
2. How would the Cedarling create User, Role and Workload entities if there is more then one id_token or access token? Or if you want RBAC... use the other authorize interfaces... not this one? 

### Policy 

```
permit(
  principal in Acme::Role::"DolphinFeeder", 
  action == Acme::Action::"GetFood", 
  resource in Acme::Resources::"ApprovedDolphinFoods",
  context 
) when {
   context.access_token.iss == "google.com" &&
   context.access_token.scope == "https://acme.com/scopes/dolphin/feed"
};

```

### Sequence Diagram

Link to sequencediagram.org diagrams.
