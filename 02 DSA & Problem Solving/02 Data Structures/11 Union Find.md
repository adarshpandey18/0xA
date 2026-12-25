**Definition:** Union Find (Disjoint Set Union, DSU) keeps items in groups. It quickly answers "are these two in the same group?" and joins two groups.

- **find(x):** the leader of the group of x
- **union(a, b):** join two groups

**Two speed tricks:**
- **Path compression:** connect nodes directly to the leader.
- **Union by size:** put the small group under the big one.

Together, each action takes almost constant time, written $O(\alpha(n))$.

## When to Use (signals)

- Groups, connected parts, friends, accounts
- Edges come one by one
- Find a cycle in an **undirected** graph
- Kruskal's algorithm

## Implementation

```java
import java.util.*;

class DSU {
    private final int[] parent, size;
    int groups;
    DSU(int n) {
        parent = new int[n]; size = new int[n]; groups = n;
        for (int i = 0; i < n; i++) { parent[i] = i; size[i] = 1; }
    }
    int find(int x) {
        while (parent[x] != x) {
            parent[x] = parent[parent[x]]; // path compression
            x = parent[x];
        }
        return x;
    }
    boolean union(int a, int b) { // false = already together (a cycle)
        a = find(a); b = find(b);
        if (a == b) return false;
        if (size[a] < size[b]) { int t = a; a = b; b = t; }
        parent[b] = a;
        size[a] += size[b];
        groups--;
        return true;
    }
}

public class Main {
    public static void main(String[] args) {
        DSU d = new DSU(5);
        d.union(0, 1);
        d.union(3, 4);
        System.out.println("Groups: " + d.groups);
        System.out.println("0 and 1 together: " + (d.find(0) == d.find(1)));
        System.out.println("1 and 3 together: " + (d.find(1) == d.find(3)));
        System.out.println("New link 1-0 is useful: " + d.union(1, 0));
    }
}
```

**Output**

```text
Groups: 3
0 and 1 together: true
1 and 3 together: false
New link 1-0 is useful: false
```

## Limits

- It cannot remove an edge. Trick: process the steps in reverse and **add** edges.
- It does not give the path.

## Practice

- [ ] [547. Number of Provinces](https://leetcode.com/problems/number-of-provinces/) · Medium
- [ ] [684. Redundant Connection](https://leetcode.com/problems/redundant-connection/) · Medium
- [ ] [1319. Number of Operations to Make Network Connected](https://leetcode.com/problems/number-of-operations-to-make-network-connected/) · Medium
- [ ] [990. Satisfiability of Equality Equations](https://leetcode.com/problems/satisfiability-of-equality-equations/) · Medium
- [ ] [721. Accounts Merge](https://leetcode.com/problems/accounts-merge/) · Medium
- [ ] [947. Most Stones Removed with Same Row or Column](https://leetcode.com/problems/most-stones-removed-with-same-row-or-column/) · Medium
- [ ] [1202. Smallest String With Swaps](https://leetcode.com/problems/smallest-string-with-swaps/) · Medium
- [ ] [803. Bricks Falling When Hit](https://leetcode.com/problems/bricks-falling-when-hit/) · Hard

**Remember:** Same group or not + joining → Union Find.
