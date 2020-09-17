### [IVertex.cs](https://github.com/IliaGodlevsky/PathFinding/blob/master/PathFind/GraphLibrary/Vertex/Interface/IVertex.cs)

***

IVertex is an interface for all vertices in project. If you want algorithm to work correctly, you must realize that interface in class, that suppose to be a vertex class. 
The IVertex interface includes

* bool IsEnd {get;set;} property. If vertex is considered to be the destination vertex this property must be set to true. Algorithm will stop, when find a vertex which is the destination vertex.

* bool IsObstacle {get;set;} property. If vertex is considered to be an obstacle and you want algorithm to ignore such obstacles in the [pathfinding](Pathfinding), you must set this property to true.

* bool IsStart{get;set;} property. If a vertex is considered to be a start of [pathfinding](Pathfinding) this property must be set to true.

* bool IsVisited{get;set;} property. In all vertices, that during the [pathfinding](Pathfinding) was visited, this property will be set to true. Algorithm will not visite such a vertex again.

* int Cost{get;set;} property. It is the cost of vertex. This number also is displayed on graph field.

* List<IVertex> Neighbours {get;set;} property. Contains vertices that surrounds vertex.

* double AccumulatedCost {get;set;} property. This is the cost, that consists of all the sum of costs of vertices from start vertex to this vertex.

* Position Position {get;set;} property. A cartesian coordinates of vertex on the graph

* IVertex ParentVertex {get;set;} property. A link to a neighbour vertex with the smallest accumulated cost. This information is needed to restore the path

* VertexDto Dto {get;} property. A truncated information about the vertex. Is used for serialization

* Other methods to colorize vertex on graph.
