### [IVertex.cs](https://github.com/IliaGodlevsky/PathFinding/blob/master/PathFind/GraphLibrary/Vertex/Interface/IVertex.cs)

***

IVertex is an interface for all vertices in project. If you want algorithm to work correctly, you must realize that interface in class, that suppose to be a vertex class. 
The IVertex interface includes
* bool IsEnd {get;set;} property. If vertex is considered to be the destination vertex this property must be set to true. Algorithm will stop, when find a vertex which is the destination vertex.
* bool IsObstacle {get;set;} property. If vertex is considered to be an obstacle and you want algorithm to ignore such obstacles in the [pathfinding](Pathfinding), you must set this property to true.
* bool IsStart{get;set;} property. If a vertex is considered to be a start of [pathfinding](Pathfinding) this property must be set to true.
* bool IsVisited{get;set;} property. In all vertices, that during the [pathfinding](Pathfinding) was visited, this property will be set to true. Algorithm will not visited such a vertex again.