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
{
  "users": [
    { "id": "john_doe", "roles": ["aui-admin"] },
    { "id": "jane_smith", "roles": ["aui-manager"] },
    { "id": "viewer_user", "roles": ["aui-viewer"] },
    { "id": "custom_user", "roles": ["custom_role"] }
  ],
  "roles": [
    { "id": "aui-admin", "permissions": ["view_clients", "edit_clients", "delete_clients"] },
    { "id": "aui-manager", "permissions": ["view_clients", "edit_clients"] },
    { "id": "aui-viewer", "permissions": ["view_clients"] },
    { "id": "custom_role", "permissions": ["view_clients", "delete_clients"] }
  ],
  "permissions": [
    { "id": "view_clients" },
    { "id": "edit_clients" },
    { "id": "delete_clients" }
  ],
  "resources": [
    { "id": "oidc_clients" }
  ],
  "actions": [
    { "id": "view_clients" },
    { "id": "edit_clients" },
    { "id": "delete_clients" }
  ]
}
```