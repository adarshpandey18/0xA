**Definition:** Kadane finds the **maximum sum subarray** in $O(n)$ time and $O(1)$ space.

**Idea:** At each item ask: join the old part, or start new here? If the old sum is negative, start new.

|Item|-2|1|-3|4|-1|2|1|-5|4|
|---|---|---|---|---|---|---|---|---|---|
|Best ending here|-2|1|-2|4|3|5|**6**|1|5|

## Implementation

```java
public class Main {
    static int maxSubarray(int[] a) {
        int current = a[0], best = a[0]; // not 0: all items may be negative
        for (int i = 1; i < a.length; i++) {
            current = Math.max(a[i], current + a[i]);
            best = Math.max(best, current);
        }
        return best;
    }
    static int maxProduct(int[] a) { // a negative can turn the smallest into the biggest
        int max = a[0], min = a[0], best = a[0];
        for (int i = 1; i < a.length; i++) {
            int x = a[i], p = max * x, q = min * x;
            max = Math.max(x, Math.max(p, q));
            min = Math.min(x, Math.min(p, q));
            best = Math.max(best, max);
        }
        return best;
    }
    static int maxCircular(int[] a) { // around the end = total - smallest middle part
        int total = 0, curMax = 0, max = Integer.MIN_VALUE, curMin = 0, min = Integer.MAX_VALUE;
        for (int x : a) {
            total += x;
            curMax = Math.max(x, curMax + x); max = Math.max(max, curMax);
            curMin = Math.min(x, curMin + x); min = Math.min(min, curMin);
        }
        return max < 0 ? max : Math.max(max, total - min); // all negative: don't take an empty part
    }
    public static void main(String[] args) {
        System.out.println(maxSubarray(new int[]{-2, 1, -3, 4, -1, 2, 1, -5, 4}));
        System.out.println(maxProduct(new int[]{2, 3, -2, 4, -1}));
        System.out.println(maxCircular(new int[]{5, -3, 5}));
    }
}
```

**Output**

```text
6
48
10
```

## 🧪 Practice Problems (LeetCode)

- [ ] [53. Maximum Subarray](https://leetcode.com/problems/maximum-subarray/) · Medium
- [ ] [152. Maximum Product Subarray](https://leetcode.com/problems/maximum-product-subarray/) · Medium
- [ ] [918. Maximum Sum Circular Subarray](https://leetcode.com/problems/maximum-sum-circular-subarray/) · Medium
- [ ] [121. Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) · Easy
- [ ] [1749. Maximum Absolute Sum of Any Subarray](https://leetcode.com/problems/maximum-absolute-sum-of-any-subarray/) · Medium
- [ ] [978. Longest Turbulent Subarray](https://leetcode.com/problems/longest-turbulent-subarray/) · Medium

**Remember:** A negative past does not help. Drop it. This is a simple form of [[01 DP Introduction|dynamic programming]].
