## Overview
[Jans Config Api](https://github.com/JanssenProject/jans/tree/main/jans-config-api) is a REST application that is developed using Weld 4.x (JSR-365) and JAX-RS. Its endpoint can be used to manage configuration and other properties of [Jans Auth Server](https://github.com/JanssenProject/jans/tree/main/jans-auth-server).

## Authentication
Jans Config Api endpoints are oAuth protected. It supports basic token as well as JWT token.

## Invoking Jans Config API via curl
Jans Config API has REST endpoints and can be invoked via curl. 

### Prerequisites
You will need:
- **jans endpoint URL**: https://<server.url>/jans-config-api/....
- **Token**: The endpoints are oAuth protected and hence will require token with appropriate scopes.

### Sample
1. Refer to [jans-config-api documentation](https://gluu.org/swagger-ui/?url=https://raw.githubusercontent.com/JanssenProject/jans/main/jans-config-api/docs/jans-config-api-swagger.yaml) to check the endpoint path and required oAuth scopes.
Example: Attribute Endpoint
![image](https://user-images.githubusercontent.com/43700552/185976927-843cd983-04fc-40b8-903b-bdde6ca422f4.png)

2. You will need client with required scopes. Jans Config Api internal client that starts with `1800` has the required scopes.

3. Use auth token to generate basic token.

_Syntax:_

```
curl -k  https://<my.jans.server.domian>/jans-auth/restv1/token -H "Accept: application/json" -u "<clientId>:<decryptedClientSecret>" -d "grant_type=client_credentials" -d "scope= <apce separated oAuth Scope List>"
```
_Example:_  generate token for attribute: 

```
curl -k  https://jans.server1/jans-auth/restv1/token -H "Accept: application/json" -u "1800.3687abff-770f-48fb-8130-97678d918adc:TUDvmnVINbKC" -d "grant_type=client_credentials" -d "scope=https://jans.io/oauth/config/attributes.readonly"
```

![image](https://user-images.githubusercontent.com/43700552/185976107-28aec46d-4843-4264-bacc-6f5bc55f70d5.png)


4. Invoke endpoint

_Syntax_:

```
curl -k -i -H "Accept: application/json" -H "Content-Type: application/json" -H "Authorization:Bearer <accessToken>" -X GET https://< my.jans.server.domian >/jans-config-api/api/v1/attributes
```

_Example:_ Invoke attribute GET endpoint:

``` 
curl -k -i -H "Accept: application/json" -H "Content-Type: application/json" -H "Authorization:Bearer 45e73488-da3f-4429-9072-e0833c703a0d" -X GET https://jans.server1/jans-config-api/api/v1/attributes
```

![image](https://user-images.githubusercontent.com/43700552/185976061-53c17a34-4cd4-4b61-8dfe-e335f0ae5542.png)

 


