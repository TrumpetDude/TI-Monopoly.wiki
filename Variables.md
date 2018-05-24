## Variables

### Player Information Matrix - [A]


| Player# (Matrix column #)  | 1  | 2  | 3  | 4  |
|---|---|---|---|---|
|  Current Space (2)| 0-39  |  0-39 |  0-39 | 0-39  |
|  Current Money (3)| 0, 1+  |  0, 1+ | 0, 1+  | 0, 1+  |
|  In Jail? (4)| 0, 1-3  |  0, 1-3 | 0, 1-3  | 0, 1-3  |

The number of columns in the matrix denotes how many people are playing.

Current Space:
* 0 = Go
* 10 = Jail
* 20 = Free Parking
* 30 = Go To Jail (after landing here, space is changed to 10)
* *5 = Railroad

Current Money:
* 0 = bankrupt or not playing
* 1+ = amount of money

In Jail:
* 0 = Not in jail (including Just Visiting)
* 1 = Has 1 roll remaining. Must pay or use GOOJF card if doubles are not rolled.
* 2 = Has 2 rolls remaining.
* 3 = Has 3 rolls remaining.

### Property Information Matrix - [B]
This stores the permanent (rent, cost, etc.) and temporary (owner, # of houses, etc) for all of the spaces on the board.

<details> 
  <summary>Show/Hide </summary>
    *1=standard property
2=railroad
3=utility
4=chance
5=community chest
6=other (corners, taxes)

**For standard properties<sup>1</sup>: 1 if whole set is owned, 0 otherwise, -1 in second space if only 2 in group

For railroads<sup>2</sup>: Total # of railroads owned by the player that owns that RR

For utilities<sup>3</sup>: 1 if other utility is owned by the same player, 0 if otherwise

|  Space # / Row # (not in matrix on calc to save memory) | Space Type* | Cost<sup>1,2,3</sup> | Rent<sup>1</sup> | With 1 House<sup>1</sup> | 2 Houses<sup>1</sup> | 3 houses<sup>1</sup> | 4 Houses<sup>1</sup> | Hotel (5 houses)<sup>1</sup> | # Houses on property<sup>1</sup> | Owned (0 or player#)<sup>1,2,3</sup> | Mortgaged? | Other in group<sup>1,2,3</sup> | Other in group<sup>1,2</sup> | Other in group<sup>2</sup> | Same player owwning info** |  
|  ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ |
|  1 | 6 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  2 | 1 | 60 | 2 | 10 | 30 | 90 | 160 | 250 | 0-5 | 0/1 | 0/1 |  |  |  | 0/1 |
|  3 | 5 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  4 | 1 | 60 | 4 | 20 | 60 | 180 | 320 | 450 | 0-5 | 0/1 | 0/1 |  |  |  | 0/1 |
|  5 | 6 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  6 | 2 | 200 |  |  |  |  |  |  |  | 0/1 | 0/1 | 16 | 26 | 36 | 0, 1-4 |
|  7 | 1 | 100 | 6 | 30 | 90 | 270 | 400 | 550 | 0-5 | 0/1 | 0/1 |  |  |  | 0/1 |
|  8 | 4 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  9 | 1 | 100 | 6 | 30 | 90 | 270 | 400 | 550 | 0-5 | 0/1 | 0/1 |  |  |  | 0/1 |
|  10 | 1 | 120 | 8 | 40 | 100 | 300 | 450 | 600 | 0-5 | 0/1 | 0/1 |  |  |  | 0/1 |
|  11 | 6 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  12 | 1 | 140 | 10 | 50 | 150 | 450 | 625 | 750 | 0-5 | 0/1 | 0/1 |  |  |  | 0/1 |
|  13 | 3 |  |  |  |  |  |  |  |  |  | 0/1 | 29 |  |  | 0/1 |
|  14 | 1 | 140 | 10 | 50 | 150 | 450 | 625 | 750 | 0-5 | 0/1 | 0/1 |  |  |  | 0/1 |
|  15 | 1 | 160 | 12 | 60 | 180 | 500 | 700 | 900 | 0-5 | 0/1 | 0/1 |  |  |  | 0/1 |
|  16 | 2 | 200 |  |  |  |  |  |  |  | 0/1 | 0/1 | 6 | 26 | 36 | 0, 1-4 |
|  17 | 1 | 180 | 14 | 70 | 200 | 550 | 750 | 950 | 0-5 | 0/1 | 0/1 |  |  |  | 0/1 |
|  18 | 5 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  19 | 1 | 180 | 14 | 70 | 200 | 550 | 750 | 950 | 0-5 | 0/1 | 0/1 |  |  |  | 0/1 |
|  20 | 1 | 200 | 16 | 80 | 220 | 600 | 800 | 1000 | 0-5 | 0/1 | 0/1 |  |  |  | 0/1 |
|  21 | 6 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  22 | 1 | 220 | 18 | 90 | 250 | 700 | 875 | 1050 | 0-5 | 0/1 | 0/1 |  |  |  | 0/1 |
|  23 | 4 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  24 | 1 | 220 | 20 | 100 | 300 | 750 | 925 | 1100 | 0-5 | 0/1 | 0/1 |  |  |  | 0/1 |
|  25 | 1 | 240 | 22 | 110 | 330 | 800 | 975 | 1150 | 0-5 | 0/1 | 0/1 |  |  |  | 0/1 |
|  26 | 2 | 200 |  |  |  |  |  |  |  | 0/1 | 0/1 | 6 | 16 | 36 | 0, 1-4 |
|  27 | 1 | 260 | 22 | 110 | 330 | 800 | 975 | 1150 | 0-5 | 0/1 | 0/1 |  |  |  | 0/1 |
|  28 | 1 | 260 | 22 | 110 | 330 | 800 | 975 | 1150 | 0-5 | 0/1 | 0/1 |  |  |  | 0/1 |
|  29 | 3 | 150 |  |  |  |  |  |  |  | 0/1 | 0/1 | 13 |  |  | 0/1 |
|  30 | 1 | 280 | 24 | 120 | 360 | 850 | 1025 | 1200 | 0-5 | 0/1 | 0/1 |  |  |  | 0/1 |
|  31 | 6 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  32 | 1 | 300 | 26 | 130 | 390 | 900 | 1100 | 1275 | 0-5 | 0/1 | 0/1 |  |  |  | 0/1 |
|  33 | 1 | 300 | 26 | 130 | 390 | 900 | 1100 | 1275 | 0-5 | 0/1 | 0/1 |  |  |  | 0/1 |
|  34 | 5 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  35 | 1 | 320 | 28 | 150 | 450 | 1000 | 1200 | 1400 | 0-5 | 0/1 | 0/1 |  |  |  | 0/1 |
|  36 | 2 | 200 |  |  |  |  |  |  |  | 0/1 | 0/1 | 6 | 16 | 26 | 0, 1-4 |
|  37 | 4 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  38 | 1 | 350 | 35 | 175 | 500 | 1100 | 1300 | 1500 | 0-5 | 0/1 | 0/1 |  |  |  | 0/1 |
|  39 | 6 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  40 | 1 | 400 | 50 | 200 | 500 | 1400 | 1700 | 2000 | 0-5 | 0/1 | 0/1 |  |  |  | 0/1 |

Blank Spaces will contain -1 in the matrix on the calculator because it does not allow empty cells.

</details>


### Real Variables
* A
* B
* C
* D
* E
* F
* G
* H
* I
* J
* K
* L
* M
* N
* O
* P
* Q
* R
* S
* T - Current Turn
* U
* V
* W
* X
* Y
* Z

### Lists:
⸤CHANCE and ⸤CHEST will store values (-100, 45, etc) that correspond to money changes from chance cards. Additionally, values such as 1, 2, or 3 will be used to indicate special cards (go to a space, pay per house or to another player, etc.) The lists are cycled through using `augment(deltaList(cumSum(L1)),{⸤LIST(1->⸤LIST`, which deletes the first element of a list, everything up, and puts the first element on the end, just like drawing a card and placing it on the bottom of the deck.