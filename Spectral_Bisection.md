Spectral bisection is a minimization problem in its essence. Considering a graph with n nodes, the goal is to minimize the edge cut (formula 1) when half of the nodes are labeled as “1” while the others labeled as “-1”.<br><br>
![Edge Cut](https://github.com/semihsolmaz/GraphPartitioning/blob/main/external_files/images/Spectral-EdgeCut-Formula.png)

Where i and j are vertices and x_i is -1 or 1 according to partition of vertex.
For the spectral bisection algorithm implementation networkx.linalg.algebraicconnectivity.spectral_ordering method is used get the node list ordered according to Fiedler vector of graph.<br>

![Spectral Bisection Flowchart](https://github.com/semihsolmaz/GraphPartitioning/blob/main/external_files/images/SpectralBisec-FlowG.png)

