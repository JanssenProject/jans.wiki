![new_mobile_architecture-toplogy](https://github.com/JanssenProject/jans/assets/3717101/74a04d6e-5ff6-4d32-b03a-db2b9a90fcbd)

## Tokens

* SSA : Software Statement Assertion -- a JWT issued by Welab and bundled in the mobile application binary. This JWT is presented when the device performs client registration and provides metadata about the software that enables automated provisioning.
* id_token : A JWT identity assertion returned to the mobile application by the AS after a web authentication flow that details the authentication event. User claims may be included in this token, or the AS may require explicit request to the AS Userinfo endpoint which returns its own JWT.
* Access Token : A reference or value token returned to the client that may contains scopes specifying the extent of access for the client which obtained it. The access token may include other standard OAuth claims or extension claims. 
* Client Update Token: This is a one-time-use reference token presented by the client to they client registration endpoint to update its data, e.g. a new public key resulting from rotation.

