
## Overview
Janssen(Jans) Inbound SAML allow users from enterprise customers to authenticate at their home IDP and access Janssen resources.
Jas and Identity Provider's will establish a trust relationship by exchanging their respective metadata. 

##Sample Flow

```mermaid
sequenceDiagram
autonumber 1
title Janssen Identity Broker Service Flow

User->Jans Resource:1.User clicks on protected Jans Resource Link
Jans Resource->Jans Identity Broker :2.Redireceds to Jans Identity Broker for Authentication
User<--Jans Identity Broker : 3.List of Identity Providers
User->Jans Identity Broker :4.Selects an Identity Provider
Jans Identity Broker->Identity Provider:5. Authentication request
Jans Identity Broker<-Identity Provider: 6.Redirected to Login Page
User<--Jans Identity Broker : 7.Presents Login Page
User-> Identity Provider: 8.User enters credentials
Jans Identity Broker<-Identity Provider: 9.Authentication response
Jans Identity Broker<-Jans Identity Broker: 10.Validates
Jans Resource<--Jans Identity Broker :11. Authentication response
User<--Jans Resource:12.Access to Jans Resource Link
```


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


Key attributes of Identity Provider 
|Name                          | Type            | Description                                                                                                                         |
| -----------------------------| ----------------|-------------------------------------------------------------------------------------------------------------------------------------|
| id                           | String          | Unique ID of the identity provider.                                                                                                 |
| redirectUri                  | String          | The redirect uri to use when configuring the identity provider.                                                                     |
| alias                        | String          | The alias uniquely identifies an identity provider and it is also used to build the redirect uri.                                   |
| displayName                  | String          | Friendly name for Identity Providers.                                                                                               |
| displayOrder                 | Number          | Number defining the order of the providers in GUI (for example, on the Login page). The lowest number will be applied first.        |   
| enabled                      | Boolean         | True to enable the identity provided.                                                                                               |                                                                                                                                |
| identityProviderMapper       | String          |                                                                                                                                     | 
| config                       | Map of [String] |                                                                                                                                     |

`Note: To add more details - WIP`                                                                                                                                 |

#### Config Api Endpoints
- **POST**: Create identity provider in the provided realm.
- **GET**: Fetches an identify provider.
- **PUT**: Updates identity provider details.
- **DELETE**: Deletes an identify provider.
