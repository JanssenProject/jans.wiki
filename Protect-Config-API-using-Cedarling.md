Currently, Config-API is using the OAuth scope to protect the endpoint. In this new approach, we are going to provide Cedarling authz. The user can switch between OAuth and Cedarling protection. The idea is coming from the protection of Frontend(Admin-UI) and Backend(Config-API) using Cedarling.

```mermaid
graph LR
    %% Style definitions
    classDef green fill:#d5f0d5,stroke:#000,stroke-width:1px;
    classDef yellow fill:#fff2cc,stroke:#000,stroke-width:1px;
    classDef blue fill:#d9e8fb,stroke:#000,stroke-width:1px;
    classDef orange fill:#f9d5b3,stroke:#000,stroke-width:1px;

    %% Top level actors
    AUI -.->|Access APIs| CAB
    U["👥 Users"] -.->|Access components| AUI
    AD["👤 Admin"] -.->|Enable cedarling<br/>Add Policy store URL| CCP
    AD -.->|Manage policy store<br/>edit/delete schema| PA

    %% Admin UI Frontend
    subgraph AUI[Admin UI Frontend]
        CCP[Cedarling Config Page]
        CC[Cedarling Client<br/>- authz user request]
    end
    class AUI green

    %% Config API Backend
    subgraph CAB[Config API Backend]
        CCB[Cedarling Client<br/>- authz user request]
    end
    class CAB yellow

    %% Policy Authoring
    subgraph PA[Policy Authoring]
        ALPD[🧩 Agama Lab Policy Designer]
        GHR[💾 GitHub Repository]
        ALPD -.-> GHR
    end
    class PA blue

    %% Lock
    L["🔒 Lock"]
    class L orange

    %% Connections between UI & Backend
    CC -.->|Send Audit data| L
    CCB -.->|Send Audit Data| L

    %% Policy store fetch
    CCB -.->|Fetch policy store| GHR
    CC -.->|Fetch policy store| GHR
```

# API and DB Configuration Properties

Properties that we need to configure Cedarling. We need to make/update the API and save properties in the DB.

- **config_api_policy_store_url**: String, used to store GitHub policy store URL for Config-API.
- **is_local_policy_store_on**: Boolean, if `true`, Config-API will use `local_config_api_policy_store` to fetch policies. If `false`, use `config_api_policy_store_url` to fetch policies from GitHub. It is good for production security reasons.
- **local_config_api_policy_store**: JSON, used to store the config API policy store JSON.

For Admin-UI, we need some more properties.
- **local_admin_ui_policy_store**: used to store admin ui policy store JSON.
- **admin_ui_policy_store_url**: used to store GitHub policy store URL for Admin-UI.
- **is_active**: if true, then enable cedarling authz for Admin-UI and Config-API, otherwise no cedarling authz.

# Policy Store

https://github.com/kdhttps/admin-ui-cedarling-config/blob/agama-lab-policy-designer/84c511a8d416187492bf7af0501282952347214dc5a6.json

# Principals

These are the kinds of principles we can add to our schema and policy store:

- Admin: full control across all system settings, manage roles and permissions
- Identity Manager: manages user lifecycle (create/update/disable users, set passwords, manage settings for clients, scripts)
- Developer: create & manage OAuth clients, redirect URIs, client secrets for App

# Resources

