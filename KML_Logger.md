This class helps us to export a **KML file** from our game.<br />

## Features: 

Each KML_file has some features, such as: <br />

•	**StringBuilder info-** the info of the file. <br />
•	**stage-** the stage of the game. <br />
•	**gameLong-** ךength of game (30 or 60 seconds). <br />

## The methods in the class:

**KML_Logger(int stage, long tine)-** Create a KML file of the given game.<br />
**getInfo()-** The written file text. <br />
**start()-** Starts write the KML file by stage number.<br />
**addEdge(Point3D p1, Point3D p2)-** Adds the edges of the graph to the KML, (p1 is source node and p2 is destination node).<br />
**addPlaceMark(String id, Point3D location)-** Adds an element to the KML, (id represents the type of the element and location of the element on the map). <br />
**kmlEnd()-** Save KML to a file.<br />