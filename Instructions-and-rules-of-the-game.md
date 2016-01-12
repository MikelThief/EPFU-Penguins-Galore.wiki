# **Introdution**

The main plot of the game consists of penguins which hunt for fishes. The whole game is played on hexagonal map. Every field represents an ice floe and on each floe penguin finds various number of fishes - from 1 to 3. In our implementation of the game, we can choose two players with infinite number of penguins for each.

#  **Rules**

The main objective of the game is to gain as much fishes (points) as possible. The total number of points for every player is calculated by toting up the score acquired by each of his penguins. 

**Moving the penguin**

There are no additional restrictions on penguins movement. Penguin is able to move through whole map in the following directions: NE, E, SE, SW, W, NW. Each player designs his own movement algorithm which can improve the process of gaining points.

**The map**

Player starts with map filled by fishes, then every penguin is placed on one of the ice floes (this can be done manually or by an algorithm, for more see section _**Instructions**_). After the movement of the penguin, an ice floe previously occupied by him dissappears and is not longer avalaible. The game ends for each penguin when he is unable to make a move. The whole game ends when any of the penguins cannot move.

# Instructions

After opening the game you can see the following menu:

![Main menu](http://i.imgur.com/DlzXbDr.png)

You can choose one of the following options:

**1 - Start the game**

**2 - Show instructions**

**3 - Exit game**

To use the main menu, press one of listed numbers on the keybord and press Enter.

## **Basic settings**

**Choosing an algorithm**

After pressing 1, you can see the instruction:

![Instruction](http://i.imgur.com/WV6W8Hg.png)

Then, the next menu appears:

![algorithm1](http://i.imgur.com/Ob7bws8.png)

Here you can choose the moving algorithm for the first player making the choice in the same way as in the first menu.

After choosing the first player's algorithm, you can do the same for the second player as well:

![algorithm2](http://i.imgur.com/fsxxRdL.png)

**Setting the board**

You can choose from two options of setting the game board:

![gameboard1](http://i.imgur.com/8DhQrop.png)

**Generating your own board**

After choosing 1, you have to enter the number of rows and columns (it determines how big will the board be):

![board](http://i.imgur.com/BxpUdK5.png)

In our example, we created board 10 (rows) x 10 (columns).

Next, we have to type the name of our board:

![board2](http://i.imgur.com/8yUcqe0.png)

In our example, we chose _board_.

**Reading the board**

When we want to load our board from the file, all we have to do is typing the name of the board in menu:

![board3](http://i.imgur.com/GJCDxbQ.png)

In our example, we loaded previously created board. 

Loading the board is a convenient option of resuming the game if we were not able to complete the round before exiting the application.

**Final settings**

After we chose an algorithm and size of a board, saved or loaded it, we still have one more setting to complete the process of personalizing our game. We have to decide how many penguins we want to give for every player:

![peng](http://i.imgur.com/8buGoFD.png) 

In our example, we assigned 2 penguins for two players which give us 4 penguins on board in total.

## **Starting the game**

After personalizing our game, the main board of the game appears on a screen regardless of chosen algorithm:

![board1](http://i.imgur.com/SSzr2O3.png)

### **Manual Overdrive**

**Placing the penguin**

In this mode we have to move our penguins manually. The first step is choosing the starting point for each penguin:

![peng1](http://i.imgur.com/ElDLite.png)

After the placement, we can see some changes on a board:

![board3](http://i.imgur.com/0rSoUpY.png)

Penguins are differentiated by colors - _**yellow**_ for **Player 1**, _**red**_ for **Player 2.**

Below the game board application shows the table; it represent scores for every player (already totted up) and coordinates of each penguin on a map in the following pattern: **[row, column]**.

**Moving the penguin**

Let's begin the game! The first thing we have to do is choosing our penguin, for example the 1-st:

![peng2](http://i.imgur.com/PkdqUdW.png)

Then, number of spaces and in which direction we want to move:

![peng3](http://i.imgur.com/IEv2aQn.png)

Here, we will move our penguin 2 spaces to the North.




