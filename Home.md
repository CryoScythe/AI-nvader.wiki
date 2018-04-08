# Memory Addresses
## Scoreboard
* Total score - 0022 (ignores first digit)
* Unit score - 0097 (ignores all other than ones)
* Life - 0029
## UFO 
* Direction - 010A(128:RTL)(129:LTR)
## Enemies
* 0340,0341,....,0356 used to represent the movement or change in last row n-1 enemies
* 0300,0301,....,0316 used to exist n-1 second last row
* 02C0,02C1,....,02D6 used to exist n-1 third last row
* 0280,0281,....,0296 used to exist n-1 fourth last row
* 0240,0241,....,0256 used to exist n-1 first row
* 0340 is the last enemy of first line