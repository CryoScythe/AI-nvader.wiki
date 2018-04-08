# Memory Addresses
## Scoreboard
* Total score - 0022 (ignores first digit)
* Unit score - 0097 (ignores all other than ones)
* Life - 0029
## UFO 
* Direction - 010A(128:RTL)(129:LTR)
## Enemies
### Forward
* 0242,0243,....,0256 first row
* 0282,0283,....,0296 second row
* 02C2,02C3,....,02D6 third row
* 0302,0303,....,0316 fourth row
* 0342,0343,....,0356 fifth row
* xxx0,xxx1 is the last enemy of (x-1)th line
### Reverse
* 0262,0261....,0276 first row
* 02A2,02A3,....,02B6 second row
* 02E2,02E3,....,02F6 third row
* 0322,0323,....,0336 fourth row
* 0362,0363,....,0376 fifth row
* xxx0,xxx1 is the last enemy of (x-1)th line