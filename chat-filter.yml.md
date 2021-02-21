# chat-filter.yml
This page is in the works.

This feature is currently only support on spigot.

There are four parts to this.

1. [outgoing-chat](https://github.com/True-cc/SPYgotUtils/wiki/chat-filter.yml/_edit#outgoing-chat)
2. [incoming](https://github.com/True-cc/SPYgotUtils/wiki/chat-filter.yml/_edit#incoming)
    1. [incoming-command](https://github.com/True-cc/SPYgotUtils/wiki/chat-filter.yml/_edit#command)
    2. [incoming-chat](https://github.com/True-cc/SPYgotUtils/wiki/chat-filter.yml/_edit#chat)
    3. [incoming-tab](https://github.com/True-cc/SPYgotUtils/wiki/chat-filter.yml/_edit#tab)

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
    is-json: false # The replacement is not json. Only for outgoing-chat. Not implemented
    # execute-commands: [] # Executed when check got triggered.
```

## outgoing-chat
Will check for and optionally cancel or modify chat going from the server to the player.
<br>
`is-json` is not implemented yet.


## incoming

Additional variables for incoming-chat and incoming-tab:<br>
label - The label of the command (with the `/` included)<br>
name - Name of the player (probably should remove)<br>
args - The arguments of the command or message

It's also going through a preprocessor that does an arg placeholder replacement.<br>
For ex: Let's say the chat is  /w Brandon Hello. How are you?<br>

%0% is replaced with     Brandon<br>
%1% is replaced with     Hello.<br>
%0-1% is replaced with   Brandon Hello.<br>
%1+% is replaced with    Hello. How are you?<br>
%6% is replaced with nothing since there's nothing at that arg<br>
%3-7% is replaced with   are you?<br>
%2+% is replaced with    How are you?

These are replaced both in strings and as variables.<br>
This is a preprocessor that happens before python code is executed. Don't ask me why I kept it.

### command
Happens when the player sends a chat starting with `/`

Nothing special.

### chat
Happens when the player sends a chat not starting with `/`

Nothing special.

### tab
Occurs when the server sends back a list of completions when the player presses [tab] in chat.

Additional variables:
completions - The completions that would normally be sent to the player.

`replacement` should return an iterable, for ex a list.