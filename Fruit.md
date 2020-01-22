This class represents a **fruit** in the game. <br />

Each fruit is worth points, which means that if the robot eats fruit, it gets points and is getting faster.<br />

There are 2 types of fruit- banana and apple.<br />
**Banana-** You can only eat if come from a higher node to a lower one. <br />
**Apple-** You can only eat if come from a lower node to a higher one. <br />

## Features: 

Each fruit has some features, such as: <br />

•	**Value-** how much the fruit worth. <br />
•	**Type-** a banana (represents by -1) or an apple (represents by 1). <br />
•	**Position-** 3D location on the graph . <br />


## The methods in the class:

***Getters:***<br />
**getValue()-** returns the value of the fruit.<br />
**getType()-** returns the type of the fruit (banana or apple). <br />
**getPos()-** returns the position of the fruit.<br />


***Setter:***<br />
**setPos(Point3D p)-** gets a string represents a position and converts to a 3D location.<br />

***toString():***<br />
**toString()-**  returns a string represents a fruit.<br />

***Comparator:***<br />
**compareTo(Fruit f)-** Compare 2 fruits by value.
