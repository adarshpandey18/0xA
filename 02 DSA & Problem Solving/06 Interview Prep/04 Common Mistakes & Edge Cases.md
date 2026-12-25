## Check Before You Say "Done"

- [ ] Empty input, one item, two items
- [ ] All items the same
- [ ] Already sorted, sorted in reverse
- [ ] Negative numbers and zero
- [ ] Very big numbers (overflow)
- [ ] No answer exists
- [ ] Even and odd length
- [ ] `k = 0`, `k = n`, `k > n`
- [ ] Tree: empty, one node, one long line
- [ ] Graph: separate parts, cycle, edge to itself

## Common Bugs in Java

|Bug|Fix|
|---|---|
|`int` overflow in sum or product|`long`; cast **before** multiplying: `(long) a * b`|
|`(lo + hi) / 2` overflow|`lo + (hi - lo) / 2`|
|`(a, b) -> a - b` overflow|`Integer.compare(a, b)`|
|`==` on `Integer` or `String`|`.equals()`|
|Added the same list again and again|`new ArrayList<>(path)`|
|Changing a list while looping|`removeIf()` or an iterator|
|`s += c` in a loop|`StringBuilder`|
|Static variable keeps old data between tests|Reset it, or don't use static|
|`Arrays.asList(intArray)`|Gives a list with one `int[]`. Use streams or a loop|
|`Arrays.fill(rows, new int[n])`|All rows are the same array. Make a new one per row|
|`Math.abs(Integer.MIN_VALUE)` is negative|Use `long`|

## Infinite Loop Check

- **Binary search:** does the range get smaller each time?
- **Two pointers:** does a pointer always move?
- **BFS/DFS:** did you mark nodes as seen?

## Debug Fast

1. Take the smallest input that fails.
2. Write the variables in a table for each step.
3. Find the first line where the value is not what you expect.

**Remember:** Most failed answers are a right idea with a small bug. Keep 5 minutes for testing.
