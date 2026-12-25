**Definition:** Dynamic Programming (DP) solves a problem by solving smaller ones **once** and saving the answers.

## When to use (signals) ⭐

- "**How many ways**", "**minimum / maximum** cost", "**is it possible**"
- At each step you have a **choice** (take or skip, left or down)
- The same smaller problem comes again and again

## 5 Steps for Any DP ⭐

1. **State:** what does `dp[i]` mean? Say it in one clear sentence.
2. **Choice:** what can I do at this step?
3. **Formula:** how does `dp[i]` come from smaller states?
4. **Base:** which answers do I know at once?
5. **Order:** which states must be ready first? Where is the final answer?

## Path to a Solution

```mermaid
flowchart LR
    A["1. Recursion<br/>(try all choices)"] --> B["2. Memo<br/>(save answers)"] --> C["3. Table<br/>(loop)"] --> D["4. Less space"]
```

Always start from recursion. Don't start from the table.

## Example: Climbing Stairs (1 or 2 steps)

- **State:** `f(i)` = number of ways to reach step i
- **Choice:** last move was 1 or 2 steps
- **Formula:** `f(i) = f(i-1) + f(i-2)`
- **Base:** `f(0) = 1`, `f(1) = 1`

```java
public class Main {
    static int calls;
    static long plain(int n) {                       // 1. O(2^n) at most
        calls++;
        return n <= 1 ? 1 : plain(n - 1) + plain(n - 2);
    }
    static long memo(int n, long[] saved) {          // 2. O(n) time, O(n) space
        calls++;
        if (n <= 1) return 1;
        if (saved[n] != 0) return saved[n];
        return saved[n] = memo(n - 1, saved) + memo(n - 2, saved);
    }
    static long table(int n) {                       // 3. no recursion
        long[] dp = new long[Math.max(2, n + 1)];
        dp[0] = dp[1] = 1;
        for (int i = 2; i <= n; i++) dp[i] = dp[i - 1] + dp[i - 2];
        return dp[n];
    }
    static long small(int n) {                       // 4. O(1) space
        long a = 1, b = 1;
        for (int i = 2; i <= n; i++) { long c = a + b; a = b; b = c; }
        return b;
    }
    public static void main(String[] args) {
        System.out.print(plain(25) + " with " + calls + " calls; ");
        calls = 0;
        System.out.println(memo(25, new long[26]) + " with " + calls + " calls");
        System.out.println(table(25) + " " + small(25));
    }
}
```

**Output**

```text
121393 with 242785 calls; 121393 with 49 calls
121393 121393
```

**Time of any DP** = number of states × work per state

## Memo vs Table

|Memo (top-down)|Table (bottom-up)|
|---|---|
|Easy to write from recursion|No stack overflow|
|Solves only needed states|Can save space|

## Common Mistakes

- Unclear meaning of `dp[i]`. This is the biggest reason for getting stuck.
- Using `0` for "not solved" when `0` is a real answer. Use `-1` or `Integer[]`.
- `Integer.MAX_VALUE + 1` overflows. Use a big safe number like `1_000_000_000`.

## DP Families

|Family|Example|
|---|---|
|[[02 1D DP]]|House Robber|
|[[03 Grid DP]]|Unique Paths|
|[[04 Knapsack DP]]|Coin Change|
|[[05 String DP]]|LCS, Edit Distance|
|[[06 Longest Increasing Subsequence]]|LIS|
|[[07 Stock DP]]|Buy and Sell Stock|
|[[08 Interval DP]]|Burst Balloons|
|[[09 Tree DP]]|House Robber III|
|[[10 Bitmask & Digit DP]]|Travelling salesman|

## Practice

- [ ] [509. Fibonacci Number](https://leetcode.com/problems/fibonacci-number/) · Easy
- [ ] [70. Climbing Stairs](https://leetcode.com/problems/climbing-stairs/) · Easy
- [ ] [746. Min Cost Climbing Stairs](https://leetcode.com/problems/min-cost-climbing-stairs/) · Easy
- [ ] [1137. N-th Tribonacci Number](https://leetcode.com/problems/n-th-tribonacci-number/) · Easy

**Remember:** DP = recursion + saved answers.
