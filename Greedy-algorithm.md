**Informal description**

Using a greedy algorithm, expand the first neighbour of the vertex. After a neighbour is generated:

* If the neighbour's heuristic is better than vertex's, the neighbour is set at the front of the stack, and the loop restarts.

* Else, the neighbour is not inserted into the stack. The procedure will evaluate the remaining neighbours (if any) of the vertex.

***

**Formal description** : 

[GreedyAlgorithm.cs](https://github.com/IliaGodlevsky/PathFinding/blob/master/PathFind/Algorithm/PathFindingAlgorithms/DepthFirstAlgorithm.cs)