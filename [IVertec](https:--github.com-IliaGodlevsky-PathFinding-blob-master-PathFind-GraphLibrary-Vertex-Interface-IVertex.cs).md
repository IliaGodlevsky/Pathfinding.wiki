### [IVertec.cs](https://github.com/IliaGodlevsky/PathFinding/blob/master/PathFind/GraphLibrary/Vertex/Interface/IVertex.cs)

IVertex is an interface for all vertices in project. If you want algorithm to work correctly, you must realize that interface in class, that suppose to be a vertex class. 
The IVertex interface includes
* bool IsEnd {get;set;} property. If vertex is consider to be the destination vertex this property must be set to true. Algorithm will stop, when find a vertex which is the destination vertex.
* bool IsObstacle {get;set;} property. If vertex is consider to be an obstacle and you want algorithm to ignore such obstacles in the [[Pathfinding]](pathfinding), you must set this property to true.
