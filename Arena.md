This class represents the **arena of the game**. <br />

## Features: 

Includes some game features such as: <br />

•	The amount of fruits & robots and lists with their data. <br />
•	Current grade and moves of the player. <br />
•	Game graph . <br />
•	Maximum level reached by the user. <br />

## The methods in the class:

***Constructor:***<br />
**init(game)-**  Initializes the game , graph, fruits list and robots list of the arena from a given game.<br />

***Getters:***<br />
**getGame()-** returns the game of that arena.<br />
**getFruits()-** returns the amount of fruits in the arena. <br />
**getMoves()-** returns the amount of moves in the arena.<br />
**getGrade()-** returns the current grade of the game. <br />
**getRobots()-** returns the amount of robots in the arena.<br />
**getGraph()-** returns the graph file name. <br />
**getFruitsList()-** returns the fruits list of the game.<br />
**getRobotsList()-** returns the robots list of the game.<br />
**getMax_user_level()-** returns the highest level the user can play.<br />

***Setters:***<br />
**setRobotsList​(List<Robot> robots)-** Updates the robot list of the game.<br />
**setFruitsList​(List<Fruit> fruits)-** Updates the fruits list of the game.<br />
**setG​(DGraph gr)-** Updates the graph in the arena.<br />


>**NOTE**: Some of the function are not tested in the JUNIT testing because they only can be use during running a game with MyGameGUI, such as init, getFruitsList, getRobotsList etc. - they use MyGameGUI.arena.getGame() in some of the functions and that can only be initialized in a real game during running MyGameGUI. <br />