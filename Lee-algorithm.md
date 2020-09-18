**Informal description**

1. [Place the vertex from which the pathfinding starts in the empty queue](https://github.com/IliaGodlevsky/PathFinding/blob/252d6f2b1ebf093da328e1a3c655daf6468e5628/PathFind/GraphLibrary/PathFindingAlgorithm/LeeAlgorithm.cs#L36).
2. Extract vertex from the head of the queue and [mark it as visited](https://github.com/IliaGodlevsky/PathFinding/blob/252d6f2b1ebf093da328e1a3c655daf6468e5628/PathFind/GraphLibrary/PathFindingAlgorithm/LeeAlgorithm.cs#L68).
* If vertex is the target vertex, then [complete the pathfinding with "success"](https://github.com/IliaGodlevsky/PathFinding/blob/252d6f2b1ebf093da328e1a3c655daf6468e5628/PathFind/GraphLibrary/PathFindingAlgorithm/LeeAlgorithm.cs#L38).
* Otherwise, all neighbours of vertex that are not yet visited and are not in the queue [must be added to the end of the queue](https://github.com/IliaGodlevsky/PathFinding/blob/252d6f2b1ebf093da328e1a3c655daf6468e5628/PathFind/GraphLibrary/PathFindingAlgorithm/LeeAlgorithm.cs#L50).
3. If the queue is empty, then all vertices of the graph have been scanned, therefore, the target vertex is unreachable from the initial one; 
end the pathfinding with the result "failure".
4. Return to item 2.

***

**Formal description** : 
[**LeeAlgorithm.cs**](https://github.com/IliaGodlevsky/PathFinding/blob/master/PathFind/GraphLibrary/PathFindingAlgorithm/LeeAlgorithm.cs)