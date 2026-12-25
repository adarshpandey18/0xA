## Read : [[16. Time Complexity.pdf]]

**Definition:** Complexity tells how the time or memory grows when the input size `n` grows. It is not seconds.

## Order (fast to slow)

|Big-O|Name|Example|
|---|---|---|
|$O(1)$|Constant|Array index, average `HashMap` get|
|$O(\log n)$|Logarithmic|Binary search|
|$O(n)$|Linear|One loop|
|$O(n \log n)$|–|Merge sort, heap sort|
|$O(n^2)$|Quadratic|Two nested loops|
|$O(2^n)$|Exponential|All subsets|
|$O(n!)$|Factorial|All orders (permutations)|

## Rules

1. Drop constants: $O(2n) = O(n)$
2. Keep the biggest part: $O(n^2 + n) = O(n^2)$
3. One loop after another → add. Loop inside a loop → multiply.
4. Two inputs → two letters: $O(n + m)$
5. Halving each time → $O(\log n)$

## Guess the Needed Solution From `n` ⭐

Rough guide, taking about $10^8$ simple steps per second.

|Limit on n|You can use|Think of|
|---|---|---|
|n ≤ 10|$O(n!)$|Permutations|
|n ≤ 20|$O(2^n)$|Backtracking, bitmask|
|n ≤ 500|$O(n^3)$|Interval DP, Floyd-Warshall|
|n ≤ 5,000|$O(n^2)$|2D DP, two loops|
|n ≤ 100,000|$O(n \log n)$|Sort, heap, binary search|
|n ≤ 1,000,000|$O(n)$|Two pointers, sliding window, hashing|
|n is huge ($10^9$+)|$O(\log n)$ or $O(1)$|Binary search on answer, math|

## Hidden Costs in Java

- `s += "x"` in a loop is $O(n^2)$. Use `StringBuilder`.
- `list.contains()` and `list.remove(0)` on `ArrayList` are $O(n)$.
- `s.substring()` copies: $O(\text{length})$.
- Recursion uses stack memory = depth of the calls.

## Special Words

- **Worst case:** slowest input. This is what interviews usually ask.
- **Amortized:** average over many operations. `ArrayList.add()` is sometimes $O(n)$ (when it grows), but $O(1)$ amortized.

## Common Trap

This looks like $O(n^2)$ but is $O(n)$. `left` moves at most `n` times **in total**.

```java
for (int right = 0; right < n; right++) {
    while (left < right && bad()) left++;
}
```

**Remember:** Read the limits first. They tell you which solution is expected.
