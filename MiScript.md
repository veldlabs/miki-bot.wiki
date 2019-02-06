> Info: MiScript is in closed beta for patrons only. if you are not a patron, please consider donating @ https://patreon.com/mikibot

Mi(ki)Script is Miki's custom command language, specifically written to make it easy to use custom commands. In this document we will show you a starter guide on how to get started with MiScript.

## Your first script
```lua
say "hello world"
```
As you might realize, this command simply makes Miki say "hello world". There's nothing else happening.

## Message variables
I understand that sometimes you would like some additional information in your discord chats. So the ability to add text from variables provided by Miki is there. 
```lua
say "Hello $[author]"
```
This would for example return
> Hello Veld