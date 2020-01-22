## Graph_Algo:

Explanation and details for graph_algo can be found in Assignment 2 - [Graphs](https://github.com/NoaAizer/Graphs/wiki)

## Game_Algo:

****The methods**:**

***Creates game elements:***<br />

**createArenaFromJson()-** Creates a new arena from the json file of the service game.<br />
**updateGrade()-** Updates the grade of the game after each move.<br />
**updateMoves()-** Updates the moves of in the game.<br />
**createFruit(fruitStr)-** Creates a "Fruit" object from ajson file.<br />
**createFruitsList()-** Creates a list of all the fruits in the game.<br />
**createRobot(String robotStr)-** Creates a "Robot" from a json file.<br />
**createRobotsList()-** Creates a list of all the robots in the game.<br />

***Auto Management algorithms:***<br />

**autoRobotLocation()-** Position the robots in an auto mode next to the fruits according to their values (from high to low)<br />
**moveRobotsAuto()-** This is the main algorithms which move the robots automatically.
Each robot goes to the closest fruit which unselected by another robot:
* *If the robot is on a source node of an edge with fruits*- finds the adjacent edge with the highest fruit values and goes to his destination node, updates this edge to be selected and adds the destination node to the list of robot's destination nodes.
* *Otherwise*, finds the closet fruit to the robot by using 'ShortestPathDist' algorithm (which use Dijkstra algorithm)
and check that there is no other robot goes to that fruit.Updates this edge to be selected and adds the destination node to the list of robot's destination nodes. - if there is a robot goes to that destination node, the robot goes to another neighbor node.
> This algorithm is divided into several functions such as- bestAdj, closetFruit, resetEdgesTag, edgeOfFruit and nodesOfFruits.

**isOnEdge()-** Checks if the given points represents a node in the graph.<br />
**findFruitSrc(Fruit)-** Finds the node which we need to get in order to eat the fruit.<br />

***Locations Algorithms:***<br />

**isANode(x,y)-** Checks if the given points represents a node in the graph.<br />
**isARobot(x,y)-** Checks if a given point is represents a robot.<br />
