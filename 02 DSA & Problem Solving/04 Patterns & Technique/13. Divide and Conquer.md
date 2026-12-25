**Definition:** Split the problem into smaller **separate** parts, solve each, then join the answers.

|Divide and Conquer|[[01 DP Introduction\|Dynamic Programming]]|
|---|---|
|Parts do not repeat|Parts repeat, so save answers|
|Merge sort, quick sort, binary search|Fibonacci, knapsack|

## Example: Count Inversions

An inversion is a pair where the left item is bigger than a later item. Count them during merge sort in $O(n \log n)$.

```java
public class Main {
    static long inversions(int[] a) { return sort(a, new int[a.length], 0, a.length - 1); }

    private static long sort(int[] a, int[] tmp, int l, int r) {
        if (l >= r) return 0;
        int mid = l + (r - l) / 2;
        long count = sort(a, tmp, l, mid) + sort(a, tmp, mid + 1, r);
        int i = l, j = mid + 1;
        for (int k = l; k <= r; k++) {
            if (j > r || (i <= mid && a[i] <= a[j])) tmp[k] = a[i++];
            else {
                tmp[k] = a[j++];
                count += mid - i + 1; // all left items still waiting are bigger
            }
        }
        System.arraycopy(tmp, l, a, l, r - l + 1);
        return count;
    }
    public static void main(String[] args) {
        System.out.println(inversions(new int[]{2, 4, 1, 3, 5}));
        System.out.println(inversions(new int[]{5, 4, 3, 2, 1}));
    }
}
```

**Output**

```text
3
10
```

## Find the Time (Master Theorem, simple form)

For $T(n) = a \cdot T(n/b) + O(n^d)$:

|Case|Time|Example|
|---|---|---|
|$a < b^d$|$O(n^d)$|–|
|$a = b^d$|$O(n^d \log n)$|Merge sort: a=2, b=2, d=1|
|$a > b^d$|$O(n^{\log_b a})$|Visit a full tree: a=2, b=2, d=0 → $O(n)$|

## 🧪 Practice Problems (LeetCode)

- [ ] [53. Maximum Subarray](https://leetcode.com/problems/maximum-subarray/) · Medium
- [ ] [169. Majority Element](https://leetcode.com/problems/majority-element/) · Easy
- [ ] [108. Convert Sorted Array to Binary Search Tree](https://leetcode.com/problems/convert-sorted-array-to-binary-search-tree/) · Easy
- [ ] [148. Sort List](https://leetcode.com/problems/sort-list/) · Medium
- [ ] [215. Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/) · Medium
- [ ] [241. Different Ways to Add Parentheses](https://leetcode.com/problems/different-ways-to-add-parentheses/) · Medium
- [ ] [315. Count of Smaller Numbers After Self](https://leetcode.com/problems/count-of-smaller-numbers-after-self/) · Hard
- [ ] [493. Reverse Pairs](https://leetcode.com/problems/reverse-pairs/) · Hard
- [ ] [23. Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/) · Hard

**Remember:** Split → solve → join. The clever work is usually in the join.
