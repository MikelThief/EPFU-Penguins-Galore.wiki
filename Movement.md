#Movement

##General
For moving the penguins we have 6 functions called MovePengA, where A is NE, E, SE, SW, W, NW (NE = North East). With the functions the player/playing algorithm can move one penguin **x** hexagons. 

##Parameters
Movement functions have parameters ID, Spaces, NumOfRows, NumOfCols, FishArray[NumOfRows][NumOfCols], AllPengs, PengArray[AllPengs][3]. For creating a playing algorithm most important parameters are ID and Spaces. ID means the ID of the penguin we want to move and Spaces how many tiles we want to move. Example function call:

    MovePengSE(1, 1, NumberOfRows, NumberOfColumns, FishArray, AllPengs, PengArray);

##Current Features
1. The whole move is checked tile by tile before doing any moving.
2. Basic movement to 6 direction works.
3. After moving the initial tile is reverted to zero.

##Needed Features
1. Feedback for the player/playing algorithm if the isn't allowed.
2. Score keeping.