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
            "roles": ["aui-admin"]
        },
        "parents": []
    },
    {
        "uid": { "type": "User", "id": "ahmad"},
        "attrs" : {
             "roles": ["aui-viewer"]
        },
        "parents": []
    }
]

```