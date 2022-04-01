| Command | Aliases | Syntax | Description |
|:---:|:---:|:---:|:---:|
| grant | permissionsgrant, pgrant, grantpermission, grantpermissions, permissiongrant | /svs grant <_action_> | Add or remove a granted permission to/from an existing ServerSign |

# Parameters

| Parameter | Description |
|:---:|:---:|
| action | If set to "delete" then all grant permissions will be removed from the ServerSign.  <br>Otherwise, if set to "add " followed by a permission node then the ServerSign will temporarily grant all permission nodes defined to the player during command execution. |

# Examples

```
/svs grant delete
/svs pgrant add permission.node
/svs grantpermission add another.permission.node
```
