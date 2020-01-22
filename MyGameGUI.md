This class is a GUI class which draws the game arena by stdDraw and implements Runnable.<br />

## Features: 

Includes some game features such as: <br />

•	**scenario_num-** Scenario number. <br />
•	**mode-** mode of the game. <br />
•	**minX,minY,maxX,maxY-** The limits of the graph. <br />
•	**kml-** Save the information to a KML file. <br />

## The methods in the class:

**MyGameGUI()-**  Starts a new game.<br />
**MyGameGUI(int sc_num)-** Initialize an auto game with a given scenario number.<br />
**getFruits()-** returns the amount of fruits in the arena. <br />
**init()-** Initializes the level ,the mode and the game and draws the graph.<br />
**initSize()-** Initialize the size of the frame according to the x,y ranges.<br />
**rangeX (Collection<node_data> collection)-** Creates a range of the x values of the nodes.<br />
**rangeY (Collection<node_data> collection)-** Creates a range of the y values of the nodes.<br />
**init (graph g)-** Updates the graph of the game. <br />
**pickScenario(int num)-** Ask the user to pick a level to play, return the chosen level.<br />
**pickMode()-** Asks the user to pick the mode he wants to play. (0-Manual or 1-Auto).<br />
**PickARobotPlace()-** Asks the user to pick a node to put the robot on. (In manual mode).<br />
**repaint()-** Updates the frame painting.<br />
**drawGraph()-** Drawing the graph in the frame.<br />
**drawNode(DGraph g2,node_data n)-** Draws a given node on the frame.<br />
**drawEdge(DGraph g2,edge_data e)-** Draws a given edge on the frame.<br />
**drawRobots()-** Draws all the robots on the frame.<br />
**drawFruits()-** Draws all the fruits on the frame.<br />
**run() -** The thread of the game<br />
