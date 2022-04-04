| Command | Aliases | Syntax | Description |
|:---:|:---:|:---:|:---:|
| silent | sil, quiet, mute | /svs silent \<boolean> | Set whether a ServerSign should display internal messages to the user |

# Parameters

| Parameter | Description |
|:---:|:---:|
| boolean | If set to true, the ServerSign will not send the player internal (non-command-defined) messages.  <br>If set to false, the ServerSign will send messages as normal. |

# Examples

```
/svs silent false
/svs quiet true
/svs mute false
```
