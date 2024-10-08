## Policy Template
```
permit(
    principal == ?principal,
    action
    resource == ?resource
) when {
  principal.role.permission.contains(resource.permission)
};
```

## Entities

```
[
    {
        "uid": { "type": "User", "id": "john_doe" },
        "attrs": {
            "role": [
                { "__entity": { "type": "Role", "id": "api-admin" } }
            ],
            "username": "john_doe"
        },
        "parents": [
             {
                "type": "Role",
                "id": "api-admin"
            }
        ]
    },
    {
        "uid": { "type": "User", "id": "ahmad"},
        "attrs" : {
             "role": [
                { "__entity": { "type": "Role", "id": "api-viewer" } }
             ],
             "username": "ahmad"
        },
        "parents": [
            {
                "type": "Role",
                "id": "api-viewer"
            }
        ]
    },
    {
        "uid": { "type": "Role", "id": "api-admin"},
        "attrs" : {
             "permission": [
                "oidc_clients_view",
                "oidc_clients_edit",
                "oidc_clients_delete",
                "scope_view",
                "scope_edit",
                "scope_delete"
             ],
             "name": "api-admin"
        },
        "parents": []
    },
    {
        "uid": { "type": "Role", "id": "api-viewer"},
        "attrs" : {
             "permission": [
                "oidc_clients_view",
                "scope_view"
             ],
             "name": "api-viewer"
        },
        "parents": []
    },
    {
        "uid": { "type": "Role", "id": "api-viewer"},
        "attrs" : {
             "permission": [
                "oidc_clients_view",
                "scope_view"
             ],
             "name": "api-viewer"
        },
        "parents": []
    },
    {
        "uid": { "type": "Feature", "id": "oidc_client"},
        "attrs" : {
             "permission": [
                "oidc_clients_view",
                "scope_view"
             ]
        },
        "parents": []
    },
]

```

## Schema

```
    entity Role {
        name: String,
        permission: Set<String>
    };

    entity User in [Role] {
        sub: String,
        username: String,
        email: email_address,
        phone_number: String,
        role: Set<Role>,
    };
    entity Application = {
        feature: Set<Feature>,
    };
    entity Feature= {
        permission: Set<String>,
    };
//actions
    action Read appliesTo {
        principal: [User, Role],
        resource: Application,
        context: Context,
    };
    action Write appliesTo {
        principal: [User, Role],
        resource: Application,
        context: Context,
    };
    action Delete appliesTo {
        principal: [User, Role],
        resource: Application,
        context: Context,
    };
```