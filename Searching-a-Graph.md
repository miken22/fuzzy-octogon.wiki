The packaged library include some common graph search algorithms. 

###Breadth/Depth First Searches

These searches are implementations of an uniformed search. There are two methods that can be used to run BFS/DFS, *search(graph, root)* or *visualizeSearch(graph, root)*. Below is a simple example to illustrate how you can apply BFS to a graph.

```java
GraphMLReader gml = new GraphMLReader();
Graph<Vertex, Edge> graph = gml.loadGraphFile(0); // Load as default graph type, sparse graph.

BreadthFirstSearch bfs = new BreadthFirstSearch();
Vertex root = graph.getVertices().iterator().next(); // Pick first vertex iterator points to as root
List<Vertex> results = bfs.search(graph, root);
```

###Uniform Cost Search

A simple, partially informed search algorithm. Assuming we continue using the script from above, a goal vertex must be determined for the search. We will continue the script below.

```java
UniformCostSearch<Vertex, Edge> ucs = new UniformCostSearch<>();
Vertex goal = results.get( results.size() - 1 );
results = ucs.search(graph, root, goal);
```

###Informed Search Algorithms

*Currently under development. There is an A** *implementation that can be used in a manner similar to the Uniform Cost Search, however I would suggest not using it for now.*