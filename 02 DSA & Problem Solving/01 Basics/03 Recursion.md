## Read : [[15. Recursion.pdf]]

**Definition:** Recursion is a method that calls itself on a smaller problem until it reaches a simple case.

## 3 Questions to Write Any Recursion

1. **Base case:** when do I stop?
2. **Trust:** if the call works for the smaller problem, what will it return?
3. **Combine:** how do I build my answer from it?

```mermaid
flowchart TD
    A["fact(3) = 3 × fact(2)"] --> B["fact(2) = 2 × fact(1)"]
    B --> C["fact(1) = 1 (base)"]
    C -. "1" .-> B
    B -. "2" .-> A
```

## Implementation

```java
public class Main {
    static long factorial(int n) {
        if (n <= 1) return 1;            // base
        return n * factorial(n - 1);     // smaller problem + combine
    }

    static boolean isPalindrome(String s, int l, int r) {
        if (l >= r) return true;
        return s.charAt(l) == s.charAt(r) && isPalindrome(s, l + 1, r - 1);
    }

    // Fast power: x^n in O(log n)
    static double power(double x, long n) {
        if (n < 0) return 1 / power(x, -n);
        if (n == 0) return 1;
        double half = power(x, n / 2);
        return n % 2 == 0 ? half * half : half * half * x;
    }

    static void hanoi(int n, char from, char to, char help) {
        if (n == 0) return;
        hanoi(n - 1, from, help, to);
        System.out.println("Disk " + n + ": " + from + " -> " + to);
        hanoi(n - 1, help, to, from);
    }

    public static void main(String[] args) {
        System.out.println(factorial(5));
        System.out.println(isPalindrome("level", 0, 4));
        System.out.println(power(2, 10) + " " + power(2, -1));
        hanoi(2, 'A', 'C', 'B');
    }
}
```

**Output**

```text
120
true
1024.0 0.5
Disk 1: A -> B
Disk 2: A -> C
Disk 1: B -> C
```

## Complexity

- **Time** = number of calls × work in each call.
- **Space** = deepest chain of calls.
- `fib(n) = fib(n-1) + fib(n-2)` makes about $2^n$ calls, because it solves the same thing again and again. Saving answers fixes it → [[01 DP Introduction]].

## Types

|Type|Example|
|---|---|
|One call|Factorial, linked list|
|Two calls|Tree, merge sort, Fibonacci|
|Loop of calls|[[09. Backtracking]]|

## Common Mistakes

- No base case, or the problem does not get smaller → `StackOverflowError`.
- Ignoring the returned value.
- Very deep recursion (for example 100,000). Use a loop or your own stack.

## Practice

- [ ] [509. Fibonacci Number](https://leetcode.com/problems/fibonacci-number/) · Easy
- [ ] [344. Reverse String](https://leetcode.com/problems/reverse-string/) · Easy
- [ ] [50. Pow(x, n)](https://leetcode.com/problems/powx-n/) · Medium
- [ ] [206. Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/) · Easy
- [ ] [21. Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/) · Easy
- [ ] [24. Swap Nodes in Pairs](https://leetcode.com/problems/swap-nodes-in-pairs/) · Medium

**Remember:** Don't follow every call in your head. Trust the smaller call.
