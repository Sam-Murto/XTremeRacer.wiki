### Abstract and High Level Use Cases

|UC1. Player plays the game| 
|---|
|TUCBW: The player performs an available action |
|TUCEW: The player has lost the game and sees the loss menu|

|UC2. Player uses the pause menu|
|---|
|TUCBW: The player sees the pause menu|
|TUCEW: The player sees that the game has continued, restarted, or gone to the main menu based on the button they pressed|

|UC3. Player uses the lose menu|
|---|
|TUCBW: The player sees the lose menu |
|TUCEW: The player sees that the game has restarted or gone to the main menu, depending on the button pressed |

|UC4. Player uses the main menu|
|---|
|TUCBW: The player sees the main menu |
|TUCEW: The player starts the game or exits the game |

|UC5. Player selects the difficulty |
|---|
|TUCBW: The player presses the "select difficulty" button on the main menu|
|TUCEW: The player sees that the difficulty has changed and is on the main menu|

|UC6. Game startup |
|---|
|TUCBW: The player presses the "play" or "restart button" button |
|TUCEW: The player sees that the game has started|

### Usecase text (Expanded) Using Two-Column Format

#### UC1.

|UC1. Player plays the game|
|---|
|Preconditions: The game is currently running (UC6: Game startup)|

|Actor: Player | System : Xtreme Racer |
|---|---|
|1. TUCBW the player performs an available action: <br/> 1a. Make a move by pressing the left or right buttons<br/> 1b. Pause the game by pressing the pause button<br/> 1c. Do nothing | 2. The system updates the player's score, spawns obstacles on the track, moves existing obstacles down the track, and checks if the player's car has crashed <br/> 2a. If the player has pressed the pause button, pause the game and display the pause screen <br/> 2b. If the player has crashed, the player's health is decremented <br/> 2bi. If the player has no health remaining, the system displays the loss screen <br/> 2bii. If the player has health remaining, the game continues <br/> 2c. If the player has not crashed, the system checks if the player made a move <br/> 2ci. If the player pressed a move button, the system validates the move <br/> 2cia. If the move is valid, the system performs the move on the player's car <br/> 2cib. If the move is invalid, the system does not perform the move <br/> 2cii. If the player does nothing, the system does nothing with the player's car|
|3a. Player sees the pause screen: **Go to UC2 (Player uses the pause menu)** <br/> 3bi. Player has lost the game and sees the lose menu: **Usecase ends** <br/> 3bii. The players sees that they have crashed and that the game is ongoing: **Go to step 1** <br/> 3cia. Player sees that the car has made the desired move: **Go to step 1**<br/> 3cib. Player sees that the car has not moved: **Go to step 1**<br/> 3cii. Player sees that the car has not moved: **Go to step 1**| |

|Postconditions: Player has lost the game and sees the lose menu|
|---|

#### UC2.
|UC2. Player uses the pause menu |
|---|
|Preconditions: Player presses the pause button and Xtreme Race is paused.|

|Actor: Player | System : XTreme Racer |
|---|---|
|1. TUCBW the player can see the pause menu displayed.|2a. If the player clicks on resume button. <br> 2b. If the player clicks on start new game, **go to UC6** <br> 2c. If the player clicks on back to main menu.|
|3a. Player can see the game resumed with score updating and obstacles moving towards players car. <br> 3b. Player can see the game restarted with score zero and new obstacles generated, started moving towards the players car <br> 3c. Player can see the main menu displayed. |

|Postconditions: Player can see the game resumed or restarted or main menu displayed. |
|---|


#### UC3.

|UC3. Player uses the lose menu |
|---|
|Preconditions: Player has crashed and game is halted.|

|Actor: Player | System : XTreme Racer |
|---|---|
| 1. TUCBW player can see the lose menu with start new game, back to main menu options diaplyed| 2a. if the player clicks on start new game, **go to UC6** <br> 2b. If the player clicks on back to main menu option|
|3a. Player can see the game restarted, score updating with obstacles moving towards the players car. <br> 3b. Player can see the main menu displayed with options to select difficulty, start new game. ||

|Postconditions: Player can see the game restarted or main menu diplayed.|
|---|

#### UC4.

|UC4. Player uses the main menu |
|---|
|Preconditions: Player has just started the game with initial main menu displayed.|

|Actor: Player | System : XTreme Racer |
|---|---|
|1. TUCBW the player can see the main menu with various options to start the game or exit the game.| 2a. If the player clicks on start new game, **go to UC6** <br> 2b. If the player clicks on exit game. <br> 2c. If the player chooses the change difficulty option, **go to UC5**|
|3a. Player can see score updating with obstacles moving towards the player car. <br> 3b. Player can see the game closed. <br> 3c. PLayer can see the  difficulty options menu.||

|Postconditions: Player can see the game started or closed. |
|---|

#### UC5.

|UC5. Player selects the difficulty |
|---|
|Preconditions: The player is using the main menu (UC4: Player uses the main menu)|

|Actor: Player | System : XTreme Racer |
|---|---|
| 1. TUCBW: The player presses the "choose difficulty" button| 2. The system displays the difficulty options menu |
| 3. The player sees the difficulty options menu and selects a difficulty by clicking on one of the available buttons: <br/> 3a. Easy <br/> 3b. Normal <br/> 3c. Hard | 4. The system records the selected difficulty and indicates that the difficulty is selected |
| 5. The player presses the "back to main menu" button |6. The system switches to the main menu with the selected difficulty applied |
| 7. TUCEW: The user sees that the difficulty has changed and is on the main menu | |

|Postconditions: The game is ready to start, the player is using the main menu and sees that the difficulty has changed|
|---|

#### UC6.

|UC6. Game startup|
|---|
|Preconditions: The game is not currently being played. The game is ready to start.|

|Actor: Player | System : XTreme Racer |
|---|---|
| 1. TUCBW: The player presses the "play" or "restart button" button  | 2. The system resets the player's score to 0 and the rest of the game to its original state |
| TUCEW: The player sees that the game has started |  |

|Postconditions: The game has started|
|---|


### Usecase Diagram

![c664dc4c-b4c6-45a4-8d6e-8468ff7b7f2c](https://github.com/UTDClassroomOrg/courseproject-cs6359-f23-cs6359_f23_group01/assets/124397844/b1bc049d-4de7-490f-abe2-44a499578cb2)

