## List of Formulated Function Requirements:

|FR | Description | Priority (1-10): <br/> Ranking by <br/>dependencies |
|---|---|---|
|FR1.| XTreme Racer must allow the player to press left or right on their keyboard in order to move the car to the next lane and avoid obstacles| 1|
|FR2.| XTreme Racer must allow the player to continue playing until the car collides with 3 obstacles in order to lose the game | 2|
|FR3. | XTreme Racer must spawn obstacles at a starting interval of 50 frames and ensure that at least one lane is open in order to allow the player to avoid the obstacles |  1|
|FR4. | XTreme Racer must give visual feedback by displaying animations for car movement and getting hit in order to make gameplay more engaging |  3|
|FR5. | XTreme Racer must give visual feedback by increasing the obstacles' size using the interpolation function $size = minsize + (maxsize-minsize) * t^2$, where $t$ is the fraction of the progress the obstacle has made to the end of the lane, as it approaches the player's car in order to make gameplay more engaging | 3|
|FR6. | XTreme Racer must give audio feedback by playing sounds for car movement and car crashing in order to make gameplay more engaging | 3|
|FR7. | XTreme Racer must display the score during and after the game based on time survived in order for the player to see their progress and final score |  3|
|FR8. | XTreme Racer must allow the player to pause or resume the game in order to allow players to temporarily stop playing the game |  4|
|FR9. | XTreme Racer must allow the player to select between easy, normal, and hard difficulty options before the game begins in order to change the spawn frequency and speed of obstacles | 2|
|FR10. | XTreme Racer must decrease the spawn interval of obstacles by 10% in hard mode, 5% in normal mode, or 3% in easy mode, of its current value every 5 seconds in order to make the game more challenging for the player | 2|
|FR11. | XTreme Racer must move obstacles down the lane towards the player, which will reach the end of the lane in $f$ frames, in order to damage the player| 2 | 
|FR12. | XTreme Racer must start with an obstacle speed, $f$, value of 250 frames, and decrease $f$ by 5% in hard mode, 3% in normal mode, or 2% in easy mode of its current value in order to increase the challenge to the player over time| 3|
|FR13. | XTreme Racer must allow the player to view the leaderboard in order to see how their score compares to others |  3|
|FR14. | XTreme Racer must allow the player to enter their name upon earning a high score in order to place their entry on the leaderboard | 4|

## List of Formulated Non-function (Quality) Requirements:
|NFR | Description | (Clarification) What does it mean? | (Operationalization) <br/> Map to FR - Traceability <br/>between NFR and FRs |
|---|---|---|---|
|NFR1.|XTreme Racer must be challenging but fair to ensure engaging gameplay| At any given time, there must be an open lane for the car. A safe path for the car to follow must always exist. Obstacles will spawn at a given interval, but to make it more challenging the interval and number of obstacles will increase over time. | FR3. FR10. |
|NFR2.|XTreme Racer must give clear feedback to the player when damaged or an action is taken in order to make gameplay engaging | Feedback to players is given visually and audibly. There must be animations and sounds for car movement, switching lanes, collisions, and losing.|FR4. FR5. FR 6.  | 
|NFR3.|XTreme Racer must provide options for player to customize the gameplay that the system provides them.| Game must be able to pause/resume, quit when player takes an action either visually or through keyboard.  | FR9. | 
|NFR4.|XTreme Racer must allow for the player to adjust the difficulty of the game in order to create a more user friendly experience |The player will pick between difficulty options before the start of the game. The difficulty can be defined as the frequency that obstacles spawn and the speed at which they approach the player. | FR9. FR10. FR12. |
|NFR5.|XTreme Racer must feel responsive and good to control to the player in order make gameplay more engaging | The player moves incrementally from lane to lane, which means that taking extraneous input will result in a large amount of unintended movement. Therefore movement should only occur when the key is first pressed down, and the player must first release and then press the movement key back down again.  | FR1. |

## Constraints:
* Xtreme Racer must be developed using Java in GreenFoot
* Xtreme Racer must be developed in two iterations, with deadlines on 10/14/2023 and 11/11/2023
* Xtreme Racer must be developed using proper object oriented design with easy, maintainable code
* Xtreme Racer must be developed with no budget
* Xtreme Racer must be developed in a team of 3