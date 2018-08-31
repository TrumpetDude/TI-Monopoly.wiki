## Programs
At some point, I would like to bundle all of these programs together into an app (memory permitting). Until the project is finished, they will remain separate programs. If memory becomes too big of an issue, I will use an assembly hexcode to archive some programs when they are not being used.

### Naming Convention
1. MN     - indicates that this is part of the Monopoly group of programs
2. [NAME] - a short indicator of what the program does

### Programs List
* MNBUY   - used when purchasing a property
* MNINFO  - where information about players and properties can be viewed
* MNMENU  - the main menu of the program
* MNNEW   - creates a new game
* MNMOVE  - rolls the dice and moves the player
* MNPAY   - checks for overspending/bankruptcy
* MNTURN  - function varies depending on what space is landed on
* MNAUCT  - auctions properties
* MNMANAG - where players manage their properties (buy/sell houses, mortgage)
* MNTRADE - allows people to trade properties

### Program Functions:
This is missing a couple of programs. I'll catch up with it at some point soon.

MNMENU (starting program):
* label 0: menu
* label 1: directs to AMNNEW
* label 2: quits the program
* more menu options will be added later

MNNEW:
* Set/Improvement and Ownership information (last 2 columns) of Property Info Matrix
Cuts off the last two columns, then puts them back (now filled with 0s)
* asks how many players and makes sure it is an integer greater than 1
* resets Player Info Matrix (deletes, sets according to size, gives each player $1500
* resets all other variables
* clears the home and graph screen
* directs to AMNMOVE

MNMOVE:
This is the engine for the game.
See AMNMOVE Program Flow.jpeg for a flowchart and sequence of the code. (outdated, but pretty close)
* rolls the dice
* notes if they rolled doubles (sends to jail if 3 in a row, rolls again otherwise)
* checks if the player is in jail and acts accordingly if they are
* Moves the player, checks if player passes go
* Directs to AMNTURN
* Once the turn is finished, changes turn (or there were no doubles) and restarts

MNTURN:
* checks what program directed to it, skips the next three steps unless coming from AMNMOVE
* checks if a special space (not a property) was landed on and acts accordingly (more details later)
* The player pays rent on the property, buys it, or does nothing, depending on who owns it and what they want to do.
* If it is unowned and the player passes, directs to AMNAUCT
* gives the option to end turn, manage their properties (directs to AMNMANAG), or trade properties (directs to AMNTRADE)
* if doubles were rolled, directs back to AMNMOVE

MNMANAG:
* For now, simply says unavailable and directs back to AMNTURN

MNTRADE:
* For now, simply says unavailable and directs back to AMNTURN

MNCHANCE/MNCHEST:
* Checks which card is at the top of the stack and carries out that card/s action
* Moves that card to the bottom