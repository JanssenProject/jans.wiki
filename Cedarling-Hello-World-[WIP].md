# Cedarling Hello World

This is a simple application demonstrating the use case of an API gateway, where the gateway calls the Flask sidecar to check if access to an endpoint is allowed or not. The gateway will only allow access if the sidecar returns a "True" decision.

## Sequence diagram

[View Here](https://sequencediagram.org/index.html#initialData=C4S2BsFMAIEEAUCS0DiBDYkDuaCeAoAIwHthhiBbABzQCdQBjEGgO2AGdp80HzboAqu0i18NeiCatgqDNjxi6jZmjbQAyiAAmkBnXxCRAWgB86TDlwAuVAFEAKtAD0VWqV2YtAHRawArsAAFsS0IABeGCDELDYAQpB0ItAAdKn45vK4ppo6erQ28ADy6o5ODJBadOAgLADmTpAAbmjgfpHRPgDeAETsfoQAVh7dNj3AuFSQI9DdAFIA6vbdADQ+3drT3eWVtNV1KzOuxJMSkOwjXd085ezsAPrkANaQLJupyd0Avt-4Obp02W0-3y0G2VRqtWSaACwVCYUgAAprmd7k8XgBKbjgGSwAAyuMK81+QLypgyllG3VyIHYUVeNmAtD8kE+6TkllMhnyACYAAy86A9WhnPzYzZHTC8CrQYXsYh+WjlL74SDgYTQAAitgAcgBNYm5AFmdl4SnU2nRaYAMxawlWLAY0UwAA9gKN3j9yXhOcIQQAWXkAZmgADEQoRtDoWCqWFogA)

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

### Sample Authzen request

```json
{
	"subject": {
		"type": "JWT",
		"id": "cedarling",
		"properties": {
			"access_token": ""
		}
	},
	"resource": {
		"type": "Jans::HTTP_Request",
		"id": "some_id",
		"properties": {
			"header": {},
			"url": {
				"host": "protected.host",
				"path": "/protected",
				"protocol": "http"
			}
		}
	},
	"action": {
		"name": "Jans::Action::\"GET\""
	},
	"context": {}
}

```

## Prerequisites

- [Docker](https://docs.docker.com/engine/install/) and [docker compose](https://docs.docker.com/compose/install/)
- Python 3.10 or higher

### Setup Policy Store

To begin, we will need to set up a policy store that can be downloaded and loaded by the sidecar. This process is simplified by using [Agama Lab](https://cloud.gluu.org/agama-lab).

- Navigate to [Agama Lab](https://cloud.gluu.org/agama-lab) `<------ Sign in using Github` 

    ![image](https://github.com/user-attachments/assets/3ebe8a17-3ba7-45a6-86cf-a29f67ee6d17)

- Select a repository you want to use to store cedarling policies and schemas. The repository must have at least one commit on the default branch.

    ![image](https://github.com/user-attachments/assets/33ddef5f-4614-4aa9-9fb1-4aa9f9e810a6)
- Once initialization is done, create a policy store: 
    ![image](https://github.com/user-attachments/assets/e46a9568-3b2b-4264-9e35-033912601e93)
- Open the policy store by clicking the arrow next to it
- Click on "Policies"
- Click on "Add Policy"
- In the next screen, there are three sections for different parts of the cedar policy.
    - **Policy Effect**: Leave as "Permit"
    - **Principal scope**: Select "Match any principal of the specified type". On the dropdown, select "testStore::Workload"
    ![image](https://github.com/user-attachments/assets/505839f7-ae91-4bcc-bfa9-a7ab88e35d04)
    - **Resources scope**: Select "Match any resource of the specified type". On the dropdown, select "testStore::HTTP_Request"
    ![image](https://github.com/user-attachments/assets/c53f9159-11dc-4c5f-a732-2e296c8aa9f7)
    - **Actions scope**: Select "Match one specific action". On the dropdown, select "testStore::Action::GET"
    ![image](https://github.com/user-attachments/assets/5a41d418-83ee-441a-b3e5-e26b08e6b95c)
- In the section "Policy Conditions", paste this snippet:
    ```
    when {context.access_token.scope.contains("secret.scope")};
    ```
    ![image](https://github.com/user-attachments/assets/d81f252b-7a4a-4486-b47b-2f9da6acf8e2)

- Click "Check" to make sure the syntax is correct
- Click "Preview" and then click "Text policy".
- Your policy should be identical to this:
    ```
    permit(principal is testStore::Workload, action == testStore::Action::"GET", resource is testStore::HTTP_Request) when { ((context["access_token"])["scope"]).contains("secret.scope") };
    ```
- Click Save
- On the top navigation pane, click on "Trusted Issuers"
    ![image](https://github.com/user-attachments/assets/ca7ddbdb-a6b8-4414-9aa1-7626bf1edbfa)
- Click "Add Issuer"
- On the next page, add in the following details:
    - Name: Test IDP
    - Description: Test IDP
    - OpenID Configuration Endpoint: TBD
    - TBD
    - Click Save
- Back on the policy store list, find your policy store and click on the `Link` icon
    ![image](https://github.com/user-attachments/assets/d3cce14c-ad5b-4b48-9873-8bdb3a55afe0)
- This will copy the URL for your policy store. You will need this for the sidecar setup

### Setup sidecar
- Clone the [Janssen](https://github.com/JanssenProject/jans) repository
- Navigate to `jans/jans-cedarling/flask-sidecar`
- Modify `secrets/bootstrap.json` to your specifications. In particular, set `CEDARLING_POLICY_STORE_URI` to the URL you copied from Agama Lab. Save the file.
- Run `docker compose up`
- The sidecar is now running on http://127.0.0.1:5000

### Setup gateway

For this example we will be using [Flask](https://flask.palletsprojects.com/en/stable/). For ease of use we recommend setting up a virtual environment. 

- Create a folder named `demo` and navigate to it
- Create a virtual environment: `python -m venv venv` and activate it: `source venv/bin/activate`
- Install flask and requests: `pip install flask requests`
- Create a file called `gateway.py` and paste in the following content: 
```python
from flask import Flask, abort, json, request
import requests

app = Flask(__name__)
token_jwt = "" # TODO

@app.route("/protected")
def protected():
	token = request.headers.get("Authorization")
	if token is None:
		abort(403)
	token_jwt = token.split(" ")[1]
	payload = {
		"subject": {
			"type": "JWT",
			"id": "cedarling",
			"properties": {
				"access_token": token_jwt
			}
		},
		"resource": {
			"type": "Jans::HTTP_Request",
			"id": "some_id",
			"properties": {
				"header": {},
				"url": {
					"host": "protected.host",
					"path": "/protected",
					"protocol": "http"
				}
			}
		},
		"action": {
			"name": "Jans::Action::\"GET\""
		},
		"context": {}
	}
	response = requests.post("http://127.0.0.1:5000/cedarling/evaluation", json=payload)
	if response.ok and response.json()["decision"] == True:
		return {"protected_content": "secret"}
	abort(403)

```
- Run the gateway: `flask --app gateway --port 5001 run`
- Access the protected endpoint on your browser: http://127.0.0.1:5001/protected. You should get a 403
- Access the protected endpoint via curl with a JWT: `curl http://127.0.0.1:5001/protected -H "Authorization: Bearer <JWT>"`. This should return a successful response.