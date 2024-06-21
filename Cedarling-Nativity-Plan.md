## Topology Diagram

![lock-topology (1)](https://github.com/JanssenProject/jans/assets/3717101/13c9a49c-0965-43db-be2d-48c0da13af9c)

[original requirements](https://github.com/JanssenProject/jans/wiki/Jans-PDP-Mesh)

## JS App

* Needs to call the WASM component using a few javascript lines of code (ideally 1-2)
* Input from JS component is object 
```
input = { 
           "access_token": ["..."], 
           "id_token": ["..."], 
           "userinfo_token": ["..."], 
           "tx_token": ["..."],
           "resource": "ReportXYZ",
           "action": "View",
           "context": {
                       "network_type": "VPN",
                       "user_agent": "Chrome 125.0.6422.77 (Official Build) (arm64)"
                      }
         }

decision_result = authz(input)

```

## Bootstrap properties

Either `POLICY_STORE_URI` or `LOCK_MASTER_CONFIGURATION_URI` must be provided. `SSA_JWT` may be required for client registration to call the Lock Master endpoints. 

* **`APPLICATION_NAME`** : Human friendly identifier for this application

* **`POLICY_STORE_URI`** : URI where Cedarling can get zip file with the Cedar policies, Cedar Schema, and Trusted Issuer JSON. This file can be local.

* **`LOCK_MASTER_CONFIGURATION_URI`** : URI where Cedarling can get JSON file with all required metadata about Lock Master, e.g. `https://acme.com/.well-known/lock-master-configuration`

* **`SSA_JWT`** : SSA that Cedarling can use during dynamic client registration for Lock Master deployments.

* **`POLICY_STORE_ID`** : A way for the Cedarling to request a specific policy store from Lock Master

* **`LOG_LEVEL`** : Controls the verbosity of Cedar logging.

* **`AUDIT_LOG_INTERVAL`** : How often to send log messages to Lock Master (0 to turn off trasmission)

* **`AUDIT_HEALTH_INTERVAL`** : How often to send health messages to Lock Master (0 to turn off trasmission)

* **`AUDIT_TELEMETRY_INTERVAL`** : How often to send telemetry messages to Lock Master (0 to turn off trasmission)

* **`DYNAMIC_CONFIGURATION`** : Enabled | Disabled, controls whether Cedarling should listen for SSE config updates

* **`GET_TOKEN_STATUS_LIST_UPDATES`** : Whether the Cedarling should register for SSE updates for Lock Master deployments.

* **`SIGNATURE_ALGORITHMS_SUPPORTED`** : ....

* **`SIGNATURE_VALIDATION`** : Enabled | Disabled 

## Policy Store

The policy store is a JSON file that contains all the data the Cedarling needs to verify JWT tokens and evaluate policies:

1. Cedar Schema - JSON format Schema file
2. Cedar Policies - JSON format Policy Set file (beware CLI bug [cedar-950](https://github.com/cedar-policy/cedar/issues/950))
3. Trusted Issuers - JSON file with below syntax

## Trusted Issuer Schema

Because it's out of scope of Cedar, we need to define this: 

```
[
{"name": "Google", 
 "Description": "Consumer IDP", 
 "openid_configuration_endpoint": "https://accounts.google.com/.well-known/openid-configuration",
 "access_tokens": {"trusted": True}, 
 "id_tokens": {"trusted":True, "principal_identifier": "email"},
 "userinfo_tokens": {"trusted": True, "role_mapping": "role"},  
 "tx_tokens": {"trusted": True}
},
...
]
```

## Cedarling Functionality

* Startup:
  - Load Env Variables
  - Load Policies
  - DCR
* Authz
  - Create entities
  - Run policy
* Report
  - Health
  - Telemetry
  - Logging
* SSE 
  - Update Status List
  - Update Config
  - Report

## Startup Sequence Diagram

![Cedarling_Startup_Sequence](https://github.com/JanssenProject/jans/assets/3717101/d5860c4a-ccf9-416a-9aaa-b3829f338916)

[Source](https://sequencediagram.org/index.html#initialData=IYVwLg9gdiC2BGBTATgAgFBgJZgDaNQGFEATYZXLKAc1QGUxywQAHexARxESgGNF06HtjABPVPzIUq1dCyZZeWeVDATS5ALQ9qVAfOTYlKtQHkWPAJIARVAAVkEAG5YSKOQuPBVqAEqIWCABnHAhkUQ9DRWVvNQAZCF4Aa1QAWWAgsHd0SXJKGk0APlzpGgAuVATgElR4CAgwTORgNl5oADMsahBm7GgMCBY1EBCaVFxE4FxUMPtTOMtCAE0AfToAFVNfAFEVgFVfSxyNUuoAHk1-QJDIcIq7CEpecQYwggApOlMAOSEoEnQg2Go1ocVMhAA0itUgBBDbbXwrQg-ABilgA4gcYetLD99odjlJ8tQiuYrLYHM5XCh7qYNqgAPTIRC6TIoAD8AB0oKgghB2mAAO7kRArTLALKwYQAXgA3u8AOrrAC+3MQAA8WFhelhoNKAIwAC3QZKgNnsjhcbmQpIsZoplupyAqADUpq4JYhuXR+UKRfRGJLhABubmEZmeoiUYSobaqHARU3mylWlBFErEioAJgADPrUABqCTR1QrVyEvIyW3ki1U620+kMyBJHjc6jNUtiCzSwgltTh0jCLBTVDojtgE125OO63pk6Z1DAXj8IJBFbNngV05FBLJNIZLLO0fbdaMtpQTrUMrcmHgQ0ALwqS5Xa43PMFOENvLaFlQ0tQABEGYyAB6C7ik6RsjaxTzjIFSBE8ohirciAAHT3sofwAsBNAXDBUjaDQeiuu6ZBZPQvCGogsDAIy9iPNEiBBOgEyDKg7SzFM0zrMgIxZDUlirtwyBBBgOEkoUSYOnWNLHqeDIAFaCkka49Fgk41imTpzkScGoIqEJ0FuxI6ZW5SoKwZEEGAvGZLyKFYYCQwWSClTglCsLwoiyLfGimK+NiuLfPiRziXh4H7lBDbyaAJA4NeUC3mAD5PsuTGvhALZQNyABCEAkKIFTcrK3IAcyQQgLgYArG0bgAdmOY5gANKgpWwEE1D1YBDBMKw9AgGlq4AS1pW8H2ZYkF1AGoTNAGtVAypibBuE7okEEHrJdB0NsjITMkYpBAIEWQYemimacFSEB0XSoKgAA+qDrJlPABhKIyVFgmSOUAA)

## Authz Sequence Diagram

![cedarling-authz-sequence-diagram](https://github.com/JanssenProject/jans/assets/3717101/1c098bf3-f2c3-44c4-bbcd-030d7502e00b)



[Source](https://sequencediagram.org/index.html#initialData=IYVwLg9gdiC2BGBTATgAgFBgJZgDaNQGFEATYZXLKAc1QEFwALAL1QCVEBHERAZzFQBlLjygBjAgBEswasmCx06YGMhoADil7R0iKNjABPVPGQQA7rxS79OYwCteAWmDr1Ng8YlkKVah7tUb3InPWoqRACjVAB5AAUlZEQAM1QIADcUVE1kbSgAGniALnomKFRGV00oXgA6evR4pwA+Rxc3IpUJXl4AfUgAaz0AHSgsEn6IIahRgFUrZCpkiFQAFSmRqFX5GpVsaDWNqHQcvJbTCwWSkhXtWEQwRj90C8sUFraqkvRPtw-nL5ECC4fCqVBUdTgIqjQZ6Xj5UZiaBgRAADzACKgSW0IGQEkxeywOl+6hawV8NBKoEezAAFBDwABKdDkyg0Mmkchs6glAASwF4jHyqFwECmIHU4KgkIEsJq6FFEEliBUjFQICgAygFnKACkAOqrFmcinUDk+bklABqwEoZBRqANq1QvCw1CgwDAuMirL85q5fhKgjUBDlFQFavStp4MJW91gEGQXlVkT0JGNFr9zXJoRoERKouAJCCJtQ9uAqGSZlgqCS3D4YAzAfZ2ZNufCUEQJSsUGL1JYqHrScridG2IguIkqCpqiJxxzYQi-tNJTiKFgOFQAHpUJI9IYm6b-u11Kv15ud3uoAegA)

## Schema

```
namespace Jans {
    // ******  TYPES  ******
    type Url = {
        protocol: String,
        host: String,
        path: String,
    };
    type email_address = {
        id: String, 
        domain: String,
    };
    type Context = {
            network: ipaddr,
            network_type: String,
            user_agent: String, 
            operating_system: String,
            device_health: Set<String>,
            current_time: Long,
            geolocation: Set<String>,
            fraud_indicators: Set<String>,
    };

    // ******  Entities  ******
    entity TrustedIssuer = {
        issuer_entity_id: Url,
    };
    entity Client  = {
        client_id: String,
        iss: TrustedIssuer,
    };
    entity Application = {
        name: String,
        client: Client,
    };
    entity Role;
    entity User in [Role] {
        sub: String,
        username: String,
        email: email_address,
        phone_number: String,
        role: Set<String>,
    };

    entity Access_token  = {
        aud: String,
        exp: Long,
        iat: Long,
        iss: TrustedIssuer,
        jti: String,
        nbf: Long,
        scope: String,
    };
    entity id_token  = {
        acr: Set<String>,
        amr: String,
        aud: String,
        azp: String,
        birthdate: String,
        email: email_address,
        exp: Long,
        iat: Long,
        iss: TrustedIssuer,
        jti: String,        
        name: String,
        phone_number: String,
        role: Set<String>,
        sub: String,
    };
    entity Userinfo_token  = {
        aud: String,
        birthdate: String,
        email: email_address,
        exp: Long,
        iat: Long,
        iss: TrustedIssuer,
        jti: String,
        name: String,
        phone_number: String,
        role: Set<String>,
        sub: String,
    };

    // ******  Actions  ******
    action Compare appliesTo {
        principal: [User, Role],
        resource: Application,
        context: Context,
    };
    action Execute appliesTo {
        principal: [User, Role],
        resource: Application,
        context: Context,
    };
    action Monitor appliesTo {
        principal: [User, Role],
        resource: Application,
        context: Context,
    };
    action Read appliesTo {
        principal: [User, Role],
        resource: Application,
        context: Context,
    };
    action Search appliesTo {
        principal: [User, Role],
        resource: Application,
        context: Context,
    };
    action Share appliesTo {
        principal: [User, Role],
        resource: Application,
        context: Context,
    };
    action Tag appliesTo {
        principal: [User, Role],
        resource: Application,
        context: Context,
    };
    action Write appliesTo {
        principal: [User, Role],
        resource: Application,
        context: Context,
    };
}

```

[JSON Format](https://raw.githubusercontent.com/nynymike/cedar-playground/main/cedarling-schema.json)

## Entity Mapping 

* **TrustedIssuer**: Created on startup from Policy Store
* **Client**: Created from access token 
* **Application**: Created if input supplies an Application name
* **Role**: Created for each `role` claim value in the joined id_token and userinfo token
* **User**: Created based on the joined id_token and userinfo token. `sub` is the entity identifier
* **Access_token**: 1:1 mapping from claims in token
* **id_token**: 1:1 mapping from claims in token
* **Userinfo_token**: 1:1 mapping from claims in token

## Cederling Agama Lab / AdminUI Mockups

[Here](https://github.com/GluuFederation/private/wiki/Agama-Lab-Policy-Mockup)

## Lock Master Swagger

https://github.com/JanssenProject/jans/blob/main/jans-lock/lock-master.yaml

