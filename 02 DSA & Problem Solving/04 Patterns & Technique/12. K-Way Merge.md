**Definition:** Merge K sorted lists using a min heap that holds the **current first item** of each list.

**Time:** $O(N \log K)$, where N = all items · **Space:** $O(K)$

## Implementation

```java
import java.util.*;

public class Main {
    static List<Integer> merge(List<List<Integer>> lists) {
        PriorityQueue<int[]> pq = new PriorityQueue<>(Comparator.comparingInt(x -> x[0])); // {value, list, index}
        for (int i = 0; i < lists.size(); i++)
            if (!lists.get(i).isEmpty()) pq.offer(new int[]{lists.get(i).get(0), i, 0});
        List<Integer> out = new ArrayList<>();
        while (!pq.isEmpty()) {
            int[] top = pq.poll();
            out.add(top[0]);
            List<Integer> from = lists.get(top[1]);
            int next = top[2] + 1;
            if (next < from.size()) pq.offer(new int[]{from.get(next), top[1], next});
        }
        return out;
    }
    public static void main(String[] args) {
        System.out.println(merge(List.of(List.of(1, 4, 7), List.of(2, 5), List.of(), List.of(3, 6, 8, 9))));
    }
}
```

**Output**

```text
[1, 2, 3, 4, 5, 6, 7, 8, 9]
```

## Signals

- "K sorted lists / arrays / rows"
- "K pairs with the smallest sum"
- "Smallest range that covers all lists"

## 🧪 Practice Problems (LeetCode)

- [ ] [21. Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/) · Easy
- [ ] [88. Merge Sorted Array](https://leetcode.com/problems/merge-sorted-array/) · Easy
- [ ] [23. Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/) · Hard
- [ ] [378. Kth Smallest Element in a Sorted Matrix](https://leetcode.com/problems/kth-smallest-element-in-a-sorted-matrix/) · Medium
- [ ] [373. Find K Pairs with Smallest Sums](https://leetcode.com/problems/find-k-pairs-with-smallest-sums/) · Medium
- [ ] [632. Smallest Range Covering Elements from K Lists](https://leetcode.com/problems/smallest-range-covering-elements-from-k-lists/) · Hard
- [ ] [264. Ugly Number II](https://leetcode.com/problems/ugly-number-ii/) · Medium
- [ ] [355. Design Twitter](https://leetcode.com/problems/design-twitter/) · Medium

**Remember:** The next smallest item is always one of the K first items.
