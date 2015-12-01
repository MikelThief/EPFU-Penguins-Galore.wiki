#Useful functions

##General
This section involves useful functions that can be used during the development of the framework and in player algorithms.

##Checking functions
###CheckPeng()
CheckPeng() checks if the hexagon in the given coordinates is free. Return 1 if it's free and 0 if there's already a penguin in given coordinates. It requires 4 parameters: Row, Col, AllPengs and PengArray. In short Row and Col represent the x,y coordinates of the hexagon we want to check. Used in PosPeng(), PosPeng2(), CheckTile(). Example function call:

    CheckPeng(Row, Col, AllPengs, PengArray);

###CheckBoard()
CheckBoard() returns the number of fishes in given coordinates. Like CheckPeng() it requires 4 parameters: Row, Col, NumOfCols and FishArray[][NumOfCols]. Used in CheckTile(). Example function call:

    CheckBoard(Row, Col, NumOfCols, FishArray);

###CheckTile()
CheckTile() returns 1 if it's possible to use the tile/hexagon and 0 if it's not. Uses CheckBoard() to check that the number of fishes isn't 0 and CheckPeng() to see if it's already occupied. Requires 6 parameters. Used in CheckMove(). Example function call:

    CheckTile(Row, Col, NumOfCols, FishArray, AllPengs, PengArray);

###CheckMove()
CheckMove() checks one move in given direction hex by hex to see if it's possible (return 1) or not (return 0). Directions are from 1 to 6 (NE-NW clockwise). Uses CheckTile() for the hex by hex checking. Takes 9 parameters. Used in MovePeng() functions. Example function call:

     CheckMove(idRow, 6, Spaces, Row, Col, NumOfCols, FishArray, AllPengs, PengArray)