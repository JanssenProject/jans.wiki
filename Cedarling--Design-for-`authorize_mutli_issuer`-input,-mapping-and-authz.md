### See Also
* https://github.com/JanssenProject/jans/issues/11834

## Input JSON 

This is the easiest, because all the developer does is send a list of all the tokens: 

```
[
  {
    "mapping": "Jans::Tx_token",
    "parent": "Jans::Workload",
    "payload": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9..."
  },
  {
    "mapping": "Jans::Access_Token", 
    "parent": "Jans::Workload",
    "payload": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  },
  {
    "mapping": "Jans::Id_token", 
    "parent": "Jans::User",
    "payload": "eyJhbGciOiJFZERTQSIsInR5cCI6IkpXVCJ9..."
  },
  {
    "mapping": "Jans::Userinfo_token"
    "parent": "Jans::User",
    "payload": "eyJhbGciOiJFZERTQSIsInR5cCI6IkpXVCJ9..."
  }

]
```

We could also require the developer to specify the domain for each issuer... but why do this when its better to rely on the `iss` claim in the token...

```
{ "accounts.google.com": 
  [
     {
       "mapping": "Jans::Tx_token",
       "parent": "Jans::Workload",
       "payload": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9..."
     },
     {
       "mapping": "Jans::Access_Token", 
       "parent": "Jans::Workload",
       "payload": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
     }
  ],
 "idp.dolphin.sea": 
  [ 
    {
       "mapping": "Jans::Id_token", 
       "parent": "Jans::User",
       "payload": "eyJhbGciOiJFZERTQSIsInR5cCI6IkpXVCJ9..."
    },
    {
       "mapping": "Jans::Userinfo_token"
       "parent": "Jans::User",
       "payload": "eyJhbGciOiJFZERTQSIsInR5cCI6IkpXVCJ9..."
     }
  ]
}
```

#### Mapping

1. There is only one `User` and `Workload` parent entity!
2. All tokens are referenced via the `principal`. For example, consider this conceptual data structure:

```

- Jans::User
  - tokens
    - iss : google.com : [token1, token2, token3]
    - iss : dolphin.sea : [token4, token5]

- Jans::Workload
  - tokens
    - iss : google.com : [token6, token7, token8]

```

### Policy 

How could we make a policy that says the workload should get access if it has any access token from Google that has with scope-a? In the policy we only have access to this mapping through the principal. So it would have to be something like scoppe in principal.tokens.iss["google.com"]

### Sequence Diagram

Link to sequencediagram.org diagrams.

### Alternate design

Require the tokens in `context.tokens`

```

##### Notes

* Some really shitty IDPs might not mint tokens with the `iss` claim. We should perhaps just ignore these lame domains for now.