To load a graph stored in the *trivial graph format* use the following syntax format:
```java
// Create the graph loader
TGFLoader tgfl = new TGFLoader();

// Call the method to load the graph, returns the graph type as specified by the integer argument
// and the boolean tells the parser if the graph should be directed or not.
Graph<Integer, Edge> graph = tgfl.loadTrivialGraphFile(0, false);

// Use the graph as desired
System.out.println(graph.getVertexCount());
```
To load a graph using the *GraphML* format use the following format:

```java
// Create the GraphML parser, and have it return the graph, type specified by the integer argument 
GraphMLReader graphBuilder = new GraphMLReader();
Graph<Vertex, Edge> graph = graphBuilder.loadGraphFile(0);
```
**Important**

Using either loader, the JUNG2 Graph class, and Edge class are members of external packages that must be imported into the script. Use the Build Tools to select the packages: 

`core.components` for the Edge class and `algorithms.graphloader` from the provided library

`edu.uci.ics.jung.graph` from JUNG2 packages for the Graph class