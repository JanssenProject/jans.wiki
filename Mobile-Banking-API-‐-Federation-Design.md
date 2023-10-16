
![new_mobile_architecture drawio (1)](https://github.com/JanssenProject/jans/assets/3717101/e97db574-70a5-45bd-880c-5fabe1a35255)

## Tokens

* SSA : Software Statement Assertion -- a JWT issued by the Bank and bundled in the mobile application binary. This JWT is presented when the device performs client registration and provides metadata about the software that enables automated provisioning.
* Access Token : A reference or value token (JWT) returned to the client, whose JSON payload may include standard and extension claims. For access tokens which are used to calling a Bank API, DPoP access tokens mitigate the risk of token leakage. 
* id_token: Identity Assertion obtained after the code flow. 
* Client Update Token: This is a one-time-use reference token returned to the client after DCR, enabling the client to update its own data, e.g. perform key rotation.
* Transaction Token: A token that aligns with this proposed [OAuth Draft](https://sgnl-ai.github.io/transaction-tokens/) that provides a fine-grain token to share information available across microservices.

## Scopes

In OAuth, the scope claim values of the access token are frequently used to convey the extent of access granted to the client. Which scopes a client can obtain during DCR is determined by the presented SSA. The required scopes for an API are defined in the OpenAPI metadata using the `security` and `oauth2` schema. Note in the example below how the endpoint URL and HTTP method are used for course grain access control.  

```
  /api/v1/account:
    get:
       security:
        - oauth2:
          - https://bank.tld/account.read
          - https://bank.tld/account.admin
```

## Policies 

Policies are defined using the [Rego](https://www.openpolicyagent.org/docs/latest/#rego) language, which are evaluated by a local [OPA](https://www.openpolicyagent.org/docs/latest/#running-opa) authorization service. Because OPA requires all data and policies in memory, the OPAL server is used to stream realtime updates to OPAL clients in a fanout pub-sub topology, which update the local OPA instances via the OPA bundles API.

## Dynamic Client Registration 

Dynamic Client Registration ("DCR") is key to security. Each device has its own unique client registration record--it's own client_id, it's own registered public key. By registering a public key, the client can authenticate using an asymmetric secret. It's also possible to user proof of possession tokens, mitigating the risk of a leaked token. Also during DCR, we can verify the integrity of the software--that the Mobile Bank App calling our API has not been modified--by comparing the checksum of the software installed on the device with the checksum available on the Play Store / App Store.

![image](https://github.com/JanssenProject/jans/assets/32794267/2475128a-5612-4d46-87c4-de9998801cca)

```
title Mobile Bank Security - Dynamic Client Registration

actor Person
participant Device
participant App
participant App Server
participant Play Integrity API
participant Google Play server
participant Auth Server
database Identity Store

Person->Device: 1. Open App
Device->App: 
App->Play Integrity API: 2. requestIntegrityToken(nonce)
Play Integrity API->App: 3. token
App->App Server: 4. token
App Server->Google Play server: 5. decrypt and verify token
Google Play server->App Server: 6. token payload
App Server->App: 7. integrity verdict
App->Auth Server: 8. DCR Request:\nSSA, Attestation (integrity verdict as claim)\nPublic key
Auth Server->Auth Server: 9. Validate SSA 
Auth Server<->Auth Server: 10. Validate attested integrity verdict \n (using interception script)
Auth Server<->Identity Store: 11. Create client record
Auth Server->App: 12. client_id\nclient update token
App->App: 13. Ready for User\nIdentity Enrollment
```

## User Registration, Authentication, Step Up

After the Mobile Bank App instance has performed DCR on the person's device, we need to identify the Person and enroll credentials for subsequent authentication. To do this, Mobile Bank App will make multiple calls to the [Authorization Challenge endpoint](https://docs.jans.io/head/admin/auth-server/endpoints/authorization-challenge/) until a code is returned, per the [OAuth 2.0 for First-Party Native Applications](https://www.ietf.org/archive/id/draft-parecki-oauth-first-party-native-apps-00.html) draft. Authentication, registration and stepped-up flows are specified by the client using the `acr` parameter of the Authorization Challenge request. Each `acr` is mapped to a Gluu Flex [interception script](https://docs.jans.io/head/admin/developer/scripts/authorization-challenge/). Once the Mobile Bank App obtains a code, it will present it at the `/token` endpoint along with [JWT private key client authentication](https://docs.jans.io/head/admin/auth-server/client-management/client-authn/#client_secret_jwt) to obtain an access token.

```
title Mobile Bank Security - Resource Owner Interaction

actor Person
participant Device
participant App
participant Auth Server
database Identity Store
participant API GW
participant PDP
participant Bank API
Person->Device: 1. Open App
loop Register | Authenticate | Step-up
App->Device: 2. Login screen
Person->App: 3. Do something
App<->Auth Server: /authz-challenge
end
Auth Server->App: code
App<->Auth Server: /token
App->API GW: call endpoint
API GW->API GW: validate\nclient creds
API GW->API GW: validate\naccess token
API GW<->PDP: Authorize scopes
alt success
API GW<->Bank API: get content
API GW->App: resource
end
alt fail
API GW->App: Error Code
end
```
![Mobile Bank - RO Authn](https://github.com/JanssenProject/jans/assets/3717101/5e798992-7e09-4e4e-a607-a7e722cea31a)

[sequencediagram.org link](https://sequencediagram.org/index.html#initialData=C4S2BsFMAIFkHsBGIrQEIEMB2BraBlSAYwFcAnMAT2gFpoAlSAZ3nKJgHkB3LSM6AJJZgfDEVDwsAKCljg8fgAU+LaQAcMZUERAbh0ACKQAbiHZSNWs7uzBoAQTVqLm7Tf32SwABYE+xvikAEwxgDEQMJhgBIMhhKgJ5MkgXKx09O3tFAWgAcQB1VLcM6EUDRSLrEsxcB2ypZTJVGgA+I1N2AC5oAEYAOmgONTiHJylweHg1BkgAcxAmEX4AHwcvbzjtUJhV-BE1GhJnRwO2kzNIboAmAYAZeHmsaCYiZLiGlUlWk+6AZgGDPBnvAALaQHwgLCzKQnAA833WfjIATI3QA9Bh1gAvGhEbwYcBQKEpOJBGGIwjIvjfJzdIjwWIwpzwlqeHxIlHo+Q4d4nb7ZPL5OkE8DQUlqeCQ4AwgUFfk5ArdYwEkAhEQAHSwRHAIE20FekCCTBlCvy8sFSpVasgmrE7CYTGg3N5svyLLKim6bO8ChAWJgLymzFk4DsTBIRHtxqyppZNTwMe6s3B+skImEJsFNLU3WSLDYJKwZIJdgAZhgUJm5azadAAKJkMgKaAAYQZhbJQA)

## API Authorization

The API Gateway is the policy enforcement point. It relies on a local OPA server, running as a sidecar to make the policy decision.

## Logout

As client tokens are short lived, the Mobile Bank App can just delete the local copy of the token. 

