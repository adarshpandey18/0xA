**Definition:** Small changes to binary search let you find first, last, nearest, or rotated positions.

## One Template for Most Cases ⭐

Think of the array as `false false false true true true`. Find the **first true**.

```java
int lo = 0, hi = n;            // hi = n means "no true found"
while (lo < hi) {
    int mid = lo + (hi - lo) / 2;
    if (condition(mid)) hi = mid;   // mid may be the answer
    else lo = mid + 1;              // answer is after mid
}
// lo = first true
```

|Goal|Condition|Answer|
|---|---|---|
|First item ≥ x (lower bound)|`a[mid] >= x`|`lo`|
|First item > x (upper bound)|`a[mid] > x`|`lo`|
|Last item ≤ x|`a[mid] > x`|`lo - 1`|
|How many x|–|upper − lower|

## Implementation

```java
import java.util.*;

public class Main {
    static int lowerBound(int[] a, int x) {
        int lo = 0, hi = a.length;
        while (lo < hi) {
            int mid = lo + (hi - lo) / 2;
            if (a[mid] >= x) hi = mid; else lo = mid + 1;
        }
        return lo;
    }
    static int[] firstAndLast(int[] a, int x) {
        int first = lowerBound(a, x);
        if (first == a.length || a[first] != x) return new int[]{-1, -1};
        int lo = first, hi = a.length;        // upper bound
        while (lo < hi) {
            int mid = lo + (hi - lo) / 2;
            if (a[mid] > x) hi = mid; else lo = mid + 1;
        }
        return new int[]{first, lo - 1};
    }
    // Sorted, then rotated: [4,5,6,7,0,1,2]. One half is always sorted.
    static int searchRotated(int[] a, int x) {
        int lo = 0, hi = a.length - 1;
        while (lo <= hi) {
            int mid = lo + (hi - lo) / 2;
            if (a[mid] == x) return mid;
            if (a[lo] <= a[mid]) {                       // left half is sorted
                if (a[lo] <= x && x < a[mid]) hi = mid - 1; else lo = mid + 1;
            } else {                                     // right half is sorted
                if (a[mid] < x && x <= a[hi]) lo = mid + 1; else hi = mid - 1;
            }
        }
        return -1;
    }
    static int minRotated(int[] a) {
        int lo = 0, hi = a.length - 1;
        while (lo < hi) {
            int mid = lo + (hi - lo) / 2;
            if (a[mid] > a[hi]) lo = mid + 1; else hi = mid;
        }
        return a[lo];
    }
    static int peak(int[] a) { // any item bigger than its neighbours
        int lo = 0, hi = a.length - 1;
        while (lo < hi) {
            int mid = lo + (hi - lo) / 2;
            if (a[mid] < a[mid + 1]) lo = mid + 1; else hi = mid; // walk uphill
        }
        return lo;
    }
    public static void main(String[] args) {
        System.out.println(lowerBound(new int[]{1, 3, 3, 5}, 4));
        System.out.println(Arrays.toString(firstAndLast(new int[]{5, 7, 7, 8, 8, 10}, 8)));
        int[] r = {4, 5, 6, 7, 0, 1, 2};
        System.out.println(searchRotated(r, 0) + " " + minRotated(r));
        System.out.println(peak(new int[]{1, 2, 3, 1}));
    }
}
```

**Output**

```text
3
[3, 4]
4 0
2
```

- These rotated versions need **different** values. With duplicates, the worst case becomes $O(n)$.

## Practice

- [ ] [34. Find First and Last Position of Element in Sorted Array](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/) · Medium
- [ ] [278. First Bad Version](https://leetcode.com/problems/first-bad-version/) · Easy
- [ ] [744. Find Smallest Letter Greater Than Target](https://leetcode.com/problems/find-smallest-letter-greater-than-target/) · Easy
- [ ] [162. Find Peak Element](https://leetcode.com/problems/find-peak-element/) · Medium
- [ ] [852. Peak Index in a Mountain Array](https://leetcode.com/problems/peak-index-in-a-mountain-array/) · Medium
- [ ] [33. Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/) · Medium
- [ ] [153. Find Minimum in Rotated Sorted Array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/) · Medium
- [ ] [81. Search in Rotated Sorted Array II](https://leetcode.com/problems/search-in-rotated-sorted-array-ii/) · Medium
- [ ] [74. Search a 2D Matrix](https://leetcode.com/problems/search-a-2d-matrix/) · Medium
- [ ] [240. Search a 2D Matrix II](https://leetcode.com/problems/search-a-2d-matrix-ii/) · Medium
- [ ] [540. Single Element in a Sorted Array](https://leetcode.com/problems/single-element-in-a-sorted-array/) · Medium
- [ ] [4. Median of Two Sorted Arrays](https://leetcode.com/problems/median-of-two-sorted-arrays/) · Hard

**Remember:** `lo < hi` with `hi = mid` → finds a border. `lo <= hi` → finds an exact value.
