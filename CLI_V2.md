Bringing Joy to Janssen Admins

# Reference
* [Command Line Interface Guidelines](https://clig.dev/)

# Requirements
* CLI should handle config for all Janssen Project server components: Auth Server, FIDO, SCIM, Client API, Config API
* Device flow for authentication
* Access token lifetime: 60 minutes -- no refresh token. 
* Properties file in `./config/jans-cli.ini` with user settings
* Command Mode
  * one liner to execute a command
  * input data stored as JSON (base64 encoded? url encoded? file?)
* Interactive Mode
  * When you list entities, it should return first 10 items automatically and then give the option to filter results another way
  * Interactive mode writes `command-audit.log` with equivalent command one liner
  * Fields that have well known values (like response_type), admin should be able to select
  * For Add entity commands, required fields first, then most often used, then others grouped by similarity
  * Always enable a user to cancel and go back one screen, section home, or home screen
  * Never make user enter any inum
  * Show summary and confirm before writes
  * Logout function should delete access token
* Plugins
  * Extends functionality of CLI
  * Plugins specified by user in `jans-cli.ini` 
  * Installed in extra folders in projects
  * args should have plugin namespace

# Auth Server: Scripts

![jans_admin-script-form drawio](https://user-images.githubusercontent.com/3717101/178524056-b82b96b6-5487-4810-a4fb-9ef957ebe06d.png)

# Auth Server: Clients
![jans_admin-clients-list drawio](https://user-images.githubusercontent.com/3717101/181815515-deb5ee49-eac3-4fa7-9af4-7b27666e583c.png)

## Client Page 1
![jans_admin-client-1 drawio (2)](https://user-images.githubusercontent.com/3717101/183690771-847eeadc-c126-4529-829b-f37258ba9719.png)
## Client Page 2
![jans_admin-client-2 drawio](https://user-images.githubusercontent.com/3717101/183468062-13102091-b425-4c42-8bda-cfe4e7e04960.png)
## Client Page 3
![jans_admin-client-3 drawio](https://user-images.githubusercontent.com/3717101/178648742-02387970-f797-45b2-b88d-999ef7da0984.png)
## Client Page 4
![jans_admin-client-4 drawio](https://user-images.githubusercontent.com/3717101/178648748-06e1d561-ac2e-47cf-8307-923c29067f3c.png)
## Client Page 5
![jans_admin-client-5](https://user-images.githubusercontent.com/3717101/190206521-a2dc2bb3-2fc5-4ef2-ac40-8d73bbc6dd26.png)
### UMA Resource Detail
![jans_admin-UMA-Resource drawio](https://user-images.githubusercontent.com/3717101/181678846-01f17a15-835c-4e1a-ab1c-aad5a5f623e3.png)
## Client Page 6 
![jans_admin-client-6 drawio](https://user-images.githubusercontent.com/3717101/178648767-f1ef42a7-bf8c-4473-9bb3-8daf84fda912.png)
## Client Page 7
![jans_admin-client-7 drawio (4)](https://user-images.githubusercontent.com/3717101/183691238-90e620ed-ba57-44c2-9ac6-bfe7df1046d0.png)
## Client Page 8
![jans_admin-client-8 drawio (1)](https://user-images.githubusercontent.com/3717101/180818718-2fc65e78-aa1e-4792-b89e-7e0d0c160cc6.png)


# Auth Server: Scopes

Note: Spontaneous Scopes are READ ONLY. They should show up in search results; admins can view a spontaneous scope. But admins cannot create a spontanous scope--creation only happens when an authorized client presents a spontaneous scope at the token endpoint.

## Scopes List
![jans_admin-scopes-list drawio](https://user-images.githubusercontent.com/3717101/178834800-1935339d-f7c2-4d03-b260-c05134946cf8.png)
## OAuth Scopes Page
![jans_admin-scopes-1 drawio (1)](https://user-images.githubusercontent.com/3717101/180835994-3cc447b4-d7fa-4fcc-a464-5d13a9a0c596.png)
## OpenID Scopes Page
![jans_admin-scopes-2 drawio (1)](https://user-images.githubusercontent.com/3717101/180836008-ccd083c1-1f9a-4564-ae2c-4a45bbda8b66.png)
# Dynamic Scopes Page
![jans_admin-scopes-3 drawio (1)](https://user-images.githubusercontent.com/3717101/185483175-4007caf2-bb2b-4d49-9251-2a4da748b0f1.png)
## Spontaneous Scopes Page
![jans_admin-scopes-4 drawio (3)](https://user-images.githubusercontent.com/3717101/183687087-de87efe9-986b-4431-acbf-bcd674fafee0.png)
# UMA Scopes Page
![jans_admin-scopes-5 drawio](https://user-images.githubusercontent.com/3717101/180836067-41fa12ca-af00-4e3f-baa4-ac13d541751e.png)

# Agama
![jans_admin-Agama-1 drawio](https://user-images.githubusercontent.com/3717101/209689260-75939839-7e34-496e-b4da-21eb955485f5.png)

# Software Statement Assertion (SSA)

SSA's are JWT's, issued by Auth Server, that are used by a developer during dynamic client registration to prove authorization to obtain protected client credentials. See the [SSA Endpoint Documentation](https://docs.jans.io/v1.0.6/admin/auth-server/endpoints/ssa/) and [Swagger docs](https://gluu.org/swagger-ui/?url=https://raw.githubusercontent.com/JanssenProject/jans/v1.0.6/jans-auth-server/docs/swagger.yaml#/SSA) for more info.

## Browse / Search SSA's
![jans_admin-SSA-1 drawio](https://user-images.githubusercontent.com/3717101/214436720-083648af-d8f2-4a16-a4da-1dd0c60967e3.png)

## Create SSA

![jans_admin-SSA-2 drawio (1)](https://user-images.githubusercontent.com/3717101/214604855-1af9fc1b-fd68-4a35-a192-e8cc1dcf5dd5.png)

## View / Edit / Revoke / Show-Token

![jans_admin-SSA-3 drawio (1)](https://user-images.githubusercontent.com/3717101/214604886-a066f76d-fda8-4502-8010-9dd4b95078e7.png)

# ASCII ART Title Page

```
                      --------------------¶¶¶¶¶¶¶¶
  __¶¶¶            --------------------¶¶¶¶    ¶¶
 __¶¶  ¶¶¶     ----------------------¶¶¶      ¶¶
___¶     ¶¶¶¶                      ¶¶        ¶¶
___¶        ¶¶¶¶                 ¶¶         ¶¶
 -¶¶           ¶¶¶¶             ¶¶         ¶¶
  ¶¶              ¶¶¶¶¶¶       ¶          ¶¶
  ¶¶                   ¶¶¶   ¶¶          ¶¶
   ¶                     ¶¶  ¶      ¶¶¶¶¶¶¶
   ¶¶                    ¶¶ ¶     ¶¶    ö ¶¶¶
    ¶¶                     ¶¶¶¶¶¶¶         ¶¶¶¶
      ¶¶                                 ¶¶¶
       ¶¶¶                              ¶¶
          ¶¶¶¶                   JANS  ¶¶
              ¶¶               ADMIN  ¶¶
               ¶¶¶¶¶¶         TOOL   ¶¶
 ¶¶¶¶¶¶¶¶¶¶¶¶¶¶¶                    ¶¶
  ¶                              ¶¶¶¶
   ¶¶                        ¶¶¶¶¶
    ¶¶               ¶¶¶¶¶¶¶¶¶
      ¶¶¶¶             ¶¶
         ¶¶¶¶¶¶¶¶¶¶¶¶¶¶¶¶
```