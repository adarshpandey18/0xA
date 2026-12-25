**Level:** Advanced. Less common in interviews.

- **Bridge:** an edge that splits the graph if removed (undirected).
- **Articulation point:** a node that splits the graph if removed.
- **Strongly Connected Component (SCC):** a group where every node can reach every other (directed).

## Idea (Tarjan)

- `time[x]` = when DFS first reached x.
- `low[x]` = the earliest time that x or its subtree can go back to.
- Edge `a → b` is a **bridge** if `low[b] > time[a]`: b's side has no other way back.

## Kosaraju for SCC

1. DFS the graph. Save nodes when they finish.
2. Turn all edges around.
3. DFS in reverse finish order. Each DFS = one SCC.

```java
import java.util.*;

public class Main {
    static int clock;

    static void bridges(List<List<Integer>> g, int node, int parent, int[] time, int[] low, List<String> out) {
        time[node] = low[node] = ++clock;
        for (int next : g.get(node)) {
            if (next == parent) continue;
            if (time[next] != 0) { low[node] = Math.min(low[node], time[next]); continue; }
            bridges(g, next, node, time, low, out);
            low[node] = Math.min(low[node], low[next]);
            if (low[next] > time[node]) out.add(node + "-" + next);
        }
    }
    static void finish(List<List<Integer>> g, int node, boolean[] seen, Deque<Integer> done) {
        seen[node] = true;
        for (int next : g.get(node)) if (!seen[next]) finish(g, next, seen, done);
        done.push(node);
    }
    static int countScc(int n, int[][] edges) {
        List<List<Integer>> g = empty(n), back = empty(n);
        for (int[] e : edges) { g.get(e[0]).add(e[1]); back.get(e[1]).add(e[0]); }
        Deque<Integer> done = new ArrayDeque<>();
        boolean[] seen = new boolean[n];
        for (int i = 0; i < n; i++) if (!seen[i]) finish(g, i, seen, done);
        seen = new boolean[n];
        int count = 0;
        for (int node : done) if (!seen[node]) { count++; finish(back, node, seen, new ArrayDeque<>()); }
        return count;
    }
    static List<List<Integer>> empty(int n) {
        List<List<Integer>> g = new ArrayList<>();
        for (int i = 0; i < n; i++) g.add(new ArrayList<>());
        return g;
    }
    public static void main(String[] args) {
        List<List<Integer>> g = empty(4);
        for (int[] e : new int[][]{{0, 1}, {1, 2}, {2, 0}, {1, 3}}) { g.get(e[0]).add(e[1]); g.get(e[1]).add(e[0]); }
        List<String> out = new ArrayList<>();
        bridges(g, 0, -1, new int[4], new int[4], out);
        System.out.println("Bridges " + out);
        System.out.println("SCC " + countScc(5, new int[][]{{0, 1}, {1, 2}, {2, 0}, {2, 3}, {3, 4}}));
    }
}
```

**Output**

```text
Bridges [1-3]
SCC 3
```

- This bridge code expects at most one edge between two nodes.

## Practice

- [ ] [1192. Critical Connections in a Network](https://leetcode.com/problems/critical-connections-in-a-network/) · Hard
- [ ] [1568. Minimum Number of Days to Disconnect Island](https://leetcode.com/problems/minimum-number-of-days-to-disconnect-island/) · Hard
- [ ] [802. Find Eventual Safe States](https://leetcode.com/problems/find-eventual-safe-states/) · Medium

**Remember:** "Critical connection" → bridge → Tarjan.
