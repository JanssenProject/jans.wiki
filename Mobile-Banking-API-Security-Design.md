
![bank-mobile-topology](https://github.com/JanssenProject/jans/assets/3717101/5a50d95c-2475-4f2d-8da4-7824b1f0e644)

## Tokens

* SSA : Software Statement Assertion -- a JWT issued by the Bank and bundled in the mobile application binary. This JWT is presented when the device performs client registration and provides metadata about the software that enables automated provisioning.
* id_token : A JWT identity assertion returned to the mobile application by the AS after a web authentication flow that details the authentication event. User claims may be included in this token, or the AS may require explicit request to the AS Userinfo endpoint which returns its own JWT.
* Access Token : A reference or value token returned to the client that may contains scopes specifying the extent of access for the client which obtained it. The access token may include other standard OAuth claims or extension claims. 
* Client Update Token: This is a one-time-use reference token presented by the client to they client registration endpoint to update its data, e.g. a new public key resulting from rotation.

## Dynamic Client Registration 

Dynamic Client Registration ("DCR") is key to security. Each device has its own unique client registration record--it's own client_id, it's own registered public key. By registering a public key, it enables us to perform client authentication using asymetric secrets, and to use proof of possession tokens, which mitigate any attacks that involve a leaked token. Also during DCR, we can verify the integrity of the software--that the app calling our API has not been modified--by comparing the checksum of the software installed on the device with the checksum available on the Play Store / App Store.

![Mobile Bank Security-DCR](https://github.com/JanssenProject/jans/assets/3717101/737237f7-b350-44a2-b213-3556ab9da689)


```
title Mobile Bank Security - Dynamic Client Registration

actor Person
participant Device
participant App
participant Auth Server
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
[sequencediagram.org link](https://sequencediagram.org/index.html#initialData=C4S2BsFMAIFkHsBGIrQEIEMB2BraBlSAYwFcAnMAT2gFpoARSrDAWxCOgGFwRIthoAJUgBzEAGdgZDKHhYAUPIxFg8MtAAKkMuLnyADhjKgiIQ-waQAbu0gGjJs9gEBBffvvH2Tiy5LAACwJtK215ABMZDEQMcRgASXC+UGBqfFUyO0MvU3MBAHF4eBFUDXAMNIy7LR05GgA+emtbAC5oAEYAOmgAeX0+aDcPJpsiSAahlvkhif8gwjJQsjaAJm76TkEhSABHEkhJFoAdLHx8FwAaQeBgA+AZEDkTjRJEHg4cSEppueDF7VmgT+SzaAGZugA1DA8SK3AjnH5AhZLAA8DUKxVK5UqakgbQALJDoSBYTAXDc7g89H4kSFtGj6olklQCFU2gBWbqcTIyGBEHjJaCZIhqcKI+Z0sgTdxtABs3X5vH4AH0SSdFYKSPpSdBVJ8FDN6pNoAB2brCDDhagAMzU0AAqnEyCcmfwWQBRLBkeDgcAsZLyIA)

## User Registration and Authentication

After the Mobile Bank App instance has performed DCR on the person's device, we need to identify the Person and enroll credentials for subsequent authentication. To do this, Mobile Bank App will make multiple calls to the [Authorization Challenge endpoint](https://docs.jans.io/v1.0.18/admin/auth-server/endpoints/authorization-challenge/) until a code is returned, per the [OAuth 2.0 for First-Party Native Applications](https://www.ietf.org/archive/id/draft-parecki-oauth-first-party-native-apps-00.html) draft. Each workflow is defined using an Authorization Challenge [interception script](https://docs.jans.io/v1.0.18/admin/developer/scripts/authorization-challenge/). The Mobile Bank App invokes a specific script using the `acr` request parameter. Once the Mobile Bank App obtains a code, it will present it at the `/token` endpoint along with client authentication to obtain an access token JWT 

## Client Authentication at the token endpoint

The Client should use private key authentication.

## API Authorization

How to evaluate access tokens and other contextual information to control access to the Bank's API.

## Logout

How a person can terminate an active session on the mobile device.

## Scopes

Publication of scopes; mapping of Scopes to Verified Permissions; API gateway scope filter; publication of scopes in SSA; dynamic scopes