# Mashiron-V

Mashiron-V is the highly extensible auto reply bot written with Golang.  
Intended for use in small community with people who have enough knowledge such as devs.

WARN: This bot is intended for usage in secure environment which everyone in the guild is trusted.  
If you want to use this bot in unsecure envs, please consider adding some auth methods to commands such as `add` and `delete`.

## TOC

1. Command reference
1. about yaml

## Command reference

Please add prefix(`m.` by default) to each command.  
If command which is already registered was input after the prefix, the command will be called.

### ping

Pong!  
Can check if she works.

### help

Shows link to this page.

### list

Shows list of the registered command.  
If list is over 2000 unicode points, it will be send over file.  
Otherwise, it will be send with embed.  
It taking a command name (key in yaml) as an argument, only the command in question can be displayed.  
The argument can take multiple values.

### delete

Deletes registered command.
It takes a command name (key in yaml) as an argument.  
The argument can take multiple values.

Ex: `m.delete key`

### add

Adds command.  
Commands will be written with yaml, so please append codeblock after this command.  
You can add multiple commands at once btw

#x: This command adds command which: when message is sent with content `a`, `b` will be returned.

m.add  
\`\`\`yaml  
a:  
&nbsp;&nbsp;&nbsp;&nbsp;return:  
&nbsp;&nbsp;&nbsp;&nbsp;\- b  
\`\`\`

## About yaml

Bot behavior can be defined using yaml.  
For details, please refer to [reference](yaml-en).