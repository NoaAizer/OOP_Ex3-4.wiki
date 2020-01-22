This class represents using MySQL Data-Base.<br />

## Features: 
*       **numOfGames-** . <br />
*       **highestLevel-** . <br />
•	**highestGrades-** . <br />
•	**positions-** . <br />
•	**passedLevels-**  . <br />


## The methods in the class:

**main()-** Simple main for demonstrating the use of the Data-base.<br />
**initPassedLevel()-** Initialize the Hash-Map with the levels conditions. <br />
**printLog()-** simply prints all the games as played by the users (in the database).<br />
**getKML(int id, int level)-** returns the KML string as stored in the database (userID, level).<br />
***getDetails(int id)-*** returns the user statistics stored in the database (id represents the given user ID).<br />
**getPositions-**  returns the user positions stored in the database (id represents the given user ID).<br />
**allUsers()-** returns the list of all users.