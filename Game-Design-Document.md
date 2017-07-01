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
The goal is to defeat "Algebra-Robot"(Enemy) to survive as long as possible. You will lose if you are hit by "Algebra-Robot". Algebra-Robots will enter into the game field continuously and move around on it, so you have to dodge them and defeat them as quickly as you can.

#### Gameplay Mechanics
* In General

This game is designed to learn variable expression. Each Algebra-Robot has its own variable expression and Algebra-Robot will attack according to it.

The game field is a 10×10 grid. Algebra-Robots move around on it randomly. The game character is also on the field and you can control him to move in all directions. You have to control him to dodge Algebra-Robots.

In addition, the field will flash several times at a certain timing and the number of times of the flash will be put into x(variable). Then each "Algebra-Robot" stops at where it is and punches by extending its arm forward for a value of its variable expression.
(For example, if the field flashes two times and a Algebra-Robot has 2x+1, the Algebra-Robot will punch forward for 5 cells of the field(grid).)

You have to dodge this punch, but you can also defeat them by stepping on an Algebra-Robot's fist when its arm stretch out completely. But an Algebra-Robot is supposed to punch like a boxer, which means after extending its arm to punch, it will shrink its arm back immediately, so you are required to anticipate how far the punch will reach by calculating the variable expression before it starts.

* Two Modes

This game has two modes, "Endless Play" and "For Education". The former mode is for people who have already mastered it, and the latter is for children who haven't learn variable expression at all.
Both mode have almost same game mechanics, but there is a small difference about the goal.

* Endless Play
  
In this mode, there is only one stage. Enemies appear limitlessly and the pace of spawning enemies will gradually increase. In addition, variable expressions enemies have will be getting complicated.
In this way, the game will be getting difficult. So what you try to do is to survive as long as you can.
The score will increasing based on how long you survive.

* For Education

In this mode, level stages are applied. Level mechanics is designed based on the difficulty of variable expressions enemies will have. In each stage, the number of enemies are fixed and you are required to defeat all enemies in a certain time. To defeat all of the enemies means stage clear and let you move on to next stage.
So the goal is to defeat all enemies in each stage and complete all stages.

* items design


#### Level Design
[describe what a typical level or puzzle would look like]

[Back to top ^](#)

---

### Technical

#### Scenes
* [list the different scenes/screens used in the game]

#### Controls/Input
[describe the control scheme used in the game]

#### Classes/SKS
* Classes
  * [list classes needed and some basic information about required implementation]
* SKS
  * [list SKS files you will need to create]

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first playable build, core gameplay, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_planing your game_
* [goals for the week]

#### Week 2
_finishing a playable build_
* [goals for the week, should be finishing a playable game]

#### Week 3
* [goals for the week]

#### Week 4
* [goals for the week, should be finishing all core gameplay]

#### Week 5
_starting the polish_
* [goals for the week]

#### Week 6
_submitting to the App Store_
* [goals for the week, should be finishing the polish -- demo day on Saturday!]

[Back to top ^](#)