## Topology Diagram

[Here](https://github.com/JanssenProject/jans/wiki/Jans-PDP-Mesh)

## JS App

* Needs to call the WASM component using a few javascript lines of code (ideally 1-2)
* Input from JS component is object 
```
input = {  "access_token": ["..."], 
           "id_token": ["..."], 
           "userinfo_token": ["..."], 
           "tx_token": ["..."],
           "resource": "ReportXYZ",
           "action": "View",
           "context": {"current_time": 1717030934,
                       "network: "94.72.102.71",
                       "browser": "Chrome 125.0.6422.77 (Official Build) (arm64)"
                      }
         }

decision_result = authz(input)

```
## Startup Sequence Diagram

![Cedarling_Startup_Sequence](https://github.com/JanssenProject/jans/assets/3717101/41cb9996-0e6e-4ce4-a38a-fbd4c541df8d)

[Source](https://sequencediagram.org/index.html#initialData=IYVwLg9gdiC2BGBTATgAgFBgJZgDaNQGFEATYZXLKAc1QGUxywQAHexARxESgGNF06HtjABPVPzIUq1dCyZZeWeVDATS5ALQ9qVAfOTYlKtQHkWPAJIARVAAVkEAG5YSKOQuPBVqAEqIWCABnHAhkUQ9DRWVvNQAZCF4Aa1QAWWAgsHd0SXJKGk0APlzpGgAuVATgElR4CAgwTORgNl5oADMsahBm7GgMCBYzNHgQKBJ8VAA6AC9lHI1S6gAeIv9AkMhwioBxRDVAyl5xTLCCWeVUTvwhcYWpfJWiku0aPQqANWBKMiz6XgAFohYMBUAB6ewQI5YRBBdC4epsdphVDfXCoAAqyBAmVIqEsQSC3GQQQwJUeRXMVlsDmcrhQu32qCwhOJqBYIHgR1QSUQESpUBs9kcLjcyGei0eFSmACsAO5JUnXATkmQSh4yCqsX4EMDYzKoU7IAQ8Ej3PJqwoCoW00UM+ymOgY8HG3S45AAfgAOlBDRB2mA5eREAB9TLALKwYQAXgA3gApADqGIAvj7EAAPFhYXpYaDRgCMAPQ1ppIvp4qtFkFZbpYs+31cEcQPro-sDwfojEjwgA3D7CMbm0RKMJUABRVQ4fnVm3lsXqi3lVAAJgADAXUABqCSj1Qh1zmpaU2e1u3ICp2R3OsGQXlQH3UZr7sQWaOEPdqQekYRYb6oHZnzAEtT2FOsUEXJYKmAXh+EJEM7x4I9HlWQoEmSNIMiyC8HSdcFQBIHAyh9ABBcAARmaDYNhIIEIge8fQAIQgEhRAqH1Yx9AAiY0iVwMAQzaNwuIqdc1wAGlQbjYCCagRNQLiGCYVh6BAajCS4yTuN4T8DxIeSuKmIyuKkqAU2QmRUPQlJ0ndS9r3BNooE6WgKgAVRYHUgg9CyaCsxIbKw+06DocdwQRZIwyCARrMw91NEgqVMXonguwjHFKhZNRtWbOEgA)

## Authz Sequence Diagram

![sequence_diagram](https://github.com/JanssenProject/jans/assets/3717101/3e096b57-2441-45f7-8cb1-6b22df740a84)

[Source](https://sequencediagram.org/index.html#initialData=C4S2BsFMAIGFICYEMBO4QDsDm0CCBXYACwC9oAlSAR30gGdhoBla2jAYxgBEQksUkAWwBQwpO2AB7FNAAOkFHUkZhkDKGABPaACMUkgO50Fq9WG0ArOgFoks2aY3bOyNJiyPz0F6mtqsmJCeWtAA8gAKoiiQAGbQkgBuCnIKShgANBEAXHiERBjQRHbyGHQAdBXCEdYAfFa29jninHR0APpSANZqeAAqADoYIAgdkt0FAJIIAxgAqsYomDGS0L1jPbMzvQKl4qDKq+sFvQAevcLyisq1eoYLOQgrSoKQxO7Ct0YKtfXFOcK-ew-Gx-OCScBQCTQTCyQhZQZdNR0dKDdjKYCQE7AFEYaJKfAoTg4vYgZQAkFAmo+NzYJp5EgAChhhAAlMJqehsLUOe4cgkkOhkBjoAApADqvWgdBAWAwSGABPo7MQqE5WG5KpQfmwgRy4EkSAQ3k10CFSGgMX0gmg0Ro9GAytcao1rm1AQwkByxgwRqQ9OgdpQ2mWKEGeMkBM40CaElJKmpbsCLtVvOg4QUgjA0AA9NAuGpNI6U1y6hTZDl0yhM4xc-mMIWgA)

## Schema

```
namespace Jans {
    type Context = {
            "network": ipaddr,
            "network_type": String,
            "browser": String, 
            "operating_system": String,
            "device_health": Set<String>,
            "current_time": Long,
            "geolocation": Set<String>,
            "fraud_indicators": Set<String>,
    };
    type StandardClaims = {
        "iss": TrustedIssuer,
        "exp": Long,
        "aud": String,
        "iat": Long,
        "jti": String,
    };
    type Url = {
        "protocol": String,
        "host": String,
        "path": String,
    };
    type email_address = {
        id: String, 
        domain: String,
    };
    entity TrustedIssuer = {
        "issuer_entity_id": Url,
    };
    entity Client  = {
        "client_id": String,
        "iss": TrustedIssuer,
    };
    entity HTTP_Request = {
        "url": Url,
        "header": Set<String>,
        "accept": Set<String>,
    };
    entity Application = {
        "name": String,
        "client": Client,
    };
    entity User = {
        "sub": String,
        "username": String,
        "email": email_address,
        "phone_number": String,
        "role": String,
    };
    entity Access_token  = {
        "std_claims": StandardClaims,
        "nbf": Long,
        "scope": String,
    };
    entity id_token  = {
        "std_claims": StandardClaims,
        "sub": String,
        "acr": Set<String>,
        "amr": String,
        "azp": String,
        "name": String,
        "email": email_address,
        "phone_number": String,
        "birthdate": String,
        "role": Set<String>,
    };
    entity Userinfo_token  = {
        "sub": String,
        "std_claims": StandardClaims,
        "name": String,
        "email": email_address,
        "phone_number": String,
        "birthdate": String,
        "role": Set<String>,
    };
    action POST appliesTo {
        principal: Client,
        resource: HTTP_Request,
        context: Context,
    };
    action GET appliesTo {
        principal: Client,
        resource: HTTP_Request,
        context: Context,
    };
    action PUT appliesTo {
        principal: Client,
        resource: HTTP_Request,
        context: Context,
    };
    action DELETE appliesTo {
        principal: Client,
        resource: HTTP_Request,
        context: Context,
    };
    action HEAD appliesTo {
        principal: Client,
        resource: HTTP_Request,
        context: Context,
    };
    action PATCH appliesTo {
        principal: Client,
        resource: HTTP_Request,
        context: Context,
    };
    action Access appliesTo {
        principal: User,
        resource: Application,
        context: Context,
    };
}

```
[Here](https://github.com/nynymike/cedar-playground/blob/main/gluu_lock.cedarschema)

## Cederling Agama Lab / AdminUI Mockups

[Here](https://github.com/GluuFederation/private/wiki/Agama-Lab-Policy-Mockup)


