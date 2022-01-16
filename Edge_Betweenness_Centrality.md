Betweenness centrality of an edge is the ratio of shortest paths passing through an edge to total number of shortest paths in the graph (formula 3).<br><br>
![Edge Betweenness Centrality Formula](https://github.com/semihsolmaz/GraphPartitioning/blob/main/external_files/images/EdgeBeet-Formula.png)<br><br>
Where G is the graph that is partitioned, and e is an edge in G.
For the implementation edge betweenness centrality partitioning algorithm networkx.algorithms.centrality.edge_betweenness_centrality method is used to select edges with highest edge betweenness centrality for removal.<br><br>
![Edge Betweenness Centrality Partition Flowchart](https://github.com/semihsolmaz/GraphPartitioning/blob/main/external_files/images/edgebeet-FlowG.png)