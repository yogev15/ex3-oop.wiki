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

* getKey - returns the id of the vertex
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

**DiGraph:**

**variables:**

* nodeSize - the number of vertexes in the graph
* edgeSize - the number of edges in the graph
* mc - number of changes that the graph did
* graphDict - a dictionary of the nodes in the graph(id is the key and the value is the vertex)

**methods:**

* v_size - returns the number of vertices in the graph	
* e_size - returns the number of edges in the graph	
* get_mc - returns the number of modification done on this graph	
* add_edge - adds an edge to the graph	
* add_nod - adds a vertex to the graph		
* remove_node - removes a node from the graph	
* remove_edge - removes an edge from the graph	
* getNode - a method that returns a Node object by given a specific key
* all_out_edges_of_node - returns a dictionary of all the nodes connected from a specific Node	
* all_in_edges_of_node - returns a dictionary of all the nodes connected to a specific Node	
* get_all_v - returns a dictionary of all the nodes in the graph

**GraphAlgo:**

**variables:**

* graph - a Digraph variable

**methods:**

get_graph - The directed graph on which the algorithm works on	
load_from_json - A method that loads the current graph from a json file	
save_to_json - A method that saves the current graph to a json file	
shortest_path - returns a list of vertexes id's of the shortest path from node id1 to node id2 using Dijkstra's Algorithm (as a different method)	
connected_component - returns a list of the strongly Connected Component of a node in the graph
connected_components - returns a list of list of the all strongly Connected Component in the graph
plot_graph - plots the graph to graph images