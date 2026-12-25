**Definition:** A heap always gives you the smallest (min heap) or largest (max heap) item first. It is a full tree stored in an array.

- Parent of `i`: `(i - 1) / 2`. Children: `2i + 1`, `2i + 2`.

|Action|Time|
|---|---|
|See the top|$O(1)$|
|Add, remove top|$O(\log n)$|
|Build from n items|$O(n)$|
|Find any item|$O(n)$|

## When to Use (signals)

- "Top K", "K largest", "K closest" → [[11. Top K & Two Heaps]]
- "Merge K sorted"
- Always take the smallest next: Dijkstra, scheduling
- Median of a stream → two heaps

## Implementation

```java
import java.util.*;

class MinHeap {
    private int[] a = new int[4];
    private int size;

    void add(int x) {
        if (size == a.length) a = Arrays.copyOf(a, size * 2);
        a[size] = x;
        int i = size++;
        while (i > 0 && a[i] < a[(i - 1) / 2]) { // move up
            swap(i, (i - 1) / 2);
            i = (i - 1) / 2;
        }
    }
    int poll() {
        if (size == 0) throw new NoSuchElementException();
        int top = a[0];
        a[0] = a[--size];
        int i = 0;
        while (true) {                            // move down
            int small = i, l = 2 * i + 1, r = 2 * i + 2;
            if (l < size && a[l] < a[small]) small = l;
            if (r < size && a[r] < a[small]) small = r;
            if (small == i) break;
            swap(i, small);
            i = small;
        }
        return top;
    }
    boolean isEmpty() { return size == 0; }
    private void swap(int i, int j) { int t = a[i]; a[i] = a[j]; a[j] = t; }
}

public class Main {
    public static void main(String[] args) {
        MinHeap h = new MinHeap();
        for (int x : new int[]{5, 1, 8, 3, 2, 9}) h.add(x);
        StringBuilder sb = new StringBuilder();
        while (!h.isEmpty()) sb.append(h.poll()).append(' ');
        System.out.println(sb.toString().trim());
    }
}
```

**Output**

```text
1 2 3 5 8 9
```

In interviews use `PriorityQueue`, but know how up and down moves work.

## Practice

- [ ] [1046. Last Stone Weight](https://leetcode.com/problems/last-stone-weight/) · Easy
- [ ] [703. Kth Largest Element in a Stream](https://leetcode.com/problems/kth-largest-element-in-a-stream/) · Easy
- [ ] [215. Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/) · Medium
- [ ] [973. K Closest Points to Origin](https://leetcode.com/problems/k-closest-points-to-origin/) · Medium
- [ ] [621. Task Scheduler](https://leetcode.com/problems/task-scheduler/) · Medium
- [ ] [767. Reorganize String](https://leetcode.com/problems/reorganize-string/) · Medium
- [ ] [1642. Furthest Building You Can Reach](https://leetcode.com/problems/furthest-building-you-can-reach/) · Medium
- [ ] [295. Find Median from Data Stream](https://leetcode.com/problems/find-median-from-data-stream/) · Hard

**Remember:** Need the smallest or largest again and again → heap.
