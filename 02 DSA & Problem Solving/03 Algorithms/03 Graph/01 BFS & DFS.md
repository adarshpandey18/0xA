**Definition:** Two ways to visit every node of a graph.

|BFS (Breadth First)|DFS (Depth First)|
|---|---|
|Goes level by level|Goes deep, then comes back|
|Uses a **queue**|Uses **recursion** or a stack|
|Gives the **shortest path** when edges have no weight|Good for paths, cycles, connected parts|

**Time:** $O(V + E)$ · **Space:** $O(V)$

```mermaid
flowchart LR
    A((0)) --- B((1))
    A --- C((2))
    B --- D((3))
    C --- D
```

From 0 → BFS: 0 1 2 3. DFS: 0 1 3 2.

## Implementation

```java
import java.util.*;

public class Main {
    static final int[][] DIRS = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};

    static List<Integer> bfs(List<List<Integer>> g, int start) {
        List<Integer> order = new ArrayList<>();
        boolean[] seen = new boolean[g.size()];
        Queue<Integer> q = new ArrayDeque<>(List.of(start));
        seen[start] = true;                      // mark when you ADD, not when you take
        while (!q.isEmpty()) {
            int node = q.poll();
            order.add(node);
            for (int next : g.get(node)) if (!seen[next]) { seen[next] = true; q.offer(next); }
        }
        return order;
    }
    static void dfs(List<List<Integer>> g, int node, boolean[] seen, List<Integer> order) {
        seen[node] = true;
        order.add(node);
        for (int next : g.get(node)) if (!seen[next]) dfs(g, next, seen, order);
    }
    // Number of islands: DFS on a grid
    static int islands(char[][] grid) {
        int count = 0;
        for (int r = 0; r < grid.length; r++)
            for (int c = 0; c < grid[0].length; c++)
                if (grid[r][c] == '1') { count++; sink(grid, r, c); }
        return count;
    }
    static void sink(char[][] g, int r, int c) {
        if (r < 0 || c < 0 || r == g.length || c == g[0].length || g[r][c] != '1') return;
        g[r][c] = '0';
        for (int[] d : DIRS) sink(g, r + d[0], c + d[1]);
    }
    // Rotten oranges: BFS from MANY starts at once
    static int minutesToRot(int[][] g) {
        Queue<int[]> q = new ArrayDeque<>();
        int fresh = 0, minutes = 0;
        for (int r = 0; r < g.length; r++) for (int c = 0; c < g[0].length; c++) {
            if (g[r][c] == 2) q.offer(new int[]{r, c});
            if (g[r][c] == 1) fresh++;
        }
        while (!q.isEmpty() && fresh > 0) {
            minutes++;
            for (int i = q.size(); i > 0; i--) {
                int[] cell = q.poll();
                for (int[] d : DIRS) {
                    int r = cell[0] + d[0], c = cell[1] + d[1];
                    if (r < 0 || c < 0 || r == g.length || c == g[0].length || g[r][c] != 1) continue;
                    g[r][c] = 2;
                    fresh--;
                    q.offer(new int[]{r, c});
                }
            }
        }
        return fresh == 0 ? minutes : -1;
    }
    // Directed cycle: 0 = new, 1 = on current path, 2 = done
    static boolean hasCycle(List<List<Integer>> g, int node, int[] state) {
        if (state[node] != 0) return state[node] == 1;
        state[node] = 1;
        for (int next : g.get(node)) if (hasCycle(g, next, state)) return true;
        state[node] = 2;
        return false;
    }
    public static void main(String[] args) {
        List<List<Integer>> g = List.of(List.of(1, 2), List.of(0, 3), List.of(0, 3), List.of(1, 2));
        System.out.println("BFS " + bfs(g, 0));
        List<Integer> order = new ArrayList<>();
        dfs(g, 0, new boolean[4], order);
        System.out.println("DFS " + order);
        System.out.println("Islands " + islands(new char[][]{"110".toCharArray(), "010".toCharArray(), "001".toCharArray()}));
        System.out.println("Minutes " + minutesToRot(new int[][]{{2, 1, 1}, {1, 1, 0}, {0, 1, 1}}));
        System.out.println("Cycle " + hasCycle(List.of(List.of(1), List.of(2), List.of(0)), 0, new int[3]));
    }
}
```

**Output**

```text
BFS [0, 1, 2, 3]
DFS [0, 1, 3, 2]
Islands 2
Minutes 4
Cycle true
```

## Key Ideas

- **Many starts:** put all start cells in the queue first (rotten oranges, 01 matrix).
- **Two colours (bipartite):** neighbours must get different colours.
- **Think in reverse:** start from the border or the target (surrounded regions, Pacific Atlantic).

## Common Mistakes

- Marking a node as seen when it is **taken** from the queue. The same node is then added many times.
- Checking only node 0. The graph may have separate parts, so loop over all nodes.
- Cycle in an **undirected** graph: ignore the edge back to the parent.

## Practice

- [ ] [733. Flood Fill](https://leetcode.com/problems/flood-fill/) · Easy
- [ ] [200. Number of Islands](https://leetcode.com/problems/number-of-islands/) · Medium
- [ ] [695. Max Area of Island](https://leetcode.com/problems/max-area-of-island/) · Medium
- [ ] [994. Rotting Oranges](https://leetcode.com/problems/rotting-oranges/) · Medium
- [ ] [542. 01 Matrix](https://leetcode.com/problems/01-matrix/) · Medium
- [ ] [130. Surrounded Regions](https://leetcode.com/problems/surrounded-regions/) · Medium
- [ ] [417. Pacific Atlantic Water Flow](https://leetcode.com/problems/pacific-atlantic-water-flow/) · Medium
- [ ] [133. Clone Graph](https://leetcode.com/problems/clone-graph/) · Medium
- [ ] [785. Is Graph Bipartite?](https://leetcode.com/problems/is-graph-bipartite/) · Medium
- [ ] [127. Word Ladder](https://leetcode.com/problems/word-ladder/) · Hard
- [ ] [752. Open the Lock](https://leetcode.com/problems/open-the-lock/) · Medium
- [ ] [934. Shortest Bridge](https://leetcode.com/problems/shortest-bridge/) · Medium
- [ ] [1091. Shortest Path in Binary Matrix](https://leetcode.com/problems/shortest-path-in-binary-matrix/) · Medium
- [ ] [1926. Nearest Exit from Entrance in Maze](https://leetcode.com/problems/nearest-exit-from-entrance-in-maze/) · Medium

**Remember:** Shortest with no weights → BFS. Everything else → the one that is easier to write.
