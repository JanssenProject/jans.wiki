# Cedarling Hello World

This is a simple application demonstrating the use case of an API gateway, where the gateway calls the Flask sidecar to check if access to an endpoint is allowed or not. The gateway will only allow access if the sidecar returns a "True" decision.

## Sequence diagram

```
title API Gateway
bottomparticipants 
actor User
participant Gateway
participant Sidecar
User->Gateway: GET /protected\nAuthorization: Bearer ...
Gateway->Sidecar: POST /cedarling/evaluation\n{"subject": {"type": "JWT",\n"id": "cedarling", "properties":\n{"access_token": "..."}}}
Sidecar->Sidecar: cedarling.authorize(access_token)
alt ALLOW
Sidecar->Gateway: {"decision": true}
Gateway->User:200 {"result": "protected resource"}
else DENY
Sidecar->Gateway: {"decision": false,\ncontext: {...}}
Gateway->User: 403 Forbidden
end
```

## Prerequisites

- [Docker](https://docs.docker.com/engine/install/) and [docker compose](https://docs.docker.com/compose/install/)
- Python 3.10 or higher

### Setup Policy Store

To begin, we will need to set up a policy store that can be downloaded and loaded by the sidecar. This process is simplified by using [Agama Lab](https://cloud.gluu.org/agama-lab).

- Go to [Agama Lab](https://cloud.gluu.org/agama-lab)
- Sign in using Github, and grant permissions to Agama Lab. Then, navigate to "Policy Designer" on the left hand pane:

    ![image](https://github.com/user-attachments/assets/604c9187-d2d0-4d21-be09-4143a517d812)
- Select a repository you want to use to store cedarling policies and schemas. The repository must have at least one commit on the default branch.

    ![image](https://github.com/user-attachments/assets/33ddef5f-4614-4aa9-9fb1-4aa9f9e810a6)
- Once initialization is done, create a policy store: 

    ![image](https://github.com/user-attachments/assets/e46a9568-3b2b-4264-9e35-033912601e93)
- Open the policy store by clicking the arrow next to it
- Click on "Policies"
- TBI

### Setup sidecar
- Clone the [Janssen](https://github.com/JanssenProject/jans) repository
- Navigate to `jans/jans-cedarling/flask-sidecar`
- Modify `secrets/bootstrap.json` to your specifications. In particular, set `CEDARLING_POLICY_STORE_URI` to the URL you copied from Agama Lab. Save the file.
- Run `docker compose up`
- The sidecar is now running on http://127.0.0.1:5000

## Setup gateway

For this example we will be using [Flask](https://flask.palletsprojects.com/en/stable/). For ease of use we recommend setting up a virtual environment.
TBI