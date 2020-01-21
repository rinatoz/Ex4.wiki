The following methods are implemented in KML Logger class:
1.KML_logger() - single constractor which constructs the header or beggining of the kml file structure - see code for more info. 
2.Styleid(FileWriter fw,String styleid) - this function sets the icons of the kml (in our case it is apple,banana and robot icons). 
3.fillFruit(FileWriter fw,String position,String fruit) - here we add the fruits to the file one by one while game is running. 
4.fillPlacemark(FileWriter fw,String position) - adds the movements that is need to be done to the file one by one while game is running. 
5.fillNodes(FileWriter fw,String position) - fills the nodes of the graph.
6.fillEdges(FileWriter fw,String coordinates) - fills the edges of all the graph (the RED line in the final KML file).
7.openKMLFolder(FileWriter fw,String foldername,String description) - opens a folder provided by foldername and fills a description by a description string. 
8.closeKMLFolder(FileWriter fw) - closes the last