# CLI v2: Bringing Joy to Janssen Admins

## Reference
* [Command Line Interface Guidelines](https://clig.dev/)

## Requirements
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

## Script Screenshot

![jans_admin-script-form drawio](https://user-images.githubusercontent.com/3717101/178524056-b82b96b6-5487-4810-a4fb-9ef957ebe06d.png)

## Auth Server - Client Screenshots

![jans_admin-clients-view drawio](https://user-images.githubusercontent.com/3717101/178555206-3e93786e-7726-4efa-93df-739c2bd5c616.png)

***

![jans_admin-client-edit-1 drawio](https://user-images.githubusercontent.com/3717101/178555263-7b86d613-cab7-4af9-98fa-9c5fe60dbb68.png)

***

![jans_admin-client-edit-2 drawio](https://user-images.githubusercontent.com/3717101/178555300-7bc3635e-79cf-4d4b-9cc7-a35bcba0cd18.png)

***

![jans_admin-client-edit-3 drawio](https://user-images.githubusercontent.com/3717101/178555316-fb27daa3-9146-4774-82ab-aa5459d5fc0f.png)

***

![jans_admin-client-edit-4 drawio](https://user-images.githubusercontent.com/3717101/178555341-7e6b378b-13c3-4384-9f18-aab3622fe387.png)

***

![jans_admin-client-edit-5 drawio](https://user-images.githubusercontent.com/3717101/178555387-6e62db13-ef93-4207-a38a-ae7d0d5ccdf4.png)

***

![jans_admin-client-edit-6 drawio](https://user-images.githubusercontent.com/3717101/178555423-fc4190e6-10c3-417f-98f1-cda2e0119ae6.png)

***

![jans_admin-client-edit-7 drawio](https://user-images.githubusercontent.com/3717101/178555444-e7505f6d-d2bd-4e7b-a464-2ee3156883f6.png)


***

![jans_admin-client-edit-8 drawio](https://user-images.githubusercontent.com/3717101/178555473-4d23945e-0b38-412a-89a5-db70b10ec279.png)

***
# ASCII ART Title Page ! 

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