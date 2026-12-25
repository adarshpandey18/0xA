**Definition:** All "Buy and Sell Stock" problems are one idea: each day you either **hold** a stock or you are **free**.

```mermaid
stateDiagram-v2
    Free --> Hold : buy (- price)
    Hold --> Free : sell (+ price)
    Free --> Free : wait
    Hold --> Hold : wait
```

- `hold = max(hold, free - price)`
- `free = max(free, hold + price)`

## Implementation

```java
import java.util.*;

public class Main {
    static int once(int[] p) { // one buy, one sell
        int low = Integer.MAX_VALUE, best = 0;
        for (int x : p) { low = Math.min(low, x); best = Math.max(best, x - low); }
        return best;
    }
    static int many(int[] p, int fee) { // no limit, fee per sell
        int free = 0, hold = -p[0];
        for (int x : p) {
            int oldFree = free;
            free = Math.max(free, hold + x - fee);
            hold = Math.max(hold, oldFree - x);
        }
        return free;
    }
    static int cooldown(int[] p) { // wait one day after a sell
        int free = 0, hold = -p[0], prevFree = 0; // prevFree = free one day before
        for (int x : p) {
            int oldFree = free;
            free = Math.max(free, hold + x);
            hold = Math.max(hold, prevFree - x);
            prevFree = oldFree;
        }
        return free;
    }
    static int atMostK(int[] p, int k) {
        int[] free = new int[k + 1], hold = new int[k + 1];
        Arrays.fill(hold, -1_000_000_000);
        for (int x : p) for (int t = k; t >= 1; t--) {
            free[t] = Math.max(free[t], hold[t] + x);
            hold[t] = Math.max(hold[t], free[t - 1] - x); // a buy starts trade t
        }
        return free[k];
    }
    public static void main(String[] args) {
        System.out.println(once(new int[]{7, 1, 5, 3, 6, 4}));
        System.out.println(many(new int[]{7, 1, 5, 3, 6, 4}, 0) + " " + many(new int[]{1, 3, 2, 8, 4, 9}, 2));
        System.out.println(cooldown(new int[]{1, 2, 3, 0, 2}));
        System.out.println(atMostK(new int[]{3, 2, 6, 5, 0, 3}, 2));
    }
}
```

**Output**

```text
5
7 8
3
7
```

**Time:** $O(n)$; with a limit of k trades $O(n \cdot k)$

## Practice

- [ ] [121. Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) · Easy
- [ ] [122. Best Time to Buy and Sell Stock II](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-ii/) · Medium
- [ ] [714. Best Time to Buy and Sell Stock with Transaction Fee](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-transaction-fee/) · Medium
- [ ] [309. Best Time to Buy and Sell Stock with Cooldown](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-cooldown/) · Medium
- [ ] [123. Best Time to Buy and Sell Stock III](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iii/) · Hard
- [ ] [188. Best Time to Buy and Sell Stock IV](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iv/) · Hard

**Remember:** Draw the states and arrows. The code follows from them.
