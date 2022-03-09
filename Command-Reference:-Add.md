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

## IF Statements


IF Statements: 	A conditional IF statement is defined in this format: **<if> [!]conditional operator key:parameters**

Only 1 operator key & parameter pair can be defined per statement; an operator key must always be given, parameters may be required (depending on the operator)

Even if no parameters are provided, the ':' separator must be present at the end of the operator key.

Prefixing an operator key with ! will make that conditional check negative, so it will execute its block if the condition is FALSE rather than TRUE.

This statement should be concluded with an <endif> statement, although it is not strictly required.

Available Conditional Operators:

|Operator Key                                    | Parameters                                                                                         | Condition                                                                                                                                                    |
| ---                                            | ---                                                                                                | ---                                                                                                                                                          |
|hasPerm                                         | permission node                                                                                    | The player must have the specified permission node                                                                                                           |
|isOp                                            | none                                                                                               | The player must be a server operator                                                                                                                         |
|loopIs                                          | integer representing the loop number                                                               | The current loop must be as specified                                                                                                                        |
|random                                          | percentage in the format \<number>%                                                                | The specified percentage chance                                                                                                                              |
|usesTallyIs                                     | integer representing the uses tally                                                                | The uses tally must be as specified                                                                                                                          |
|isBefore                                        | 13 character long date/time (*see below)                                                           | It must be before the specified date/time                                                                                                                    |
|isAfter                                         | 13 character long date/time (*see below)                                                           | It must be after the specified date/time                                                                                                                     |
|checkOption                                     | \<ID>=\<value>[\|\<value>\|...] (^see below)                                                       | The player must have chosen one of the specified answers                                                                                                     |
|onlinePlayers                                   | \<operator>\<amount> (~see below)                                                                  | The number of players on the server must match the statement                                                                                                 |
|nearbyPlayers                                   | \<radius>\<operator>\<amount> (~see below)                                                         | There must be \<amount> players within \<radius> blocks                                                                                                      |
|placeholder                                     | %\<placeholder_key>%=\<value>[\|\<value>\|...] or %\<placeholder_key>%[\<\|>]\<value> ($see below) | The comparison of %\<placeholder_key>% with \<value> must be valid (More info see [PlaceholderApi](https://www.spigotmc.org/resources/placeholderapi.6245/)) |
|scoreboard:hasTeam                              | hasTeam=\<value>[\|\<value>\|...]                                                                  | Verify that the player has joined one of the teams that match \<value>                                                                                       |

- \* Please see the "timelimit" command reference further down for a detailed explanation of the date & time format
- ^ An 'option menu' must be present on the ServerSign, where 'ID' is the menu's identifier & 'value'(s) are answer labels
- ~ The <operator> parameter can be either '>' '<' or '=' and <amount> should be an integer
- $ The operator can be either '>' '<' or '='. If operator is '>' or '<' <value> should be a number else can be any value