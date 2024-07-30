A design for a first party mobile application that leverages dynamic client registration (DCR), DPoP access tokens, and FIDO user authenticaiton. In Jans Auth Server, we would end up having at least three long lived entries: one for the person, one for each device (client), and one for each FIDO credential. 

This spec leverages the following IETF drafts 
* [OAuth 2.0 for First-Party Native Applications](https://www.ietf.org/archive/id/draft-parecki-oauth-first-party-native-apps-00.html)
* [The Use of Attestation in OAuth 2.0 Dynamic Client Registration](https://www.ietf.org/archive/id/draft-tschofenig-oauth-attested-dclient-reg-00.html).
* [OAuth 2.0 Demonstrating Proof-of-Possession at the Application Layer (DPoP)](https://www.ietf.org/archive/id/draft-ietf-oauth-dpop-16.html)


![Mobile Authentication with DPoP and FIDO)](https://github.com/JanssenProject/jans/assets/3717101/c4aac578-056f-456d-a811-44fbfcfc65ef)


```
title Mobile Authentication with DPoP and FIDO
autonumber 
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

participant ChangeMe1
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

[https://sequencediagram.org](https://sequencediagram.org/index.html#initialData=C4S2BsFMAIFkHsBGIrQIIFdgAtIDtQBjAQ1Hj2gHcxtoARABXgemLwBNoAxASToHkAUIOKFg8AE7QGkCQGdyggA7EJRECoLolS5avWbg9SADcQhSHrXmNbI3VPmYAaUgBPOeImWV1wra1MHGgAZVkTWSsDO24QdngAJlDwyN9owIYeKJtDbSVQr0tBADNyYGLiAFsUN2hK8ngRLHIMSsRZaABGYTScmIBhbDYAc0hYSG7CCTBzYnB6eEo8cHhiTjQdQRl5cgBaAD4N-JDCgC5k1UJaUqkjwQczCwAeA6OCyUhznjxPOfm7-CcYRTGYkeZ0Nx4KrmaD9cAgfBGABKkGGIE8ElIIEU2wUeFeOnOJ30eUERxe+weTnOAHFIPZHBZoCA8KV7ozIBSqUzXB4ztA6XhZKQYABrdxydmPSCvLC0MISCISc4Aem8aM8HSJgOgSgwiHhhGg4rcAB1WZJoIR4YjWHKKABqVg6VjAYCQX5kPBkuXJRWyWXBBVK84mOZxEXm4gu0juz3Y71zIyxj3ALHkaDDeDwdg+oMpCQHbmfK02rTq9HATFe6DeORKchySyQcBN11xtM1xBrPPygtFjnnAAsAAYR9AAN4AIlkEkkU9OU+77AA+in4+QpwAac0ziRziQr9gekFKL0L6BT4MdJUgYqzGvwYrO-LrzsJ6AVFCQdhTgC+giAoBHDCEm0AAKJ4HO4DgJUtoABRcCA8hGKAcHQBgcgssML4AJTCLi5AUkc5wYHE0AqrqlDmvBxRYBg3jnAAclw-RWqo7A7hQlq3vexAGjAUw-oiIBzPhRyBn2-rKtI-AhAAKhRxBygAXrsVx-PgozQOa0CTlOoiHmG4AYB6C5TkolC7Pg0HgNuumXtaCIECucTmZ0CQAMxDvZFCXnIhDwEokDmcpOBqRpMFaSFAFBFJSqSX6IbQMZEbulRZI6BSSHxEk14ybwAjQMg8BwVWMI2fAMFwQQvZJQGhyElaObNiB0AiOARj9H86CZJlSiJfl5wMHJikqmF2ARUMUV4NpDnToZK7GaZcjmfeuW+XpU5OYirm-ouHneZt-mBcFoWqep01QLNMV1flBJKMOI6edwkjIOwx54PNe4HheBlypIIAqemeArt4ACOZHeL+XF6Zex7SiuTZyFhm6LhgACaCQAJzAAAMgkXCdOwNLYOAiB4EiSgY-+ggrEFdo4BQENQz+xWQCQmEwHEK7iOKFAsqluYSZSg7oBwc7kZRIByeahX8L1WSEXgXJi0oda2iVZXTIQ-UHDliT1TJKrrfA0AJOcSEcBhTZSIgtQmgAEmw7BQA6SIMFuVq4IQoqfnEht1g2PwwFhwxQsADGWAbeX9vseTnLALKofA-NUDQ0DAG4wX+7leuHL6Q2yQpSkXZF12jN9i3LWZi6mwkx3bWWwB7e5Xk+bDJ1BSFi4AB5uCpjcI04SMeqjeDmZjOP44TxOk+TlPU439e86n+Dmdj7AJOwuwABxDrv2OdNjFiH4Q2O03FRuDQW5wAGqyHetT15na-elf92NY9zXHsBws6DfaSqo+b4HNIFY80AnTqxAGGdKJpGbYHfoXOOJFoA8BRqZegTAWCiAsCjVe-N85oEyOcXBY8CH4D-kAA)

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

[sequencediagram.org](https://sequencediagram.org/index.html#initialData=C4S2BsFMAIFkHsBGIrQIIFdgAtIDtQBjAQ1Hj2gHcxtoARABXgemLwBNoAxASToHkAUMSzkMAW0SQATtGGFg8WQxkBncoIAOxaURDaC6TZq069B4PUgA3EIUindd-W0t0bdmAGlIAT1WK0g7aToQuhpg40ADKMtYyjuau3CDs8ABMMXEJIUkRDDyJzhZGmjGBDoIAZuTAVcTiKL7Q4uTwwqJ4ElKyAIyCRWElAMLYbADmkLCQ-YTSYHbE4PTwlHjg8MScaMaCKtLqeAC0AHw7ZdEVAFxZOoS0NbLngu629gA8p+flSpA3PHgAktls98JwBnMFiRlnRfHgGnZoMNwCB8JYAEqQcYgALSUggDT7Q5fYw3S5mUqCc6fE6vTw3ADikDcHns0BAeBqL1ZkBpdLZPn812gTLwMlIMAA1n5VNy3pAvlhaLFpPFpDcAPRBbEBGTQMlg6CaDCIFGEaDS3wAHU5SmghBRaNYSooAGpWMZWMBgJAgWQ8FSlVlVTJFVEVWqbtYlqkJTbiJ7SD6-QSA0tLEnfcB8eRoON4PB2IHw9lpKd+X97Y7DNqccA8f7oEFVJpyKoHJBwO2vcns43EFti8rS+WeTcACwABkn0AA3gAiGTSJTzq7zgfsAD6mZT5HnABobYvpMvpJv2L7IZp-avoPOI3q1SAqotG-Aqh6yju+6noPUUJA7DzgAvoIYJgRwAzptAACieDLuA4DiE6AAUXAgAcligMh0AYKoHLjJ+ACUAxEuQNLnDcGCpNAGpGpQNooVUWAYEENwAHJcMM9o6Owh4UHaT4vsQpowHMgFoiASwkecYbDiG6rQAw-DRAAKrRIg4AAXkc9zAvgkzQDa0BzvOxBzJu0bgBgvqrvOmiUEc+AIeAB7GXeDqogQm6pHZvTpAAzOObkUHeqiEPAmiQHZmnYDpemIQZ0WgZE8lqnJwaRtAVmxj69FUsYNLoWkmQPopvACNAyDwMh9aIs58CIchBBDploZnKS9qFh2kFyNBwzAugBQFZoGVlTcylqRpSrxWMiV4IZ7kLuZZ5WTZqh2S+JUhSZ86eWiPlAWu-lBTtYURVFMUzbpc1QAtyWtWVJKaBOk4BdwSjIOwF54Etx6nreZlKkoIBaTmeCbkEACO1FBEB-EmXeF7ypu7aqPhe5rhgACa6QAJzAAAMukXC9OwDLYOAiB4OimjYyBggbJFzo4BQ0Ow4BVWQCQeEwKkm6KNKFAcjlRaybSY7oBwy40XRIAqTaFX8ENhRkXgfKS5ozZOtVtXzIQI2nMVGRtYpGpbfA0DpDc6EcLh7ayIgzSWgAEmw7BQK66IMPu9q4IQkp-qkJvNq2gIwPh4zwsArEOMbpUjicpQ3LAHJYfAQtUDQ0DAL4UVByVhtnEG41KSp6karFs36fdf0rZZSzrZtwfpGde3VsAh1+YFwUI+dkXRWuAAevhaW3yOeKjvoY3gdk4-jRMk2TFNUzTdNtxb6QCxn+B2Xj7DpOwRwABzjsfeO9Hj9jn4QeMM6lptjaWNwAGoyM+zSbznO8Bg-T0dS9LqF4IJi2ME-BSmpBb4BtBFC80B3RaxANGPKloWbYF-iXROlFoA8HRjZegTAWDmXsOjbeQsi5oAKDcYh08yH4BAUAA)
