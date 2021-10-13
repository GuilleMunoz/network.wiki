Welcome to the Documentation of this project.

# Data Structures

### Graph

The main class, Graph, is where the data structure core is implemented.
The most commonly used representation of a graph are:
- Adjacency matrix
- Adjacency list

The former has a space complexity of `O(N^2)` whereas the latter's complexity is `O(E)` (where `E` is the number of edges).
Only considering space, the main advantage of the matrix representation is that the matrix can be stored in a continuous array in memory.

The main advantage of the matrix representation is that the complexity of checking whether an edge between two nodes exists
is `O(1)` while the complexity of the other is `O(N)`.
On the opposite, adding a node to the graph has a complexity of `O(N)` for the matrix form and `O(1)` for the alternative.

For this project, we decide to represent graphs with adjacency list representation.

### Edge

A class used to represent edges in a graph: 
- A source node
- A destination node
- Weight