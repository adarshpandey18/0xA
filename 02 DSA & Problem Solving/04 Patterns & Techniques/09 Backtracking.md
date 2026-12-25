**Definition:** Try a choice, go deeper, then **undo** the choice and try the next one. It explores all possibilities.

---
## When to use

- "**All** subsets / permutations / combinations / ways"
- Puzzles: N-Queens, Sudoku, word search
- Small limits: n ≤ 20 or so

```mermaid
flowchart TD
    A["[ ]"] --> B["[1]"]
    A --> C["[2]"]
    A --> D["[3]"]
    B --> E["[1,2]"]
    B --> F["[1,3]"]
    C --> G["[2,3]"]
    E --> H["[1,2,3]"]
```

## Template ⭐

```java
void go(int start, List<Integer> path) {
    if (done) { result.add(new ArrayList<>(path)); return; } // COPY
    for (int i = start; i < n; i++) {
        if (!allowed(i)) continue;  // cut bad paths early
        path.add(a[i]);             // choose
        go(i + 1, path);            // explore
        path.remove(path.size() - 1); // undo
    }
}
```

|Problem|Next call|
|---|---|
|Subsets, combinations (use once)|`go(i + 1)`|
|Can use the same item again|`go(i)`|
|Permutations (order matters)|Start from 0 + `used[]`|
|Array has duplicates|Sort + skip: `if (i > start && a[i] == a[i-1]) continue;`|

## Implementation

```java
import java.util.*;

public class Main {
    static void subsets(int[] a, int start, List<Integer> path, List<List<Integer>> out) { // a is sorted
        out.add(new ArrayList<>(path));
        for (int i = start; i < a.length; i++) {
            if (i > start && a[i] == a[i - 1]) continue; // skip same value at this level
            path.add(a[i]);
            subsets(a, i + 1, path, out);
            path.remove(path.size() - 1);
        }
    }
    static void permutations(int[] a, boolean[] used, List<Integer> path, List<List<Integer>> out) {
        if (path.size() == a.length) { out.add(new ArrayList<>(path)); return; }
        for (int i = 0; i < a.length; i++) {
            if (used[i]) continue;
            used[i] = true; path.add(a[i]);
            permutations(a, used, path, out);
            used[i] = false; path.remove(path.size() - 1);
        }
    }
    static void combinationSum(int[] a, int start, int left, List<Integer> path, List<List<Integer>> out) {
        if (left == 0) { out.add(new ArrayList<>(path)); return; }
        for (int i = start; i < a.length && a[i] <= left; i++) { // a is sorted: stop early
            path.add(a[i]);
            combinationSum(a, i, left - a[i], path, out);        // i: can use again
            path.remove(path.size() - 1);
        }
    }
    static int queens(int row, int n, boolean[] col, boolean[] d1, boolean[] d2) {
        if (row == n) return 1;
        int ways = 0;
        for (int c = 0; c < n; c++) {
            if (col[c] || d1[row + c] || d2[row - c + n]) continue;
            col[c] = d1[row + c] = d2[row - c + n] = true;
            ways += queens(row + 1, n, col, d1, d2);
            col[c] = d1[row + c] = d2[row - c + n] = false;
        }
        return ways;
    }
    static boolean wordAt(char[][] g, String w, int i, int r, int c) {
        if (i == w.length()) return true;
        if (r < 0 || c < 0 || r == g.length || c == g[0].length || g[r][c] != w.charAt(i)) return false;
        char keep = g[r][c];
        g[r][c] = '#'; // used on this path
        boolean ok = wordAt(g, w, i + 1, r + 1, c) || wordAt(g, w, i + 1, r - 1, c)
                || wordAt(g, w, i + 1, r, c + 1) || wordAt(g, w, i + 1, r, c - 1);
        g[r][c] = keep;
        return ok;
    }
    public static void main(String[] args) {
        List<List<Integer>> out = new ArrayList<>();
        subsets(new int[]{1, 2, 2}, 0, new ArrayList<>(), out);
        System.out.println(out);
        out = new ArrayList<>();
        permutations(new int[]{1, 2, 3}, new boolean[3], new ArrayList<>(), out);
        System.out.println(out);
        out = new ArrayList<>();
        combinationSum(new int[]{2, 3, 6, 7}, 0, 7, new ArrayList<>(), out);
        System.out.println(out);
        System.out.println("8 queens: " + queens(0, 8, new boolean[8], new boolean[16], new boolean[17]));
        System.out.println(wordAt(new char[][]{{'A', 'B'}, {'C', 'D'}}, "ABDC", 0, 0, 0));
    }
}
```

**Output**

```text
[[], [1], [1, 2], [1, 2, 2], [2], [2, 2]]
[[1, 2, 3], [1, 3, 2], [2, 1, 3], [2, 3, 1], [3, 1, 2], [3, 2, 1]]
[[2, 2, 3], [7]]
8 queens: 92
true
```

## Complexity

- Subsets: $O(n \cdot 2^n)$ · Permutations: $O(n \cdot n!)$

## Common Mistakes

- Adding `path` itself, not a copy. All answers become the same list.
- Forgetting to undo.
- Only the **count** or **best** is asked? DP may be faster.

## 🧪 Practice Problems (LeetCode)

- [ ] [78. Subsets](https://leetcode.com/problems/subsets/) · Medium
- [ ] [90. Subsets II](https://leetcode.com/problems/subsets-ii/) · Medium
- [ ] [46. Permutations](https://leetcode.com/problems/permutations/) · Medium
- [ ] [47. Permutations II](https://leetcode.com/problems/permutations-ii/) · Medium
- [ ] [77. Combinations](https://leetcode.com/problems/combinations/) · Medium
- [ ] [39. Combination Sum](https://leetcode.com/problems/combination-sum/) · Medium
- [ ] [40. Combination Sum II](https://leetcode.com/problems/combination-sum-ii/) · Medium
- [ ] [17. Letter Combinations of a Phone Number](https://leetcode.com/problems/letter-combinations-of-a-phone-number/) · Medium
- [ ] [22. Generate Parentheses](https://leetcode.com/problems/generate-parentheses/) · Medium
- [ ] [131. Palindrome Partitioning](https://leetcode.com/problems/palindrome-partitioning/) · Medium
- [ ] [79. Word Search](https://leetcode.com/problems/word-search/) · Medium
- [ ] [93. Restore IP Addresses](https://leetcode.com/problems/restore-ip-addresses/) · Medium
- [ ] [698. Partition to K Equal Sum Subsets](https://leetcode.com/problems/partition-to-k-equal-sum-subsets/) · Medium
- [ ] [51. N-Queens](https://leetcode.com/problems/n-queens/) · Hard
- [ ] [37. Sudoku Solver](https://leetcode.com/problems/sudoku-solver/) · Hard

**Remember:** Choose → explore → undo.
