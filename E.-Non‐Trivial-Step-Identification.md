# Non-Trivial Steps Identification:

### UC1

[Link to UC1](https://github.com/UTDClassroomOrg/courseproject-cs6359-f23-cs6359_f23_group01/wiki/C.-Usecase-Model#uc1) *UC1. Player plays the game

 - Step 2: Game updates state and verifies player movement (Entire step is nontrivial except 2cii, in which nothing happens)

### UC2

[Link to UC2](https://github.com/UTDClassroomOrg/courseproject-cs6359-f23-cs6359_f23_group01/wiki/C.-Usecase-Model#uc2) *UC2. Player uses the pause menu.
 - Step 2a: Player clicks on resume button ([Sequence Diagram](https://github.com/UTDClassroomOrg/courseproject-cs6359-f23-cs6359_f23_group01/wiki/G.-Usecase-Realization#uc2))
 - Step 2b: Player clicks on start new game (Trivial because it is covered in UC6) ([Sequence Diagram](https://github.com/UTDClassroomOrg/courseproject-cs6359-f23-cs6359_f23_group01/wiki/G.-Usecase-Realization#uc6))

### UC3

[Link to UC3](https://github.com/UTDClassroomOrg/courseproject-cs6359-f23-cs6359_f23_group01/wiki/C.-Usecase-Model#uc3) *UC3. Player uses the lose menu
 - Step 2a: Player clicks on start new game (Trivial because it is covered in UC6) ([Sequence Diagram](https://github.com/UTDClassroomOrg/courseproject-cs6359-f23-cs6359_f23_group01/wiki/G.-Usecase-Realization#uc6))
### UC4

[Link to UC4](https://github.com/UTDClassroomOrg/courseproject-cs6359-f23-cs6359_f23_group01/wiki/C.-Usecase-Model#uc4) *UC4. Player uses the main menu
 - Step 2a: Player clicks on start new game (Trivial because it is covered in UC6) ([Sequence Diagram](https://github.com/UTDClassroomOrg/courseproject-cs6359-f23-cs6359_f23_group01/wiki/G.-Usecase-Realization#uc6))

### UC5

[Link to UC5](https://github.com/UTDClassroomOrg/courseproject-cs6359-f23-cs6359_f23_group01/wiki/C.-Usecase-Model#uc5) *UC5. Player selects the difficulty

 - Step 2: System closes main menu and displays the difficulty menu
 - Step 4: System changes the difficulty based on button pressed (all sub-steps)
 - Step 6: System closes difficulty menu and displays the main menu

### UC6

[Link to UC6](https://github.com/UTDClassroomOrg/courseproject-cs6359-f23-cs6359_f23_group01/wiki/C.-Usecase-Model#uc6) *UC6. Game startup

 - Step 2: System creates all needed actors for game, and sets values to initial state