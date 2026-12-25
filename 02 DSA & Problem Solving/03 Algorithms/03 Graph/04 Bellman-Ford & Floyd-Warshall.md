|  |Bellman-Ford|Floyd-Warshall|
|---|---|---|
|Finds|One start → all|All pairs|
|Negative weights|✅|✅|
|Finds a negative cycle|✅ (reachable from the start)|✅ (`dist[i][i] < 0`)|
|Time|$O(V \cdot E)$|$O(V^3)$|
|Use when|Negative edges, at most K edges|V up to about 400|

**Negative cycle:** a loop with total cost below 0. Then "shortest" has no meaning.

## Ideas

- **Bellman-Ford:** improve every edge V − 1 times. If one more round still improves, there is a negative cycle.
- **Floyd-Warshall:** for each middle node k, check if going `i → k → j` is shorter.

```java
import java.util.*;

public class Main {
    static final long INF = Long.MAX_VALUE / 4;

    static long[] bellmanFord(int n, int[][] edges, int start) { // {from, to, cost}
        long[] dist = new long[n];
        Arrays.fill(dist, INF);
        dist[start] = 0;
        for (int round = 1; round <= n; round++) {
            boolean changed = false;
            for (int[] e : edges) {
                if (dist[e[0]] < INF && dist[e[0]] + e[2] < dist[e[1]]) {
                    dist[e[1]] = dist[e[0]] + e[2];
                    changed = true;
                }
            }
            if (!changed) return dist;
        }
        return null; // still changing in round n: negative cycle
    }
    // At most k stops = at most k+1 edges
    static int cheapest(int n, int[][] flights, int from, int to, int k) {
        long[] dist = new long[n];
        Arrays.fill(dist, INF);
        dist[from] = 0;
        for (int i = 0; i <= k; i++) {
            long[] next = dist.clone(); // copy: only one more edge per round
            for (int[] f : flights) next[f[1]] = Math.min(next[f[1]], dist[f[0]] + f[2]);
            dist = next;
        }
        return dist[to] >= INF ? -1 : (int) dist[to];
    }
    static long[][] floydWarshall(int n, int[][] edges) {
        long[][] d = new long[n][n];
        for (int i = 0; i < n; i++) { Arrays.fill(d[i], INF); d[i][i] = 0; }
        for (int[] e : edges) d[e[0]][e[1]] = Math.min(d[e[0]][e[1]], e[2]);
        for (int k = 0; k < n; k++)      // k MUST be the outer loop
            for (int i = 0; i < n; i++)
                for (int j = 0; j < n; j++)
                    if (d[i][k] < INF && d[k][j] < INF) d[i][j] = Math.min(d[i][j], d[i][k] + d[k][j]);
        return d;
    }
    public static void main(String[] args) {
        int[][] edges = {{0, 1, 4}, {0, 2, 5}, {2, 1, -3}, {1, 3, 2}};
        System.out.println(Arrays.toString(bellmanFord(4, edges, 0)));
        System.out.println("Negative cycle: " + (bellmanFord(2, new int[][]{{0, 1, 1}, {1, 0, -2}}, 0) == null));
        System.out.println(cheapest(3, new int[][]{{0, 1, 100}, {1, 2, 100}, {0, 2, 500}}, 0, 2, 1));
        System.out.println(floydWarshall(4, edges)[0][3]);
    }
}
```

**Output**

```text
[0, 2, 5, 4]
Negative cycle: true
200
4
```

## Practice

- [ ] [787. Cheapest Flights Within K Stops](https://leetcode.com/problems/cheapest-flights-within-k-stops/) · Medium
- [ ] [743. Network Delay Time](https://leetcode.com/problems/network-delay-time/) · Medium
- [ ] [1334. Find the City With the Smallest Number of Neighbors at a Threshold Distance](https://leetcode.com/problems/find-the-city-with-the-smallest-number-of-neighbors-at-a-threshold-distance/) · Medium
- [ ] [399. Evaluate Division](https://leetcode.com/problems/evaluate-division/) · Medium
- [ ] [1462. Course Schedule IV](https://leetcode.com/problems/course-schedule-iv/) · Medium

**Remember:** Negative weight → Bellman-Ford. All pairs and small → Floyd-Warshall.
