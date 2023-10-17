# Keycloak SAML v2.0 identity brokering 

Guide to setup Keycloak SAML v2.0 identity broker logins to Gluu Server.

You can also refer to Keycloak Server Administration Guide's [SAML v2.0 Identity Providers](https://www.keycloak.org/docs/latest/server_admin/index.html#saml-v2-0-identity-providers).

## Software Requirement

- Keycloak Server: 
- SAML IDP: We will be using Gluu server. 
- Jans-Tarp Extension

## Step 1: Keycloak Server installation and setup
1. Download and extract Keycloak server from [Keycloak Site](https://www.keycloak.org/downloads)
2. Start Keycloak server.[Refer Keycloak Getting started](https://www.keycloak.org/downloads)(https://www.keycloak.org/getting-started/getting-started-zip)
3. Create an admin user.

## Step 2: Create new Realm  
1. Login as admin
2. Create new Realm. [Refer Create a realm section](https://www.keycloak.org/downloads)(https://www.keycloak.org/getting-started/getting-started-zip) 

## Step 3: Create Keycloak SAML2.0 Identity Provider 
1. Login as admin.
2. Select the newly created Realm.
3. Click **Identity providers** from left pane.
4. Click on **SAML v2.0**
![image](https://github.com/JanssenProject/jans/assets/43700552/478ca243-7f32-4455-be12-831cd998425e)

5. Enter details, note **Alias** value is used as **kc_idp_hint** for redirected to appropriate IDP.
![image](https://github.com/JanssenProject/jans/assets/43700552/c9286bf4-059d-46ee-85d9-705f85e74dfa)

6. Export and save Keycloak, **SAML 2.0 Service Provider Metadata**.
![image](https://github.com/JanssenProject/jans/assets/43700552/5096b3d2-a857-4d93-853c-4ca85c74df30)

7. IDP details to be added in Step#8.
8. Save the details.
 
## Step 4: Create a KC Client **If using Tarp this step can be avoided** 
1. Login as admin
![image](https://github.com/JanssenProject/jans/assets/43700552/aefb87bf-3dc4-42d2-b8d9-57cde0919163)

2. Create OpenID Connect Client and Save the Client.
![image](https://github.com/JanssenProject/jans/assets/43700552/7a802501-846a-4615-93b8-7b6072ba0e9c)

3. Set the Access Type to Confidential 
4. Set **Root URL** and **Valid redirect URI** of the IDP

## Step 5: Trust Relationship in Gluu SAML 
1. Login as Gluu admin tool.
2. Create SAML Trust relationship.
3. Set **Entity Type** as Single SP.
4. Set **Metadata Location** as File.
5. Upload Keycloak SAML 2.0 Service Provider Metadata that was saved in Step#3
![image](https://github.com/JanssenProject/jans/assets/43700552/4bc9e59e-2fcb-4cff-8161-e291387ccdcb)

6. Save Trust Relationship.
![image](https://github.com/JanssenProject/jans/assets/43700552/3548d078-a844-41f5-955b-8b42dbe87262)

## Step 6: Create Gluu users 
1. Login as Gluu admin tool.
2. Click on **Manage People** and Add User
![image](https://github.com/JanssenProject/jans/assets/43700552/57c67324-71c7-40ca-a871-5ccc6371de49)

## Step 7: Save Gluu SAML IDP metadata file
1. Hit https://<gluu.server>/idp/shibboleth
2. Export and save Gluu SAML IDP metadata file

## Step 8: Update Keycloak SAML2.0 Identity Provider with IDP details
1. Login as admin.
2. Navigate and select the SAML2.0 Identity Provider under appropriate Realm.
3. Set **Use entity descriptor** to Off
4. **Import config from file**, upload the saved Gluu SAML IDP metadata file.
5. Manually update Service provider entity ID to https://<gluu.server>/identity
6. Save the details.

## Step 9: Keycloak setting for testing
1. Login to KC admin console
2. Go to Clients -->Client registration-->Client details-->Trusted Hosts  and set Trusted Hosts to required value.
3. Go to Client scopes and create OpenID scope of Optional assigned type.

## Step 10: Testing using Tarp 
1. Install Tarp, check details [here](https://github.com/JanssenProject/jans/tree/main/demos/jans-tarp).
2. Open Tarp extension
3. Enter URL of Keycloak OpenID configuration. Example http://<keycloak-server>/realms/keycloak-external-broker/.well-known/openid-configuration.
4. Click Register
5. Registered Client details are displayed, enter **Additional Params** to hint Keycloak about IDP to be trigger. Example **{"kc_idp_hint":"gluu-saml-idp-1"}**
6. Click "Trigger Auth Code Flow. 
7. This should redirect to IDP login page
8. Enter user details and login



