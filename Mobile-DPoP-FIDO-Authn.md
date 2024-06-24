A design for a first party mobile application that leverages dynamic client registration (DCR), DPoP access tokens, and FIDO user authenticaiton. In Jans Auth Server, we would end up having at least three long lived entries: one for the person, one for each device (client), and one for each FIDO credential. 

This spec leverages the following IETF drafts 
* [OAuth 2.0 for First-Party Native Applications](https://www.ietf.org/archive/id/draft-parecki-oauth-first-party-native-apps-00.html)
* [The Use of Attestation in OAuth 2.0 Dynamic Client Registration](https://www.ietf.org/archive/id/draft-tschofenig-oauth-attested-dclient-reg-00.html).
* [OAuth 2.0 Demonstrating Proof-of-Possession at the Application Layer (DPoP)](https://www.ietf.org/archive/id/draft-ietf-oauth-dpop-16.html)


![Mobile Authentication with DPoP and FIDO)](https://github.com/JanssenProject/jans/assets/3717101/c4aac578-056f-456d-a811-44fbfcfc65ef)


```
title Mobile Authentication with DPoP and FIDO

actor Person
participant App
participant Device
participant Device Keystore
participant Auth Server
participant Fido2 Server
participant API
participant App Store

fontfamily mono
autonumber 1

critical Download App
Person->App Store: Search for App
Device<->App Store: Install App
end 

critical Dynamic Client Registration
Person->App: Start App
App<->Device: Get Device info
Device<->Device Keystore: Generate keys
Device->Auth Server: /register : Send public key\nfor client authn + app attestation
Auth Server->Auth Server: validate\napp attestation
alt attestation good
Auth Server->Device: client registration response
else attestation bad
Auth Server->Device: 400 {"error":"bad_attestation",\n"error_description": "Server verification of app attestation failed"}
end
end

alt Enrollment (First time using app)

Person<->App: uid / pw\n(future: NFC card,\n or verifiable credential)
App->Auth Server: POST /authz-challenge \n  {"acr_values":"pw-enroll",\n  "client_id":"1234",\n  "scope":"authz-challenge"}
Auth Server->Auth Server: validate pw
App<->Fido2 Server: FIDO biometric enrollment
Auth Server->App: code
end
 
alt Call API
App->Auth Server: POST /authz-challenge \n  {"acr_values":"fido2",\n  "client_id":"1234",\n  "scope":"authz-challenge"}
Auth Server->App: 403 Forbidden\n  {"error": "authorization_required",\n   "device_session":"uY29tL2F1dGhlbnRpY"}
loop authn required because id_token invalid
App->Device: Android / iOS\nFIDO API
Person<->Device: present biometric
App->Fido2 Server: /fido 2: Find user by keyHandle+RP, check fido2 response signature
Fido2 Server-> App: Mint token with type fido2
App->Auth Server: POST /authz-challenge\n  {"acr_values":"fido2",\n  "client_id":"1234",\n  "scope":"xyz",\n  "device_session":"uY29tL2F1dGhlbnRpY",\n  "fido2_token":"9d2d-848919ce89c9"}
Auth Server->Auth Server: Verify fido2 token
Auth Server->App: code
end
App->Auth Server: /token\ncode + private key authn
Auth Server->App: Issue DPoP access_token
App->API: access_token
end
```

[https://sequencediagram.org](https://sequencediagram.org/index.html#initialData=C4S2BsFMAIFkHsBGIrQIIFdgAtIDtQBjAQ1Hj2gHcxtoARABXgemLwBNoAxASToHkAUIOKFg8AE7QGkCQGdyggA7EJRECoLolS5avWbg9SADcQhSHrXmNbI3VPmYAaUgBPOeImWV1wra1MHGgAZVkTWSsDO24QdngAJlDwyN9owIYeKJtDbSVQr0tBADNyYGLiAFsUN2hK8ngRLHIMSsRZAF4ARmE0nJiAYWw2AHNIWEgewgkwc2JwenhKPHB4Yk40HUEZeXIAWgA+TfyQwoAuZNVCWlKpY8EHMwsAHkPjgslIC548T3mF+74TjCaazEgLOhuPBVczQAbgED4IwAJUgIxAngkpBAih2Cjwbx0F1O+jygmOrwOjycFwA4pB7I4LNAQHhSg8mZBKdTma4POdoPS8LJSDAANbuOQcp6QN5YWhhCQRCQXAD03nRnlk0GJQOgSgwiARhGgErcAB02ZJoIQEUjWPKKABqVg6VjAYCQP5kPDk+XJJWyOXBRXKi4meZxUWW4hu0ie70433zIzxr3AbHkaAjeDwdh+kMpCSHHlfG12rQajHALE+6DeORKchySyQcAt90JjN1xDrAsKoslzkXAAsAAYx9AAN4AIlkEkkM7OM977AA+mnE+QZwAaS1ziQLiRr9he0FKH1L6Az0Pa5UgYpzOvwYqu-Kb7tJ6AVFCQdgzgBfQQgWAjhhBTaAAFE8AXcBwEqe0AAouBAeQjFABDoAwORWRGN8AEphDxchKWOC4MDiaBVX1ShLUQ4osAwbwLgAOS4AYbVUdg9woa170fYgjRgaY-yREB5kI45gwHQMVWkfgQgAFSo4h5QALz2a5-nwMZoEtaBpxnURjwjcAMC9JcZyUSg9nwWDwF3fTr1tRECDXOJLK6BIAGYR0cihrzkQh4CUSBLNUnANK0uCdLCoCghk5VpIDMNoFMqNPRo8kdEpFD4iSW85N4ARoGQeAEJrWE7PgOCEIIfsUqDI4iRtPNWzA6ARHAIwBn+dBMmypRksKi4GAU5TVQi7AouGGK8F0pzZ2MtdTPMuRLMffL-IMmcXKRdz-2XLzfO2wLgtC8L1M02aoHmuKGsKwklFHMdvO4SRkHYU88EWg8jyvIz5UkEA1MzPA128ABHCjvH-HiDOvU8ZTXFs5Bw7dlwwABNBIAE5gAAGQSLgunYWlsHARA8GRJQscAwRVhCh0cAoKGYb-UrIBIbCYDiNdxAlChWXS-MpKpYd0A4BdKOokAFMtYr+H6rJiLwbkJaUBt7TKiqZkIQbDjyxJGrk1VNvgaAEguFCOCwlspEQWozQACTYdgoCdZEGB3G1cEIMVvziY2GybX4YBwkZoWAJjLCNgrBwOPILlgVl0PgQWqBoaBgDcULA-yg2jn9Eb5KUlSrui26xl+5bVos5dzYSU7dorYADs8ny-Phs6QrC5cAA83DU5ukacFGvXRvBLOxvHCeJ0nycp6naebxv+fT-BLNx9gEnYPYAA4R333Gulxixj8IXH6YSk3hqLC4ADVZAfWpG+zjffRvx7mue1rT1A0WOg76yTVALfAlpgqnmgC6TWIAIyZTNMzbAn9i4JzItAHgaNzL0CYCwUQFg0br0FoXNAmQLj4InkQ-AACgA)

## DPoP Detailed Sequence Diagram

```
title DPoP sender-constraint access_token and refresh_token

autonumber 1
note right of RP: Authorization Code Flow
RP->AS: Request authorization with dpop_jtk
AS->AS: dpop_jkt saved for authorization code
AS->RP: Return authorization code

note right of RP: Token Request
RP->AS: Request token with DPoP JWT
AS->AS: Validates DPoP JWT
AS->AS: Validates dpop_jkt against DPoP JWT if it's authz code

AS->AS: Creates access_token bound to public key cnf/jkt
note right of AS: if AT is bearer cnf/jkt is available via introspection 
AS->RP: Returns DPoP-bound access_token with cnf/jkt (response token_type=DPoP)
RP->RS: Request resource with access_token and DPoP JWT (with "ath" - AT hash)
RS->RS: Validates access_token against DPoP (public key match cnf/jkt)
RS->RS: Validates DPoP against access_token (access_token hash in DPoP "ath")
RS->RP: Return protected resource
```

![DPOP-sequence](https://github.com/JanssenProject/jans/assets/3717101/134b23b4-067e-4817-9593-df36a43cff69)

[sequencediagram.org](https://sequencediagram.org/index.html#initialData=C4S2BsFMAIBEAUD29oGdIDsAmkBOBaAY0Q1WFwEMQNhoLDDJVUB9YRAa0zu2l0gBm-VAAs2nTAChJFAK7sMsgLYAjPNACMkjImAxcIAOYjaiAdABK8AFzQAgvJGIDALwqgS0AMKIc0AGLgiADuklb4AHx2AMq2FpAAjrJMtHLATq7uIJ7BYCLQWAAOiIUsAFbAHJIxkTG2RSXlHLSoFABukFjQAs50js4gbh4Y0MQ41dGRVnGQwLK4I2kZg1meY5DSOnp8RibQZpY20AAqEiPxSSlh8LWxlonJZNDsXCO56XBIKABSAOrHE1utgAahRwCAsO4mJ9kNA-gCalE7qDwZC9KgCsVSmVmnRDFRSLQELD4dAQOYwAByDFLFyjXwbQFI2xefhQmkMJisF7cFSIWS8djQQqyFTgwjQLgAT1GGAEAHoccBtLp9LtTOY6mTNccyRi1BR+LhZQqlXq6G0qOAKGKYG0QBQyTRcIhUIVIIRhtAmdN7nMFhjiTc+QKuvRGMxxK9oO98oQ5YrcQAKYTFUgwHkYNhS90AXiDAEprlM7hdHrRhPzcIwY3k6JzI5meF0g3D-tAk7HoAAidwibvQfD2XUiCiiIsWSYRScgsEQ9n1iPcs54glPVtJkVikAS6XQJTuQhxhNKidTmfQFHz9EwlAUfHUJ7hrlR7hJ5+Nlej0RO289vvdmeUxHPE-ojIULp6J6nR8EwVaMJIQA)
