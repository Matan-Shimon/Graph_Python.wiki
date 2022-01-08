# DFS Algorithm logic
The algorithm logic is based on the following:
1) changing the node tag to 1.
2) going through all of his edges.
3) for each edge, the algorithm will call the DFS again with the dest key.
4) by that, the algorithm will go through all of the accesible nodes in a depth search from the specific node.

# Transpose Algorithm logic
The algorithm logic is based on the following:
1) copying the graph.
2) going through all of the edges.
3) for each edge, we are changing the direction of the edge (source and dest).
4) if both edges exist between two node (for both ways), we just swapping the weight between them.
5) if an edge exist only in one way we will remove the edge and create it in the opposite way.

# Is Connected Algorithm logic
The algorithm logic is based on the following:
1) copying the graph.
2) choosing a specific (random) node and running on the copied graph it DFS algorithm.
2) if theres a node in the copied graph that his tag didn't change to 1, then we return false.
3) if all nodes tag has been changed to 1, we will reset the nodes of the copied graph and perform a Transpose algorithm on the copied graph.
4) now we will perform again a DFS algorithm from the same node.
5) if there's a node with tag 0, we will return false, else, true.

# Dijkstra Algorithm logic
The algorithm logic is based on the following:
1) creating a priority queue.
2) adding the node to the queue.
3) going through all of his edges.
4) if the node dest tag of the specific edge is 0 we will add it to the queue.
5) calculting the weight of each node and updating it.
6) after going through all of his edges, we will change the source tag to 1.
7) by that, we will prevent from going back to a node that has already been "scanned".