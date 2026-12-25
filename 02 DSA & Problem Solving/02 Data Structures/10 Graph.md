**Definition:** A graph is a set of points (**nodes**) joined by lines (**edges**). Maps, friends and course order are graphs.

|Word|Meaning|
|---|---|
|Directed / undirected|One-way / two-way edges|
|Weighted|Edges have a cost|
|Cycle|You can come back to the start|
|Connected|Every node can be reached|
|DAG|Directed, no cycle|
|Degree|Number of edges on a node|
|Tree|Connected, no cycle, n − 1 edges|

## How to Store

|Way|Space|Good for|
|---|---|---|
|**Adjacency list**|$O(V + E)$|Most problems|
|Adjacency matrix|$O(V^2)$|Small or dense graphs, Floyd-Warshall|
|Edge list|$O(E)$|Kruskal, Bellman-Ford|
|Grid|–|Each cell is a node; 4 neighbours|

V = nodes, E = edges.

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        int n = 4;
        int[][] edges = {{0, 1}, {0, 2}, {1, 2}, {2, 3}};
        List<List<Integer>> graph = new ArrayList<>();
        for (int i = 0; i < n; i++) graph.add(new ArrayList<>());
        for (int[] e : edges) {
            graph.get(e[0]).add(e[1]);
            graph.get(e[1]).add(e[0]); // remove this line for a directed graph
        }
        System.out.println(graph);
    }
}
```

**Output**

```text
[[1, 2], [0, 2], [0, 1, 3], [2]]
```

## Which Algorithm? ⭐

|Question|Use|
|---|---|
|Visit all, count groups|[[01 BFS & DFS]] or [[11 Union Find]]|
|Shortest path, no weights|BFS|
|Shortest path, weights ≥ 0|[[03 Dijkstra]]|
|Weights are only 0 or 1|0-1 BFS ([[03 Dijkstra]])|
|Negative weights, or at most K stops|[[04 Bellman-Ford & Floyd-Warshall]]|
|All pairs, small n|Floyd-Warshall|
|Order with "must come before"|[[02 Topological Sort]]|
|Connect all at the lowest cost|[[05 Minimum Spanning Tree]]|
|Edges added one by one, same group?|[[11 Union Find]]|
|Critical edge|[[06 Bridges & Strongly Connected Components]]|

## Spot a Hidden Graph

- **State = node, move = edge.** Word Ladder: word = node, one letter change = edge.

## Practice

- [ ] [1971. Find if Path Exists in Graph](https://leetcode.com/problems/find-if-path-exists-in-graph/) · Easy
- [ ] [997. Find the Town Judge](https://leetcode.com/problems/find-the-town-judge/) · Easy
- [ ] [841. Keys and Rooms](https://leetcode.com/problems/keys-and-rooms/) · Medium
- [ ] [133. Clone Graph](https://leetcode.com/problems/clone-graph/) · Medium
- [ ] [547. Number of Provinces](https://leetcode.com/problems/number-of-provinces/) · Medium
- [ ] [1466. Reorder Routes to Make All Paths Lead to the City Zero](https://leetcode.com/problems/reorder-routes-to-make-all-paths-lead-to-the-city-zero/) · Medium

**Remember:** First say what a node is and what an edge is. Then choose the algorithm.
