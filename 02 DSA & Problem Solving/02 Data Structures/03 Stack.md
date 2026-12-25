## Read : [[21. Stack.pdf]]

**Definition:** A stack is Last In, First Out (LIFO). Like a pile of plates: the last plate placed is taken first.

- `push`, `pop`, `peek` are all $O(1)$.
- In Java use `Deque<Integer> stack = new ArrayDeque<>()`, not the old `Stack` class.

## When to Use (signals)

- Matching brackets or tags
- Undo, back button
- "Nearest greater / smaller" → [[06. Monotonic Stack & Queue]]
- Nested things: `3[a2[b]]`
- Turning recursion into a loop

## Implementation

```java
import java.util.*;

class MinStack { // minimum in O(1)
    private final Deque<int[]> stack = new ArrayDeque<>(); // {value, min so far}
    void push(int x) { stack.push(new int[]{x, stack.isEmpty() ? x : Math.min(x, stack.peek()[1])}); }
    void pop() { stack.pop(); }
    int top() { return stack.peek()[0]; }
    int min() { return stack.peek()[1]; }
}

public class Main {
    static boolean validBrackets(String s) {
        Deque<Character> stack = new ArrayDeque<>();
        for (char c : s.toCharArray()) {
            if (c == '(') stack.push(')');
            else if (c == '[') stack.push(']');
            else if (c == '{') stack.push('}');
            else if (stack.isEmpty() || stack.pop() != c) return false;
        }
        return stack.isEmpty();
    }
    static int evalRPN(String[] tokens) { // "2 1 + 3 *" means (2 + 1) * 3
        Deque<Integer> stack = new ArrayDeque<>();
        for (String t : tokens) {
            if (!"+-*/".contains(t)) { stack.push(Integer.parseInt(t)); continue; }
            int b = stack.pop(), a = stack.pop(); // order matters
            stack.push(switch (t) { case "+" -> a + b; case "-" -> a - b; case "*" -> a * b; default -> a / b; });
        }
        return stack.pop();
    }
    static String decode(String s) { // 3[a2[c]] -> accaccacc
        Deque<Integer> counts = new ArrayDeque<>();
        Deque<StringBuilder> texts = new ArrayDeque<>();
        StringBuilder current = new StringBuilder();
        int n = 0;
        for (char c : s.toCharArray()) {
            if (Character.isDigit(c)) n = n * 10 + (c - '0');
            else if (c == '[') { counts.push(n); texts.push(current); n = 0; current = new StringBuilder(); }
            else if (c == ']') current = texts.pop().append(current.toString().repeat(counts.pop()));
            else current.append(c);
        }
        return current.toString();
    }
    public static void main(String[] args) {
        System.out.println(validBrackets("{[]}()") + " " + validBrackets("(]"));
        System.out.println(evalRPN(new String[]{"2", "1", "+", "3", "*"}));
        System.out.println(decode("3[a2[c]]"));
        MinStack m = new MinStack();
        m.push(5); m.push(2); m.push(7);
        System.out.println(m.min());
        m.pop(); m.pop();
        System.out.println(m.min());
    }
}
```

**Output**

```text
true false
9
accaccacc
2
5
```

## Common Mistakes

- `pop()` or `peek()` on an empty stack.
- Forgetting the last check: stack must be empty at the end.

## Practice

- [ ] [20. Valid Parentheses](https://leetcode.com/problems/valid-parentheses/) · Easy
- [ ] [155. Min Stack](https://leetcode.com/problems/min-stack/) · Medium
- [ ] [232. Implement Queue using Stacks](https://leetcode.com/problems/implement-queue-using-stacks/) · Easy
- [ ] [150. Evaluate Reverse Polish Notation](https://leetcode.com/problems/evaluate-reverse-polish-notation/) · Medium
- [ ] [394. Decode String](https://leetcode.com/problems/decode-string/) · Medium
- [ ] [71. Simplify Path](https://leetcode.com/problems/simplify-path/) · Medium
- [ ] [735. Asteroid Collision](https://leetcode.com/problems/asteroid-collision/) · Medium
- [ ] [227. Basic Calculator II](https://leetcode.com/problems/basic-calculator-ii/) · Medium
- [ ] [224. Basic Calculator](https://leetcode.com/problems/basic-calculator/) · Hard
- [ ] [32. Longest Valid Parentheses](https://leetcode.com/problems/longest-valid-parentheses/) · Hard

**Remember:** "Most recent first" → stack.
