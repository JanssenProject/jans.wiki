# Keycloak SAML v2.0 identity brokering 

Guide to setup Keycloak SAML v2.0 identity broker logins to Gluu Server.

You can also refer to Keycloak Server Administration Guide's [SAML v2.0 Identity Providers](https://www.keycloak.org/docs/latest/server_admin/index.html#saml-v2-0-identity-providers).

## Software Requirement

- Keycloak Server: 
- SAML IDP: Gluu 4 Shibboleth IDP in our example. 
- Jans-Tarp Extension

## Step 1: Save Gluu SAML IDP metadata file
1. Navigate browser to `https://<gluu.server>/idp/shibboleth`
2. Export and save Gluu SAML IDP metadata file. This will be required in **Step#4** to setup Keycloak SAML Identity Provider.
![image](https://github.com/JanssenProject/jans/assets/43700552/9224142d-fc25-4286-a264-16251165d1e1)

## Step 2: Keycloak Server installation and setup
1. Download and extract Keycloak server from [Keycloak Site](https://www.keycloak.org/downloads)
2. Start Keycloak server. [Refer Keycloak Getting started](https://www.keycloak.org/downloads)(https://www.keycloak.org/getting-started/getting-started-zip)
3. Create an admin user.

## Step 3: Create new Realm  
1. Login as admin
2. Create new Realm. [Refer Create a realm section](https://www.keycloak.org/downloads)(https://www.keycloak.org/getting-started/getting-started-zip) 

## Step 4: Create Keycloak SAML Identity Provider 
1. Login as admin.
2. Select the newly created Realm.
3. Click **Identity providers** from left pane.
4. Click on **SAML v2.0**
![image](https://github.com/JanssenProject/jans/assets/43700552/36451b1b-7f92-4c6e-92d5-f6f6c373922d)

5. Enter details, note **Alias** value is used as **kc_idp_hint** for redirected to appropriate IDP.
![image](https://github.com/JanssenProject/jans/assets/43700552/09511490-af19-4c10-8ae9-f1e4cc849d00)

6. Export and save Keycloak, **SAML 2.0 Service Provider Metadata**. This will be required in **Step#6** to setup Gluu SAML Trust Relationship.
![image](https://github.com/JanssenProject/jans/assets/43700552/208b6e24-4569-4f71-855f-b13bb5e3d75a)

![image](https://github.com/JanssenProject/jans/assets/43700552/a58c68da-8502-44ca-bc3b-86fb2392597a)

7. Set **Use entity descriptor** to Off.
![image](https://github.com/JanssenProject/jans/assets/43700552/650e96fe-b039-4566-982a-bd2ca5ea4c8d)

8. **Import config from file**, upload the Gluu SAML IDP metadata file saved in **Step#1**.
![image](https://github.com/JanssenProject/jans/assets/43700552/b9cd4da0-1336-4fa3-9584-7a07a4d14547)

9. Manually update Service provider entity ID. Example **https://<gluu.server>/idp/shibboleth**
![image](https://github.com/JanssenProject/jans/assets/43700552/3cb18993-1685-4cad-a263-d11364613db1)

10. Save the details.
 
## Step 5: Create a KC Client **If using Tarp this step can be avoided** 
1. Login as admin
2. Create OpenID Connect Client and Save the Client.
![image](https://github.com/JanssenProject/jans/assets/43700552/e7d341a3-64fd-4e5c-9c89-af967f7d78b4)

3. Set the Access Type to Confidential 
![image](https://github.com/JanssenProject/jans/assets/43700552/85df83fd-3219-4063-87b2-c36d04a6754e)


4. Set **Root URL** and **Valid redirect URI** of the IDP. Example **https://<gluu.server>/identity**
![image](https://github.com/JanssenProject/jans/assets/43700552/8ac68938-2d16-4742-bd07-93f377896155)


## Step 6: Trust Relationship in Gluu SAML 
1. Login as Gluu admin tool.
2. Create SAML Trust relationship.
3. Set **Entity Type** as Single SP.
4. Set **Metadata Location** as File.
5. Upload Keycloak SAML 2.0 Service Provider Metadata that was saved in **Step#4**
![image](https://github.com/JanssenProject/jans/assets/43700552/9d1da528-2802-476b-ace9-cdc0f4ca069f)

6. Save Trust Relationship.

## Step 7: Create Gluu users 
1. Login as Gluu admin tool.
2. Click on **Manage People** and Add User
![image](https://github.com/JanssenProject/jans/assets/43700552/48f97882-9235-4fa1-b3ed-1d23e442ad04)

## Step 8: Keycloak setting for testing
1. Login to KC admin console
2. Go to Clients -->Client registration-->Client details-->Trusted Hosts  and set Trusted Hosts to required value.
3. Go to Client scopes and create OpenID scope of Optional assigned type.

## Step 9: Testing using Tarp 
1. Install Tarp, check details [here](https://github.com/JanssenProject/jans/tree/main/demos/jans-tarp).
2. Open Tarp extension.
3. Enter URL of Keycloak OpenID configuration. Example http://<keycloak-server>/realms/keycloak-external-broker/.well-known/openid-configuration.
4. Click Register.
5. Registered Client details are displayed, enter **Additional Params** to hint Keycloak about IDP to be trigger. Example **{"kc_idp_hint":"gluu-saml-idp-1"}**
6. Click "Trigger Auth Code Flow. 
7. This should redirect to IDP login page.
8. Enter user details and login.



