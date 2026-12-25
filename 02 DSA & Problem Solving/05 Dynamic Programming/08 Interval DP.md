**Definition:** The state is a range `(l, r)`. Solve small ranges first, then bigger ones. Try each place `k` to split.

`dp[l][r] = best over k of ( dp[l][k] + dp[k][r] + cost )`

**Time:** usually $O(n^3)$, so n is about 500 or less.

## Burst Balloons: Think in Reverse

Don't ask which balloon bursts **first**. Ask which bursts **last** in the range. Then left and right parts are separate.

```java
public class Main {
    static int burst(int[] a) {
        int n = a.length;
        int[] b = new int[n + 2];                 // add 1 at both ends
        b[0] = b[n + 1] = 1;
        System.arraycopy(a, 0, b, 1, n);
        int[][] dp = new int[n + 2][n + 2];       // balloons strictly between l and r
        for (int len = 2; len <= n + 1; len++)    // small ranges first
            for (int l = 0; l + len <= n + 1; l++) {
                int r = l + len;
                for (int k = l + 1; k < r; k++)   // k bursts last
                    dp[l][r] = Math.max(dp[l][r], dp[l][k] + dp[k][r] + b[l] * b[k] * b[r]);
            }
        return dp[0][n + 1];
    }
    // Fewest cuts so that every part is a palindrome
    static int minCuts(String s) {
        int n = s.length();
        boolean[][] pal = new boolean[n][n];
        int[] cuts = new int[n];
        for (int r = 0; r < n; r++) {
            cuts[r] = r;
            for (int l = 0; l <= r; l++) {
                pal[l][r] = s.charAt(l) == s.charAt(r) && (r - l < 2 || pal[l + 1][r - 1]);
                if (pal[l][r]) cuts[r] = l == 0 ? 0 : Math.min(cuts[r], cuts[l - 1] + 1);
            }
        }
        return cuts[n - 1];
    }
    public static void main(String[] args) {
        System.out.println(burst(new int[]{3, 1, 5, 8}));
        System.out.println(minCuts("aab"));
    }
}
```

**Output**

```text
167
1
```

## Practice

- [ ] [516. Longest Palindromic Subsequence](https://leetcode.com/problems/longest-palindromic-subsequence/) · Medium
- [ ] [1039. Minimum Score Triangulation of Polygon](https://leetcode.com/problems/minimum-score-triangulation-of-polygon/) · Medium
- [ ] [375. Guess Number Higher or Lower II](https://leetcode.com/problems/guess-number-higher-or-lower-ii/) · Medium
- [ ] [312. Burst Balloons](https://leetcode.com/problems/burst-balloons/) · Hard
- [ ] [132. Palindrome Partitioning II](https://leetcode.com/problems/palindrome-partitioning-ii/) · Hard
- [ ] [1547. Minimum Cost to Cut a Stick](https://leetcode.com/problems/minimum-cost-to-cut-a-stick/) · Hard
- [ ] [486. Predict the Winner](https://leetcode.com/problems/predict-the-winner/) · Medium
- [ ] [877. Stone Game](https://leetcode.com/problems/stone-game/) · Medium

**Remember:** Loop by **length**, not by start. If "first" is hard, try "last".
