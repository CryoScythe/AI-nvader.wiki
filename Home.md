# Memory Addresses
## Scoreboard
* Total score - 0022 (ignores first digit)
* Unit score - 0097 (ignores all other than ones)
* Life - 0029
## UFO 
* Direction - 010A(128:RTL)(129:LTR)
## Enemies
* 0342,0344,....,0354 used to represent the movement or change in last row n-1 enemies
* 0300,0302,....,0314 used to exist n-1 second last row
* 02C0,02C2,....,02D4 used to exist n-1 third last row
* 0280,0282,....,0294 used to exist n-1 fourth last row
* 0240,0242,....,0254 used to exist n-1 first row
* 0340 is the last enemy of first line