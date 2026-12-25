**Definition:** Dijkstra finds the shortest path from one node to all others when **no weight is negative**.

**Idea:** always take the nearest node not yet finished. Its distance is final.

**Time:** $O(E \log V)$ with a heap (normal graphs) · **Space:** $O(V + E)$

```java
import java.util.*;

public class Main {
    record Edge(int to, int cost) {}
    record State(int node, long dist) {}

    static long[] dijkstra(List<List<Edge>> g, int start) {
        long[] dist = new long[g.size()];
        Arrays.fill(dist, Long.MAX_VALUE);
        dist[start] = 0;
        PriorityQueue<State> pq = new PriorityQueue<>(Comparator.comparingLong(State::dist));
        pq.offer(new State(start, 0));
        while (!pq.isEmpty()) {
            State s = pq.poll();
            if (s.dist() > dist[s.node()]) continue; // old entry
            for (Edge e : g.get(s.node())) {
                long d = s.dist() + e.cost();
                if (d < dist[e.to()]) {
                    dist[e.to()] = d;
                    pq.offer(new State(e.to(), d));
                }
            }
        }
        return dist;
    }
    // 0-1 BFS: weights are only 0 or 1, no heap needed. O(V + E)
    static int[] zeroOne(List<List<Edge>> g, int start) {
        int[] dist = new int[g.size()];
        Arrays.fill(dist, Integer.MAX_VALUE);
        dist[start] = 0;
        Deque<Integer> dq = new ArrayDeque<>(List.of(start));
        while (!dq.isEmpty()) {
            int node = dq.pollFirst();
            for (Edge e : g.get(node)) {
                if (dist[node] + e.cost() >= dist[e.to()]) continue;
                dist[e.to()] = dist[node] + e.cost();
                if (e.cost() == 0) dq.offerFirst(e.to()); else dq.offerLast(e.to());
            }
        }
        return dist;
    }
    public static void main(String[] args) {
        List<List<Edge>> g = List.of(
                List.of(new Edge(1, 4), new Edge(2, 1)),
                List.of(new Edge(3, 1)),
                List.of(new Edge(1, 2), new Edge(3, 5)),
                List.of());
        System.out.println(Arrays.toString(dijkstra(g, 0)));
        List<List<Edge>> z = List.of(List.of(new Edge(1, 1), new Edge(2, 0)), List.of(), List.of(new Edge(1, 0)));
        System.out.println(Arrays.toString(zeroOne(z, 0)));
    }
}
```

**Output**

```text
[0, 3, 1, 4]
[0, 0, 0]
```

## Dry Run (first graph)

|Take|Distances after (0,1,2,3)|
|---|---|
|0 (dist 0)|0, 4, 1, ∞|
|2 (dist 1)|0, **3**, 1, 6|
|1 (dist 3)|0, 3, 1, **4**|
|3 (dist 4)|0, 3, 1, 4|

## Common Mistakes

- Using it with negative weights. It can give a wrong answer.
- Forgetting to skip old entries (still correct, but slow).
- To print the path, save `parent[next] = node` when you update.

**Changed forms:** cost can be the *maximum* step (Path With Minimum Effort) or a *product* (Maximum Probability).

## Practice

- [ ] [743. Network Delay Time](https://leetcode.com/problems/network-delay-time/) · Medium
- [ ] [1631. Path With Minimum Effort](https://leetcode.com/problems/path-with-minimum-effort/) · Medium
- [ ] [1514. Path with Maximum Probability](https://leetcode.com/problems/path-with-maximum-probability/) · Medium
- [ ] [778. Swim in Rising Water](https://leetcode.com/problems/swim-in-rising-water/) · Hard
- [ ] [1334. Find the City With the Smallest Number of Neighbors at a Threshold Distance](https://leetcode.com/problems/find-the-city-with-the-smallest-number-of-neighbors-at-a-threshold-distance/) · Medium
- [ ] [1976. Number of Ways to Arrive at Destination](https://leetcode.com/problems/number-of-ways-to-arrive-at-destination/) · Medium
- [ ] [2290. Minimum Obstacle Removal to Reach Corner](https://leetcode.com/problems/minimum-obstacle-removal-to-reach-corner/) · Hard
- [ ] [1368. Minimum Cost to Make at Least One Valid Path in a Grid](https://leetcode.com/problems/minimum-cost-to-make-at-least-one-valid-path-in-a-grid/) · Hard

**Remember:** Weighted, not negative, shortest → Dijkstra = BFS with a heap.
