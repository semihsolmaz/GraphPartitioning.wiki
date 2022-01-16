Kernighan-Lin algorithm starts with equal arbitrary partitions and swaps the nodes between partitions that maximizes the gain (formula 2) to minimize edge cut between partitions. Number of swaps before giving up is given.<br>

`Gain of Swap=(|Cut edges of a|-|Uncut edges of a|)+ (|Cut edges of b|-|Uncut edges of b|) - (# of edges between a and b) `

Where a and b are the vertices to be swapped. Cut edges of a vertex is the number of edges that are cut for the initial partition designation. Similarly, uncut edges are edges that is inside the initial partition.
networkx.algorithms.community.kernighan_lin.kernighan_lin_bisection method is used to get partitions based on Kernighan-Lin algorithm.<br>

![Kerbighan-Lin Flowchart](https://github.com/semihsolmaz/GraphPartitioning/blob/main/external_files/images/KerLin-FlowG.png)

