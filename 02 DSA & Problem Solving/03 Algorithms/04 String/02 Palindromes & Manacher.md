**Definition:** A palindrome reads the same from both sides: `level`.

|Task|Way|Time|
|---|---|---|
|Check one string|Two pointers from both ends|$O(n)$|
|Longest palindromic **substring**|Grow from each centre|$O(n^2)$|
|Same, fastest|Manacher|$O(n)$|
|Longest palindromic **subsequence**|[[05 String DP]]|$O(n^2)$|
|Can letters form one?|At most one letter has an odd count|$O(n)$|

## Implementation

```java
public class Main {
    static int grow(String s, int l, int r) { // length of the palindrome from this centre
        while (l >= 0 && r < s.length() && s.charAt(l) == s.charAt(r)) { l--; r++; }
        return r - l - 1;
    }
    static String longest(String s) {
        int start = 0, best = 0;
        for (int i = 0; i < s.length(); i++) {
            int len = Math.max(grow(s, i, i), grow(s, i, i + 1)); // odd and even
            if (len > best) { best = len; start = i - (len - 1) / 2; }
        }
        return s.substring(start, start + best);
    }
    // Manacher: use the mirror side to skip work
    static String manacher(String s) {
        StringBuilder t = new StringBuilder("^");
        for (char c : s.toCharArray()) t.append('#').append(c);
        t.append("#$"); // aba -> ^#a#b#a#$ : every palindrome is now odd
        int[] p = new int[t.length()];
        int centre = 0, right = 0, best = 0;
        for (int i = 1; i < t.length() - 1; i++) {
            if (i < right) p[i] = Math.min(right - i, p[2 * centre - i]);
            while (t.charAt(i + p[i] + 1) == t.charAt(i - p[i] - 1)) p[i]++;
            if (i + p[i] > right) { centre = i; right = i + p[i]; }
            if (p[i] > p[best]) best = i;
        }
        int start = (best - p[best]) / 2;
        return s.substring(start, start + p[best]);
    }
    public static void main(String[] args) {
        System.out.println(longest("babad") + " " + longest("cbbd"));
        System.out.println(manacher("babad") + " " + manacher("cbbd"));
    }
}
```

**Output**

```text
bab bb
bab bb
```

- "Grow from the centre" is enough for most interviews. Know that Manacher exists.

## Practice

- [ ] [125. Valid Palindrome](https://leetcode.com/problems/valid-palindrome/) · Easy
- [ ] [680. Valid Palindrome II](https://leetcode.com/problems/valid-palindrome-ii/) · Easy
- [ ] [5. Longest Palindromic Substring](https://leetcode.com/problems/longest-palindromic-substring/) · Medium
- [ ] [647. Palindromic Substrings](https://leetcode.com/problems/palindromic-substrings/) · Medium
- [ ] [409. Longest Palindrome](https://leetcode.com/problems/longest-palindrome/) · Easy
- [ ] [131. Palindrome Partitioning](https://leetcode.com/problems/palindrome-partitioning/) · Medium
- [ ] [516. Longest Palindromic Subsequence](https://leetcode.com/problems/longest-palindromic-subsequence/) · Medium
- [ ] [234. Palindrome Linked List](https://leetcode.com/problems/palindrome-linked-list/) · Easy
- [ ] [336. Palindrome Pairs](https://leetcode.com/problems/palindrome-pairs/) · Hard

**Remember:** Try both centres: one letter (odd) and between two letters (even).
