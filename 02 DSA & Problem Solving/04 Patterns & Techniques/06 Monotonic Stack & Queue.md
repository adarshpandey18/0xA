**Definition:** A monotonic stack keeps its items only in increasing or only in decreasing order. Before you add an item, remove the ones that break the order.

---
## When to use

- "Next greater", "previous smaller", "days until warmer"
- Biggest rectangle in a histogram
- "Maximum of every window" → monotonic **queue** (deque)

|Need|Keep stack (bottom → top)|Pop while|
|---|---|---|
|Next **greater**|Decreasing|new > top|
|Next **smaller**|Increasing|new < top|

**When an item is popped, the new item is its answer.** Store **indexes**, not values.

## Implementation

```java
import java.util.*;

public class Main {
    static int[] daysUntilWarmer(int[] t) {
        int[] ans = new int[t.length];
        Deque<Integer> stack = new ArrayDeque<>(); // days still waiting
        for (int i = 0; i < t.length; i++) {
            while (!stack.isEmpty() && t[i] > t[stack.peek()]) {
                int day = stack.pop();
                ans[day] = i - day;
            }
            stack.push(i);
        }
        return ans;
    }
    // For each bar: how far can it stretch before a smaller bar?
    static int largestRectangle(int[] h) {
        Deque<Integer> stack = new ArrayDeque<>();
        int best = 0;
        for (int i = 0; i <= h.length; i++) {
            int now = i == h.length ? 0 : h[i];    // last 0 empties the stack
            while (!stack.isEmpty() && now < h[stack.peek()]) {
                int height = h[stack.pop()];
                int left = stack.isEmpty() ? -1 : stack.peek();
                best = Math.max(best, height * (i - left - 1));
            }
            stack.push(i);
        }
        return best;
    }
    static int[] windowMax(int[] a, int k) {
        int[] ans = new int[a.length - k + 1];
        Deque<Integer> dq = new ArrayDeque<>();    // indexes, values decreasing
        for (int i = 0; i < a.length; i++) {
            if (!dq.isEmpty() && dq.peekFirst() <= i - k) dq.pollFirst();      // left the window
            while (!dq.isEmpty() && a[dq.peekLast()] <= a[i]) dq.pollLast();   // can never be max
            dq.offerLast(i);
            if (i >= k - 1) ans[i - k + 1] = a[dq.peekFirst()];
        }
        return ans;
    }
    public static void main(String[] args) {
        System.out.println(Arrays.toString(daysUntilWarmer(new int[]{73, 74, 75, 71, 69, 72, 76, 73})));
        System.out.println(largestRectangle(new int[]{2, 1, 5, 6, 2, 3}));
        System.out.println(Arrays.toString(windowMax(new int[]{1, 3, -1, -3, 5, 3, 6, 7}, 3)));
    }
}
```

**Output**

```text
[1, 1, 4, 2, 1, 1, 0, 0]
10
[3, 3, 5, 5, 6, 7]
```

**Time:** $O(n)$. Each item is pushed once and popped at most once.

- **Circular array:** loop `2n` times and use `i % n`.

## 🧪 Practice Problems (LeetCode)

- [ ] [496. Next Greater Element I](https://leetcode.com/problems/next-greater-element-i/) · Easy
- [ ] [739. Daily Temperatures](https://leetcode.com/problems/daily-temperatures/) · Medium
- [ ] [503. Next Greater Element II](https://leetcode.com/problems/next-greater-element-ii/) · Medium
- [ ] [901. Online Stock Span](https://leetcode.com/problems/online-stock-span/) · Medium
- [ ] [402. Remove K Digits](https://leetcode.com/problems/remove-k-digits/) · Medium
- [ ] [316. Remove Duplicate Letters](https://leetcode.com/problems/remove-duplicate-letters/) · Medium
- [ ] [84. Largest Rectangle in Histogram](https://leetcode.com/problems/largest-rectangle-in-histogram/) · Hard
- [ ] [85. Maximal Rectangle](https://leetcode.com/problems/maximal-rectangle/) · Hard
- [ ] [907. Sum of Subarray Minimums](https://leetcode.com/problems/sum-of-subarray-minimums/) · Medium
- [ ] [239. Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/) · Hard
- [ ] [1438. Longest Continuous Subarray With Absolute Diff Less Than or Equal to Limit](https://leetcode.com/problems/longest-continuous-subarray-with-absolute-diff-less-than-or-equal-to-limit/) · Medium
- [ ] [42. Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/) · Hard

**Remember:** "Nearest bigger or smaller" → monotonic stack.
