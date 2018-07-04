## Variables

### Player Information Matrix - [A]
Stores information about the players.

<details> 
  <summary>Show/Hide </summary>

| Player# (Matrix column #)  | 1  | 2  | 3  | 4  |
|---|---|---|---|---|
|  Current Space (1)| 1-40  |  1-40 |  1-40 | 1-40  |
|  Current Money (2)| 0, 1+  |  0, 1+ | 0, 1+  | 0, 1+  |
|  In Jail? (3)| 0, 1-3  |  0, 1-3 | 0, 1-3  | 0, 1-3  |

Number of columns in the matrix = How many people are playing

Current Space:
* 1 = Go
* 11 = Jail
* 21 = Free Parking
* 31 = Go To Jail (after landing here, space is changed to 10)
* *6 = Railroad

Current Money:
* -.5 = bankrupt
* 0+ = amount of money

In Jail:
* 0 = Not in jail (including Just Visiting)
* 1 = Has 1 roll remaining. Must pay or use GOOJF card if doubles are not rolled.
* 2 = Has 2 rolls remaining.
* 3 = Has 3 rolls remaining.
</details>

### Property Information Matrix - [B]
This stores the permanent (rent, cost, etc.) and temporary (owner, # of houses, etc) for all of the properties on the board.

<details> 
  <summary>Show/Hide </summary>
*Set/Improvement information: 
Standard prperties only. 
-1=unimproved, 0=part of full set, 1-4=# of houses, 5=hotel

| cost | rent | 1 house | 2 houses | 3 houses | 4 houses | hotel | Set/Improvement information*| owned (0 or player #, add .5 if mortgaged |
| ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ |
| 60 | 2 | 10 | 30 | 90 | 160 | 250 | -1 to 5 | 0, 1-4.5 |
| 60 | 4 | 20 | 60 | 180 | 320 | 450 | -1 to 5 | 0, 1-4.5 |
| 200 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0, 1-4.5 |
| 100 | 6 | 30 | 90 | 270 | 400 | 550 | -1 to 5 | 0, 1-4.5 |
| 100 | 6 | 30 | 90 | 270 | 400 | 550 | -1 to 5 | 0, 1-4.5 |
| 120 | 8 | 40 | 100 | 300 | 450 | 600 | -1 to 5 | 0, 1-4.5 |
| 140 | 10 | 50 | 150 | 450 | 625 | 750 | -1 to 5 | 0, 1-4.5 |
| 150 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0, 1-4.5 |
| 140 | 10 | 50 | 150 | 450 | 625 | 750 | -1 to 5 | 0, 1-4.5 |
| 160 | 12 | 60 | 180 | 500 | 700 | 900 | -1 to 5 | 0, 1-4.5 |
| 200 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0, 1-4.5 |
| 180 | 14 | 70 | 200 | 550 | 750 | 950 | -1 to 5 | 0, 1-4.5 |
| 180 | 14 | 70 | 200 | 550 | 750 | 950 | -1 to 5 | 0, 1-4.5 |
| 200 | 16 | 80 | 220 | 600 | 800 | 1000 | -1 to 5 | 0, 1-4.5 |
| 220 | 18 | 90 | 250 | 700 | 875 | 1050 | -1 to 5 | 0, 1-4.5 |
| 220 | 18 | 90 | 250 | 700 | 875 | 1050 | -1 to 5 | 0, 1-4.5 |
| 240 | 20 | 100 | 300 | 750 | 925 | 1100 | -1 to 5 | 0, 1-4.5 |
| 200 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0, 1-4.5 |
| 260 | 22 | 110 | 330 | 800 | 975 | 1150 | -1 to 5 | 0, 1-4.5 |
| 260 | 22 | 110 | 330 | 800 | 975 | 1150 | -1 to 5 | 0, 1-4.5 |
| 150 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0, 1-4.5 |
| 280 | 24 | 120 | 360 | 850 | 1025 | 1200 | -1 to 5 | 0, 1-4.5 |
| 300 | 26 | 130 | 390 | 900 | 1100 | 1275 | -1 to 5 | 0, 1-4.5 |
| 300 | 26 | 130 | 390 | 900 | 1100 | 1275 | -1 to 5 | 0, 1-4.5 |
| 320 | 28 | 150 | 450 | 1000 | 1200 | 1400 | -1 to 5 | 0, 1-4.5 |
| 200 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0, 1-4.5 |
| 350 | 35 | 175 | 500 | 1100 | 1300 | 1500 | -1 to 5 | 0, 1-4.5 |
| 400 | 50 | 200 | 500 | 1400 | 1700 | 2000 | -1 to 5 | 0, 1-4.5 |

</details>

### Real Variables
For holding values that stand alone and do not make sense to be grouped together. These may end up having multiple parts (through decimals or complex numbers) to store more data if needed.

<details> 
  <summary>Show/Hide </summary>

|Variable|Meaning|Type|Set|Changed|Function|
|---|---|---|---|---|---|
|A|Amount gained or lost from a card|Real|MNTURN if a card is drawn |When a card is drawn|Store value of chance/community chest draw (temporarily, until actual cards are coded)|
|B|Buildings Left|Complex (a+b_i_)|MNNEW|Whenever a house/hotel is built or sold|Real part stores number of Houses remaining, Imaginary part stores number of Hotels remaining.|
|C|Die #|Real|MNMOVE|Every Roll|Store Die Value|
|D|Die #|Real|MNMOVE|Every Roll|Store Die Value|
|E|Even building indicator|Boolean (0/1)|MNMANAG|Evaluating if houses can be bought or sold|False if house purchase/sale is legal, true if it would result in 1 property of a set having 2 more or fewer houses than another|
|I|Iterator|Real|Loops|Loops|Iterating|
|J|Iterator|Real|Loops|Loops|Iterating, iterating another value while I is being used|
|H|House cost|Real|MNMANAG|MNMANAG|Storng house cost|
|L|Line|Real|MNINFO|MNINFO|Ensure not more than 7 lines displayed at once|
|M|Row of [B] corresponding to player space S|Real|Beginning of MNTURN|Each time MNTURN Runs|Convert the space the player is on (1-40) to it's corresponding row in Matrix [B] (1-28). 0 if there is no corresponding row (they did not land on a property|
|N|Number of players|Real|MNNEW|Never|Set dimensions of [A], know when to loop back to first player|
|O|Owner of Property Landed On|Real|MNTURN|MNTURN if a property is landed on|Store owner of property|
|P|Current player|Real|MNNEW|Every Turn at end of MNTURN|Track current player|
|R|Rolls|Real|MNNEW|+1 every doubles roll, reset at beginning of MNTURN|Track how many doubles are rolled|
|S|Space|Real|Beginning of AMNTURN|Each Roll|Shorten notation for current space|
|T|Number of RRs|Real|MNTURN, AMNINFO|+1 for every RR owned by the same person|Figure out how much rent to charge for a RR|
|V|Property info to View|Real|Input in MNVIEW, MNMANAG|Input in MNVIEW, MNMANAG|Track which property is selected|
|W|Player info to View|Real|Input in MNVIEW, MNMANAG|Input in MNVIEW, MNMANAG|Track which player is selected|
|Z|If game can be continued|Boolean (0/1)|Input in AMNVIEW|Input in MNVIEW|Track how many doubles are rolled|
|Ans|Last evaluated expression|Varies|All the time|All the time|Indicator for Gotos under Ifs (not If:Thens) to avoid memory leaks|
</details>

### Lists:

Used for small groups of related values or for iterating through things.

<details> 
  <summary>Show/Hide </summary>

* ⸤CHANCE and ⸤CHEST will store values (-100, 45, etc) that correspond to money changes from chance cards. Additionally, values such as 1, 2, or 3 will be used to indicate special cards (go to a space, pay per house or to another player, etc.) The lists are cycled through using `augment(deltaList(cumSum(L1)),{⸤LIST(1->⸤LIST`, which deletes the first element of a list, everything up, and puts the first element on the end, just like drawing a card and placing it on the bottom of the deck.

* ⸤Board contains the rows of Matrix [B] that correspond to each space on the board if there is one

* L1 is a temporary list used to check if all members of a set are owned by the same person. It stores 2-3 values that correspond to rows in matrix [B].
</details>

### Strings

Used for Word-Related Information

<details> 
  <summary>Show/Hide </summary>
* Str1 stores the names of the properties on the board. These will eventually be changed to avoid any copyright infringement. Each space has 16 characters (the width of a monochrome home screen). The string is sliced using the sub() command.

    GO              MEDITERRANEAN AVCOMMUNITY CHEST BALTIC AV       INCOME TAX      READING RR      ORIENTAL AV     CHANCE          VERMONT AV      CONNECTICUT AV  JAIL            ST CHARLES PLACEELECTRIC COMPANYSTATES AV       VIRGINIA AV     PENNSYLVANIA RR ST JAMES PLACE  COMMUNITY CHEST TENNESSEE AV    NEW YORK AV     FREE PARKING    KENTUCKY AV     CHANCE          INDIANA AV      ILLINOIS AV     B AND O RR      ATLANTIC AV     VENTNOR AV      WATER WORKS     MARVIN GARDENS  GO TO JAIL      PACIFIC AV      N. CAROLINA AV  COMMUNITY CHEST PENNSYLVANIA AV SHORT LINE RR   CHANCE          PARK PLACE      LUXURY TAX      BOARDWALK     

* Str2 is what players input when searching for a property in AMNINFO

* Str3 contains the names of the players. Each name is limited to 9 characters, and the characters not occupied by the name are spaces.

* Str4 is a temporary string used when players input their names and when a players name is searched for in AMNINFO
</details>