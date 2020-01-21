# Objects
* game_service game 
* DGraph g 
* Graph_Algo ga
* ArrayList<Robot> robots
* ArrayList<myFruits> fruits
* double maxX
* double maxY
* double minX
* double minY
* int scenario
* String type
* MyManageGame m1

# Constructors
* public MyGameGUI() - dipultive construtctor
* public MyGameGUI(game_serice game , DGraph g)

# functions
* public void limit() - helper function to building a GUI , check the limit of the final points (the minimum and maximum points)

* public void initGUI()- draw all (robots , fruits, and graph)

* public void drawS() - this function draws the scenario of the game.

* public void addRobots -this function accesses to the list of the robots on the game's server, adding to a list of robots in this class. (using Json reader)

* public void addFruits()-this function accesses to the list of the fruitss on the game's server, adding to a list of fruits in this class. (using Json reader)

* public void drawRobots ()- this function place each robot at the GUI screen , by using the point3D of the robot. 

* public void drawFruits ()- this function place each fruit at the GUI screen , by using the point3D of the fruit. 

* public void Mouse() - let the costumer choose start nodes to the robots.

* public void moveRobotsManual() - let the costumer move the robots by mouse,the game offers the neighboring vertices to the vertex the robot is on.

* public void run() -( implements Runable) , at the constructor the costumer choose type of game , this is the function that run the game. using threads.



![](https://scontent.fsdv3-1.fna.fbcdn.net/v/t1.0-9/82643907_2741991509201871_1537314721047248896_n.jpg?_nc_cat=104&_nc_ohc=XxtWDaN5EH0AX9-zfvH&_nc_ht=scontent.fsdv3-1.fna&oh=3bdd22d3b3e961a2d26f60072479c061&oe=5EA0E831)
