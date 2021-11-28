# Table of contents:
1. <a href="#welcome">Welcome</a>
1. <a href="#gamemodes">Game modes</a>
   1. <a href="#solo">Singleplayer</a>
   1. <a href="#duel">1v1 Duel</a>
   1. <a href="#bot">Player vs Bot</a>
1. <a href="#accounts">Accounts and Leaderboard</a>
1. <a href="#ranks">Ranking system</a>
# Welcome to the 13TRIS wiki!<a id="welcome">
We are five computer science students at the Baden Württemberg Cooperative State University Karlsruhe. In the third semester, we attend a lecture called „Software Engineering“ where we are encouraged to build our own projects in small teams. 
We decided to build 13TRIS, which is quite similar to a very famous block game (you can probably guess which one ;-) ), but with a twist. That twist is, that every 13th block does something special. What exactly happens is not exactly clear to us at this point, but we will add what exactly happens once we settled for something. We still are in the very early stages of development, so this Wiki is getting extended while we are developing.<br> **Attention: All pictures on this wiki at this point of time are pictures of mockups, not the actual website! Also, please note that the domain 13tris.com is currently neither owned by nor associated to us in any way!**<br>
If you have any questions, you can either write an issue here on github or write a comment on our [blog](http://13tris.dkoeck.de) (sorry for not using https, we currently can't use that on subdomains. We will try to solve that.)
# Game modes <a id="gamemodes">
At this point, we've got three gamemodes:
## Singleplayer <a id="solo">
The classic gamemode. You play to remove lines of blocks and reach the highest score.
Here's a UI Mockup:<br><br>
![a mockup picture of the singleplayer game mode](https://github.com/13TRIS/13TRIS/blob/main/docs/design/solo-game-mode.svg)

## Duel (1v1 with two players) <a id="duel">
If you want a little more competetive feeling (or just wanna have fun with a friend), this is the mode for you. While playing the game, you can see the board of your friend at the side and can win, if you reach a higher score.
For this, we too got a mockup:<br><br>
![a mockup picture of the 1v1 gamemode](https://github.com/13TRIS/13TRIS/blob/main/docs/design/game-mode-1v1.svg)

## Player vs Bot <a id="bot">
This game mode is the exact same as the duel, only that your opponent is a bot, not another person. this may be cool if you like to play at odd times where all your friends are asleep, play all the time, have no friends (which probably is caused by the fact that you use your time playing some random block game you got from a random github repo, just a hint 😉 ) or just wanna play with a bit of pressure without embarassing yourself in front of your friends, you can use this mode.

# Accounts and Leaderboard <a id="accounts">
Oh, so playing against your friends one on one is not enough pressure for you? Either you should listen to that song from the band Queen, or you should try to reach the top of the leaderboard. When registered (which currently is required for playing), your score will get saved on the server and appear in the leaderboard on the home page, where everyone can gaze at your incredible score (or laugh at it, depending on your skill). You can see the leaderboard here:<br><br>
![mockup of the home page](https://github.com/13TRIS/13TRIS/blob/main/docs/design/home.svg)
# Ranking system <a id="ranks">
As of right now, you get one point for each line cleared. This will get improved and then updated here.