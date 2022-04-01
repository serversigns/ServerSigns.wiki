| Command | Aliases | Syntax | Description |
|:---:|:---:|:---:|:---:|
| cancelpermission | canpermission, canperm, cancelperm, cperm, cpermission | /svs cancelpermission \<permission> \[message\] | Users with this permission will not be able to execute the ServerSign |

# Parameters

| Parameter | Description |
|:---:|:---:|
| permission | The permission node that will be used when checking the player for a match. |
| message | The message that should be shown to the player if they have the specified permission. |

# Examples

```
/svs cancelpermission permission.node
/svs cancelperm permission.node &eYour permissions are &ctoo high &efor this ServerSign!
/svs cperm permission.node You don't need to use this ServerSign!
```
