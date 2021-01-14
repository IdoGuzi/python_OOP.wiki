##  Classes 
## NodeData(inside DiGraph)
represent a node of our graph, attributes:
* node_id - unique id for any node
* pos - geolocation position
* weight - for the algorithms
* tag - for the algorithms
### main functions:
__init__() - constractor

## GeoLocation(inside DiGraph)
represent location in a 3d space - we use it in order to locate our vertices and edges, attributes:
* x -x ax 3d point 
* y -y ax 3d point 
* z -z ax 3d point
## DiGraph
main class represent our w&d graph, attributes:
* v -vertices at the graph
* nodeSize
* edgeSize
* mc
* nei_nodes_in- for a given nodes, we get a dictionary represent is inside neibhors
* nei_nodes_out- for a given nodes, we get a dictionary represent is out neibhors
### main(!) functions:
* v_size() - nodes size
* e_size() - edges size
* get_all_v() ->dictionary 
* add_node() 
* add_edge() 
* all_out_edges_of_node(node_id) - getting the all edges of a given node
* remove_node(node_id: int) 
* remove_edge(node_id1:int, node_id:int) 






## GraphAlgo
attribute: graph (for algorithm purpose) 
### main(!) functions/algorithms:
* load_from_json()
* save_to_json()
* connected_component(id)
* connected_components()
* shortest_path(id1,id2)
* dijkstra(src: int)
* graph_plot()
### Not important classes such as tests. Read documentation in the file if needed