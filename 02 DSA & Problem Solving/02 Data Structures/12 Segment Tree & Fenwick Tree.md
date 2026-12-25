## Read : [[23. Segment Tree.pdf]]

**Definition:** Both answer **range questions** (sum, min, max) quickly, even when values change.

|Tool|Range query|Update one|Use for|
|---|---|---|---|
|Plain array|$O(n)$|$O(1)$|Few queries|
|[[04. Prefix Sum & Difference Array\|Prefix sum]]|$O(1)$|$O(n)$|No updates|
|**Fenwick tree (BIT)**|$O(\log n)$|$O(\log n)$|Sums, short code|
|**Segment tree**|$O(\log n)$|$O(\log n)$|Sum, min, max, gcd...|

```mermaid
flowchart TD
    A["[0-3] sum 10"] --> B["[0-1] sum 3"]
    A --> C["[2-3] sum 7"]
    B --> D["1"]
    B --> E["2"]
    C --> F["3"]
    C --> G["4"]
```

## Implementation

```java
class SegmentTree { // range minimum; change Math.min for other questions
    private final int n;
    private final int[] tree;
    SegmentTree(int[] a) {
        n = a.length;
        tree = new int[2 * n];
        System.arraycopy(a, 0, tree, n, n);                                  // leaves
        for (int i = n - 1; i > 0; i--) tree[i] = Math.min(tree[2 * i], tree[2 * i + 1]);
    }
    void update(int i, int value) {
        i += n;
        tree[i] = value;
        for (i /= 2; i > 0; i /= 2) tree[i] = Math.min(tree[2 * i], tree[2 * i + 1]);
    }
    int min(int l, int r) { // both ends included
        int best = Integer.MAX_VALUE;
        for (l += n, r += n + 1; l < r; l /= 2, r /= 2) {
            if ((l & 1) == 1) best = Math.min(best, tree[l++]);
            if ((r & 1) == 1) best = Math.min(best, tree[--r]);
        }
        return best;
    }
}

class Fenwick { // sums
    private final long[] tree;
    Fenwick(int n) { tree = new long[n + 1]; }
    void add(int i, long delta) { for (i++; i < tree.length; i += i & -i) tree[i] += delta; }
    long prefix(int i) { long s = 0; for (i++; i > 0; i -= i & -i) s += tree[i]; return s; } // sum of 0..i
    long sum(int l, int r) { return prefix(r) - prefix(l - 1); }
}

public class Main {
    public static void main(String[] args) {
        int[] a = {5, 2, 8, 1, 9};
        SegmentTree st = new SegmentTree(a);
        System.out.println(st.min(0, 2) + " " + st.min(2, 4));
        st.update(3, 7);
        System.out.println(st.min(2, 4));

        Fenwick f = new Fenwick(a.length);
        for (int i = 0; i < a.length; i++) f.add(i, a[i]);
        System.out.println(f.sum(1, 3));
        f.add(1, 10);
        System.out.println(f.sum(1, 3));
    }
}
```

**Output**

```text
2 1
7
11
21
```

- To update a **whole range** at once, a segment tree uses **lazy propagation**: save the change at a big node and pass it down only when needed.

## Practice

- [ ] [303. Range Sum Query - Immutable](https://leetcode.com/problems/range-sum-query-immutable/) · Easy
- [ ] [307. Range Sum Query - Mutable](https://leetcode.com/problems/range-sum-query-mutable/) · Medium
- [ ] [315. Count of Smaller Numbers After Self](https://leetcode.com/problems/count-of-smaller-numbers-after-self/) · Hard
- [ ] [493. Reverse Pairs](https://leetcode.com/problems/reverse-pairs/) · Hard
- [ ] [327. Count of Range Sum](https://leetcode.com/problems/count-of-range-sum/) · Hard

**Remember:** No updates → prefix sum. Updates + sum → Fenwick. Updates + min/max → segment tree. Asked less often in normal interviews.
