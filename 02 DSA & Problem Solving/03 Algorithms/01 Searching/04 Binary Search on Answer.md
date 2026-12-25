**Definition:** Don't search in the array. Search in the **range of possible answers**, and check each guess.

## When to Use (signals) ⭐

- "**Minimum** speed / size / days so that..."
- "**Maximize the minimum**" or "**minimize the maximum**"
- If answer `x` works, then every bigger (or every smaller) `x` also works.

## Steps

1. Smallest possible answer = `lo`. Largest = `hi`.
2. Write `works(x)`. Often a simple loop.
3. Find the first `x` that works.

**Time:** $O(\text{check} \times \log(\text{range}))$

## Implementation

```java
public class Main {
    // Koko: smallest eating speed to finish all piles in h hours
    static int minSpeed(int[] piles, int h) {
        int lo = 1, hi = 1;
        for (int p : piles) hi = Math.max(hi, p);
        while (lo < hi) {
            int speed = lo + (hi - lo) / 2;
            long hours = 0;
            for (int p : piles) hours += (p + speed - 1) / speed; // round up
            if (hours <= h) hi = speed; else lo = speed + 1;
        }
        return lo;
    }
    // Split into k parts so that the biggest part sum is as small as possible
    static int splitArray(int[] a, int k) {
        int lo = 0, hi = 0;
        for (int x : a) { lo = Math.max(lo, x); hi += x; }
        while (lo < hi) {
            int limit = lo + (hi - lo) / 2, parts = 1, sum = 0;
            for (int x : a) {
                if (sum + x > limit) { parts++; sum = 0; }
                sum += x;
            }
            if (parts <= k) hi = limit; else lo = limit + 1;
        }
        return lo;
    }
    public static void main(String[] args) {
        System.out.println(minSpeed(new int[]{3, 6, 7, 11}, 8));
        System.out.println(splitArray(new int[]{7, 2, 5, 10, 8}, 2));
    }
}
```

**Output**

```text
4
18
```

## Finding the Largest That Works

```java
while (lo < hi) {
    int mid = lo + (hi - lo + 1) / 2;  // +1: round up, or it can loop forever
    if (works(mid)) lo = mid; else hi = mid - 1;
}
```

## Practice

- [ ] [875. Koko Eating Bananas](https://leetcode.com/problems/koko-eating-bananas/) · Medium
- [ ] [1011. Capacity To Ship Packages Within D Days](https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/) · Medium
- [ ] [410. Split Array Largest Sum](https://leetcode.com/problems/split-array-largest-sum/) · Hard
- [ ] [1482. Minimum Number of Days to Make m Bouquets](https://leetcode.com/problems/minimum-number-of-days-to-make-m-bouquets/) · Medium
- [ ] [1283. Find the Smallest Divisor Given a Threshold](https://leetcode.com/problems/find-the-smallest-divisor-given-a-threshold/) · Medium
- [ ] [1552. Magnetic Force Between Two Balls](https://leetcode.com/problems/magnetic-force-between-two-balls/) · Medium
- [ ] [2187. Minimum Time to Complete Trips](https://leetcode.com/problems/minimum-time-to-complete-trips/) · Medium
- [ ] [378. Kth Smallest Element in a Sorted Matrix](https://leetcode.com/problems/kth-smallest-element-in-a-sorted-matrix/) · Medium
- [ ] [719. Find K-th Smallest Pair Distance](https://leetcode.com/problems/find-k-th-smallest-pair-distance/) · Hard

**Remember:** "Smallest x that is enough" → guess x, check, halve.
