This class helps us to export a KML file from our game.<br />


This class helps us to export a KML file from our game.

Object variables:



int scenario: the scenario of the game.
StringBuilder content: the content of the file.
Constructors and methods implemented:
private KML_Logger(int scenario): private constructor for Singelton use and initialize the beginning of the file.
public void start(): initiate the beginning of the file by scenario number.
public void addPlacemark(Point3D coordinate, String obj_type): add placemark in KML file.
public void end(): closing the file.
public void export(): writing to a file.
public static KML_Logger getInstance(int scenario): static function that creates a only one object of KML_Logger type. (Singelton Design Pattern)

