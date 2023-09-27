
## Overview
Janssen(Jans) Inbound SAML allow users from enterprise customers to authenticate at their home IDP and access Janssen resources.
Jas and Identity Provider's will establish a trust relationship by exchanging their respective metadata. 

## Sample Flow
![Janssen_Identity_Broker_Service_Sequence_Diagram_2](https://github.com/JanssenProject/jans/assets/43700552/38d0db98-16e9-48bf-bb27-d29d12d71e02)

## Use Case
Jans prospective customers have their own SAML IDP. Thus using JIBS the users of customers will be able to authenticate against their existing IDP 
seamlessly without registering a new account with Jans Server. In such a scenario we can use Janssen Keycloak as Broker and 
customers SAML IDP as Provider.
User will be presented  with a list of identity providers from which they can authenticate.

## Currently supported Protocol
SAML v2.0

As an intermediary service, the identity broker is responsible for creating a trust relationship with an external identity provider 
r is an intermediary service that connects multiple service providers with different identity providers.

## Components
Janssen Inbound SAML comprises the following components:
Jans Server
Jans Config Api
Janssen Identity Broker


### Jans Config Api
Existing saml-plugin plugin will expose new endpoint for creating and managing Identity Provider.
Keycloak API will be leveraged to configure the IDP in Keycloak server acting as Identity Broker.


Key attributes of Identity Provider:
|Name                          | Type            | Description                                                                                                                         |
| -----------------------------| ----------------|-------------------------------------------------------------------------------------------------------------------------------------|
| id                           | String          | Unique ID of the identity provider.                                                                                                 |
| redirectUri                  | String          | The redirect uri to use when configuring the identity provider.                                                                     |
| alias                        | String          | The alias uniquely identifies an identity provider and it is also used to build the redirect uri.                                   |
| displayName                  | String          | Friendly name for Identity Providers.                                                                                               |
| displayOrder                 | Number          | Number defining the order of the providers in GUI (for example, on the Login page). The lowest number will be applied first.        |   
| enabled                      | Boolean         | True to enable the identity provided.                                                                                               |                                                                                                                                |
| identityProviderMapper       | String          | Identity provider Mapper                                                                                                            | 
| config                       | Map of [String] | Identity provider config properties                                                                                                 |                                           

`Note: To add more details - WIP`                                                                                                                                 
   
#### Config Api Endpoints
- **POST**: Create identity provider in the provided realm.
- **GET**: Fetches an identify provider.
- **PUT**: Updates identity provider details.
- **DELETE**: Deletes an identify provider.
