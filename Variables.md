## Variables

### Player Information Matrix - [A]
Stores information about the players.

<details> 
  <summary>Show/Hide </summary>

| Player# (Matrix column #)  | 1  | 2  | 3  | 4  |
|---|---|---|---|---|
|  Current Space (1)| 0-39  |  0-39 |  0-39 | 0-39  |
|  Current Money (2)| 0, 1+  |  0, 1+ | 0, 1+  | 0, 1+  |
|  In Jail? (3)| 0, 1-3  |  0, 1-3 | 0, 1-3  | 0, 1-3  |

The number of columns in the matrix denotes how many people are playing.

Current Space:
* 1 = Go
* 11 = Jail
* 21 = Free Parking
* 31 = Go To Jail (after landing here, space is changed to 10)
* *6 = Railroad

Current Money:
* 0 = bankrupt or not playing
* 1+ = amount of money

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

* For standard properties: houses - 0-5 (5=hotel) (0.5 = full set owned but unmimproved)

* For railroads: Total # RRs owned by same player (0=unowned)

* For utilities: Total # Utilities owned by same player

|  Space # | Space Type 1=standard property, 2=railroad, 3=utiliy | cost | rent | 1 house | 2 houses | 3 houses | 4 houses | hotel | Set/Improvement information* | owned (0 or player #, add .5 if mortgaged) |
|  ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ |
|  2 | 1 | 60 | 2 | 10 | 30 | 90 | 160 | 250 | 0-5 | 0, 1-4.5 |
|  4 | 1 | 60 | 4 | 20 | 60 | 180 | 320 | 450 | 0-5 | 0, 1-4.5 |
|  6 | 2 | 200 | 0 | 0 | 0 | 0 | 0 | 0 | 0, 1-4 | 0, 1-4.5 |
|  7 | 1 | 100 | 6 | 30 | 90 | 270 | 400 | 550 | 0-5 | 0, 1-4.5 |
|  9 | 1 | 100 | 6 | 30 | 90 | 270 | 400 | 550 | 0-5 | 0, 1-4.5 |
|  10 | 1 | 120 | 8 | 40 | 100 | 300 | 450 | 600 | 0-5 | 0, 1-4.5 |
|  12 | 1 | 140 | 10 | 50 | 150 | 450 | 625 | 750 | 0-5 | 0, 1-4.5 |
|  13 | 3 | 150 | 0 | 0 | 0 | 0 | 0 | 0 | 0, 1-2 | 0, 1-4.5 |
|  14 | 1 | 140 | 10 | 50 | 150 | 450 | 625 | 750 | 0-5 | 0, 1-4.5 |
|  15 | 1 | 160 | 12 | 60 | 180 | 500 | 700 | 900 | 0-5 | 0, 1-4.5 |
|  16 | 2 | 200 | 0 | 0 | 0 | 0 | 0 | 0 | 0, 1-4 | 0, 1-4.5 |
|  17 | 1 | 180 | 14 | 70 | 200 | 550 | 750 | 950 | 0-5 | 0, 1-4.5 |
|  19 | 1 | 180 | 14 | 70 | 200 | 550 | 750 | 950 | 0-5 | 0, 1-4.5 |
|  20 | 1 | 200 | 16 | 80 | 220 | 600 | 800 | 1000 | 0-5 | 0, 1-4.5 |
|  22 | 1 | 220 | 18 | 90 | 250 | 700 | 875 | 1050 | 0-5 | 0, 1-4.5 |
|  24 | 1 | 220 | 20 | 100 | 300 | 750 | 925 | 1100 | 0-5 | 0, 1-4.5 |
|  25 | 1 | 240 | 22 | 110 | 330 | 800 | 975 | 1150 | 0-5 | 0, 1-4.5 |
|  26 | 2 | 200 | 0 | 0 | 0 | 0 | 0 | 0 | 0, 1-4 | 0, 1-4.5 |
|  27 | 1 | 260 | 22 | 110 | 330 | 800 | 975 | 1150 | 0-5 | 0, 1-4.5 |
|  28 | 1 | 260 | 22 | 110 | 330 | 800 | 975 | 1150 | 0-5 | 0, 1-4.5 |
|  29 | 3 | 150 | 0 | 0 | 0 | 0 | 0 | 0 | 0, 1-2 | 0, 1-4.5 |
|  30 | 1 | 280 | 24 | 120 | 360 | 850 | 1025 | 1200 | 0-5 | 0, 1-4.5 |
|  32 | 1 | 300 | 26 | 130 | 390 | 900 | 1100 | 1275 | 0-5 | 0, 1-4.5 |
|  33 | 1 | 300 | 26 | 130 | 390 | 900 | 1100 | 1275 | 0-5 | 0, 1-4.5 |
|  35 | 1 | 320 | 28 | 150 | 450 | 1000 | 1200 | 1400 | 0-5 | 0, 1-4.5 |
|  36 | 2 | 200 | 0 | 0 | 0 | 0 | 0 | 0 | 0, 1-4 | 0, 1-4.5 |
|  38 | 1 | 350 | 35 | 175 | 500 | 1100 | 1300 | 1500 | 0-5 | 0, 1-4.5 |
|  40 | 1 | 400 | 50 | 200 | 500 | 1400 | 1700 | 2000 | 0-5 | 0, 1-4.5 |

</details>

### Real Variables
For holding values that stand alone and do not make sense to be grouped together. These may end up having multiple parts (through decimals or complex numbers) to store more data if needed.

<details> 
  <summary>Show/Hide </summary>

|Variable|Meaning|Type|Set|Changed|Function|
|---|---|---|---|---|---|
|C|Die #|Real|AMNMOVE|Every Roll|Store Die Value|
|D|Die #|Real|AMNMOVE|Every Roll|Store Die Value|
|I|Iterator|Real|For() loops|During For() Loops|Iterating |
|K|Last pressed key|Real|||Storing getKey|
|N|Number of players|Real|AMNNEW|Never|Set dimensions of [A], know when to loop back to first player|
|P|Current player|Real|AMNNEW|Every Turn at end of AMNTURN|Track current player|
|R|Rolls|Real|AMNNEW|+1 every doubles roll, reset at begining of AMNTURN|Track how many doubles are rolled|
</details>

### Lists:

Used for small groups of related values or for iterating through things.

<details> 
  <summary>Show/Hide </summary>

* ⸤CHANCE and ⸤CHEST will store values (-100, 45, etc) that correspond to money changes from chance cards. Additionally, values such as 1, 2, or 3 will be used to indicate special cards (go to a space, pay per house or to another player, etc.) The lists are cycled through using `augment(deltaList(cumSum(L1)),{⸤LIST(1->⸤LIST`, which deletes the first element of a list, everything up, and puts the first element on the end, just like drawing a card and placing it on the bottom of the deck.
</details>