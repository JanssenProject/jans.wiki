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

## Sequence Diagram

![sequence_diagram](https://github.com/JanssenProject/jans/assets/3717101/3e096b57-2441-45f7-8cb1-6b22df740a84)

[Source](https://sequencediagram.org/index.html#initialData=C4S2BsFMAIGFICYEMBO4QDsDm0CCBXYACwC9oAlSAR30gGdhoBla2jAYxgBEQksUkAWwBQwpO2AB7FNAAOkFHUkZhkDKGABPaACMUkgO50Fq9WG0ArOgFoks2aY3bOyNJiyPz0F6mtqsmJCeWtAA8gAKoiiQAGbQkgBuCnIKShgANBEAXHiERBjQRHbyGHQAdBXCEdYAfFa29jninHR0APpSANZqeAAqADoYIAgdkt0FAJIIAxgAqsYomDGS0L1jPbMzvQKl4qDKq+sFvQAevcLyisq1eoYLOQgrSoKQxO7Ct0YKtfXFOcK-ew-Gx-OCScBQCTQTCyQhZQZdNR0dKDdjKYCQE7AFEYaJKfAoTg4vYgZQAkFAmo+NzYJp5EgAChhhAAlMJqehsLUOe4cgkkOhkBjoAApADqvWgdBAWAwSGABPo7MQqE5WG5KpQfmwgRy4EkSAQ3k10CFSGgMX0gmg0Ro9GAytcao1rm1AQwkByxgwRqQ9OgdpQ2mWKEGeMkBM40CaElJKmpbsCLtVvOg4QUgjA0AA9NAuGpNI6U1y6hTZDl0yhM4xc-mMIWgA)

## Schema

```
namespace Jans{
    type Context = {
            "network": ipaddr,
            "network_type": String,
            "browser": String, 
            "operating_system": String,
            "device_health": [String],
            "current_time": Long,
            "geolocation": [String],
            "fraud_indicators": [String]
    };
    type StandardClaims{
        "iss": TrustedIssuer,
        "exp": Long,
        "aud": String,
        "iat": Long,
        "jti": String
    };
    type Url {
        "protocol": String,
        "host": String,
        "path": String
    };
    entity TrustedIssuer = {
        "issuer_entity_id": Url
    };
    entity Client  = {
        "client_id": String,
        "iss": TrustedIssuer
    };
    entity HTTP_Request = {
        "url": Url
        "header": [String],
        "accept": [String]
    };
    entity Application = {
        "name": String
    };
    entity User = {
        "username": String,
        "email": String,
        "phone_number": String,
        "role": String
    };
    entity User in [Role];
    entity Access_token  = {
        "std_claims" = StandardClaims,
        "nbf": Long,
        "scope": String
    };
    entity Id_token  = {
        "std_claims" = StandardClaims,
        "sub": String,
        "acr": [String],
        "amr": String,
        "azp": String,
        "name": String,
        "phone_number": String,
        "birthdate": String,
        "role": [String]
    };
    entity Userinfo_token  = {
        "sub" = String,
        "std_claims" = StandardClaims,
        "name": String,
        "phone_number": String,
        "birthdate": String,
        "role": [String],
        "email": String
    };
    action POST appliesTo {
        resource: HTTP_Request,
        context: Context
    };
    action GET appliesTo {
        resource: HTTP_Request,
        context: Context
    };
    action PUT appliesTo {
        resource: HTTP_Request,
        context: Context
    };
    action DELETE appliesTo {
        resource: HTTP_Request,
        context: Context
    };
    action HEAD appliesTo {
        resource: HTTP_Request,
        context: Context
    };
    action PATCH appliesTo {
        resource: HTTP_Request,
        context: Context
    };
    action Access appliesTo {
        resource: Application;
        context: Context
    };
}
```
[Here](https://github.com/nynymike/cedar-playground/blob/main/gluu_lock.cedarschema)

## Cederling Agama Lab / AdminUI Mockups

[Here](https://github.com/GluuFederation/private/wiki/Agama-Lab-Policy-Mockup)


