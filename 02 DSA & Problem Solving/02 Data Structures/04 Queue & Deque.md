## Read : [[22. Queue.pdf]]

**Definition:** A queue is First In, First Out (FIFO), like a line at a shop. A **deque** can add and remove at both ends.

|Method|Queue is full or empty|
|---|---|
|`add`, `remove`, `element`|Throws an exception|
|`offer`, `poll`, `peek`|Returns `false` or `null`|

## When to Use (signals)

- Level by level work, shortest path without weights → [[01 BFS & DFS]]
- Process in arrival order
- Maximum of each window → deque in [[06. Monotonic Stack & Queue]]

## Implementation

```java
import java.util.*;

class CircularQueue { // fixed array, reused in a circle
    private final int[] data;
    private int head, size;
    CircularQueue(int capacity) { data = new int[capacity]; }
    boolean offer(int x) {
        if (size == data.length) return false;
        data[(head + size++) % data.length] = x;
        return true;
    }
    Integer poll() {
        if (size == 0) return null;
        int x = data[head];
        head = (head + 1) % data.length;
        size--;
        return x;
    }
}

class QueueWithStacks { // each item moves once, so O(1) amortized
    private final Deque<Integer> in = new ArrayDeque<>(), out = new ArrayDeque<>();
    void offer(int x) { in.push(x); }
    int poll() {
        if (out.isEmpty()) while (!in.isEmpty()) out.push(in.pop());
        return out.pop();
    }
}

public class Main {
    public static void main(String[] args) {
        CircularQueue q = new CircularQueue(2);
        System.out.println(q.offer(1) + " " + q.offer(2) + " " + q.offer(3));
        System.out.println(q.poll() + " " + q.offer(3) + " " + q.poll() + " " + q.poll() + " " + q.poll());
        QueueWithStacks s = new QueueWithStacks();
        s.offer(1); s.offer(2);
        System.out.print(s.poll() + " ");
        s.offer(3);
        System.out.println(s.poll() + " " + s.poll());
    }
}
```

**Output**

```text
true true false
1 true 2 3 null
1 2 3
```

## Practice

- [ ] [232. Implement Queue using Stacks](https://leetcode.com/problems/implement-queue-using-stacks/) · Easy
- [ ] [225. Implement Stack using Queues](https://leetcode.com/problems/implement-stack-using-queues/) · Easy
- [ ] [622. Design Circular Queue](https://leetcode.com/problems/design-circular-queue/) · Medium
- [ ] [933. Number of Recent Calls](https://leetcode.com/problems/number-of-recent-calls/) · Easy
- [ ] [387. First Unique Character in a String](https://leetcode.com/problems/first-unique-character-in-a-string/) · Easy
- [ ] [649. Dota2 Senate](https://leetcode.com/problems/dota2-senate/) · Medium

**Remember:** "First come, first served" or "level by level" → queue.
