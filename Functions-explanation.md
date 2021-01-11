### Class : DiGraph  
This class implements GraphInterface functions which we will explain.  
but first a little bit about this class , it represents a directed weighted graph by few data structures  
the graph nodes are being saved at a dictionary that has key with nodes id and value of the node himself (we created him at NodeData Class), then we saved his edges at a dictionary as well that as a key he saves nodes id and each key has another dictionary as a value at that dictionary we find the node id as a key (the node that the first node is pointing at) and his value will be the weight of the edge, at the same way we saved another dictionary that shows for each node which nodes points on him.  
now we'll explain about he class functions :  
- `vsize()` : returns the number of nodes that are at the graph.  
- `esize()` : returns the number of edges that are at the graph.  
- `getallv()` : returns the dictionary we explained about above that saves all the graph nodes with the id at the keys and the nodes at the value.  
- `all_in_edges_of_node()` : returns a dict of all the nodes that the wanted node has edges to and the key is their id value is the weight of the edge.  
- `all_out_edges_of_node()` : returns a dict of all the nodes that the wanted node has edges from and the key is their id value is the weight of the edge.  
- `add_edge()` : return true if adding edge was successful, we add an edge by adding the dest to the dict of the src that insid the dict that saves the edges with value of the edge weight,  and we do it in the save way for the dict that saves the edges that go in a node but replace the src with dest.  
- `add_node()` : adds a node to the graph by creating a new node and adding it to the graph dict of nodes.  
- `remove_node()` : removing a node from the graph by deleting him from the graph dict of nodes then going on all his edges and removing it.  
- `remove_edge()` : removes a wanted edge between to nodes by deleting this edge from the dictionaries that saves the edges.  



### Class : GraphAlgo  
This class implements GrapAlgoInterface functions which we'll now explain.  
in this class we are using functions on the graphs we create.
- `shortest_path(id1: int, id2: int)` : returns a tuple with two elements one is the shortest distance that we can go from one wanted node to the other, and the second one is a list of nodes id's that we will need to go trough to get the distance we got.  
this function use dijkstra algorithm.  
- `connected_component(self, id1: int)` : returns the Strongly connected nodes with the wanted node at a list of nodes.  
- `connected_components()` : returns a list of lists of all the Strongly connected nodes at the graph.  
- `save_from_json()` : saves a graph as a json file.  
- `load_from_json()` : loads a json file into a new graph.   
  


### Class : network  
This class was made only to use networkX 