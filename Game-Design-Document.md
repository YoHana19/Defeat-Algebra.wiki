## Table of Contents
  * [Game Design](#game-design)
    * [Objective](#objective)
    * [Gameplay Mechanics](#gameplay-mechanics)
    * [Level Design](#level-design)
  * [Technical](#technical)
    * [Scenes](#scenes)
    * [Controls/Input](#controlsinput)
    * [Classes](#classessks)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### Game Design

#### Objective
* In Endless Play mode

The goal is to defeat "Algebra-Robot"(enemy) to survive as long as possible and get a comic book as much as you can. 

* In For Education mode

The goal is to defeat all of "Algebra-Robot"(enemy) in fixed period.

You will lose if you are hit by them. They will enter into the game field continuously and move around on it, so you have to dodge or defeat them as quickly as you can.

#### Gameplay Mechanics
* In General

This game is designed to learn variable expression. Each of enemies has its own variable expression and it will attack according to the value of its variable expression.

The game field is a 10×10 grid. enemies move around on it randomly. The game character is also on the field and you can control him to move in all directions. You have to control him to dodge enemies.

In addition, the field will flash several times at a certain timing and the number of times of the flash will be put into x(variable). Then each of enemies stops at where it is and will punch by extending its arm forward for a value of its variable expression.
(For example, if the field flashes two times and an enemy has 2x+1, the enemy will punch forward for 5 cells of the field(grid).)

You have to dodge this punch, but you can also defeat an enemy by stepping on its fist when its arm stretches out completely. But an enemy is supposed to punch like a boxer, which means it will shrink its arm back right after finishing to extend their arm to punch, so you are required to anticipate how far the punch will reach by calculating the variable expression before it starts.

* Two Modes

This game has two modes, "Endless Play" and "For Education". The former mode is for people who have already mastered variable expression, and the latter is for children who haven't learn it at all.
Both modes have almost same game mechanics, but there is a small difference about the goal.

* Endless Play
  
In this mode, there is only one stage. Enemies appear limitlessly and the pace of spawning enemies will gradually accelerate. In addition, variable expressions enemies have will be getting complicated.
In this way, the game will be getting difficult. A comic book is generated at some cell of the grid randomly and you try to get it to get score.
So what you try to do is to survive as long as possible and get as many comic books as you can.
The score will increase based on how many comic books you have got.

* For Education

In this mode, level stages are applied. Level mechanics is designed based on the difficulty of variable expressions enemies will have. In each stage, the number of enemies are fixed and you are required to defeat all enemies in a certain time. To defeat all of the enemies is the condition of stage clear and let you move on to a next stage. So the goal is to defeat all enemies in each stage and complete all stages.

* Items Design

As the game progresses, several useful items will appear. Items are brought by "Algebra-Frog". This frog also has its own variable expression and it will extend and shrink back its tongue in the same way as "Algebra-Robot". An item is put on the tip of the tongue. You can get the item by step on the item.
You can store items up to five. When you get an item, the item is displayed on your item list. You can use your items anytime by tapping the item on the list.

* items list
  * Speed Up: to make the player's moving speed faster
  * Time Stop: to stop enemies in a certain period of time
  * Algebra Catapult: to throw a stone for a variable expression you set. If the stone hit an enemy, the enemy will be destroyed.
  * Thunder Generator: to generate thunder in the way to link lightning rots you set. If the thunder hit an enemy, the enemy will be destroyed.
  * ...

* Enemy Types

A basic enemy is "Algebra-Robot" with one variable expression. Variable Expression ranges from "x" to "2x+3-x+1+3x" to "x^2-3-x" to "...".

There is "Union-Algebra-Robot", whose variable expression is composed of multiple other "Algebra-Robot". For  example, "Union-Algebra-Robot" has this kind of valuable expression: "(yellowBot)+2(blueBot)", which means "(yellowBot's valuable expression)+2(blueBot's valuable expression)"

Also, there is "Algebra-Robot" with multiple variable expressions. This enemy will punch not only forward but also other directions for the value of each of variable expressions.

#### Level Design
In "For Education" mode, players don't know what a variable is. So the game starts with simple variable, "x", then will gradually make variable expression complicated.
The basic difference between levels is what kind of variable expressions enemies have.

* Level 1: x 
* Level 2: x+1, x+2, 1+x, ...
* Level 3: 2×x, x+x, 2x, ...
* Level 4: 2x, 3x, 4x, ...
* Level 5: 2x+1, 2x-1, 1+3x, ...
* Level 6: 2x+2+1, 2+3-3x, ...
* Level 7: 2x+1+x-3, 3+x-2x+4, ...
* Level 8: 2(x+2), (2x-3)2, ...
* level 9: "Union-Algebra-Robot", ...
* ...


[Back to top ^](#)

---

### Technical

#### Scenes
* Main Menu

This scene is called firstly, displaying the title. It has mode buttons, "Endless Play" and "For Education" so you will select modes here.

* GameScene for Endless Play

In this scene, you can play Endless Play mode. Enemies keep to appear limitlessly and you will try to dodge or defeat them to survive as long as you can.

![paperprototype1](https://user-images.githubusercontent.com/25522631/27810961-7b36a73e-6015-11e7-87dd-2417de50572f.png)

If a punch of enemies reaches the edge of the grid before stretching out, it will keep extending their arm from the opposite edge. 

![paperprototype2](https://user-images.githubusercontent.com/25522631/27810963-7db8bf42-6015-11e7-8927-2cddbc6fd417.png)

* Best Score Scene for Endless Play

Best score is kept track and displayed here.

-------------------------- (Within MVP) -------------------------------

* Select Level Menu for For Education

After selecting For Education mode, this scene is called. When you complete a stage, the level of the stage will be unlocked and displayed here.

* Level 1-9 GameScene for For Education 

Each level GameScene is almost same as GameScene for Endless Play. But time limit will be set and the number of enemies to appear is decided.

#### Controls/Input
You will control a player character by swiping screen in all directions and single touch for stop.
You will use items by tapping each item icon.
With some items, you will input variable expression or set them at some position you want.

#### Classes/SKS
* Classes
  * GameSceneEndless
    * make spawn enemies mechanics
    * make spawn frog(items) mechanics
    * put item you get into item holder
    * use item when tapping item in item holder  
    * make collision mechanics: destroy enemies if their fists are stepped on / a player will die if he is hit by enemies
    * make effects when an enemy are destroyed
    * control a player by swiping
    * generate comic books
    * make score mechanics
    * make tutorial
  * GameSceneEducation
    * move to next stage automatically when player defeat all enemies in a stage
    * set timeout mechanics
    * make mechanics to set up variable expression on each enemy in each stage
    * make score mechanics
  * MainMenu
    * set mode select buttons
  * LevelSelectMenu
    * set stage level select buttons
    * unlock stages if they are completed 
  * HighScoreMenu
    * keep track of best score and display it  
  * Enemy
    * move enemies one cell by one cell of a grid automatically
    * make animation of walking for four directions
    * change direction when an enemy reaches edge of a field
    * make mechanics to set up variable expression on each enemy
    * extend and shrink back their arms according to their variable expressions
    * put several color on enemies
    * set up "Union-Algebra-Robot"
  * Flog
    * make animation of extend tongue
  * Player
    * make animation of walking for four directions
  * items
    * speedUp: make player's speed of movement fast
    * StopTime: stop enemies
    * catapult: set position of catapult and throw stone as far as variable expression player set, enemies that is hit by this stone will be destroyed
    * lightningRod: set position of two rod then thunder will link them, enemies that is hit by this thunder will be destroyed
  * Grid
    * calculate the size of one cell
    * flash the grid random times at a certain timing

* SKS
  * enemies

![front1](https://user-images.githubusercontent.com/25522631/28005028-3f933e8a-64fd-11e7-9e5d-cd3fd7f3aea2.png)

  * a player character

![herofront](https://user-images.githubusercontent.com/25522631/28005013-2ce7db6a-64fd-11e7-91e4-4511d7ec5302.png)
 
  * a grid

![grid](https://user-images.githubusercontent.com/25522631/28005034-4899a186-64fd-11e7-8771-426d192cf159.png)

  * a game console

![gameconsole](https://user-images.githubusercontent.com/25522631/28006402-fca889a2-6503-11e7-8a73-41e771a42f76.png)

  * item icons
  * variable-frog delivering items
  * a score label
  * x label to display a value of x

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first playable build, core gameplay, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_planing your game_
* gather materials to use in the game, make animation of walking of enemy and player.

grid(done), enemy(done), player(done), gameConsole(done), backGrounds[GameScene(done), MainMenu, LevelMenu, HighScoreMenu], items[speedUp, stopTime, catapult, stone, lightningRod, thunder], frog, buttons

#### Week 2
_finishing a playable build_
* finish endless play mode without items
  * move enemies one cell by one cell of a grid automatically(done)
  * control player by swiping(done)
  * extend and shrink back their arms according to their variable expressions:4h(done)
  * generate punch from opposite side when it reach the edge of the grid:3h(done)
  * make collision mechanics: destroy enemies if their fists are stepped on / a player will die if he is hit by:3h(done)
  * make mechanics to set up variable expression on each enemy:3h(done)
  * flash the grid random times at a certain timing:1h(done)
  * make spawn enemies mechanics:2h(done)
  * generate game consoles:1h(done)
  * generate mines as a tool to destroy enemy:1h(done)
  * make score mechanics:1h(done)
  * make tutorial:6h(done)

Note:I realize the game should be turn based to give user enough time to count the number of grid.

18h

#### Week 3
* make MainMenu, tutorial and item system(speedUp, stopTime) and build for education mode by level 5
  * modify the game to turn based:6h
  * make MainMenu:3h
  * make animation of extend tongue:3h
  * make spawn frog(items) mechanics:4h
  * put item you get into item holder:3h
  * use item when tapping item in item holder:3h
  * speedUp:1h
  * stopTime:2h
  * set timeout mechanics:2h
  * make mechanics to set up variable expression on each enemy in each stage:8h
  * make score mechanics:3h
  * make effects when an enemy are destroyed:3h

35h

#### Week 4
* finish item system and for education mode
  * catapult:12h
  * lightning rod:3h
  * make mechanics to set up variable expression on each enemy in each stage:8h
  * polish game constants:6h
  * add sound:6h

35h

#### Week 5
_starting the polish_
* finish level select menu and high score menu and tweak some constants like speed of enemy
  * set stage level select buttons:3h
  * unlock stages if they are completed:5h
  * keep track of best score and display it:12h
  * make other type of enemies:15h

35h

#### Week 6
_submitting to the App Store_
* tweak some constants like speed of enemy, UI and make other type of enemy if I can.
  * put several color on enemies:10h

[Back to top ^](#)