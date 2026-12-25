**Definition:** Greedy takes the best choice at each step and never goes back.

- It is fast and short, but **not always correct**.
- It works only if a best local choice is always part of some best full answer.

## Greedy or DP?

Coins `{1, 3, 4}`, amount 6:
- Greedy: 4 + 1 + 1 = **3 coins** ❌
- DP: 3 + 3 = **2 coins** ✅

**Test your greedy idea:** try to break it with a small example. If you find one, use DP.

**How to explain it (exchange argument):** "Take any best answer. I can swap its first choice with my greedy choice, and it does not get worse."

## Common Greedy Choices

|Problem|Choice|
|---|---|
|Most meetings|Earliest **end** first|
|Assign cookies|Smallest cookie that is enough|
|Jump Game|Keep the farthest reach|
|Gas station|If the tank is below 0, start after this station|
|Task scheduler|Most common task first|
|Fractional knapsack|Best value per kg first|

## Implementation

```java
import java.util.*;

public class Main {
    static boolean canJump(int[] a) {
        int reach = 0;
        for (int i = 0; i < a.length; i++) {
            if (i > reach) return false;
            reach = Math.max(reach, i + a[i]);
        }
        return true;
    }
    static int minJumps(int[] a) { // like BFS levels
        int jumps = 0, end = 0, far = 0;
        for (int i = 0; i < a.length - 1; i++) {
            far = Math.max(far, i + a[i]);
            if (i == end) { jumps++; end = far; } // this jump is finished
        }
        return jumps;
    }
    static int gasStart(int[] gas, int[] cost) {
        int total = 0, tank = 0, start = 0;
        for (int i = 0; i < gas.length; i++) {
            int d = gas[i] - cost[i];
            total += d;
            tank += d;
            if (tank < 0) { start = i + 1; tank = 0; }
        }
        return total < 0 ? -1 : start;
    }
    static List<Integer> partitionLabels(String s) { // each letter in one part only
        int[] last = new int[26];
        for (int i = 0; i < s.length(); i++) last[s.charAt(i) - 'a'] = i;
        List<Integer> out = new ArrayList<>();
        for (int i = 0, start = 0, end = 0; i < s.length(); i++) {
            end = Math.max(end, last[s.charAt(i) - 'a']);
            if (i == end) { out.add(end - start + 1); start = i + 1; }
        }
        return out;
    }
    static int candy(int[] r) { // two passes: left rule, then right rule
        int[] c = new int[r.length];
        Arrays.fill(c, 1);
        for (int i = 1; i < r.length; i++) if (r[i] > r[i - 1]) c[i] = c[i - 1] + 1;
        for (int i = r.length - 2; i >= 0; i--) if (r[i] > r[i + 1]) c[i] = Math.max(c[i], c[i + 1] + 1);
        return Arrays.stream(c).sum();
    }
    public static void main(String[] args) {
        System.out.println(canJump(new int[]{2, 3, 1, 1, 4}) + " " + canJump(new int[]{3, 2, 1, 0, 4}));
        System.out.println(minJumps(new int[]{2, 3, 1, 1, 4}));
        System.out.println(gasStart(new int[]{1, 2, 3, 4, 5}, new int[]{3, 4, 5, 1, 2}));
        System.out.println(partitionLabels("ababcbacadefegdehijhklij"));
        System.out.println(candy(new int[]{1, 0, 2}));
    }
}
```

**Output**

```text
true false
2
3
[9, 7, 8]
5
```

## 🧪 Practice Problems (LeetCode)

- [ ] [455. Assign Cookies](https://leetcode.com/problems/assign-cookies/) · Easy
- [ ] [860. Lemonade Change](https://leetcode.com/problems/lemonade-change/) · Easy
- [ ] [122. Best Time to Buy and Sell Stock II](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-ii/) · Medium
- [ ] [55. Jump Game](https://leetcode.com/problems/jump-game/) · Medium
- [ ] [45. Jump Game II](https://leetcode.com/problems/jump-game-ii/) · Medium
- [ ] [134. Gas Station](https://leetcode.com/problems/gas-station/) · Medium
- [ ] [763. Partition Labels](https://leetcode.com/problems/partition-labels/) · Medium
- [ ] [435. Non-overlapping Intervals](https://leetcode.com/problems/non-overlapping-intervals/) · Medium
- [ ] [621. Task Scheduler](https://leetcode.com/problems/task-scheduler/) · Medium
- [ ] [406. Queue Reconstruction by Height](https://leetcode.com/problems/queue-reconstruction-by-height/) · Medium
- [ ] [846. Hand of Straights](https://leetcode.com/problems/hand-of-straights/) · Medium
- [ ] [678. Valid Parenthesis String](https://leetcode.com/problems/valid-parenthesis-string/) · Medium
- [ ] [135. Candy](https://leetcode.com/problems/candy/) · Hard
- [ ] [502. IPO](https://leetcode.com/problems/ipo/) · Hard

**Remember:** Try to break your greedy with a small example before you trust it.
