**Definition:** Use a heap to keep only the items that matter. Needs [[08 Heap & Priority Queue]].

## Top K: Use the Opposite Heap ⭐

- **K largest → min heap** of size K. The top is the weakest; throw it out.
- **K smallest → max heap** of size K.
- Time $O(n \log k)$, better than sorting $O(n \log n)$ when k is small.

## Two Heaps: Running Median

- Max heap keeps the **smaller half**. Min heap keeps the **bigger half**.
- Sizes differ by at most 1. The median is at the tops.

## Implementation

```java
import java.util.*;

class MedianFinder {
    private final PriorityQueue<Integer> low = new PriorityQueue<>(Comparator.reverseOrder());
    private final PriorityQueue<Integer> high = new PriorityQueue<>();
    void add(int x) {
        low.offer(x);
        high.offer(low.poll());                          // biggest of low goes to high
        if (high.size() > low.size()) low.offer(high.poll()); // low has same or one more
    }
    double median() { return low.size() > high.size() ? low.peek() : (low.peek() + (double) high.peek()) / 2; }
}

public class Main {
    static int kthLargest(int[] a, int k) {
        PriorityQueue<Integer> min = new PriorityQueue<>();
        for (int x : a) {
            min.offer(x);
            if (min.size() > k) min.poll();
        }
        return min.peek();
    }
    static List<Integer> topKFrequent(int[] a, int k) { // bucket way: O(n)
        Map<Integer, Integer> count = new HashMap<>();
        for (int x : a) count.merge(x, 1, Integer::sum);
        List<List<Integer>> bucket = new ArrayList<>();
        for (int i = 0; i <= a.length; i++) bucket.add(new ArrayList<>());
        count.forEach((x, c) -> bucket.get(c).add(x));
        List<Integer> out = new ArrayList<>();
        for (int c = a.length; c > 0; c--) for (int x : bucket.get(c)) if (out.size() < k) out.add(x);
        return out;
    }
    public static void main(String[] args) {
        System.out.println(kthLargest(new int[]{3, 2, 1, 5, 6, 4}, 2));
        System.out.println(topKFrequent(new int[]{1, 1, 1, 2, 2, 3}, 2));
        MedianFinder m = new MedianFinder();
        for (int x : new int[]{5, 2, 8, 1}) { m.add(x); System.out.print(m.median() + " "); }
        System.out.println();
    }
}
```

**Output**

```text
5
[1, 2]
5.0 3.5 5.0 3.5
```

## 🧪 Practice Problems (LeetCode)

- [ ] [703. Kth Largest Element in a Stream](https://leetcode.com/problems/kth-largest-element-in-a-stream/) · Easy
- [ ] [215. Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/) · Medium
- [ ] [347. Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/) · Medium
- [ ] [692. Top K Frequent Words](https://leetcode.com/problems/top-k-frequent-words/) · Medium
- [ ] [973. K Closest Points to Origin](https://leetcode.com/problems/k-closest-points-to-origin/) · Medium
- [ ] [658. Find K Closest Elements](https://leetcode.com/problems/find-k-closest-elements/) · Medium
- [ ] [451. Sort Characters By Frequency](https://leetcode.com/problems/sort-characters-by-frequency/) · Medium
- [ ] [767. Reorganize String](https://leetcode.com/problems/reorganize-string/) · Medium
- [ ] [295. Find Median from Data Stream](https://leetcode.com/problems/find-median-from-data-stream/) · Hard
- [ ] [480. Sliding Window Median](https://leetcode.com/problems/sliding-window-median/) · Hard
- [ ] [502. IPO](https://leetcode.com/problems/ipo/) · Hard

**Remember:** K largest → min heap. It feels reversed, but the smallest of the big ones must leave first.
