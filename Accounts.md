# Profiles
Profiles is one big module that keeps track of anything related to your account.

## Leaderboards
Leaderboards returns the top 12 global users based on selected command switches:<br> 

`>leaderboards <page number>` - returns top global users sorted by the amount of Exp they have.<br>
`>leaderboards local <page number>` - returns top users in your server sorted by the amount of Exp they have.<br>
`>leaderboards mekos <page number>` - returns top global users sorted by the amount of Mekos they have.<br>
`>leaderboards commands <page number>` - returns top global users sorted by the number of commands they have used.<br>
`>leaderboards rep <page number>` - returns top global users sorted by the number of rep they have.

## Profile
Profile shows all information about your account:<br>

`>profile` - shows your profile<br>
`>profile <@user>` - shows the mentioned person's profile<br>

## Marriage Commands
Marriage-related commands:<br>

`>marry <@user>` - Propose to someone. <br>
`>declinemarriage <@user>` - Declines the person's proposal. :^( <br>
`>acceptmarriage <@user>` - Accepts the person's proposal. :^)   <br>
`>showproposals` - Shows who you proposed to and who you're getting proposed by. <br>
`>divorce <@user>` - Divorces the person you're married to. If the person left the server and is no longer mention-able, you can do `>divorce <name of the user shown on your profile>`

## Database Commands
Database-related command:<br>

`>syncname` - If your username isn't the same as the one in the database, do this. <br>
`>syncavatar` - If your avatar isn't the same as the one in the database, do this.

## Money Commands
Commands that involve the use of Mekos:<br>

`>daily` - gives you a daily reward of 100 Mekos (23 hour cooldown).<br>
`>give @user <amount>` - gives mekos to another person. <br>
`>mekos` or `>bal` - checks your balance. <br>
`>mekos @user` or `>bal @user` - check another person's balance.

## Other Commands
Commands that aren't in any category but it is in the `Accounts` module:<br>

`>rep <@user>` - Give someone reputation points. You can give 3 reputation points per day, and they reset at 12AM in GMT (UK Time).
`>setrolelevel <level> <role name>` - This means that at a certain level (locally in the server), you will get that role. Only works when Miki has **Manage Roles** permission and you have **Manage Server** permission.

# Events
## OnMessage
### Granting experience
Whenever a player messages, Miki grants experience based on a few factors including time of the message. If the message is too swiftly sent after another, Miki won't grant any experience.

### Checking for achievements
If a player messages something that is in relation to an achievement, the bot will grant the player the achievement. For the list of achievements, check them here [achievements](https://github.com/velddev/miki/wiki/Achievements)