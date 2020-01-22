This class represents using MySQL Data-Base.<br />

There are 2 Data-Bases used int this class:<br />
1. **Users-** Contains all the game users and their id.<br />
2. **Logs-** Contains the data of all the users games.<br />

Each row in the data base represents a game of a user: <br />
User ID, level ID , amount of moves were made in the game, the score earned in the game and the date the user played .<br />

## Features: 

There are some features in that class represents data about a given user (by his ID).<br />

•       **Number Of Games-** The amount of games he has played. <br />
•      **Highest Level-** The highest level he has reached. <br />
•	**Highest Grades-** The highest grades he got in each level. <br />
•	**Positions-** The positions in each on of the 11 levels. . <br />
•	**Passed Levels-** A data structure that contains the minimum score and the maximum number of moves a user has to<br />                     make in order pass the levels. <br />

## The methods in the class:

**main()-** Simple main for demonstrating the use of the Data-base.<br />
**initPassedLevel()-** Initialize the Hash-Map with the levels conditions. <br />
**printLog()-** simply prints all the games as played by the users (in the database).<br />
**getKML(int id, int level)-** returns the KML string as stored in the database (userID, level).<br />
**getDetails(int id)-** returns the user statistics stored in the database of the given user:<br /> 
* Amount of games.<br />
* The current level he reached.<br />
* The best grades in each on of the 24 levels.<br />

**getPositions-**  Returns the user positions in each one of the 11 stages from the data stored in the database.<br />
**allUsers()-** Returns the list with all the game users ids.