## Topology Diagram

![lock-topology (1)](https://github.com/JanssenProject/jans/assets/3717101/13c9a49c-0965-43db-be2d-48c0da13af9c)

[original requirements](https://github.com/JanssenProject/jans/wiki/Jans-PDP-Mesh)

## JS App

* Needs to call the WASM component using a few javascript lines of code (ideally 1-2)
* Input from JS component is object 
```
input = {  "application" : "CRM",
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

## Startup Sequence Diagram

![Cedarling_Startup_Sequence](https://github.com/JanssenProject/jans/assets/3717101/efbfc2e9-a8e1-4f6d-a9d1-c7c9e6869d5e)


[Source](https://sequencediagram.org/index.html#initialData=IYVwLg9gdiC2BGBTATgAgFBgJZgDaNQGFEATYZXLKAc1QGUxywQAHexARxESgGNF06HtjABPVPzIUq1dCyZZeWeVDATS5ALQ9qVAfOTYlKtQHkWPAJIARVAAVkEAG5YSKOQuPBVqAEqIWCABnHAhkUQ9DRWVvNQAZCF4Aa1QAWWAgsHd0SXJKGk0APlzpGgAuVATgElR4CAgwTORgNl5oADMsahBm7GgMCBY1EBCaVFxE4FxUMPtTOMtCAE0AfToAFVNfAFEVgFVfSxyNUuoAHk1-QJDIcIrAyl5RFcywxAA6AC9lISgSdEGw1GtDipkIAGkVqkAIIbba+FaEUwAOQAYpYAOIHaHrSwo-aHY5SfLUIrmKy2BzOVwoCp2UwbVAAemQiF0mRQAH4ADpQVBBCDtMAAd3IiBejCysGEAF4AN4AKQA6usAL68xAADxYWF6WGgMoAjAALdDkqA2eyOFxuZBkiwWynWmnICoANSmrmAWV5dEFIrF9EliGlqgA3LzCKzvQRCJRhKhtqocBFzZaqTaUEUSiSKgAmAAMhtQAGoJPHVCtXES8jJ7RSrdTbXSGetmZAkjxedRmpWxBYZXGsAmo6RhFgpqgMb2wGaHennbbsydc6hgLx+EEgisOzwa6ciglkmkMllXVPtm2mW0oJ1qGVedDwMbPhV15vt7u+cKcMb+W0LFQGVUAAIhzGQQPQI8UnSDk7WKFcZHuCBHmeV5WS+H4eH+cCaAuBCpG0Gg9HdT0yCyeheGNENgGZewUOiRAgnQCZBlQdpZimaZ1mQEYshqSwt24ZAggwXDSUKNMnSbWkLyvAArYUkm3HosDnBsMxdZdiSQ1BlXBOh9xJbTa3KVBWHIggwF4zJ+VuARsIBIZzOBSowUhGE4QRJE0UxbFcXxA4jnE-DoJPOCW0ZJlQBIHAHygJ8wBfN8NyYz8IE7KBeQAIQgEhRAqXk5V5EDWSCEBcDAFY2jcED8wLAsABpUBK2AgmoOrQIYJhWHoEBUq3EDmpK3gKyq1xOpA95ppAlqoFVMTELww9Ehg09ZLoOhtmZCZkheIIBDC2Cz00EzTgqQgOi6VBUAAH1QdYMp4INvRGSosEyX5-iAA)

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


```
components:
  responses:
    DEFAULT_ERROR:
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
      description: Default error response
    UNPROCESSABLE_ENTITY:
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
      description: Unprocessable Entity
  schemas:
    Audit:
      properties:
        client_id:
          type: string
        message:
          type: string
        result_code:
          type: integer
      required:
      - client_id
      - message
      - result_code
      type: object
    Error:
      properties:
        code:
          description: Error code
          type: integer
        errors:
          description: Errors
          type: object
        message:
          description: Error message
          type: string
        status:
          description: Error name
          type: string
      type: object
    PaginationMetadata:
      properties:
        first_page:
          type: integer
        last_page:
          type: integer
        next_page:
          type: integer
        page:
          type: integer
        previous_page:
          type: integer
        total:
          type: integer
        total_pages:
          type: integer
      type: object
    WellKnown:
      properties:
        audit_uri:
          type: string
        config_uri:
          type: string
        lock_sse_uri:
          type: string
        oauth_as_well_known:
          type: string
      required:
      - audit_uri
      - config_uri
      - lock_sse_uri
      - oauth_as_well_known
      type: object
  securitySchemes:
    Bearer:
      bearerFormat: JWT
      scheme: bearer
      type: http
    Client Credentials:
      bearerFormat: JWT
      description: Access Token for endpoint
      flows:
        clientCredentials:
          scopes:
            https://jans.io/oauth/scopes/cedarling: ''
            https://jans.io/oauth/scopes/lock_sse: ''
          tokenUrl: https://account.gluu.org/jans-auth/restv1/token
      scheme: bearer
      type: oauth2
host: https://lock.master.gluu.cloud
info:
  title: Lock Master Endpoints
  version: 0.1
openapi: 3.0.2
paths:
  /.well-known/lock-master-configuration:
    get:
      responses:
        '200':
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/WellKnown'
          description: OK
        default:
          $ref: '#/components/responses/DEFAULT_ERROR'
      tags:
      - Lock Master
  /audit/health:
    post:
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/Audit'
        required: true
      responses:
        '200':
          description: OK
        '422':
          $ref: '#/components/responses/UNPROCESSABLE_ENTITY'
        default:
          $ref: '#/components/responses/DEFAULT_ERROR'
      security:
      - Client Credentials:
        - https://jans.io/oauth/scopes/cedarling
      summary: Sends health check
      tags:
      - Audit
  /audit/log:
    post:
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/Audit'
        required: true
      responses:
        '200':
          description: OK
        '422':
          $ref: '#/components/responses/UNPROCESSABLE_ENTITY'
        default:
          $ref: '#/components/responses/DEFAULT_ERROR'
      security:
      - Client Credentials:
        - https://jans.io/oauth/scopes/cedarling
      summary: Sends log
      tags:
      - Audit
  /audit/telemetry:
    post:
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/Audit'
        required: true
      responses:
        '200':
          description: OK
        '422':
          $ref: '#/components/responses/UNPROCESSABLE_ENTITY'
        default:
          $ref: '#/components/responses/DEFAULT_ERROR'
      security:
      - Client Credentials:
        - https://jans.io/oauth/scopes/cedarling
      summary: Sends telemetry log
      tags:
      - Audit
  /config:
    get:
      parameters:
      - in: query
        name: policy_store_format
        required: false
        schema:
          type: string
      - in: query
        name: policy_store_id
        required: false
        schema:
          type: string
      responses:
        '200':
          content:
            application/octet-stream:
              schema:
                format: binary
                type: string
          description: OK
        '422':
          $ref: '#/components/responses/UNPROCESSABLE_ENTITY'
        default:
          $ref: '#/components/responses/DEFAULT_ERROR'
      security:
      - Client Credentials:
        - https://jans.io/oauth/scopes/cedarling
      summary: Returns a zip containing policy store(s)
      tags:
      - Config
  /config/issuers:
    get:
      parameters:
      - in: query
        name: policy_store_format
        required: false
        schema:
          type: string
      - in: query
        name: policy_store_id
        required: false
        schema:
          type: string
      responses:
        '200':
          description: OK
        '422':
          $ref: '#/components/responses/UNPROCESSABLE_ENTITY'
        default:
          $ref: '#/components/responses/DEFAULT_ERROR'
      security:
      - Client Credentials:
        - https://jans.io/oauth/scopes/cedarling
      summary: Returns schema for trusted issuers
      tags:
      - Config
  /config/policy:
    get:
      parameters:
      - in: query
        name: policy_store_format
        required: false
        schema:
          type: string
      - in: query
        name: policy_store_id
        required: false
        schema:
          type: string
      responses:
        '200':
          description: OK
        '422':
          $ref: '#/components/responses/UNPROCESSABLE_ENTITY'
        default:
          $ref: '#/components/responses/DEFAULT_ERROR'
      security:
      - Client Credentials:
        - https://jans.io/oauth/scopes/cedarling
      summary: Returns the policy set
      tags:
      - Config
  /config/schema:
    get:
      parameters:
      - in: query
        name: policy_store_format
        required: false
        schema:
          type: string
      - in: query
        name: policy_store_id
        required: false
        schema:
          type: string
      responses:
        '200':
          description: OK
        '422':
          $ref: '#/components/responses/UNPROCESSABLE_ENTITY'
        default:
          $ref: '#/components/responses/DEFAULT_ERROR'
      security:
      - Client Credentials:
        - https://jans.io/oauth/scopes/cedarling
      summary: Returns the schema for the policy
      tags:
      - Config
  /lock_sse:
    get:
      responses:
        '200':
          description: OK
        default:
          $ref: '#/components/responses/DEFAULT_ERROR'
      security:
      - Client Credentials:
        - https://jans.io/oauth/scopes/lock_sse
      summary: Subscribes to SSE stream
      tags:
      - Lock SSE
tags:
- description: Lock Master Endpoints
  name: Lock Master
- description: Posts Audit Log to Auth Server
  name: Audit
- description: Retrieve policy stores
  name: Config
- description: Subscribe to SSE
  name: Lock SSE

```

