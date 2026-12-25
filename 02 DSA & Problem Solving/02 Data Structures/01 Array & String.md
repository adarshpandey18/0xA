## Read : [[06. Arrays.pdf]] · [[13. Strings & StringBuilder.pdf]]

**Definition:** An array stores items side by side in memory, so any index can be read at once. A `String` is a list of characters that cannot be changed in Java.

|Action|How|Time|
|---|---|---|
|Read or write by index|Direct|$O(1)$|
|Search (not sorted)|Check each item|$O(n)$|
|Search (sorted)|Binary search|$O(\log n)$|
|Insert or delete in the middle|Must shift items|$O(n)$|

## Which Technique?

|Problem says|Try|
|---|---|
|Sorted, find a pair|[[01. Two Pointers]]|
|Longest or shortest **subarray / substring**|[[02. Sliding Window]]|
|Sum of a range, subarray sum = k|[[04. Prefix Sum & Difference Array]]|
|Maximum subarray sum|[[05. Kadane's Algorithm]]|
|Next greater / smaller|[[06. Monotonic Stack & Queue]]|
|Numbers 1..n, find missing or duplicate|[[04 Cyclic Sort]]|
|Count or find fast|[[05 Hashing]]|

- **Subarray / substring:** side by side. **Subsequence:** same order, gaps allowed. **Subset:** any order.

## Implementation

```java
import java.util.*;

public class Main {
    static void reverse(int[] a, int l, int r) {
        while (l < r) { int t = a[l]; a[l++] = a[r]; a[r--] = t; }
    }
    // Rotate right by k: reverse all, then both parts. O(1) space
    static void rotate(int[] a, int k) {
        k %= a.length;
        reverse(a, 0, a.length - 1);
        reverse(a, 0, k - 1);
        reverse(a, k, a.length - 1);
    }
    // Dutch flag: sort 0,1,2 in one pass
    static void sortColors(int[] a) {
        int low = 0, i = 0, high = a.length - 1;
        while (i <= high) {
            if (a[i] == 0) swap(a, i++, low++);
            else if (a[i] == 2) swap(a, i, high--); // don't move i: new value not checked
            else i++;
        }
    }
    static void swap(int[] a, int i, int j) { int t = a[i]; a[i] = a[j]; a[j] = t; }

    // Product of all others, no division
    static int[] productExceptSelf(int[] a) {
        int[] ans = new int[a.length];
        int left = 1;
        for (int i = 0; i < a.length; i++) { ans[i] = left; left *= a[i]; }
        int right = 1;
        for (int i = a.length - 1; i >= 0; i--) { ans[i] *= right; right *= a[i]; }
        return ans;
    }
    // Majority: appears more than n/2 times (Boyer-Moore voting)
    static int majority(int[] a) {
        int pick = 0, votes = 0;
        for (int x : a) {
            if (votes == 0) pick = x;
            votes += x == pick ? 1 : -1;
        }
        return pick;
    }
    static void nextPermutation(int[] a) {
        int i = a.length - 2;
        while (i >= 0 && a[i] >= a[i + 1]) i--;       // 1. first drop from the right
        if (i >= 0) {
            int j = a.length - 1;
            while (a[j] <= a[i]) j--;                 // 2. next bigger value
            swap(a, i, j);
        }
        reverse(a, i + 1, a.length - 1);              // 3. smallest tail
    }
    public static void main(String[] args) {
        int[] a = {1, 2, 3, 4, 5};
        rotate(a, 2);
        System.out.println(Arrays.toString(a));
        int[] c = {2, 0, 2, 1, 1, 0};
        sortColors(c);
        System.out.println(Arrays.toString(c));
        System.out.println(Arrays.toString(productExceptSelf(new int[]{1, 2, 3, 4})));
        System.out.println(majority(new int[]{2, 2, 1, 1, 1, 2, 2}));
        int[] p = {1, 3, 2};
        nextPermutation(p);
        System.out.println(Arrays.toString(p));
    }
}
```

**Output**

```text
[4, 5, 1, 2, 3]
[0, 0, 1, 1, 2, 2]
[24, 12, 8, 6]
2
[2, 1, 3]
```

## Common Mistakes

- Index out of range at the first or last item.
- `s1 == s2` for strings. Use `equals()`.
- Forgetting an empty array or one item.
- `k` bigger than the length when rotating.

## Practice

- [ ] [121. Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) · Easy
- [ ] [26. Remove Duplicates from Sorted Array](https://leetcode.com/problems/remove-duplicates-from-sorted-array/) · Easy
- [ ] [88. Merge Sorted Array](https://leetcode.com/problems/merge-sorted-array/) · Easy
- [ ] [189. Rotate Array](https://leetcode.com/problems/rotate-array/) · Medium
- [ ] [75. Sort Colors](https://leetcode.com/problems/sort-colors/) · Medium
- [ ] [238. Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/) · Medium
- [ ] [169. Majority Element](https://leetcode.com/problems/majority-element/) · Easy
- [ ] [31. Next Permutation](https://leetcode.com/problems/next-permutation/) · Medium
- [ ] [14. Longest Common Prefix](https://leetcode.com/problems/longest-common-prefix/) · Easy
- [ ] [151. Reverse Words in a String](https://leetcode.com/problems/reverse-words-in-a-string/) · Medium
- [ ] [8. String to Integer (atoi)](https://leetcode.com/problems/string-to-integer-atoi/) · Medium
- [ ] [41. First Missing Positive](https://leetcode.com/problems/first-missing-positive/) · Hard

**Remember:** If the brute force has two loops, ask what information you can save to remove one.
