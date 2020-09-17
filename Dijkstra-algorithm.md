**Informal description**

Let the node at which we are starting be called the initial node. Let the distance of node Y be the distance from the initial node to Y. Dijkstra's algorithm will assign some initial distance values and will try to improve them step by step.

1. Mark all vertices unvisited. Create a set of all the unvisited vertices.
2. Assign to every vertice a tentative distance value: set it to zero for our initial vertex and to infinity for all other nodes. Set the initial node as current.
3. For the current vertex, consider all of its unvisited neighbours and calculate their tentative distances through the current vertex. Compare the newly calculated tentative distance to the current assigned value and assign the smaller one. For example, if the current vertex A is marked with a distance of 6, and the edge connecting it with a neighbour B has length 2, then the distance to B through A will be 6 + 2 = 8. If B was previously marked with a distance greater than 8 then change it to 8. Otherwise, the current value will be kept.
4. When we are done considering all of the unvisited neighbours of the current vertex, mark the current node as visited and remove it from the unvisited set. A visited vertex will never be checked again.
5. If the destination vertex has been marked visited (when planning a route between two specific vertices) or if the smallest tentative distance among the nodes in the unvisited set is infinity (when planning a complete traversal; occurs when there is no connection between the initial vertex and remaining unvisited vertices), then stop. The algorithm has finished.
6. Otherwise, select the unvisited vertex that is marked with the smallest tentative distance, set it as the new "current vertex", and go back to step 3.

When planning a route, it is actually not necessary to wait until the destination node is "visited" as above: the algorithm can stop once the destination node has the smallest tentative distance among all "unvisited" nodes (and thus could be selected as the next "current").

***

**Formal description** : [DijkstraAlgorithm.cs](https://github.com/IliaGodlevsky/PathFinding/blob/master/PathFind/GraphLibrary/PathFindingAlgorithm/DijkstraAlgorithm.cs)