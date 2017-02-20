#Profiles
Profiles is one big module that keeps track of anything related to your account.

##Leaderboards
Leaderboards returns the top 10 global users based on selected command switches:<br> 

`>leaderboards` - returns top 10 global users sorted by the amount of Exp they have.<br>
`>leaderboards local` - returns top 10 users in your server sorted by the amount of Exp they have.<br>
`>leaderboards mekos` - returns top 10 global users sorted by the amount of Mekos they have.<br>
`>leaderboards commands` - returns top 10 global users sorted by the number of commands they have used.<br>

##Profile
Profile shows all information about your account.

`>profile` - shows your profile<br>
`>profile @Veld` - shows the mentioned person's profile<br>

##Money Commands
Commands that involve the use of Mekos.<br>

`>daily` - gives you a daily reward of 100 Mekos (23 hour cooldown).<br>
`>give @user <amount>` - gives mekos to another person. <br>
`>slots <amount>` - gamble mekos to get more mekos. See **Slot Win Values** for win payouts. <br>
###Slot Win Values:
2 cherry = 20% won <br>
3 cherry = 60% won <br>
2 tangerines = 60% won <br>
3 tangerines = 90% won <br>
2 pomegranate = 20% won <br>
3 pomegranate = 60% won <br>
2 strawberry =  40% won <br>
3 strawberry = 120% won <br>
3 pineapple = 200% won <br>
3 grapes = 300% won <br>
3 stars = 600% won <br>
Anything else: 0% won. You're just that bad.

#Events
##OnMessage
###Granting experience
Whenever a player messages, Miki grants experience based on a few factors. Time of the message. If the message is too swiftly sent after another, Miki won't grant any experience.

###Checking for achievements
If a player messages something that is in relation to a achievement, the bot will grant the player the achievement. for a list of achievements, check them here [achievements](https://github.com/velddev/miki/wiki/Achievements)