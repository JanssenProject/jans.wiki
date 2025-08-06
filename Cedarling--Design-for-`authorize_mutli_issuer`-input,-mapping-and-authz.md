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
    "mapping": "Jans::Access_Token", 
    "payload": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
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

### Alternate design

Require the tokens in `context.tokens`

```

##### Notes

* Some really shitty IDPs might not mint tokens with the `iss` claim. We should perhaps just ignore these lame domains for now.