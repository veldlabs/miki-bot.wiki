#Profiles
Profiles is one big module that keeps track of anything related to your account.

##Leaderboards
Leaderboards returns the top 10 users with the highest level.<br> 

`>leaderboards` - returns top 10 global users<br>
`>leaderboards mekos` - returns top 10 global users for the amount of Mekos they have.<br>
`>leaderboards commands` - returns top 10 global users for the number of commands they use.<br>

##Profile
Profile shows all information about your account.

`>profile` - shows your profile<br>
`>profile @Veld` - shows the mentioned person's profile<br>

##Money Commands
Commands that involve the use of ~~drugs~~ Mekos.<br>

`>daily` - gives you a daily reward of 100 Mekos (24 hour cooldown).<br>
`>give @user 100` - gives mekos to another person.

#Events
##OnMessage
###Granting experience
Whenever a player messages, Miki grants experience based on a few factors. Time of the message. If the message is too swiftly sent after another, Miki won't grant any experience.

###Checking for achievements
If a player messages something that is in relation to a achievement, the bot will grant the player the achievement. for a list of achievements, check them here [achievements](https://github.com/velddev/miki/wiki/Achievements)