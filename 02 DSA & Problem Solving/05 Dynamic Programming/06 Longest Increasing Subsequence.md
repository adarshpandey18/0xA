**Definition:** The longest list of items, in the same order, where each is bigger than the one before. Gaps are allowed.

`[10, 9, 2, 5, 3, 7, 101, 18]` → `[2, 3, 7, 101]` → length 4

## Two Ways

|Way|Time|Idea|
|---|---|---|
|DP|$O(n^2)$|`dp[i]` = longest that **ends** at i|
|Binary search|$O(n \log n)$|`tails[k]` = smallest possible last item for length k + 1|

## Implementation

```java
import java.util.*;

public class Main {
    static int lisDp(int[] a) {
        int[] dp = new int[a.length];
        int best = 0;
        for (int i = 0; i < a.length; i++) {
            dp[i] = 1;
            for (int j = 0; j < i; j++) if (a[j] < a[i]) dp[i] = Math.max(dp[i], dp[j] + 1);
            best = Math.max(best, dp[i]);
        }
        return best;
    }
    static int lisFast(int[] a) {
        int[] tails = new int[a.length];
        int size = 0;
        for (int x : a) {
            int lo = 0, hi = size;
            while (lo < hi) { // first tail >= x
                int mid = (lo + hi) / 2;
                if (tails[mid] >= x) hi = mid; else lo = mid + 1;
            }
            tails[lo] = x;
            if (lo == size) size++;
        }
        return size;
    }
    public static void main(String[] args) {
        int[] a = {10, 9, 2, 5, 3, 7, 101, 18};
        System.out.println(lisDp(a) + " " + lisFast(a));
    }
}
```

**Output**

```text
4 4
```

- `tails` gives the correct **length**, but it is not the real sequence.
- **Equal items allowed?** Use `tails[mid] > x`.
- **Russian Doll Envelopes:** sort width up, and height **down** for the same width. Then LIS on height.

## Practice

- [ ] [300. Longest Increasing Subsequence](https://leetcode.com/problems/longest-increasing-subsequence/) · Medium
- [ ] [673. Number of Longest Increasing Subsequence](https://leetcode.com/problems/number-of-longest-increasing-subsequence/) · Medium
- [ ] [368. Largest Divisible Subset](https://leetcode.com/problems/largest-divisible-subset/) · Medium
- [ ] [646. Maximum Length of Pair Chain](https://leetcode.com/problems/maximum-length-of-pair-chain/) · Medium
- [ ] [1027. Longest Arithmetic Subsequence](https://leetcode.com/problems/longest-arithmetic-subsequence/) · Medium
- [ ] [354. Russian Doll Envelopes](https://leetcode.com/problems/russian-doll-envelopes/) · Hard
- [ ] [1048. Longest String Chain](https://leetcode.com/problems/longest-string-chain/) · Medium
- [ ] [1671. Minimum Number of Removals to Make Mountain Array](https://leetcode.com/problems/minimum-number-of-removals-to-make-mountain-array/) · Hard

**Remember:** `dp[i]` must **end** at i. So the answer is the biggest of all `dp`, not the last one.
