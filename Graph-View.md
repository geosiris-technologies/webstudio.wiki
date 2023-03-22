The graph view allows to visualize the relations between energyml objects of the workspace.

# Update data

The first view of the graph will be empty. To avoid unnecessary requests to the Webstudio backend, the update of the graph data must be triggered manually by clicking on the **Update data from EPC** button.

Before data update :
![empty-graph](https://github.com/geosiris-technologies/webstudio/blob/main/doc/image/graph/interface_modal_graph_empty.png)

After data update :
![empty-graph-loaded](https://github.com/geosiris-technologies/webstudio/blob/main/doc/image/graph/interface_modal_graph_loaded.png)

When graph data has been updated, a **FIRP** list is shown on the right side. Every type of entity (Feature/Interpretation/Representation/Property/Others) has its own color. The color corresponds to nodes color inside the graph.

Every type can be expanded to see the corresponding elements : 
![empty-graph-loaded-expanded](https://github.com/geosiris-technologies/webstudio/blob/main/doc/image/graph/interface_modal_graph_loaded_expanded.png)

# Visualize objects in the graph :

Objects can be added in the graph by checking them from the *FIRP* list view, or directly with their *Uuid* with the top "search bar". 
![one-node-graph](https://github.com/geosiris-technologies/webstudio/blob/main/doc/image/graph/interface_modal_graph_loaded_expanded_import_search.png)

A node with a dotted border means that some of its related objects are not currently visualised in the graph.
![partial-graph](https://github.com/geosiris-technologies/webstudio/blob/main/doc/image/graph/interface_modal_graph_loaded_expanded_nodes.png)

Here the node named "[R]_depthVolve_F3_2011" has other related object not currently shown in the graph.
A **double click** on this node will add to the graph every missing related objects (if present in the workspace).

![full-graph](https://github.com/geosiris-technologies/webstudio/blob/main/doc/image/graph/interface_modal_graph_loaded_expanded_nodes_all.png)


# Nodes position :

The graph can be reshaped automatically with the **Automate nodes position** button.



