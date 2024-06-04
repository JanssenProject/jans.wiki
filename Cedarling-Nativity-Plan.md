## Topology Diagram

![lock-topology](https://github.com/JanssenProject/jans/assets/3717101/1f8cb2a7-209f-4ee5-911f-8ec05a620fcf)

[original requirements](https://github.com/JanssenProject/jans/wiki/Jans-PDP-Mesh)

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
## Bootstrap properties

* **POLICY_STORE_URI** : URI where Cedarling can get zip file with the Cedar policies, Cedar Schema, and Trusted Issuer JSON. 

* **LOCK_MASTER_CONFIGURATION_URI** : URI where Cedarling can get JSON file with all required metadata about Lock Master, e.g. `https://acme.com/.well-known/lock-master-configuration`

* **SSA_JWT** : SSA that Cedarling can use during dynamic client registration

## Startup Sequence Diagram

![Cedarling_Startup_Sequence](https://github.com/JanssenProject/jans/assets/3717101/b3557a0e-b526-45c0-b2d3-c8a81925d276)


[Source](https://sequencediagram.org/index.html#initialData=IYVwLg9gdiC2BGBTATgAgFBgJZgDaNQGFEATYZXLKAc1QGUxywQAHexARxESgGNF06HtjABPVPzIUq1dCyZZeWeVDATS5ALQ9qVAfOTYlKtQHkWPAJIARVAAVkEAG5YSKOQuPBVqAEqIWCABnHAhkUQ9DRWVvNQAZCF4Aa1QAWWAgsHd0SXJKGk0APlzpGgAuVATgElR4CAgwTORgNl5oADMsahBm7GgMCBY1MNQAd2AcVEhUakQ1dsdYVAB6NqhO2h4SQKowHI1S6gAeIv9AkMhwioBxOdRAyl5xTLCCADoAL2VUTvwhKBI+yk+WORRK2hoegqADVgJQyFl6LwABaIWDAFb2CCPLCIILoXD1NjtEZw3CoAAqyBAmVIqEsQSC3GQQQwJRBRXMVlsDmcrhQNzuWEZzPuIHgj1QSUQES5UBs9kcLjcyDBBxBFTeACtRklWb8BOyZGrgTIKqwEQQwNTMqgXsgBFsgXljYU5QrecqBfZTHQKSsHbpacgAPwAHSgdog7TA4wdAH1MsAsrBhABeADeACkAOoUgC+EcQAA8WFhelhoGmAIzI9DunlK-mqt0WeWNvkqmFw1zJxARujR2PkAgMPup1QAbgjhAdfaIlGEqAAoqocLK2x6myqTS7yqgAEwABmrqAA1BJF6p465nYdOZuO17kBU7L7-ctINKoBHqM1r2IFhpoQV5qLOpDCFgcKoNc-57A2iqdigu6HBUwC8PwjLxl+PB3iCJyFAkyRpBkWQvj6forKAJA4GUEYAILgMiHxoRheJBNhEDfhGABCEAkKIFQRhmEYAEQOkyuBgPGbRuKJFTHkeAA0qBibAQTUPJqCiWOhisPQIBsYyokqWJvCgTeJBaaJby2aJqlQPmeEyARREpOkwavu+KxrBsqAVAAqiwlpBCG6CDGoWDtD5HRdKgDrMMgUCslAiCjPc2KKM8lyILZbzOTQBHgjoUKoLC8LznQKJohiyxYjieKmVAQWWlMNpqPaBAZKgwB1E4joAgVoKEYk7mkd6dB0MuKyEskiZBAIbkkcGmgoRqlJcTw9CMMwrJxMKagWn2+JAA)

## Authz Sequence Diagram

![cedarling-authz-sequence-diagram](https://github.com/JanssenProject/jans/assets/3717101/94e2b7f1-b336-43d9-9288-4ac91a534883)


[Source](https://sequencediagram.org/index.html#initialData=IYVwLg9gdiC2BGBTATgAgFBgJZgDaNQGFEATYZXLKAc1QEFwALAL1QCVEBHERAZzFQBlLjygBjAgBEswasmCx06YGMhoADil7R0iKNjABPVPGQQA7rxS79OYwCteAWmDr1Ng8YlkKVah7tUb3InPWoqRACjVAB5AAUlZEQAM1QIADcUVE1kbSgAGniALnomKFRGV00oXgA6evR4pwA+Rxc3IpUJXl4AfUgAaz0AHSgsEn6IIahRgFUrZCpkiFQAFSmRqFX5GpVsaDWNqHQcvJbTCwWSkhXtWEQwRj90C8sUFraqkvRPtw-nL5ECC4fCqVBUdTgIqjQZ6Xj5UZiaBgRAADzACKgSW0IGQEkxeywOl+6hawV8NBKoEezAAFBDwABKdDkyg0Mmkchs6gldLAShkFGoABSAHVVqheFhqFBgGBcXwWZyKdQOT5QjQIiVcBBgCQgsrUILgKhkmZYKgktw+GAlT5uWqQmEtZK9PrqSxUNbkMZlshRtiILiJKgqaoicdyRrwlBEI6VSU4ihYDhUAB6VCSPSGO1cvz-drqRPJ1MZrNQHNAA)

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
    entity Role;
    entity User in [Role] {
        "sub": String,
        "username": String,
        "email": email_address,
        "phone_number": String,
        "role": Set<String>,
    };
    entity Access_token  = {
        "aud": String,
        "exp": Long,
        "iat": Long,
        "iss": TrustedIssuer,
        "jti": String,
        "nbf": Long,
        "scope": String,
    };
    entity id_token  = {
        "acr": Set<String>,
        "amr": String,
        "aud": String,
        "azp": String,
        "birthdate": String,
        "email": email_address,
        "exp": Long,
        "iat": Long,
        "iss": TrustedIssuer,
        "jti": String,        
        "name": String,
        "phone_number": String,
        "role": Set<String>,
        "sub": String,
    };
    entity Userinfo_token  = {
        "aud": String,
        "birthdate": String,
        "email": email_address,
        "exp": Long,
        "iat": Long,
        "iss": TrustedIssuer,
        "jti": String,
        "name": String,
        "phone_number": String,
        "role": Set<String>,
        "sub": String,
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
        principal: [User, Role],
        resource: Application,
        context: Context,
    };
}

```
[Link to @nynymike's project](https://github.com/nynymike/cedar-playground/blob/main/gluu_lock.cedarschema)

## Cederling Agama Lab / AdminUI Mockups

[Here](https://github.com/GluuFederation/private/wiki/Agama-Lab-Policy-Mockup)