Resources take fron Config API endpoints. Check [swagger here](https://github.com/JanssenProject/jans/blob/main/jans-config-api/docs/jans-config-api-swagger.yaml).

- Configuration
  - UserManagament
  - Acrs
  - Attribute
  - CacheConfiguration
    - InMemoryCacheConfiguration
    - MemcachedConfiguration
    - NativePersistanceCacheConfiguration
    - RedisCacheConfiguration
  - ConfigAPIConfiguration
  - DatabaseConfiguration
  - JansAssets
  - JWKConfiguration
  - LDAPDatabaseConfiguration
  - LoggingConfiguration
  - Logs
  - MessageConfiguration
  - OrganizationConfiguration
  - PluginsConfiguration
  - MessageConfiguration
    - PostgresMessageConfiguration
    - RedisMessageConfiguration
  - PropertiesConfiguration
  - SMTPConfigurationResource
  - HealthCheck
    - AuthServerHealthCheck
    - StatResource
- AuthnAuthz
  - AuthSessionManagement
  - ClientAuthorization
  - OAuthClients
  - OAuthScope
  - OAuthUMA
  - Token
  - CustomScript
  - Agama
- SSAResource

# Action

- POST
- PUT
- DELETE
- PATCH
- GET

# Policies

## Admin

**Admin can access configuration**

```
@id("AdminCanManageConfiguration")
permit(
  principal in Gluu::Flex::ConfigAPI::Role::"admin",
  action in [Gluu::Flex::ConfigAPI::Action::"GET",
  Gluu::Flex::ConfigAPI::Action::"POST",
  Gluu::Flex::ConfigAPI::Action::"PUT",
  Gluu::Flex::ConfigAPI::Action::"DELETE",
  Gluu::Flex::ConfigAPI::Action::"PATCH"],
  resource is Gluu::Flex::ConfigAPI::ConfigurationResource
);
```

**Admin can access Authn Authz services**

```
@id("AdminCanManageAuthnAuthz")
permit(
  principal in Gluu::Flex::ConfigAPI::Role::"admin",
  action in [Gluu::Flex::ConfigAPI::Action::"GET",
  Gluu::Flex::ConfigAPI::Action::"POST",
  Gluu::Flex::ConfigAPI::Action::"PUT",
  Gluu::Flex::ConfigAPI::Action::"DELETE",
  Gluu::Flex::ConfigAPI::Action::"PATCH"],
  resource is Gluu::Flex::ConfigAPI::ConfigurationResource
);
```

**Admin can access SSA**

```
@id("AdminCanDeleteSSA")
permit(
  principal in Gluu::Flex::ConfigAPI::Role::"admin",
  action in [Gluu::Flex::ConfigAPI::Action::"DELETE"],
  resource is Gluu::Flex::ConfigAPI::ConfigurationResource
);
```

## Manager

**Manager can access User management service**

```
@id("ManagerCanAccessUserManagement")
permit(
  principal in Gluu::Flex::ConfigAPI::Role::"manager",
  action in [Gluu::Flex::ConfigAPI::Action::"GET",
  Gluu::Flex::ConfigAPI::Action::"POST",
  Gluu::Flex::ConfigAPI::Action::"PUT",
  Gluu::Flex::ConfigAPI::Action::"DELETE",
  Gluu::Flex::ConfigAPI::Action::"PATCH"],
  resource is Gluu::Flex::ConfigAPI::UserManagament
);
```

**Manager can access Authn Authz services**

```
@id("ManagerCanAccessAuthnAuthz")
permit(
  principal in Gluu::Flex::ConfigAPI::Role::"manager",
  action in [Gluu::Flex::ConfigAPI::Action::"GET",
  Gluu::Flex::ConfigAPI::Action::"POST",
  Gluu::Flex::ConfigAPI::Action::"PUT",
  Gluu::Flex::ConfigAPI::Action::"DELETE",
  Gluu::Flex::ConfigAPI::Action::"PATCH"],
  resource is Gluu::Flex::ConfigAPI::AuthnAuthzResource
);
```

## Developer

**Developer can manage clients**

```
@id("DeveloperCanAccessClients")
permit(
  principal in Gluu::Flex::ConfigAPI::Role::"developer",
  action in [Gluu::Flex::ConfigAPI::Action::"GET",
  Gluu::Flex::ConfigAPI::Action::"POST",
  Gluu::Flex::ConfigAPI::Action::"PUT",
  Gluu::Flex::ConfigAPI::Action::"DELETE",
  Gluu::Flex::ConfigAPI::Action::"PATCH"],
  resource is Gluu::Flex::ConfigAPI::OAuthClientsResource
);

```

**Developer can manage scripts**

```
@id("DeveloperCanAccessCustomScript")
permit(
  principal in Gluu::Flex::ConfigAPI::Role::"developer",
  action in [Gluu::Flex::ConfigAPI::Action::"GET",
  Gluu::Flex::ConfigAPI::Action::"POST",
  Gluu::Flex::ConfigAPI::Action::"PUT",
  Gluu::Flex::ConfigAPI::Action::"DELETE",
  Gluu::Flex::ConfigAPI::Action::"PATCH"],
  resource is Gluu::Flex::ConfigAPI::CustomScriptResource
);
```
