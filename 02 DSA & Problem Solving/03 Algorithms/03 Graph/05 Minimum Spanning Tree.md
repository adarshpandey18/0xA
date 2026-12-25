**Definition:** A Minimum Spanning Tree (MST) connects **all** nodes with the lowest total cost and no cycle. It has V − 1 edges.

|Kruskal|Prim|
|---|---|
|Sort edges, take the cheapest that joins two groups|Grow from one node, take the cheapest edge to a new node|
|Uses [[11 Union Find]]|Uses a heap|
|$O(E \log E)$|$O(E \log V)$|
|Good for few edges|Good for many edges|

```java
import java.util.*;

public class Main {
    static int[] parent;
    static int find(int x) { return parent[x] == x ? x : (parent[x] = find(parent[x])); }

    static int kruskal(int n, int[][] edges) { // {a, b, cost}
        parent = new int[n];
        for (int i = 0; i < n; i++) parent[i] = i;
        int[][] sorted = edges.clone();
        Arrays.sort(sorted, Comparator.comparingInt(e -> e[2]));
        int total = 0, used = 0;
        for (int[] e : sorted) {
            int a = find(e[0]), b = find(e[1]);
            if (a == b) continue; // would make a cycle
            parent[a] = b;
            total += e[2];
            used++;
        }
        return used == n - 1 ? total : -1; // -1: cannot connect all
    }
    static int prim(int n, int[][] edges) {
        List<List<int[]>> g = new ArrayList<>();
        for (int i = 0; i < n; i++) g.add(new ArrayList<>());
        for (int[] e : edges) { g.get(e[0]).add(new int[]{e[1], e[2]}); g.get(e[1]).add(new int[]{e[0], e[2]}); }
        boolean[] in = new boolean[n];
        PriorityQueue<int[]> pq = new PriorityQueue<>(Comparator.comparingInt(x -> x[1]));
        pq.offer(new int[]{0, 0});
        int total = 0, used = 0;
        while (!pq.isEmpty()) {
            int[] cur = pq.poll();
            if (in[cur[0]]) continue;
            in[cur[0]] = true;
            total += cur[1];
            used++;
            for (int[] next : g.get(cur[0])) if (!in[next[0]]) pq.offer(next);
        }
        return used == n ? total : -1;
    }
    public static void main(String[] args) {
        int[][] edges = {{0, 1, 1}, {1, 2, 2}, {0, 2, 4}, {2, 3, 3}, {1, 3, 6}};
        System.out.println(kruskal(4, edges) + " " + prim(4, edges));
    }
}
```

**Output**

```text
6 6
```

- MST gives the lowest **total** cost. It does **not** give the shortest path between two nodes.

## Practice

- [ ] [1584. Min Cost to Connect All Points](https://leetcode.com/problems/min-cost-to-connect-all-points/) · Medium
- [ ] [1489. Find Critical and Pseudo-Critical Edges in Minimum Spanning Tree](https://leetcode.com/problems/find-critical-and-pseudo-critical-edges-in-minimum-spanning-tree/) · Hard

**Remember:** "Connect everything as cheaply as possible" → MST.
