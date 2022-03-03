| Command | Aliases | Syntax | Description |
|:---:|:---:|:---:|:---:|
| add     | a | /svs add [type] [params] <action> | Adds an action to a new or existing ServerSign |

## Type
A type is defined in this format: **\<type>**

Only 1 type should be defined per command

_Info_: If you have PlaceholderApi on your server you can use PAPI variables inside messages

Available types:
| Type                | Aliases                  | Description                                                                                                                                                                                            |
| ---                 | ---                      | ---                                                                                                                                                                                                    |
| \<server>           | \<srv>, \<s>             | The server executes the action as a command                                                                                                                                                            |
| \<message>          | \<msg>, \<m>             | Player is sent the action as a formatted message                                                                                                                                                       |
| \<broadcast>        | \<bcast>                 | Action is broadcast as is (with colour codes translated) to the server as a message                                                                                                                    |
| \<blank>            | \<bl>                    | Player is sent the action as an unformatted message                                                                                                                                                    |
| \<chat>             | \<say>                   | Spoofs the player typing the action as a message in chat                                                                                                                                               |
| \<addgroup>         | \<addg>                  | The player is added to the server group action                                                                                                                                                         |
| \<removegroup>      | \<remg>, \<remgroup>     | The player is removed from the server group action                                                                                                                                                     |
| \<addpermission>    | \<addperm>, \<addp>      | The player is permanently given the permission action                                                                                                                                                  |
| \<removepermission> | \<remperm>, \<remp>      | The player has the permission action permanently revoked                                                                                                                                               |
| \<canceltasks>      | \<ctasks>, \<canceltask> | Removes all queued ServerSigns tasks for the player that MATCH the regular expression pattern action.\The regex pattern action can be empty, in which case all queued tasks for the player are removed.|

## Params
A parameter (param) is defined in this format: [<ParamId>:<Value>]
Multiple different parameters can be defined in 1 command, but only 1 of each parameter type can be provided.

Available params:

| ParamId | Values                                              | Description                                                                                                                   |
| ---     | ---                                                 | ---                                                                                                                           |
| d       | integer (append optional time values: s|m|h|d|w|mo) | Set a delay in seconds (or specified time value) for the command's execution                                                  |
| p       | permission string(s), separated by \|               | Set permission(s) to be temporarily granted to the player during command execution                                            |
| ap      | "true" or "false"                                   | Set whether this task should be immediately persisted to the disk (set to true for important tasks that should never be lost) |
| click   | "left", "right", or "both"                          | Set which type clicks will trigger this command's execution                                                                   |

## Action

The string value that is used in the execution of this task.
If the action is a player command, and the first character is an asterisk (*), then the player will execute the command as if they are a server operator.

The following special parameters are replaced in the action string:
| Param        | Replaced by                                   |
| ---          | ---                                           |
| \<player>    | username of the player that clicked the sign  |
| \<name>      | username of the player that clicked the sign  |
| \<nick>      | the player's Essentials nickname              |
| \<group>     | name of the player's group                    |
| \<uuid>      | the player's uuid                             |
| \<r:x-y >    | a random number between x and y               |
| \<signLoc>   | the sign's location in the format world,x,y,z |
| Requires the ServerSign to be looped                         |
| \<loopCount> | the current loop count                        |
| \<loopsLeft> | number of loops remaining                     |
| Requires the ServerSign to have a use limit of >0            |
| \<usesLimit> | the uses limit of the ServerSign              |
| \<usesTally> | the tally of current uses                     |
| \<usesLeft>  | number of uses remaining                      |