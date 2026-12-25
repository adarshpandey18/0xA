**Definition:** Save running totals first. Then the sum of any range is one subtraction.

`prefix[i]` = sum of the first `i` items. Sum of `l..r` = `prefix[r + 1] - prefix[l]`

|Array|2|4|1|3|
|---|---|---|---|---|
|**prefix** (starts with 0)|2|6|7|10|

Sum of index 1..3 = 10 − 2 = 8

---
## When to use

- Many range sum questions, no updates
- "Subarray sum equals k", also with **negative** numbers → prefix + `HashMap`
- "Divisible by k" → use `prefix % k`
- Many range **updates**, then read at the end → **difference array**

## Implementation

```java
import java.util.*;

public class Main {
    // How many subarrays have sum k? If prefix - k was seen before, that part between has sum k
    static int subarraySum(int[] a, int k) {
        Map<Integer, Integer> seen = new HashMap<>(Map.of(0, 1)); // empty prefix
        int sum = 0, count = 0;
        for (int x : a) {
            sum += x;
            count += seen.getOrDefault(sum - k, 0);
            seen.merge(sum, 1, Integer::sum);
        }
        return count;
    }
    // Same number of 0 and 1: treat 0 as -1, find the same prefix again
    static int longestEqual01(int[] a) {
        Map<Integer, Integer> first = new HashMap<>(Map.of(0, -1));
        int sum = 0, best = 0;
        for (int i = 0; i < a.length; i++) {
            sum += a[i] == 1 ? 1 : -1;
            Integer old = first.putIfAbsent(sum, i); // keep the earliest index
            if (old != null) best = Math.max(best, i - old);
        }
        return best;
    }
    // Difference array: add v to l..r in O(1), build at the end
    static int[] rangeAdd(int n, int[][] updates) {
        int[] diff = new int[n + 1];
        for (int[] u : updates) { diff[u[0]] += u[2]; diff[u[1] + 1] -= u[2]; }
        int[] result = new int[n];
        for (int i = 0, sum = 0; i < n; i++) result[i] = sum += diff[i];
        return result;
    }
    // 2D: sum of any rectangle
    static int rectangle(int[][] m, int r1, int c1, int r2, int c2) {
        int[][] p = new int[m.length + 1][m[0].length + 1];
        for (int r = 0; r < m.length; r++)
            for (int c = 0; c < m[0].length; c++)
                p[r + 1][c + 1] = m[r][c] + p[r][c + 1] + p[r + 1][c] - p[r][c];
        return p[r2 + 1][c2 + 1] - p[r1][c2 + 1] - p[r2 + 1][c1] + p[r1][c1];
    }
    public static void main(String[] args) {
        System.out.println(subarraySum(new int[]{1, -1, 1, 1}, 1));
        System.out.println(longestEqual01(new int[]{0, 1, 0, 0, 1}));
        System.out.println(Arrays.toString(rangeAdd(5, new int[][]{{1, 3, 2}, {2, 4, 3}})));
        System.out.println(rectangle(new int[][]{{1, 2, 3}, {4, 5, 6}, {7, 8, 9}}, 1, 1, 2, 2));
    }
}
```

**Output**

```text
5
4
[0, 2, 5, 5, 3]
28
```

## Common Mistakes

- Forgetting to put `0` in the map at the start.
- Off by one: use a prefix array of size `n + 1`.

## 🧪 Practice Problems (LeetCode)

- [ ] [1480. Running Sum of 1d Array](https://leetcode.com/problems/running-sum-of-1d-array/) · Easy
- [ ] [724. Find Pivot Index](https://leetcode.com/problems/find-pivot-index/) · Easy
- [ ] [303. Range Sum Query - Immutable](https://leetcode.com/problems/range-sum-query-immutable/) · Easy
- [ ] [560. Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/) · Medium
- [ ] [525. Contiguous Array](https://leetcode.com/problems/contiguous-array/) · Medium
- [ ] [974. Subarray Sums Divisible by K](https://leetcode.com/problems/subarray-sums-divisible-by-k/) · Medium
- [ ] [523. Continuous Subarray Sum](https://leetcode.com/problems/continuous-subarray-sum/) · Medium
- [ ] [1094. Car Pooling](https://leetcode.com/problems/car-pooling/) · Medium
- [ ] [1109. Corporate Flight Bookings](https://leetcode.com/problems/corporate-flight-bookings/) · Medium
- [ ] [304. Range Sum Query 2D - Immutable](https://leetcode.com/problems/range-sum-query-2d-immutable/) · Medium
- [ ] [930. Binary Subarrays With Sum](https://leetcode.com/problems/binary-subarrays-with-sum/) · Medium
- [ ] [862. Shortest Subarray with Sum at Least K](https://leetcode.com/problems/shortest-subarray-with-sum-at-least-k/) · Hard

**Remember:** Subarray sum + negative numbers → prefix sum + HashMap.
