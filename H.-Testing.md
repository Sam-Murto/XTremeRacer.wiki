## Use Case - [UC1](https://github.com/UTDClassroomOrg/courseproject-cs6359-f23-cs6359_f23_group01/wiki/C.-Usecase-Model#uc1): Player plays the game

Valid lanes include lanes 1 through 4.

### Scenario 1: Valid move

**Input:**
Game state:
Player in lane 2. No obstacle in lane 2 or lane 1.

Player's move:
Left

**Output:**
Player in lane 1. Can have obstacle in lane 2 or lane 1.


### Scenario 2: Invalid Move (No lane to the right)
**Input:**

Game state:
Player in lane 4. No obstacle in lane.

Player's move: 
Right

**Expected Output:**
Player in lane 4. Can have obstacle in lane

### Scenario 3: Invalid Move (No lane to the left)
**Input:**

Game state:
Player in lane 1. No obstacle in lane.

Player's move:
Left

**Expected Output:**
Player in lane 1. Can have obstacle in lane

### Scenario 4: Crash (Head on, survive)
**Input:**

Game state:
Player in lane 2. Obstacle in lane 2. Player has 3 health.

Player's move:
None

**Expected Output:**
Player in lane 2. Player has 2 health. Can have obstacle in lane 2.

### Scenario 5: Crash (Head on, lose)
**Input:**

Game state:
Player in lane 2. Obstacle in lane 2. Player has 1 health.

Player's move:
None

**Expected Output:**
Loss menu.

### Scenario 6: Pause
**Input:**

Game state:
Player in lane 2. No obstacle in lane 2.

Player's move:
Pause button

**Expected Output:**
Pause menu. No movement of obstacles or player's car. No obstacles spawning.

## Use Case - [UC2](https://github.com/UTDClassroomOrg/courseproject-cs6359-f23-cs6359_f23_group01/wiki/C.-Usecase-Model#uc2): Player uses the pause menu

### Scenario 1: Clicks on Resume Button

**Input:**
Game state:
Game paused with score and obstacles freezed.

Player's move:
Clicks on Resume Button

**Output:**
Score Updating and obstacles moving towards player's car.

### Scenario 2: Clicks on Start New Game

**Input:**
Game state:
Game paused with score, obstacles, player's car freezed.

Player's move:
Clicks on Start New Game

**Output:**
Score is set to zero. Player car pushed to default lane with previous obstacles removed. New obstacles created and starts moving towards player's car.

### Scenario 3: Clicks on Back to Main Menu 

**Input:**
Game state:
Game paused with score, obstacles, player's car freezed.

Player's move:
Clicks on back to main menu.

**Output:**
Main menu. No obstacles and players car.

### Scenario 4: Clicks at a random point on screen 

**Input:**
Game state:
Game paused with score, obstacles, player's car freezed.

Player's move:
Clicks at random position on screen.

**Output:**
Nothing Changes, Game paused with score, obstacles, player's car freezed.



## Use Case - [UC3](https://github.com/UTDClassroomOrg/courseproject-cs6359-f23-cs6359_f23_group01/wiki/C.-Usecase-Model#uc3): Player uses the lose menu

### Scenario 1: Clicks on Start New Game

**Input:**
Game state:
Score displayed. No Obstacles and players car found.

Player's move:
Clicks on Start New Game

**Output:**
Score reset to zero. Player's car placed on track and new obstacles are spawned and starts moving towards players car.


### Scenario 2: Clicks on Back to Main Menu 

**Input:**
Game state:
Score displayed. No Obstacles and players car found.

Player's move:
Clicks on back to main menu.

**Output:**
Main menu. No obstacles and players car.

### Scenario 3: Clicks at a random point on screen 

**Input:**
Game state:
Score displayed. No Obstacles and players car found.

Player's move:
Clicks at random position on screen.

**Output:**
Nothing Changes.


## Use Case - [UC4](https://github.com/UTDClassroomOrg/courseproject-cs6359-f23-cs6359_f23_group01/wiki/C.-Usecase-Model#uc4): Player uses the main menu

### Scenario 1: Clicks on Start New Game

**Input:**
Game state:
Score set to zero. No Obstacles and players car found.

Player's move:
Clicks on Start New Game

**Output:**
Player's car placed on track with new obstacles spawned and starts moving towards players car.

### Scenario 2: Exits the Game.

**Input:**
Game state:
 No Obstacles and players car found.

Player's move:
Clicks on Exit Button

**Output:**
Game closed.

### Scenario 3: Clicks on Select Difficulty option

**Input:**
Game state:
No Obstacles and players car found

Player's move:
Clicks on Select Difficulty option.

**Output:**
Displays the select difficulty menu with various options and also be able to navigate back to main menu.


## Use Case - [UC5](https://github.com/UTDClassroomOrg/courseproject-cs6359-f23-cs6359_f23_group01/wiki/C.-Usecase-Model#uc5): Player selects the difficulty

### Scenario 1: Easy selected

**Input**
Game state:
On difficulty menu, game mode normal

Player action:
Click on easy button

**Output**
Game state:
On difficulty menu, game mode easy 

### Scenario 2: Hard selected

**Input**
Game state:
On difficulty menu, game mode easy

Player action:
Click on normal button

**Output**
Game state:
On difficulty menu, game mode normal

### Scenario 3: Hard selected

**Input**
Game state:
On difficulty menu, game mode normal

Player action:
Click on hard button

**Output**
Game state:
On difficulty menu, game mode hard  

### Scenario 4: Click on nothing

**Input**
Game state:
On difficulty menu, game mode normal

Player actions:
Click on area of screen with no buttons

**Output**
Game state:
No changes

### Scenario 5: Main menu button

**Input**
Game state:
On difficulty menu, game mode normal

Player action:
Click on "go to main menu" button

**Output**
Game state:
On main menu, game mode normal


## Use Case - [UC6](https://github.com/UTDClassroomOrg/courseproject-cs6359-f23-cs6359_f23_group01/wiki/C.-Usecase-Model#uc6): Game startup

### Scenario 1: Start from main menu

**Input**

Game state:
On main menu

Player action:
Click start game button

**Output**

Game state:
Game started, player score is 0 and game is in default initial state

### Scenario 2: Start from pause menu

**Input**

Game state:
On pause menu

Player action:
Click restart game button

**Output**

Game state:
Game started, player score is 0 and game is in default initial state

### Scenario 3: Start from lose menu

**Input**

Game state:
On lose menu

Player action:
Click restart game button

**Output**

Game state:
Game started, player score is 0 and game is in default initial state
