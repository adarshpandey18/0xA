**Definition:** The state is a cell `(r, c)`. You usually move only right or down.

`paths[r][c] = paths[r-1][c] + paths[r][c-1]`

## Implementation

```java
import java.util.*;

public class Main {
    static int uniquePaths(int rows, int cols) { // one row is enough
        int[] dp = new int[cols];
        Arrays.fill(dp, 1);
        for (int r = 1; r < rows; r++)
            for (int c = 1; c < cols; c++) dp[c] += dp[c - 1]; // up (old) + left (new)
        return dp[cols - 1];
    }
    static int minPathSum(int[][] g) {
        int rows = g.length, cols = g[0].length;
        int[][] dp = new int[rows][cols];
        for (int r = 0; r < rows; r++) for (int c = 0; c < cols; c++) {
            int best = r == 0 && c == 0 ? 0 : Integer.MAX_VALUE;
            if (r > 0) best = Math.min(best, dp[r - 1][c]);
            if (c > 0) best = Math.min(best, dp[r][c - 1]);
            dp[r][c] = best + g[r][c];
        }
        return dp[rows - 1][cols - 1];
    }
    // dp = side of the biggest square that ENDS at this cell (bottom right corner)
    static int maximalSquare(int[][] g) {
        int best = 0;
        int[][] dp = new int[g.length + 1][g[0].length + 1];
        for (int r = 1; r <= g.length; r++) for (int c = 1; c <= g[0].length; c++) {
            if (g[r - 1][c - 1] == 0) continue;
            dp[r][c] = 1 + Math.min(dp[r - 1][c - 1], Math.min(dp[r - 1][c], dp[r][c - 1]));
            best = Math.max(best, dp[r][c]);
        }
        return best * best;
    }
    public static void main(String[] args) {
        System.out.println(uniquePaths(3, 7));
        System.out.println(minPathSum(new int[][]{{1, 3, 1}, {1, 5, 1}, {4, 2, 1}}));
        System.out.println(maximalSquare(new int[][]{{1, 0, 1, 0, 0}, {1, 0, 1, 1, 1}, {1, 1, 1, 1, 1}, {1, 0, 0, 1, 0}}));
    }
}
```

**Output**

```text
28
7
4
```

- **If you can move in all 4 directions**, simple grid DP does not work, because there is no fixed order. Use BFS or Dijkstra.
- **Dungeon Game:** fill from the end to the start.

## Practice

- [ ] [62. Unique Paths](https://leetcode.com/problems/unique-paths/) · Medium
- [ ] [63. Unique Paths II](https://leetcode.com/problems/unique-paths-ii/) · Medium
- [ ] [64. Minimum Path Sum](https://leetcode.com/problems/minimum-path-sum/) · Medium
- [ ] [120. Triangle](https://leetcode.com/problems/triangle/) · Medium
- [ ] [931. Minimum Falling Path Sum](https://leetcode.com/problems/minimum-falling-path-sum/) · Medium
- [ ] [221. Maximal Square](https://leetcode.com/problems/maximal-square/) · Medium
- [ ] [1277. Count Square Submatrices with All Ones](https://leetcode.com/problems/count-square-submatrices-with-all-ones/) · Medium
- [ ] [174. Dungeon Game](https://leetcode.com/problems/dungeon-game/) · Hard
- [ ] [1289. Minimum Falling Path Sum II](https://leetcode.com/problems/minimum-falling-path-sum-ii/) · Hard
- [ ] [741. Cherry Pickup](https://leetcode.com/problems/cherry-pickup/) · Hard

**Remember:** Add one extra row and column of zeros to avoid border checks.
