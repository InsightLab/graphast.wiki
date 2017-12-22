# Quick Guide

> Note: this guide is for the Graphast version that is in the Develop branch

## Creating a graph
First of all, we must know that there are three basic structures in Graphast: Node, Edge and Graph.

So let's create a graph, in this case, one with 5 nodes and 7 edges:

```java
Graph g;
Node n0, n1, n2, n3, n4;
Edge e0, e1, e2, e3, e4, e5, e6;

g = new Graph();
n0 = new Node(0);
n1 = new Node(1);
n2 = new Node(2);
n3 = new Node(3);
n4 = new Node(4);
e0 = new Edge(1, 4);
e1 = new Edge(2, 4);
e2 = new Edge(0, 1);
e3 = new Edge(3, 1);
e4 = new Edge(2, 3);
e5 = new Edge(4, 3);
e6 = new Edge(3, 0);

g.addNodes(n0, n1, n2, n3, n4);
g.addEdges(e0, e2, e4, e1, e6, e5, e3);
```
> Note: the Node's argument is an ID, the Edge's arguments are Node IDs