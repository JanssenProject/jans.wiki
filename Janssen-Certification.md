## Certification profiles

### Basic OP (oidcc-basic-certification-test-plan)

Configuration

```
{
    "server": {
        "discoveryUrl": "https://milton-ch-precious-gopher.gluu.info/jans-auth/.well-known/openid-configuration",
        "login_hint": "test_user"
    },
    "client": {
        "client_name": "Test Client 1"
    },
    "client2": {
        "client_name": "Test Client 2"
    },
    "consent": {},
    "description": "Janssen",
    "publish": "summary"
}
```

**Observations:** During the process of executing the test plan for this profile, the following issues were encountered.

- [3381 Nullpointer Exception when obtaining a new token using refresh token](https://github.com/JanssenProject/jans/issues/3381)
- [3347 Feat: Date formatter configuration for userinfo](https://github.com/JanssenProject/jans/issues/3347)
- [3345 Nullpointer Exception when obtaining a new token using refresh token](https://github.com/JanssenProject/jans/issues/3345)

**Test Plan Url**

https://www.certification.openid.net/plan-detail.html?plan=xFGRGYWQUmvqB&public=true

| Passed | Total  |
|--------|--------|
| 37     | **37** |

### Implicit OP (oidcc-implicit-certification-test-plan)

Configuration

```
{
    "server": {
        "discoveryUrl": "https://milton-ch-precious-gopher.gluu.info/jans-auth/.well-known/openid-configuration",
        "login_hint": "test_user"
    },
    "client": {
        "client_name": "Test Client 1"
    },
    "client2": {
        "client_name": "Test Client 2"
    },
    "consent": {},
    "description": "Janssen",
    "publish": "summary"
}
```

**Test Plan Url**

https://www.certification.openid.net/plan-detail.html?plan=0Pq8WDjRdgF3y&public=true

| Passed | Total  |
|--------|--------|
| 58     | **58** |

_Note: In this test plan, some warnings were issued and will be reviewed._

### Hybrid OP (oidcc-hybrid-certification-test-plan)

Configuration

```
{
    "server": {
        "discoveryUrl": "https://milton-ch-precious-gopher.gluu.info/jans-auth/.well-known/openid-configuration",
        "login_hint": "test_user"
    },
    "client": {
        "client_name": "Test Client 1"
    },
    "client2": {
        "client_name": "Test Client 2"
    },
    "consent": {},
    "description": "Janssen",
    "publish": "summary"
}
```

**Test Plan Url**

https://www.certification.openid.net/plan-detail.html?plan=FCP6XcdkU9h48&public=true

| Passed | Total   |
|--------|---------|
| 102    | **102** |

_Note: In this test plan, some warnings were issued and will be reviewed._