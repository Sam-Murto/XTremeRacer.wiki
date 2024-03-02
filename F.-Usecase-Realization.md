# [UC1](https://github.com/Sam-Murto/XTremeRacer/wiki/B.-Usecase-Model#uc1)

## Sequence diagram for UC1 step 2

![284036305-8f613d32-2a5a-4fb3-b4a6-010c05b7b8bb](https://github.com/Sam-Murto/XTremeRacer/assets/124397844/52a161e0-ef1e-404e-9c9f-c6000d049d52)

## Sequence diagram for UC1 step 2a

![284036316-df6eb569-084e-4b9d-bc2b-f992c1679c23](https://github.com/Sam-Murto/XTremeRacer/assets/124397844/18e73472-2df3-4778-bde8-b400923c9abf)

## Sequence diagram for UC1 step 2b

![284036322-3b819f22-c42e-4fa7-a51a-46b150aba97a](https://github.com/Sam-Murto/XTremeRacer/assets/124397844/7d6a331a-b3a2-4aee-92be-415aab4fedbb)

## Sequence diagram for UC1 step 2c (step 2cii is trivial but is automatically covered by sequence 2ci)

![SequenceUC1-2c](https://github.com/UTDClassroomOrg/courseproject-cs6359-f23-cs6359_f23_group01/assets/124397844/92bd34ad-abec-4eba-a685-6b7c7203cc3e)

## Use of GRASP in the design for UC1 step 2:
1. The Greenfoot GUI acts a controller for the input that the player will send to the game. Therefore any objects looking for player input in step 2 (and its sub-steps) will look directly to the Greenfoot GUI for user input. The GameManager, being a type of Greenfoot World, must be responsible for the creation and deletion of any actors in the world since it is the only object capable of doing so. The GameManager also has references to each object in the game in order to allow them to coordinate as a controller. This means that the GameManager is in the best position to perform actions such as starting the game, resetting the game, pausing the game, and triggering a loss state. These limited and similar responsibilities follow the GRASP principles of the creator pattern, high cohesion, and controller pattern. 

2. display in the PauseMenu class: Every menu should be capable of displaying itself due to the information expert principle. The menu has its own set of buttons and function to assign to those buttons. Therefore the menu should be responsible for its own display logic, and the game manager can simply tell it to display when it needs to be displayed.

3. crash in the PlayerCar class: The PlayerCar class is best suited to handling its own crashing logic because it has direct access to the necessary data to use in the logic for crashes. The PlayerCar has its health, and gains a reference to the obstacle it collides with easily through Greenfoot collision detection methods, therefore it is the best candidate to handle crashing logic according to the information expert principle.

4. handleInput in PlayerCar class: The PlayerCar class needs to know when the left or right key is pressed in order to know when to move. As stated above the Greenfoot GUI already acts as an input controller, so there is no need to add yet another controller for user input. However, since the PlayerCar should be responsible for its own movement (Information Expert), the PlayerCar should be responsible for turning the desired player input into the proper form to compute the move (Also information expert). To be clear, the handleInput method returns an integer based on the key pressed (-1 for left, 1 for right, 0 for neither key pressed). This value is the desired change in the index of the lane.

5. getLane in Track class: The Track class creates the lanes that it is composed of (creator pattern). Since it owns the lanes, classes looking for information stored in the lanes must ask the Track instead (Indirection). Within this method, the Track constrains the lane selection to a valid lane stored in its array (Information expert) and creates a clone of the desired lane and returns that, instead of allowing direct access to the lane (Indirection and creator). 

6. isEqual in Lane class: The lane class is responsible to determining equality between members of its own class because of the information expert principle. If the two lanes contain the same data, they are considered equal lanes.

7. moveToLane in PlayerCar class: Some class needs all of the information required to move the car. This means it needs a reference to the car, it needs the data of the lane the car is currently in, and will need the data of the lane that the car is going to mvoe to. The car has the easiest access to this data by storing the data of its current lane. According to the information expert principle, the car should have all of the information necessary for its own movement, and therefore should also be responsible for its movement. 

# [UC2](https://github.com/Sam-Murto/XTremeRacer/wiki/B.-Usecase-Model#uc2)

## Sequence diagram for UC2 Step 2a 

![285975599-8fed5cb4-3f9a-473e-96b5-a4b0814ceb44](https://github.com/Sam-Murto/XTremeRacer/assets/124397844/5f0c1b4b-f034-4988-b74a-f7ddac77c3dd)

## Use of GRASP in the design for UC2 step 2:
1. unpause: By information expert, the gameManager should have all the capabilities it needs to perform its tasks. The game manager is responsible for the current game state, and therefore should be able to pause the game.

# [UC5](https://github.com/Sam-Murto/XTremeRacer/wiki/B.-Usecase-Model#uc5)

## Sequence diagram for UC5 step 2

![285975290-d18de55b-9e84-4a75-b083-c4b4bb73c8ae](https://github.com/Sam-Murto/XTremeRacer/assets/124397844/0939f004-ee7c-42e4-9acb-753ddc7c48ed)


## Use of GRASP in the design for UC5 step 2:
1. OnButtonPress: All buttons contain a Delegate with a function that they are assigned when constructed. OnButtonPress simply invokes the delegate's function. This results in an extremely high cohesion and lowly coupled class. The class is highly cohesive because it can be assigned only a single function that it is dedicated to performing only when it is clicked, and low coupled because it is not dependent on any other specific classes in order to be implemented. It can be used by any class as long as it assigns the button a function to use.

2. invoke: The delegate acts as a listener for the button. The delegate wraps a function from its target, and when the button is activated, the wrapped function is called via invoke. This is similar to the observer pattern, however the delegate is being used as a proxy to pass any desired parameter-less function. This results in high cohesion and low coupling by making the button only reliant on the delegate class while also maintaining very specific functionality (only performing the function assigned by an outside class like Menu). In this case the delegate for the newGameButton wraps the newGame function from GameManager. Note that in all above sequence diagrams, the buttons calling a method are doing so by invoking their Delegates, not by calling the method directly.

3. openDifficultyMenu: This is contained in the GameManager's functions. The gameManager should be in charge of actually switching the menu by the controller pattern, since it has easy access to the different menus and can simply tell them to close or display.

3. close: Menus should hold their own logic for dismantling their menus by information expert, which is passing all the buttons they own to the game manager to be removed

4. display: Menus should hold their own logic for displaying the buttons they own by information expert

## Sequence diagram for UC5 step 4

![285976806-ec3f9db4-d3de-44d4-bf1a-af3aef568cf8](https://github.com/Sam-Murto/XTremeRacer/assets/124397844/542d7316-0431-4643-86ea-2e1dee55eaac)

## Use of GRASP in the design if UC5 step 4
1. setDifficulty: By indirection, buttons should not talk directly to the game manager, so buttons call the function in the menu, which then talks to the game manager. The game manager contains setDifficulty due to the information expert principle, as it needs the difficulty information in order to prepare the game.

## Sequence diagram for UC5 step 6

![SequenceUC5-6 drawio (1)](https://github.com/UTDClassroomOrg/courseproject-cs6359-f23-cs6359_f23_group01/assets/124397844/1041e0d0-6634-4196-b21d-45d5a435cb82)

1. openMainMenu: This is contained in the gameManager's functions, like above the gameManager should be in charge of telling which menus to display or close by the controller principle, as it has easy access to every menu. 

# [UC6](https://github.com/Sam-Murto/XTremeRacer/wiki/B.-Usecase-Model#uc6)

## Sequence diagram for UC6

![285968805-6e5b262e-9a28-473c-b54c-82fa92caacfd](https://github.com/Sam-Murto/XTremeRacer/assets/124397844/a058dd91-a926-4f82-bb5f-50410ced1896)

1. newGame in GameManager class : GameManager acts as a controller between greefoot gui and the game and all the objects are created in this class. This will be the place to manage game state according to information expert principle. Therefore the GameManager should be responsible for starting a new game by creating the proper objects and setting the state of the game.

2. getTrackSize in Track Class : According to information expert, details of number of lanes present should be available in track class. Any class looking for tracksize needs to contact to track class through getTrackSize.


