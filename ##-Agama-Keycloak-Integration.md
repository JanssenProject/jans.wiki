## Agama Keycloak Integration 

## 1. Project Overview 

  Agama is a low code block programming solution to build web login flows. It's 
currently being used in Janssen as a DSL for "identity orchestration". The aim of 
this project is to port it's usage to keycloak to leverage it's abilities in creating 
web login flows in keycloak.

## 2. General Architecture and Authentication Flow

 It's important to see how , irrespective of what IDP is being used , Agama is expected to 
fit into the authentication ecosystem. A tentative diagram is shown below.
The components in the diagram are:
- `IDP Authentication Component`: When a user attempts to authenticate at the IDP, this is the component the IDP hands over the management of the authentication process to. It could be an authentication script , a core authentication management component within the idp itself, or even part of a native authentication flow.
- `Agama Core` : This is where the bulk of the work for Agama happens. A better name could be the agama engine. It interprets and runs agama flows.
- `Agama IDP Driver`: This driver is specific to every IDP Agama is to run on. It provides a consistent API that `Agama Core` leverages to "talk" to the IDP. The idea being for each primitive command or operation (input or output) that `Agama Core` interprets while running the flow, unless it's an operation it can do internally, it will request the driver to run said operation in a way that is specific to the underlying IDP. The response or access to data from the IDP is also abstracted away by the driver. It basically is an isolation layer between the core and the IDP
- `IDP`: This is the Identity Provider under which all of this runs. 

![agama-idp-architecture](https://i.ibb.co/2c7B4vD/agama-idp-architecture.jpg).

Also , an authentication flow as a sequence diagram is provided below
![kc-agama-flow](https://i.ibb.co/kQNnYMM/kc-agama-flow.png)



## 3. Implementation
  For Keycloak , pending discussion with the agama team , we're thinking of leveraging 
the `authenticator` feature of Keycloak. But all in all,  agama will in some ways substitute itself to the existing browser flow process that already ships with KC.


## 4. Proposed  Enhancements 
TBD