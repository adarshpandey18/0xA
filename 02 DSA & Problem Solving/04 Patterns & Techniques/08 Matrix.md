**Definition:** A matrix is a table of rows and columns. Most problems need careful index work.

## Tricks

|Task|How|
|---|---|
|Rotate 90° right|Transpose (swap `[i][j]`, `[j][i]`), then reverse each row|
|Spiral|Four borders: top, bottom, left, right|
|Set zeroes, $O(1)$ space|Use the first row and column as marks|
|Fully sorted matrix|Binary search; `row = i / cols`, `col = i % cols`|
|Rows and columns sorted|Start at the **top right**: too big → left, too small → down|
|Diagonals|`r - c` is the same on one diagonal, `r + c` on the other|

## Implementation

```java
import java.util.*;

public class Main {
    static void rotate(int[][] m) {
        for (int i = 0; i < m.length; i++)
            for (int j = i + 1; j < m.length; j++) { int t = m[i][j]; m[i][j] = m[j][i]; m[j][i] = t; }
        for (int[] row : m)
            for (int l = 0, r = row.length - 1; l < r; l++, r--) { int t = row[l]; row[l] = row[r]; row[r] = t; }
    }
    static List<Integer> spiral(int[][] m) {
        List<Integer> out = new ArrayList<>();
        int top = 0, bottom = m.length - 1, left = 0, right = m[0].length - 1;
        while (top <= bottom && left <= right) {
            for (int c = left; c <= right; c++) out.add(m[top][c]);
            top++;
            for (int r = top; r <= bottom; r++) out.add(m[r][right]);
            right--;
            if (top <= bottom) for (int c = right; c >= left; c--) out.add(m[bottom][c]);
            bottom--;
            if (left <= right) for (int r = bottom; r >= top; r--) out.add(m[r][left]);
            left++;
        }
        return out;
    }
    static boolean search(int[][] m, int x) { // rows and columns sorted: O(rows + cols)
        int r = 0, c = m[0].length - 1;
        while (r < m.length && c >= 0) {
            if (m[r][c] == x) return true;
            if (m[r][c] > x) c--; else r++;
        }
        return false;
    }
    public static void main(String[] args) {
        int[][] m = {{1, 2, 3}, {4, 5, 6}, {7, 8, 9}};
        System.out.println(spiral(m));
        System.out.println(search(m, 6) + " " + search(m, 10));
        rotate(m);
        System.out.println(Arrays.deepToString(m));
    }
}
```

**Output**

```text
[1, 2, 3, 6, 9, 8, 7, 4, 5]
true false
[[7, 4, 1], [8, 5, 2], [9, 6, 3]]
```

Grid as a graph (islands, paths) → [[01 BFS & DFS]]

## 🧪 Practice Problems (LeetCode)

- [ ] [48. Rotate Image](https://leetcode.com/problems/rotate-image/) · Medium
- [ ] [54. Spiral Matrix](https://leetcode.com/problems/spiral-matrix/) · Medium
- [ ] [59. Spiral Matrix II](https://leetcode.com/problems/spiral-matrix-ii/) · Medium
- [ ] [73. Set Matrix Zeroes](https://leetcode.com/problems/set-matrix-zeroes/) · Medium
- [ ] [74. Search a 2D Matrix](https://leetcode.com/problems/search-a-2d-matrix/) · Medium
- [ ] [240. Search a 2D Matrix II](https://leetcode.com/problems/search-a-2d-matrix-ii/) · Medium
- [ ] [36. Valid Sudoku](https://leetcode.com/problems/valid-sudoku/) · Medium
- [ ] [498. Diagonal Traverse](https://leetcode.com/problems/diagonal-traverse/) · Medium
- [ ] [289. Game of Life](https://leetcode.com/problems/game-of-life/) · Medium
- [ ] [1572. Matrix Diagonal Sum](https://leetcode.com/problems/matrix-diagonal-sum/) · Easy

**Remember:** Write `rows` and `cols` in variables, and test with a non-square matrix.
