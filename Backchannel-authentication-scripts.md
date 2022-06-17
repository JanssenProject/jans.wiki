# Overview
This article describes how to process login via backchannel and when browser is processing authorization, AS will recognize automatically the authenticated user, write cookies and then establish the session.

Ticket: https://github.com/JanssenProject/jans/issues/1528

# Design
![image](https://user-images.githubusercontent.com/86965029/174393605-8bcc1033-9bc3-4254-ad49-23a255649f33.png)

## Solution
In order to process the whole authorization, idea is to use resource owner password credentials grant type in the first stage, over there process the authentication as we do today, but also write in cache a short-lived token to recognize such authenticated user, then return to the client such short-lived token. During authorization, browser should send that token as part of the custom params and in the AS we should verify if that user is already authenticated using the short-lived param in the cache, then AS will write cookies, create the session and return to the client information required for this.

# Configurations
## Resource owner password credentials in token endpoint
- Enable a custom script of type `resource_owner_password_credentials`, table `jansCustomScr`.
- Modify the script in that way that the new short-lived token is written in the cache and then return it as part of the response header to the client.
```
stateUUID = str(uuid.uuid4())
userId = authenticationService.getAuthenticatedUser().getUserId()
cacheProvider = CdiUtil.bean(CacheProvider)
cacheProvider.put(300, stateUUID, userId)
context.getHttpResponse().setHeader("ropc-state", stateUUID)
```
- This script could process also custom params like browser IP or other ones that might be required during token endpoint processing.
- In order to enable this script, we need to modify client config, this could be modified in `jansClnt` table, column `jansAttrs`.
```
"ropcScripts": [
    "inum={SCRIPT_ID},ou=scripts,o=jans",
],
```
## Authorization
_Work still in progress_
- Enable an script of type `person_authentication` in order to process a custom authentication.
- Over authorization request, new short-lived param should be shared
- In the script we should get `ropc-state` and then query in cache whether that entry exists or not.
- In case entry exists, script should generate cookies and session for such request.
