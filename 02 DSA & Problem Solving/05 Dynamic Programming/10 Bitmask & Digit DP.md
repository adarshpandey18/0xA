**Level:** Advanced.

## Bitmask DP

**Idea:** a number's bits show which items are used. `mask = 101` → items 0 and 2 are used. Needs [[04 Bit Manipulation]].

- Use when n ≤ about 20 and you must know **which** items are used.
- **Travelling salesman:** `dp[mask][last]` = lowest cost to visit the cities in `mask` and end at `last`. Time $O(2^n \cdot n^2)$.

## Digit DP

**Idea:** build a number digit by digit to count numbers up to N with some rule.

- State: position, some info (such as the sum), and `tight` = "are we still equal to the start of N?". If tight, the next digit cannot pass N's digit.

```java
import java.util.*;

public class Main {
    static int tsp(int[][] d) { // start and end at city 0
        int n = d.length, big = 1_000_000_000;
        int[][] dp = new int[1 << n][n];
        for (int[] row : dp) Arrays.fill(row, big);
        dp[1][0] = 0;
        for (int mask = 1; mask < (1 << n); mask++)
            for (int last = 0; last < n; last++) {
                if (dp[mask][last] == big) continue;
                for (int next = 0; next < n; next++) {
                    if (((mask >> next) & 1) == 1) continue; // already visited
                    int m = mask | (1 << next);
                    dp[m][next] = Math.min(dp[m][next], dp[mask][last] + d[last][next]);
                }
            }
        int best = big;
        for (int last = 0; last < n; last++) best = Math.min(best, dp[(1 << n) - 1][last] + d[last][0]);
        return best;
    }
    // How many numbers in 0..N have digit sum = target?
    static long countDigitSum(String n, int target) {
        return go(n, 0, target, true, new Long[n.length()][target + 1]);
    }
    static long go(String n, int pos, int left, boolean tight, Long[][] memo) {
        if (left < 0) return 0;
        if (pos == n.length()) return left == 0 ? 1 : 0;
        if (!tight && memo[pos][left] != null) return memo[pos][left];
        int max = tight ? n.charAt(pos) - '0' : 9;
        long ways = 0;
        for (int d = 0; d <= max; d++) ways += go(n, pos + 1, left - d, tight && d == max, memo);
        if (!tight) memo[pos][left] = ways;
        return ways;
    }
    public static void main(String[] args) {
        System.out.println(tsp(new int[][]{{0, 10, 15, 20}, {10, 0, 35, 25}, {15, 35, 0, 30}, {20, 25, 30, 0}}));
        System.out.println(countDigitSum("100", 5)); // 5, 14, 23, 32, 41, 50
    }
}
```

**Output**

```text
80
6
```

## Practice

- [ ] [526. Beautiful Arrangement](https://leetcode.com/problems/beautiful-arrangement/) · Medium
- [ ] [698. Partition to K Equal Sum Subsets](https://leetcode.com/problems/partition-to-k-equal-sum-subsets/) · Medium
- [ ] [847. Shortest Path Visiting All Nodes](https://leetcode.com/problems/shortest-path-visiting-all-nodes/) · Hard
- [ ] [1986. Minimum Number of Work Sessions to Finish the Tasks](https://leetcode.com/problems/minimum-number-of-work-sessions-to-finish-the-tasks/) · Medium
- [ ] [943. Find the Shortest Superstring](https://leetcode.com/problems/find-the-shortest-superstring/) · Hard
- [ ] [233. Number of Digit One](https://leetcode.com/problems/number-of-digit-one/) · Hard
- [ ] [902. Numbers At Most N Given Digit Set](https://leetcode.com/problems/numbers-at-most-n-given-digit-set/) · Hard
- [ ] [2376. Count Special Integers](https://leetcode.com/problems/count-special-integers/) · Hard

**Remember:** n ≤ 20 and "which are used" → bitmask. "Count numbers up to N" → digit DP.
