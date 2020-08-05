# Super Basic Graph Data Structure Wiki!

Welcome to the wiki. This will detail the classes and hopefully be a place that verifies any points that aren't too clear in code. I'm attempting to keep the code as self-explanatory as possible, however I understand that there will be points where things may be a little confusing.

# Classes
## IGraph
IGraph is an abtraction of all the graphs that will be added. It contains the method stubs for adding edges, traversal functions etc.

## GraphNode<TNodeDataType>
A wrapper around the data being stored for the node. Will probably mark this as abstract at some point too so people can make their own implementations of the graph node. Contains a constructor which takes in TNodeDataType data and stores it within the node.

## BasicAdjacencyGraph<TNodeDataType>
A basic implementation of IGraph. Stores nodes in an adjacency list. As of version 0.2, it uses djikstra's algorithm for path-finding. Will be updating it later for A* and other path-finding methods.

## PriorityQueue<TItem>
A basic implementation of a priority queue, that allows for sorting based on IComparable interfaces and sorting methods.

# Credits
Credit for this goes to https://www.geeksforgeeks.org/graph-data-structure-and-algorithms/. It has an extensive variety of information on different graph topics and from those I was able to create this basic implementation.
