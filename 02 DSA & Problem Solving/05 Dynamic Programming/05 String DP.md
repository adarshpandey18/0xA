**Definition:** Two strings → state `(i, j)` = first i letters of A and first j letters of B.

|Problem|Letters same|Letters different|
|---|---|---|
|**LCS** (longest common subsequence)|`1 + dp[i-1][j-1]`|`max(dp[i-1][j], dp[i][j-1])`|
|**Edit Distance**|`dp[i-1][j-1]`|`1 + min(delete, insert, replace)`|
|**Common substring**|`1 + dp[i-1][j-1]`|`0`|

Edit Distance moves: delete = `dp[i-1][j]`, insert = `dp[i][j-1]`, replace = `dp[i-1][j-1]`.

## Implementation

```java
public class Main {
    static int[][] lcsTable(String a, String b) {
        int[][] dp = new int[a.length() + 1][b.length() + 1];
        for (int i = 1; i <= a.length(); i++) for (int j = 1; j <= b.length(); j++)
            dp[i][j] = a.charAt(i - 1) == b.charAt(j - 1) ? 1 + dp[i - 1][j - 1] : Math.max(dp[i - 1][j], dp[i][j - 1]);
        return dp;
    }
    static String lcs(String a, String b) { // walk back to get the text
        int[][] dp = lcsTable(a, b);
        StringBuilder sb = new StringBuilder();
        for (int i = a.length(), j = b.length(); i > 0 && j > 0; ) {
            if (a.charAt(i - 1) == b.charAt(j - 1)) { sb.append(a.charAt(i - 1)); i--; j--; }
            else if (dp[i - 1][j] >= dp[i][j - 1]) i--;
            else j--;
        }
        return sb.reverse().toString();
    }
    static int editDistance(String a, String b) {
        int[][] dp = new int[a.length() + 1][b.length() + 1];
        for (int i = 0; i <= a.length(); i++) for (int j = 0; j <= b.length(); j++) {
            if (i == 0) dp[i][j] = j;       // insert all
            else if (j == 0) dp[i][j] = i;  // delete all
            else if (a.charAt(i - 1) == b.charAt(j - 1)) dp[i][j] = dp[i - 1][j - 1];
            else dp[i][j] = 1 + Math.min(dp[i - 1][j - 1], Math.min(dp[i - 1][j], dp[i][j - 1]));
        }
        return dp[a.length()][b.length()];
    }
    static int palindromeSubsequence(String s) { // LCS of s and its reverse
        return lcsTable(s, new StringBuilder(s).reverse().toString())[s.length()][s.length()];
    }
    public static void main(String[] args) {
        System.out.println(lcs("abcde", "ace"));
        System.out.println(editDistance("horse", "ros"));
        System.out.println(palindromeSubsequence("bbbab"));
    }
}
```

**Output**

```text
ace
3
4
```

## Problems That Are LCS Inside

- Delete to make two strings equal: `a + b − 2 × LCS`
- Shortest common supersequence length: `a + b − LCS`
- Fewest inserts to make a palindrome: `n − palindrome subsequence`

**Time and space:** $O(n \cdot m)$

## Practice

- [ ] [1143. Longest Common Subsequence](https://leetcode.com/problems/longest-common-subsequence/) · Medium
- [ ] [583. Delete Operation for Two Strings](https://leetcode.com/problems/delete-operation-for-two-strings/) · Medium
- [ ] [72. Edit Distance](https://leetcode.com/problems/edit-distance/) · Medium
- [ ] [516. Longest Palindromic Subsequence](https://leetcode.com/problems/longest-palindromic-subsequence/) · Medium
- [ ] [1312. Minimum Insertion Steps to Make a String Palindrome](https://leetcode.com/problems/minimum-insertion-steps-to-make-a-string-palindrome/) · Hard
- [ ] [718. Maximum Length of Repeated Subarray](https://leetcode.com/problems/maximum-length-of-repeated-subarray/) · Medium
- [ ] [115. Distinct Subsequences](https://leetcode.com/problems/distinct-subsequences/) · Hard
- [ ] [1092. Shortest Common Supersequence](https://leetcode.com/problems/shortest-common-supersequence/) · Hard
- [ ] [712. Minimum ASCII Delete Sum for Two Strings](https://leetcode.com/problems/minimum-ascii-delete-sum-for-two-strings/) · Medium
- [ ] [97. Interleaving String](https://leetcode.com/problems/interleaving-string/) · Medium
- [ ] [10. Regular Expression Matching](https://leetcode.com/problems/regular-expression-matching/) · Hard
- [ ] [44. Wildcard Matching](https://leetcode.com/problems/wildcard-matching/) · Hard

**Remember:** Two strings → 2D table. Compare the **last** letters.
