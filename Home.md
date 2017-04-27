# Welcome to the BattleShip 2017 wiki!

## **Team and Title Details**

**Title:** _BattleShips Game_

**Team Members:**
>1. Aerisha Sabeen Liew Abdullah (100075464)
>2. Wong Siong Hau (4310179)
>3. Boon Kien Peng (100069632)

## Overview of the gameplay

> BattleShip is primarily a guessing game, with each player trying to figure out the location of other's warships and shoot them dwon. The original battleship game was played with paper and pencil, invented by Clifford Von Wickler before World War I. Now, this game is also played as a board game, a video game, a computer game and an online game.

## Game screens and flow
Game Screens:
![](https://github.com/aerisha/BattleShip2017/blob/master/battleshipss1.PNG)
Initial screen of the game

![](https://github.com/aerisha/BattleShip2017/blob/master/battleshipss2.PNG)
In game screen

Game flow:

![](https://github.com/aerisha/BattleShip2017/blob/master/gameFlow.PNG)

## User Interface
The Battleship is a grid-based game. Which means that the base interface of the game are built in grid form. The grids have dimension of 10 square grids x 10 square grids with X and Y axis labelled with letters and numbers respectively. There are 2 main grids:
1. For player to arrange ships and record shots by their opponent.
2. For player to record their own shots.
Player interactions in the game rely heavily on the grids. These grids acts the same way as coordinates do in allowing players to set and move to their desired position. 
![](https://github.com/aerisha/BattleShip2017/blob/master/Battleships_Paper_Game.png)

The image shows a paper-based version of the game. The letters and nummbers on the sides of the grids are used as coordinates for player interactions. For instance, to move to D row column 7, the input request from the player would be D7.

## Gameplay
![](https://github.com/aerisha/BattleShip2017/blob/a9c577704b99ccd4c8e02a1bee53a54c702f5145/gameplay.jpg)

Game Play:

1. The basic Battleship rules and instructions for playing the game are each player place their ship in theirs battlefield once located, calls out one shot (or coordinate) each turn in attempt to hit one of their opponent’s ships. 
2. To “hit” one of your opponent’s ships, you must call out a letter and a number of where you think one of their ships is located. 
3. The instructions state that once a shot is called, the opponent must immediately call out “hit” or “miss.” If one of your ships gets hit, place a red peg over the hole location on your ships that was called out. If calling a shot (or trying to hit your opponent’s ships), mark a red peg (if a hit was made) or a white peg (a miss) on your target grid located on the lid or the vertical divider between you and your opponent. This will help you keep track of your hits and misses in your hunt to find their ships.
4. Once all holes on a ship have been filled with red pegs, your ship has sunk and must be removed from the ocean. You then announce which ship has sunk. 
5. The Battleship rules on successfully sinking a ship are as follows: Carrier – 5 hits, Battleship – 4 hits, Cruiser – 3 hits, Submarine – 3 hits, Destroyer – 2 hits. 

## Assets

Images:
* Background Images
* Different type of ships images
* Canvas images

Audio:
* Starting sound
* Background sound
* Trigger sound 
* Hit sound
* Blasted / Ship destroyed sound
* Missed hit sound 
* End game sound
* Game over / Lose game sound 
* Button Clicked sound 
* Credit display sound

## List All Files Description
* DeploymentController 
> Control the players action during the deployment phase.

* DiscoveryController
> Handle the battle phase.

* EndingGameController
> Responsible for managing the interactions at the end of the game.

* GameController
> Responsible for controlling the game, managing user input, and displaying the current phase of the game.

* GameLogic
> The Main of the program.

* GameResources
> Stores and loads all of the game media resources such as images, audio, fonts, and animations.

* GameState
> Represent the state of the Battleships game play and is used to control the actions and view that displayed to the player

* HighScoreController
> Collecting and displaying high score records.

* Instructions
> Control the instruction page.

* MenuController
> Handles the drawing and users interactions form the Menu which includes Main Menu, Game Menu, and Setting Menu

* UtilityFunctions
> Contains a number of utility methods for drawing and interaction with the mouseclick.

* AIHardPlayer
> Is a type of player. AI will know the directions of the ships when it has found 2 ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. Ship still not destroyed, then the AI knows it has hit multiple ships. Then will try to destoy all around tiles that have been hit.

* AIMediumPlayer
>  The AIMediumPlayer is a type of player where it will try and destroy a ship if it has found a ship.

* AIOption
> Shows the different levels of AI.

* AIPlayer
> Is also a type of player. It can readomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles.

* AttackResult
> Shows the result after a shoot has been made.

* BattleShipsGame
> Controls a big part of the game. It will add the two players to the game and make sure that both players ships are all deployed before starting the game. It also allows players to shoot and swap turns between player. It will also check if players are destroyed.

* Direction
> The direction the ship can be oriented.

* ISeaGrid
> Defines the read only interface of a Grid. This allows each player to see and attack their opponents grid  

* Player
> Player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are detroyed. A Player can also attach.

* ResultOfAttack
> Shows the result of attacked.

* SeaGrid
> The grid upon which the ships are deployed and is viewable via the ISeaGrid interface as a read only grid. This can be used in conjuncture with the SeaGridAdapter to mask the position of the ships.

* SeaGridAdapter
> Allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.

* Ship
> Contains all the details about itself. For example the shipname, size, number of hits taken and the location. Its able to add tiles, remove, hits taken and if its deployed and destroyed. 

* ShipName
> The names of all of the ships in the game.

* Tile
> Tile knows its location on the grid, if it is a ship and if it has been shot before.

* TileView
> The values that are visable for a given tile.

## List Code or Resources that not being used
* Siren.wav is did not being utilized. 
In GameResources.cs contain the sound effect file `NewSound("Sink", "sink.wav");`. However there no such document in the assets/sounds folder. Same applies to GameController.cs where there is no siren.wav been apply in the program. Hence, this sound and any code identify with it must be pointless.

## Functional Issues
* missing action for easy opponent
* grid's graphical coordinate are not aligned to actual mouseclick when deploying ships
* only able to deploy ship through preset shuffle
* winning does not show result
* game end glitch, application freezes before going back to main menu


## Missing Features, Bugs or Extenxion Ideas

**Missing Features:**
* AI Medium Player preset

**Bugs:** 
* Grid clicking coordinate inaccurate
* unable to place ships properly
* audio issue

**Extension Ideas:**
* Add "Give Up" button at the Discovery and Deployment method 
* Add "Quit" button at the Discovery and Deployment method 
* Add "M" function to mute the background music by pressing "M" button from the keyboard
* Add "Help" button
* Add "Restart" button
* Upgrade ship model into 3D model
* Enlarge the Main Menu buttons font size


## Syntax Errors

![](https://github.com/aerisha/BattleShip2017/blob/1675eecd00040835ea3619facd2ed44f551b1750/syntaxerror.PNG)

![syntax2](https://github.com/aerisha/BattleShip2017/blob/e40aed6dd957298ac25b8c2ee15f66d9be03b38c/syntaxerror2.PNG)