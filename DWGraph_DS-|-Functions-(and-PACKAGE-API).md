## Don't miss our rich javaDoc documents!! In this projects DOCS directory.
## Has this graphs whole functions described.

**This project's weighted directed graph functions include:**

* save()- Saving the graph into a file
* load()- Loading a graph from a file
* shortestPath()- Find the lighted (the minimal weight of edges) path between two nodes using Dijkstra's algorithm, implemented by a queue
* shortestPathDist()- Returning the shortest path's between two nodes weight
* add(node_data node)- Adding nodes to a graph
* remove(node_data node)- Removing nodes from a graph
* AddEdge(node_data src, node_data dest)- #tochange- Adding neighbors to nodes in the graph- meaning creating an edge between two nodes, starting from the src node to the       dest node
* RemoveEdge(node_data src, node_data dest)- Removing neighbors to nodes in the graph- meaning creating an edge between two nodes, starting from the src node to the dest node
* Receiving the neighbors of a particular junction
* setInfo()- Adding information to the nodes themselves, in two information values ("variables") for each node
* isConnected()- Checking the connectivity of the graph, is it a connected graph or not.
* copy()- Deep copy of a graph

##This graph is the "star" of the package API.
![api](https://github.com/Dvir-Segal/Ex2OopUpdate/blob/master/Pictures/javadocs/API%20-%20DWGRAPH%20and%20gameService/package%20API.PNG)

##Package API's hierarchy
![a](https://github.com/Dvir-Segal/Ex2OopUpdate/blob/master/Pictures/javadocs/API%20-%20DWGRAPH%20and%20gameService/package%20hirarchy.PNG)

## Functions:
![java_doc1](https://github.com/Dvir-Segal/Ex2OopUpdate/blob/master/Pictures/javadocs/API%20-%20DWGRAPH%20and%20gameService/DWGraph_DS.PNG)

Tests of this graph include:

## DWGraph_DS test:
![java_doc2](https://github.com/Dvir-Segal/Ex2OopUpdate/blob/master/Pictures/javadocs/API%20-%20DWGRAPH%20and%20gameService/DWGraph_%20DS%20test.PNG)

##Interface directed_weighted graph (of DWGraph_DS CLASS)
![a](https://github.com/Dvir-Segal/Ex2OopUpdate/blob/master/Pictures/javadocs/API%20-%20DWGRAPH%20and%20gameService/dw_directed_graph%20javadoc.PNG)

## Interface of graph algo:
![a](https://github.com/Dvir-Segal/Ex2OopUpdate/blob/master/Pictures/javadocs/API%20-%20DWGRAPH%20and%20gameService/dw_graph_algo.PNG)

## DWGraph_Algo- the graphs' algorithms class-
![java_doc2](https://github.com/Dvir-Segal/Ex2OopUpdate/blob/master/Pictures/javadocs/API%20-%20DWGRAPH%20and%20gameService/dw%20Grapg%20Algo.PNG)

## DWGraph_Algo test:
![java_doc2](https://github.com/Dvir-Segal/Ex2OopUpdate/blob/master/Pictures/javadocs/API%20-%20DWGRAPH%20and%20gameService/AlgoTest.PNG)

# The graph is build from nodes, a bunch of (potenial) Node_Datas:
![java_doc2](https://github.com/Dvir-Segal/Ex2OopUpdate/blob/master/Pictures/javadocs/API%20-%20DWGRAPH%20and%20gameService/NodeData%20class.PNG)

## Node datas' test:
![a] (https://github.com/Dvir-Segal/Ex2OopUpdate/blob/master/Pictures/javadocs/API%20-%20DWGRAPH%20and%20gameService/NodeData%20test.PNG)

# The graph may contain EDGES- which means two nodes are connected in a certain direction.
We resemble it with:
## Inteface edge_data (of EdgeData CLASS)
![a](https://github.com/Dvir-Segal/Ex2OopUpdate/blob/master/Pictures/javadocs/API%20-%20DWGRAPH%20and%20gameService/edge_data.PNG)

## EdgeData CLASS
![a](https://github.com/Dvir-Segal/Ex2OopUpdate/blob/master/Pictures/javadocs/API%20-%20DWGRAPH%20and%20gameService/Edge%20Data.PNG)

## Game_Service inteface
![a](https://github.com/Dvir-Segal/Ex2OopUpdate/blob/master/Pictures/javadocs/API%20-%20DWGRAPH%20and%20gameService/game_service.PNG)

## edge_location interface
![a](https://github.com/Dvir-Segal/Ex2OopUpdate/blob/master/Pictures/javadocs/API%20-%20DWGRAPH%20and%20gameService/edge_location.PNG)

## Edge Location CLASS-
![a](https://github.com/Dvir-Segal/Ex2OopUpdate/blob/master/Pictures/javadocs/API%20-%20DWGRAPH%20and%20gameService/Edge%20Location.PNG)

##GeoLocation interface
![a](https://github.com/Dvir-Segal/Ex2OopUpdate/blob/master/Pictures/javadocs/API%20-%20DWGRAPH%20and%20gameService/geoLocation.PNG)

## GeoLocation CLASS-
resemble the location (x,y,z) in the 3D dimension of an edge, uses for the game
![a](https://github.com/Dvir-Segal/Ex2OopUpdate/blob/master/Pictures/javadocs/API%20-%20DWGRAPH%20and%20gameService/GeoLocation%20class.PNG)

##GeoLocation test
![a](https://github.com/Dvir-Segal/Ex2OopUpdate/blob/master/Pictures/javadocs/API%20-%20DWGRAPH%20and%20gameService/GeoLocation%20Test.PNG)

##
 
Got any additions/ comments? We would love to hear. 