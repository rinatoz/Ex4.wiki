The following methods are implemented in KML Logger class:
* KML_logger() - single constractor which constructs the header or beggining of the kml file structure - see code for more info. 
* Styleid(FileWriter fw,String styleid) - this function sets the icons of the kml (in our case it is apple,banana and robot icons). 
* fillFruit(FileWriter fw,String position,String fruit) - here we add the fruits to the file one by one while game is running. 
* fillPlacemark(FileWriter fw,String position) - adds the movements that is need to be done to the file one by one while game is running. 
* fillNodes(FileWriter fw,String position) - fills the nodes of the graph.
* fillEdges(FileWriter fw,String coordinates) - fills the edges of all the graph (the RED line in the final KML file).
* openKMLFolder(FileWriter fw,String foldername,String description) - opens a folder provided by foldername and fills a description by a description string. 
* closeKMLFolder(FileWriter fw) - closes the last