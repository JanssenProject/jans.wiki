## Policy Template
```
permit(
    actor in User::"{{user_id}}",
    action in Action::"{{action_id}}",
    resource == Resource::"{{resource_id}}",
    if role_assignment(actor, Role::"{{role_id}}") &&
       permission_assignment(Role::"{{role_id}}", Permission::"{{permission_id}}") &&
       resource_action(Permission::"{{permission_id}}", action)
);
```

## Entities

```
[
    {
        "uid": { "type": "User", "id": "john_doe" },
        "attrs": {
            "role": [
                { "__entity": { "type": "Role", "id": "api-admin" } }
            ]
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
             ]
        },
        "parents": [
            {
                "type": "Role",
                "id": "api-viewer"
            }
        ]
    }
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