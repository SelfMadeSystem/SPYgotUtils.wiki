# chat-filter.yml
This page is in the works.

This feature is currently only support on spigot.

There are four parts to this.

1. outgoing-chat
2. incoming-command
3. incoming-chat
4. incoming-tab

## All of them

Built in variables for all of them:<br>
`msg` - The message being sent to or received from the player<br>
`player` - The player object. Use as you would in java but with python syntax.<br>

It's structured in this way (example):
```yaml
outgoing-chat:
  example: # Average Hawk flag message is:   HAWK: Username failed check. VL: 0
    pre-exec: '' # Encase you want to do anything before.
    check: 'msg.startswith("HAWK:") and ("VL:" in msg) and not (player.getName() in msg)'
    post-exec: '' # Encase you want to do anything after. Variable "check" is whether or not the check got triggered.
    #We want that  not  to invert it because we want to cancel it if it is not their flag
    cancel: true # Cancel it; not their flag.
    # execute-commands: []

  example2: # Average Hawk notif message is:   HAWK: Username failed check. VL: 0
    pre-exec: ''
    check: 'msg.startswith("HAWK:") and "VL:" in msg and player.getName() in msg'
    #We want that  not  to invert it because we want to cancel it if its not their flag
    cancel: false # Don't cancel; it is their flag.
    replacement: '"&cOwO:&7 " + player.getName() + " failed: " + msg[msg.find(" failed ") + 8:msg.find(".")] + " with VL: "
    + msg[msg.find("VL:") + 4:] + "&a %player_x% %player_y% %player_z%"'
    is-json: false # The replacement is not json. Only for outgoing-chat
    # execute-commands: [] # Executed when check got triggered.
```

## outgoing-chat
Will check for and optionally cancel or modify chat going from the server to the player.
<br>
`is-json` is not implemented yet.


## incoming-command


## incoming-chat


## incoming-tab
