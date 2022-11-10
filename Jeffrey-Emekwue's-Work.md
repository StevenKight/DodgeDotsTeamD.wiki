# Jeffrey Emekwue's Work within the game.

## Refactoring from iteration 2
* Jeffrey Emekwue implemented a DotFactory class for simple object creation based on details provided. 
* Simplified the GameObject class's Move methods, to one single Move method, which calls the object's set X and Y speeds.

## Player Actions Upgrade
Jeffrey Emekwue added KeyDown and KeyUp Flags to allow multiple inputs to be handled simultaneously.
* This feature allows for diagonal player movement and color swap while in movement.
<br /><br />![PlayerActions](https://user-images.githubusercontent.com/115918311/200961512-a7f1dd8e-2c5f-4ede-aed1-98fb7e33815b.gif)


## Point Sprite and Object functionality
Jeffrey Emekwue created the Point Object system and Sprites
* The point sprite contains a filter layer, which allows a color to be passed in the object constructor and sets the filter to that specified color. This allows an easy way to create different point types.
* The point value varies depending on the point type
### Point Types:
* **Basic**: Value: 5pts Appears: All Levels
<br />![BasicPoint](https://user-images.githubusercontent.com/115918311/200926065-9f450fac-2038-4bf1-855e-3fd110ff0543.png)
* **Mid**: Value: 15pts Appears: Level 2 and 3
<br /> ![MidPoint](https://user-images.githubusercontent.com/115918311/200926633-16c441c3-2bad-4ab7-bec9-1b3721c9fc43.png)
* **Max**: Value: 30pts Appears: Level 3
<br />![MaxPoint](https://user-images.githubusercontent.com/115918311/200928787-5f01726e-664b-4b85-a724-b9efca353c74.png)

## Implementing Sound System
Jeffrey Emekwue created an AudioPlayer class in order to handle playing sounds.
* The audio playing method allows for multiple sounds to be played, under the same instance, to prevent sounds from being terminated prematurely.

## Scoring System
Jeffrey Emekwue added the scoring system and UI element for the game. The score UI value increments by the last hit point amount.
<br /> <br />![ScoreUpdate](https://user-images.githubusercontent.com/115918311/200974814-6918b888-f9ac-414e-a146-9a68af15ec10.gif)


## Implementing Lives System for the player
Jeffrey Emekwue added the player lives system and UI element for the game. The lives UI value decrements by 1 each time the player dies.


