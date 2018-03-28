Purpose
======================
* To calculate the quickest route from one point to another taken via user input and return an output of strings that will command the CrazyFlie
* To create a visual representation of the map

Classes
=======================

Graph.java - contains graph computation algorithms, graphical representation, node coordinates. Each door, intersection, corridor will be converted to a node.

Graph.Node.java - contains node information necessary for computing shortest path algorithm as well as coordinates

Graph.Edge.java - contains information about the distance of an edge and the angle with respect to east

MappingView.java - draws the visual representation of the graph on the Android canvas

MappingThread.java - separate thread that updates the canvas

Assumptions about the Map
==================================
* All edges are straight. There are no curves or arcs.
* All edges are on the same elevation. Edge weight does not consider incline/decline.
* Vertical mobility is not considered.
* Small obstacles, such as book cases or tables, are omitted in the map.
* The user will start at the first node of the map.

Updates
==================

### 2/8 - Graph Optimizations, Visual Representation

I am doing the visual representation of the map. I also optimized the djikstra's algorithm so that it uses an adjacency list instead of an adjacency matrix. This makes it also more compatible with other graph algorithms that we may need later.

Input format for calculating a route from src to dest is

x,y

where x and y are both integers

### 2/2 - Creating Graphical Representation

I finished the graphical representation of a map and created a test map where the drone can fly. The algorithm in finding the routing is done. The final output of Graph.java is a string consisting of directions that the drone must take to reach the destination. Each direction is separated by a line break and has the following format.

src -> dest : distance, angle

'src' is the source node. It's where the drone must be in order to properly take the direction
'dest' is the destination node. It's where the direction will take the dron.
'distance' refers to the distance needed to traverse. This is simply a numerical value. Its units are determined by the hardware.
'angle' is the absolute direction in which the drone must fly. This angle is with respect to the East which means
 
        East  -> 0 degrees
        North -> 90 degrees
        West  -> 180 degrees
        South -> 270 degrees

        Range: [0, 360)


Test Map:
        
         .....................................[E]...................
         ......................................|....................
         .........................[C]---[B]---[D]...................
         ................................|..........................
         ...............................[A].........................
         
         


There are still room for optimizations.