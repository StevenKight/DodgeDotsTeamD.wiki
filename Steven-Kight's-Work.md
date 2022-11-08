## Steven Kight's Work within the game.

### Refactoring assignment 2
Steven aided in implementing more settings features into the design of the model before working on the following features.

### Designing a UI system for the game
Steven Kight implemented a UI system for the game that begins with the main start page (figure 1).
<br>
<img width="275" alt="Start page" src="https://user-images.githubusercontent.com/65129934/200675079-974555c6-7509-4252-9d1e-2e34d4efd1b1.png"><br>
_figure 1_

When the High Scoreboard button is pressed, the UI moves to display the scoreboard (figure 2) which has 3 different sort options (see Implementing a high scoreboard).
<br>
<img width="275" alt="High score page" src="https://user-images.githubusercontent.com/65129934/200675161-4e8b0518-ca8b-46e2-8e56-dcf250521d0c.png"><br>
_figure 2_

When the Start button is pressed, the UI moves to display and start the game (figure 3).
<br>
<img width="275" alt="Game view" src="https://user-images.githubusercontent.com/65129934/200675389-36cb7078-9f31-489c-ad61-e8ae35f6f3c9.png"><br>
_figure 3_

The Reset Scoreboard button on the start (figure 1) and scoreboard (figure 2) pages clears out the scoreboard (see Implementing a high scoreboard).

### Implemented a level system
Steven also implemented the level-up system that can be found in the game.

* Level 1 has 4 attacks from North, South, East, and West. North and South dots are the same color and East and West dots are the same color, but different than North and South colors with the player being able to swap to be both colors and pass-through if the outside player's color matches the dot color. One point object worth 5 points can be found on this level. The level lasts for 25 seconds.

* Level 2 has 4 attacks from North, South, East, and West with a final blitz attack from multiple directions (NS). Dots from each direction are different colors and the final blitz attack is a different color than each of the first four waves. The player cannot pass through the final blitz dots. The outside color of the player rotates through four dot colors for each attacking wave. Same pass-through. This level has two point objects that are worth 5 and 15 respectively with the 15 being slightly less common. These point objects do disappear after some time. This level lasts 30 seconds

* Level 3 has 4 attacks from North, South, East, and West with a final blitz attack from multiple directions. The final blitz on this level is diagonal from all directions. Dots from each direction are different colors and the final blitz attack is a different color than each of the first four waves. The player cannot pass through the final blitz dots. The outside color of the player rotates through four dot colors for each attacking wave. Same pass-through. This level has three point objects that are worth 5, 15, and 30 respectively with the 30 being slightly less common. These point objects do disappear after a shorter time than those on level 2. This level lasts 35 seconds

### Implementing a power-up system
Steven also implemented the power-up system seen on levels 2 and 3 by the mushroom drifting across the screen.

This mushroom gives players what we are calling the stomp effect.
With this effect active, players can 'stomp' on other dots and delete them from the screen.

### Implementing a high scoreboard
The final implementation Steven was in charge of was creating a high scoreboard that is persistent.

The scoreboard is displayed after the user inputs their name when they get done playing and their score, level, and name are then stored in the scoreboard.

The scoreboard has three sorting options that can be found in the dropdown menu at the top of the page. These sorts are as follows:
* Player score/name/level
* Player name/score/level
* Level/score/name