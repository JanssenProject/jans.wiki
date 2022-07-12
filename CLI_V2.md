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

* Screenshots

![jans_admin-script-form drawio](https://user-images.githubusercontent.com/3717101/178524056-b82b96b6-5487-4810-a4fb-9ef957ebe06d.png)


***
![jans_admin-clients-view drawio (1)](https://user-images.githubusercontent.com/3717101/178525971-930e6f95-c7e0-4503-9d4e-3403704c1dd5.png)

***

![jans_admin-client-view drawio](https://user-images.githubusercontent.com/3717101/178524097-ca8b57f6-5b3c-4601-8484-78f62f33c089.png)

***
![jans_admin-client-view-2 drawio](https://user-images.githubusercontent.com/3717101/178534335-e25ffca9-01bc-4138-a570-06bc9d206218.png)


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