**Definition:** You have items and a limit. Choose items to get the best value, or reach an exact sum.

|Type|Rule|Inner loop over the limit|
|---|---|---|
|**0/1**|Each item once|**High → low**|
|**Unbounded**|Item can be used many times|**Low → high**|

**Why?** High → low reads old values, so the item is not used twice. Low → high reads new values, so it can be used again.

## Same Pattern, Different Question

|Question|Type|
|---|---|
|Subset Sum, Partition Equal Subset|0/1, true/false|
|Target Sum|0/1, count ways|
|Coin Change (fewest coins)|Unbounded, minimum|
|Coin Change II (ways)|Unbounded, count|

## Implementation

```java
import java.util.*;

public class Main {
    static int knapsack(int[] weight, int[] value, int limit) { // 0/1
        int[] dp = new int[limit + 1]; // dp[w] = best value with limit w
        for (int i = 0; i < weight.length; i++)
            for (int w = limit; w >= weight[i]; w--)
                dp[w] = Math.max(dp[w], dp[w - weight[i]] + value[i]);
        return dp[limit];
    }
    static boolean canPartition(int[] a) { // two groups with the same sum
        int sum = Arrays.stream(a).sum();
        if (sum % 2 == 1) return false;
        boolean[] dp = new boolean[sum / 2 + 1];
        dp[0] = true;
        for (int x : a) for (int s = sum / 2; s >= x; s--) dp[s] |= dp[s - x];
        return dp[sum / 2];
    }
    static int coinChange(int[] coins, int amount) { // fewest coins
        int big = amount + 1;
        int[] dp = new int[amount + 1];
        Arrays.fill(dp, big);
        dp[0] = 0;
        for (int c : coins) for (int a = c; a <= amount; a++) dp[a] = Math.min(dp[a], dp[a - c] + 1);
        return dp[amount] == big ? -1 : dp[amount];
    }
    static int coinWays(int[] coins, int amount) { // combinations: coins in the OUTER loop
        int[] dp = new int[amount + 1];
        dp[0] = 1;
        for (int c : coins) for (int a = c; a <= amount; a++) dp[a] += dp[a - c];
        return dp[amount];
    }
    static int orderedWays(int[] coins, int amount) { // order matters: amount in the OUTER loop
        int[] dp = new int[amount + 1];
        dp[0] = 1;
        for (int a = 1; a <= amount; a++) for (int c : coins) if (c <= a) dp[a] += dp[a - c];
        return dp[amount];
    }
    public static void main(String[] args) {
        System.out.println(knapsack(new int[]{1, 3, 4, 5}, new int[]{1, 4, 5, 7}, 7));
        System.out.println(canPartition(new int[]{1, 5, 11, 5}));
        System.out.println(coinChange(new int[]{1, 3, 4}, 6));
        System.out.println(coinWays(new int[]{1, 2, 3}, 4) + " " + orderedWays(new int[]{1, 2, 3}, 4));
    }
}
```

**Output**

```text
9
true
2
4 7
```

- `1+3` and `3+1` are one **combination** but two **ordered ways**. The loop order decides.
- **Target Sum:** plus group = `(total + target) / 2`. Then count subsets with this sum.

**Time:** $O(\text{items} \times \text{limit})$

## Practice

- [ ] [416. Partition Equal Subset Sum](https://leetcode.com/problems/partition-equal-subset-sum/) · Medium
- [ ] [494. Target Sum](https://leetcode.com/problems/target-sum/) · Medium
- [ ] [322. Coin Change](https://leetcode.com/problems/coin-change/) · Medium
- [ ] [518. Coin Change II](https://leetcode.com/problems/coin-change-ii/) · Medium
- [ ] [377. Combination Sum IV](https://leetcode.com/problems/combination-sum-iv/) · Medium
- [ ] [279. Perfect Squares](https://leetcode.com/problems/perfect-squares/) · Medium
- [ ] [474. Ones and Zeroes](https://leetcode.com/problems/ones-and-zeroes/) · Medium
- [ ] [1049. Last Stone Weight II](https://leetcode.com/problems/last-stone-weight-ii/) · Medium
- [ ] [698. Partition to K Equal Sum Subsets](https://leetcode.com/problems/partition-to-k-equal-sum-subsets/) · Medium
- [ ] [879. Profitable Schemes](https://leetcode.com/problems/profitable-schemes/) · Hard

**Remember:** Use once → loop backwards. Use many times → loop forwards.
