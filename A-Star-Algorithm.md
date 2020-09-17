**Informal description**

At each iteration of its main loop, A* needs to determine which of its paths to extend. It does so based on the cost of the path and an estimate of the cost required to extend the path all the way to the goal. Specifically, A* selects the path that minimizes

**f(n)=g(n)+h(n)}f(n)=g(n)+h(n)**

where n is the next vertex on the path, g(n) is the cost of the path from the start vertex to current vertex, and h(n) is a heuristic function that estimates the cost of the cheapest path from current vertex to the destination vertex. 
A* terminates when the path it chooses to extend is a path from start to destination or if there are no paths eligible to be extended. 
The heuristic function is problem-specific. If the heuristic function is admissible, meaning that it never overestimates the actual cost to get to the goal, A* is guaranteed to return a least-cost path from start to destination. The algorithm estends [Dijkstra algorithm](https://github.com/IliaGodlevsky/PathFinding/wiki/Dijkstra-algorithm)
> in third item of dijkstra algorithm make next action : ...if the current vertex A is marked with a distance of 6, and the edge connecting it with a neighbour B has length 2, then the distance to B through A will be 6 + 2 + **_result of heuristic function_**...

**Formal description** : 

***

*[AStarAlgorithm.cs](https://github.com/IliaGodlevsky/PathFinding/blob/master/PathFind/GraphLibrary/PathFindingAlgorithm/AStarAlgorithm.cs)

*[AStarModified.cs](https://github.com/IliaGodlevsky/PathFinding/blob/master/PathFind/GraphLibrary/PathFindingAlgorithm/AStartModified.cs)