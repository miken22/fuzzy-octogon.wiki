Currently graphs stored in the following formats can be loaded in a script:

* [Trivial Graph Format](https://en.wikipedia.org/wiki/Trivial_Graph_Format) (.tgf)
* [GraphML](https://en.wikipedia.org/wiki/GraphML) (.graphml)

Below are two examples of graph files that represent the Complete Graph K3

![k3](https://upload.wikimedia.org/wikipedia/commons/2/26/Complete_Graph_K3.svg)

###Trivial Graph Format Example

    1
    2
    3
    #
    1 2
    1 3
    2 3

Represents the complete graph K3.

###GraphML Example

     <?xml version="1.0" encoding="UTF-8"?>
     <graphml xmlns="http://graphml.graphdrawing.org/xmlns"  
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://graphml.graphdrawing.org/xmlns 
         http://graphml.graphdrawing.org/xmlns/1.0/graphml.xsd">

     <key id="d0" for="node" attr.name="color" attr.type="string">
        <default>yellow</default>
     </key>
     <key id="d1" for="edge" attr.name="weight" attr.type="double"/>

     <graph id="G" edgedefault="undirected">

         <node id="n0">
             <data key="d0">green</data>
         </node>
         <node id="n1"/>
         <node id="n2">`
             <data key="d0">blue</data>`
         </node>

         <edge id="e0" source="n0" target="n1">
             <data key="d1">1.0</data>
         </edge>
         <edge id="e1" source="n0" target="n2">
              <data key="d1">1.0</data>
         </edge>
         <edge id="e2" source="n1" target="n2">
              <data key="d1">2.0</data>
         </edge>
     </graph>
    </graphml>

___

###Loading a Graph:

To load a graph stored in the *trivial graph format* use the following syntax format:

    // Create the graph loader
    TGFLoader tgfl = new TGFLoader();

    // Call the method to load the graph, returns the graph type as specified by the integer argument
    Graph<Integer, Edge> graph = tgfl.loadTrivialGraphFile(0, false);

    // Use the graph as desired
    System.out.println(graph.getVertexCount());

To load a graph using the *GraphML* format use the following format:

    // Create the GraphML parser, and have it return the graph, type specified by the integer argument 
    GraphMLReader graphBuilder = new GraphMLReader();
    Graph<Vertex, Edge> graph = graphBuilder.loadGraphFile(0);

**Important**

Using either loader, the JUNG2 Graph class, and Edge class are members of external packages that must be imported into the script. Use the Build Tools to select the packages: 

`core.components` for the Edge class and `algorithms.graphloader` from the provided library

`edu.uci.ics.jung.graph` from JUNG2 packages for the Graph class