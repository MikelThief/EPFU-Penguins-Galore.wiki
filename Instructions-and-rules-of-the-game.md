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

### **Starting the game**

After pressing 1, you can see the instruction:

![Instruction](http://i.imgur.com/WV6W8Hg.png)

Then, the next menu appears:

![algorithm1](http://i.imgur.com/Ob7bws8.png)

Here you can choose the moving algorithm for the first player making the choice in the same way as in the first menu.

After choosing the first player's algorithm, you can do the same for the second player as well:

![algorithm2](http://i.imgur.com/fsxxRdL.png)