**Introduction**

here we will explain about our classes and the function they implement.
in our projects we have 3 classes: Node, DiGraph and GraphAlgo.

**Node:**

**variables:**
* id - a unique integer of every vertex
* nodesIn - a dictionary of nodes that are connected with the vertex ,id as key and weight as value of the edge 
* nodesOut - a dictionary of nodes that the vertex is connected to ,id as key and weight as value of the edge 
* position - every position has 3 values of 3D on a graph

**methods:**

getKey - returns the id of the vertex
* set_tag - sets the tag of each vertex	
* get_tag - returns the tag of each vertex	
* setPos - sets the position of each vertex within a tuple -> <x,y,z> 
* getPos - gets the position of each vertex
* getColor - returns the tag of each vertex (white if not visited, grey if visited, black if the algorithm is finished with the vertex
* setColor - sets the color of a vertex
* getWeight - returns the weight of the graph
* setWeight - sets the weight of the graph
* getParent - returns the vertex next way for shortest path
* setParent - sets the parent of a vertex