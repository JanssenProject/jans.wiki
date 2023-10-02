![new_mobile_architecture-toplogy](https://github.com/JanssenProject/jans/assets/3717101/74a04d6e-5ff6-4d32-b03a-db2b9a90fcbd)

## Tokens

* SSA : Software Statement Assertion -- a JWT issued by Welab and bundled in the mobile application binary. This JWT is presented when the device performs client registration and provides metadata about the software that enables automated provisioning.
* id_token : A JWT identity assertion returned to the mobile application by the AS after a web authentication flow that details the authentication event. User claims may be included in this token, or the AS may require explicit request to the AS Userinfo endpoint which returns its own JWT.
* Access Token : A reference or value token returned to the client that may contains scopes specifying the extent of access for the client which obtained it. The access token may include other standard OAuth claims or extension claims. 
* Client Update Token: This is a one-time-use reference token presented by the client to they client registration endpoint to update its data, e.g. a new public key resulting from rotation.

## Step One: Dynamic Client Registration 
![new_mobile_architecture-toplogy](https://github.com/JanssenProject/jans/assets/3717101/ed2d9933-199c-411c-9491-9b021262b0f8)

```
title Mobile Bank Security - Dynamic Client Registration

actor Person
participant Device
participant App
participant Auth Server
participant API Gateway
database Identity Store
participant Google Play Store


Person->Device: 1. Open App
Device->App:
App->Auth Server: 2. DCR Request:\nSSA, Attestation\nPublic key
Auth Server->Auth Server: 3. Validate SSA
Auth Server<->Google Play Store: Validate Attestation
Auth Server<->Identity Store: Create client record
Auth Server->App: client_id\nclient update token
App->App: Ready for User\nIdentity Enrollment
```