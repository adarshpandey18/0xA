**Definition:** An order of tasks where each task comes **after** all tasks it depends on. It exists only for a directed graph with no cycle (DAG).

```mermaid
flowchart LR
    A["Java"] --> B["Spring"]
    A --> C["DSA"]
    B --> D["Project"]
    C --> D
```

## Signals

- "Before", "prerequisite", "depends on", "build order"

## Kahn's Algorithm (BFS)

1. Count incoming edges of each node.
2. Put nodes with 0 incoming edges in the queue.
3. Take a node, remove its edges. If a neighbour now has 0, add it.
4. If not all nodes were taken → there is a **cycle**.

**Time:** $O(V + E)$

```java
import java.util.*;

public class Main {
    static int[] order(int n, int[][] pre) { // {course, needs}
        List<List<Integer>> g = new ArrayList<>();
        for (int i = 0; i < n; i++) g.add(new ArrayList<>());
        int[] incoming = new int[n];
        for (int[] p : pre) { g.get(p[1]).add(p[0]); incoming[p[0]]++; }

        Queue<Integer> q = new ArrayDeque<>();
        for (int i = 0; i < n; i++) if (incoming[i] == 0) q.offer(i);
        int[] result = new int[n];
        int k = 0;
        while (!q.isEmpty()) {
            int node = q.poll();
            result[k++] = node;
            for (int next : g.get(node)) if (--incoming[next] == 0) q.offer(next);
        }
        return k == n ? result : new int[0]; // empty = cycle
    }
    public static void main(String[] args) {
        System.out.println(Arrays.toString(order(4, new int[][]{{1, 0}, {2, 0}, {3, 1}, {3, 2}})));
        System.out.println(Arrays.toString(order(2, new int[][]{{1, 0}, {0, 1}})));
    }
}
```

**Output**

```text
[0, 1, 2, 3]
[]
```

- **DFS way:** add a node to a list after all its neighbours are done, then reverse the list.
- **Smallest order first:** use a `PriorityQueue` in place of the queue.

## Practice

- [ ] [207. Course Schedule](https://leetcode.com/problems/course-schedule/) · Medium
- [ ] [210. Course Schedule II](https://leetcode.com/problems/course-schedule-ii/) · Medium
- [ ] [802. Find Eventual Safe States](https://leetcode.com/problems/find-eventual-safe-states/) · Medium
- [ ] [1462. Course Schedule IV](https://leetcode.com/problems/course-schedule-iv/) · Medium
- [ ] [2115. Find All Possible Recipes from Given Supplies](https://leetcode.com/problems/find-all-possible-recipes-from-given-supplies/) · Medium
- [ ] [310. Minimum Height Trees](https://leetcode.com/problems/minimum-height-trees/) · Medium
- [ ] [329. Longest Increasing Path in a Matrix](https://leetcode.com/problems/longest-increasing-path-in-a-matrix/) · Hard
- [ ] [1203. Sort Items by Groups Respecting Dependencies](https://leetcode.com/problems/sort-items-by-groups-respecting-dependencies/) · Hard

**Remember:** "Must come before" → topological sort. Not all taken → cycle.
