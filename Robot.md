This class represents a **robot** in the game. <br />

The robot in the game represents the user moves on the graph.<br />
Can be moved manually or by an algorithm.<br />
If a robot eats fruit it gets points and gets faster.<br />

The points at the end of the game are the sum of all robot scores.<br />


## Features: 

Each fruit has some features, such as: <br />

•	**id-** Each robot has his own id number. <br />
•	**Value-** The amount of points earned by the robot in eating the fruits. <br />
•	**Src & dest-** represents the current robot node and the next destination . <br />
•	**Speed-** The speed of the robot. <br />
•	**Position-** 3D location on the graph . <br />



## The methods in the class:

***Getters:***<br />
**getID()-** returns the id number of the robot.<br />
**getValue()-** returns the value of the robot. <br />
**getSrc()-** returns the node on which the robot is located.<br />
**getDest()-** returns the next node to which the robot goes.<br />
**getSpeed()-** returns the speed of the robot.<br />
**getPos()-** returns the position of the robot.<br />

***Setter:***<br />
**setSrc(key)-** Updates the node of the robot.<br />
**setDest(key)-** Updates the destination of the robot.<br />
**setPos(Point3D p)-** Updates the robot location.<br />

***toString():***<br />
**toString()-**  returns a string represents a robot.<br />


![example](https://github.com/NoaAizer/OOP_Ex3-4/blob/master/data/robot.png)
