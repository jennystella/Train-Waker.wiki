Table of Contents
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
The goal of the game is to wake up as many passengers on the train as possible on the correct stop they wish to get off at. As the player wakes up each passenger at the correct stop, they gain a point. If the player does not wake up a passenger on the correct stop or wake up a passenger at all, they will be kicked out of the train and lose the game.
#### Gameplay Mechanics
In the game, the train will have a box where dots will light up to show that the train is arriving at a stop as well as another box where it will light up to indicate that the train is at a stop. The light above the door will then turn yellow to indicate that the train will move from the stop very soon. As for the passengers, they can be woken up at each stop, only if the player taps on them. The player will know when to wake up each passenger, when the passenger has a thought bubble with an exclamation mark in it. If the player taps on passengers that needed to be woken up, they will gain a point. However, if the player does not tap on the passengers that needed to be woken up or taps on passengers that did not need to be waken up at a stop, they will lose the game.  As the game continues, the speed at which the station comes and goes will go faster and faster. When the player loses, they will be able to replay the game.
#### Level Design
The level will increase by the speed at which the train comes and goes by the stops.


[Back to top ^](#)

---

### Technical

#### Scenes
- Main Menu Screen

- Game Scene Screen

- Pause Screen

- Game Over Screen

#### Controls/Input
The player interacts with the game by tapping on the passengers.

#### Classes/SKS
 Classes
- Game Scene Class
 
SKS
- Game Scene SKS

[Back to top ^](#)

---

### MVP Milestones
The overall milestones of first playable build, core gameplay, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!

#### Week 1
_planing your game_

- Finish up GDD

- Getting train light to change colors (green, yellow, default gray)

- Implementing a type of timer to control speed at which the train light color switches

- Add in a visual effect that hides the timer countdown bar but also shows that the train arriving close to the stop (dots lighting up)

- Start on function for passenger sprites to respond to the stops 
 - Add in cloud and thought signal assets
 - Make function for thought signals (i.e. exclamation mark, sleeping sign) to randomly appear in cloud bubbles

- Ensuring that, at the end of the week, the timer will be able to speed up in later rounds (the increased speed of the rounds will be implemented in the weeks to come)

#### Week 2
_finishing a playable build_

- Finish the function for the sprites to respond according to the stops
 - Add in random generator for the passengers to either be sleeping or wanting to be woken up
 - Making sure that if no passengers want to get off, then at least one should

- Implement basic scores

- Add game over

#### Week 3

- Finish game over function

- Add in start menu (with store menu option)

- Add in pause menu

- Make the Game Challenging
 - Speed of level = Adjust and quicken the countdown timer at a certain point in the game
 - Implement coins
 - Add in bar that counts down and changes colours instead of color changing square
 - Background of train door

 - Implement function to add in sprites to the scene*
 - Add more seats/passengers = Expand the seats to the other side and make door in the centre

 - Create store where users may purchase sprites with coins* (maybe stories, maybe location/background... will determine later)



#### Week 4
_goals for the week, should be finishing all core gameplay_

- Add in high scores

- Add in pause function and menu

- Add in background for window** (not sure)
 - Add in options for users if they would like to change background of the view in the train window
  - Implement infinite scroller for the background to move while train is

#### Week 5
_starting the polish_

- Finish implementing background of window view**

- Implement sounds

- Getting a light node to shine on the train light when it is green and yellow*

#### Week 6
_submitting to the App Store_

- Fixing up any bugs

[Back to top ^](#)