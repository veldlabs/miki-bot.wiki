# Admin Commands
Command and Syntax | Description | Usage
----------------|--------------|-------
`>ban @person`    | Bans someone from the server. | `>ban @xRappy`
`>kick @person`    | Kicks someone from the server. | `>kick @xRappy`
`>prefix` | Change the command prefix for that server | `>prefix /`
`>prune` | Removes all messages in the last 100 messages. | `>prune`
`>prune <amount>` | Removes all messages in the last X messages. | `>prune 15`
`>prune <amount> <user>` | Removes all messages in the last X messages from a certain user. | `>prune 15 @Rappy`
`>clean` | Removes all messages in the last 100 messages from Miki. | `>clean`

# Command/Module Management
Command and Syntax | Description | Usage
----------------|--------------|-------
`>server disable command <command>`  | Disable a command for the **server** | `>server disable command nsfw`
`>server enable command <command>`  | Enable a command for the **server** | `>server disable command slap`
`>channel disable command <command>`  | Disable a command for the **channel** | `>channel disable command nsfw`
`>channel enable command <command>`  | Enable a command for the **channel** | `>channel disable command slap`
`>server disable module <module>`  | Disable a module for the **server** | `>server disable module nsfw`
`>server enable module <module>`  | Enable a module for the **server** | `>server disable module general`
`>channel disable module <module>`  | Disable a module for the **channel** | `>channel disable module nsfw`
`>channel enable module <module>`  | Enable a module for the **channel** | `>channel disable module general`

## ***WARNING!!!***
***If you do `>disable enable` you won't about to enable anything since you won't be able to use the `>enable` command***
