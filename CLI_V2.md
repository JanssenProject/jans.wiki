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

![jans_admin-clients-view drawio](https://user-images.githubusercontent.com/3717101/178555206-3e93786e-7726-4efa-93df-739c2bd5c616.png)
***
![jans_admin-client-1 drawio](https://user-images.githubusercontent.com/3717101/178648718-8a250319-4b98-4ada-9bae-cb4883adc5ee.png)
***
![jans_admin-client-2 drawio](https://user-images.githubusercontent.com/3717101/178648730-c3361048-4b6e-482a-949f-1bda394a6992.png)
***
![jans_admin-client-3 drawio](https://user-images.githubusercontent.com/3717101/178648742-02387970-f797-45b2-b88d-999ef7da0984.png)
***
![jans_admin-client-4 drawio](https://user-images.githubusercontent.com/3717101/178648748-06e1d561-ac2e-47cf-8307-923c29067f3c.png)
***
![jans_admin-client-5 drawio (1)](https://user-images.githubusercontent.com/3717101/180818759-59e4c39d-b540-46a0-b103-4a3c38267ca5.png)
***
![jans_admin-client-6 drawio](https://user-images.githubusercontent.com/3717101/178648767-f1ef42a7-bf8c-4473-9bb3-8daf84fda912.png)
***
![jans_admin-client-7 drawio (2)](https://user-images.githubusercontent.com/3717101/180816887-332ce266-75bf-4907-87fa-c4e73083cae9.png)
***
![jans_admin-client-8 drawio (1)](https://user-images.githubusercontent.com/3717101/180818718-2fc65e78-aa1e-4792-b89e-7e0d0c160cc6.png)


# Auth Server: Scopes

Note: Spontaneous Scopes are READ ONLY. They should show up in search results; admins can view a spontaneous scope. But admins cannot create a spontanous scope--creation only happens when an authorized client presents a spontaneous scope at the token endpoint.

![jans_admin-scopes-list drawio](https://user-images.githubusercontent.com/3717101/178834800-1935339d-f7c2-4d03-b260-c05134946cf8.png)
***
![jans_admin-scopes-1 drawio](https://user-images.githubusercontent.com/3717101/178840599-a08a4a34-9062-4db8-975c-ce1257a9eae6.png)
***
![jans_admin-scopes-1 drawio](https://user-images.githubusercontent.com/3717101/178849392-bb4e9663-514f-4ac1-8581-3bd73a985c08.png)
***
![jans_admin-scopes-2 drawio](https://user-images.githubusercontent.com/3717101/178849393-919a40e5-5aa6-4391-a27c-c44f5118a581.png)
***
![jans_admin-scopes-3 drawio](https://user-images.githubusercontent.com/3717101/178849395-19ba8287-6fcb-4fe9-ba5d-af1b26be1d7b.png)
***

![jans_admin-scopes-4 drawio (2)](https://user-images.githubusercontent.com/3717101/180053125-4e0328f2-3562-4884-8582-eb8f11564e27.png)

***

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