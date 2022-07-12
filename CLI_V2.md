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

![jans_admin drawio (1)](https://user-images.githubusercontent.com/3717101/178290691-8bb6b2c7-5ef7-40fd-aebd-c1c49ab8f38a.png)

***
![jans_admin-client-view drawio (1)](https://user-images.githubusercontent.com/3717101/178401777-53285fef-7648-4e9d-bbf6-2cd012aa3ca6.png)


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