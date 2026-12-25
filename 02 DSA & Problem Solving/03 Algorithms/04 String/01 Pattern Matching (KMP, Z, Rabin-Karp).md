**Definition:** Find a small text (pattern, length m) inside a big text (length n).

|Way|Time|Idea|
|---|---|---|
|Simple|$O(n \cdot m)$|Try each start|
|**KMP**|$O(n + m)$|Don't check again what already matched|
|**Z algorithm**|$O(n + m)$|For each index: how long does it match the start?|
|**Rabin-Karp**|$O(n + m)$ average|Compare hash numbers of windows|

## KMP Idea

`lps[i]` = length of the longest start of the pattern that is also an end of `pattern[0..i]` (not the whole part).

For `ababc`: `lps = [0, 0, 1, 2, 0]`. After a mismatch, jump back to `lps`, not to 0.

```java
import java.util.*;

public class Main {
    static int[] lps(String p) {
        int[] lps = new int[p.length()];
        for (int i = 1, len = 0; i < p.length(); i++) {
            while (len > 0 && p.charAt(i) != p.charAt(len)) len = lps[len - 1];
            if (p.charAt(i) == p.charAt(len)) len++;
            lps[i] = len;
        }
        return lps;
    }
    static List<Integer> kmp(String text, String p) {
        List<Integer> found = new ArrayList<>();
        int[] lps = lps(p);
        for (int i = 0, j = 0; i < text.length(); i++) {
            while (j > 0 && text.charAt(i) != p.charAt(j)) j = lps[j - 1];
            if (text.charAt(i) == p.charAt(j)) j++;
            if (j == p.length()) { found.add(i - j + 1); j = lps[j - 1]; }
        }
        return found;
    }
    static int[] z(String s) {
        int[] z = new int[s.length()];
        for (int i = 1, l = 0, r = 0; i < s.length(); i++) {
            if (i < r) z[i] = Math.min(r - i, z[i - l]);
            while (i + z[i] < s.length() && s.charAt(z[i]) == s.charAt(i + z[i])) z[i]++;
            if (i + z[i] > r) { l = i; r = i + z[i]; }
        }
        return z;
    }
    static List<Integer> rabinKarp(String text, String p) {
        List<Integer> found = new ArrayList<>();
        int n = text.length(), m = p.length();
        if (m > n) return found;
        final long base = 256, mod = 1_000_000_007;
        long high = 1, hp = 0, ht = 0;
        for (int i = 1; i < m; i++) high = high * base % mod;
        for (int i = 0; i < m; i++) { hp = (hp * base + p.charAt(i)) % mod; ht = (ht * base + text.charAt(i)) % mod; }
        for (int i = 0; ; i++) {
            if (hp == ht && text.startsWith(p, i)) found.add(i); // same hash can be luck: check
            if (i + m == n) return found;
            ht = (ht - text.charAt(i) * high % mod + mod) % mod; // remove left
            ht = (ht * base + text.charAt(i + m)) % mod;         // add right
        }
    }
    public static void main(String[] args) {
        System.out.println(Arrays.toString(lps("ababc")));
        System.out.println(kmp("abababcabab", "abab") + " " + rabinKarp("abababcabab", "abab"));
        System.out.println(Arrays.toString(z("aabaab")));
    }
}
```

**Output**

```text
[0, 0, 1, 2, 0]
[0, 2, 7] [0, 2, 7]
[0, 1, 0, 3, 1, 0]
```

## Practice

- [ ] [28. Find the Index of the First Occurrence in a String](https://leetcode.com/problems/find-the-index-of-the-first-occurrence-in-a-string/) · Easy
- [ ] [459. Repeated Substring Pattern](https://leetcode.com/problems/repeated-substring-pattern/) · Easy
- [ ] [686. Repeated String Match](https://leetcode.com/problems/repeated-string-match/) · Medium
- [ ] [796. Rotate String](https://leetcode.com/problems/rotate-string/) · Easy
- [ ] [214. Shortest Palindrome](https://leetcode.com/problems/shortest-palindrome/) · Hard
- [ ] [1392. Longest Happy Prefix](https://leetcode.com/problems/longest-happy-prefix/) · Hard
- [ ] [187. Repeated DNA Sequences](https://leetcode.com/problems/repeated-dna-sequences/) · Medium

**Remember:** In real code use `text.indexOf(p)`. Learn KMP for the interview.
