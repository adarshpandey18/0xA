**Definition:** Problems with start and end times. Almost always **sort first**.

**Overlap rule:** A and B overlap if `A.start <= B.end && B.start <= A.end` (use `<` if touching ends do not count).

|Goal|Sort by|
|---|---|
|Merge, insert|Start|
|Keep the most that do not overlap|**End**|
|How many at the same time|Sweep line, or min heap of end times|

## Implementation

```java
import java.util.*;

public class Main {
    static int[][] merge(int[][] in) {
        int[][] a = in.clone();
        Arrays.sort(a, Comparator.comparingInt(x -> x[0]));
        List<int[]> out = new ArrayList<>();
        for (int[] x : a) {
            int[] last = out.isEmpty() ? null : out.get(out.size() - 1);
            if (last == null || x[0] > last[1]) out.add(x.clone());
            else last[1] = Math.max(last[1], x[1]); // max: x can be fully inside
        }
        return out.toArray(new int[0][]);
    }
    static int removeToAvoidOverlap(int[][] in) {
        int[][] a = in.clone();
        Arrays.sort(a, Comparator.comparingInt(x -> x[1])); // earliest end first
        int kept = 0;
        long end = Long.MIN_VALUE;
        for (int[] x : a) if (x[0] >= end) { kept++; end = x[1]; }
        return a.length - kept;
    }
    // Sweep line: +1 at a start, -1 at an end. Biggest running sum = rooms
    static int roomsNeeded(int[][] a) {
        TreeMap<Integer, Integer> change = new TreeMap<>();
        for (int[] x : a) { change.merge(x[0], 1, Integer::sum); change.merge(x[1], -1, Integer::sum); }
        int now = 0, best = 0;
        for (int c : change.values()) best = Math.max(best, now += c);
        return best;
    }
    public static void main(String[] args) {
        System.out.println(Arrays.deepToString(merge(new int[][]{{1, 3}, {8, 10}, {2, 6}, {15, 18}})));
        System.out.println(removeToAvoidOverlap(new int[][]{{1, 2}, {2, 3}, {3, 4}, {1, 3}}));
        System.out.println(roomsNeeded(new int[][]{{0, 30}, {5, 10}, {15, 20}}));
    }
}
```

**Output**

```text
[[1, 6], [8, 10], [15, 18]]
1
2
```

**Time:** $O(n \log n)$ for sorting

## 🧪 Practice Problems (LeetCode)

- [ ] [56. Merge Intervals](https://leetcode.com/problems/merge-intervals/) · Medium
- [ ] [57. Insert Interval](https://leetcode.com/problems/insert-interval/) · Medium
- [ ] [435. Non-overlapping Intervals](https://leetcode.com/problems/non-overlapping-intervals/) · Medium
- [ ] [452. Minimum Number of Arrows to Burst Balloons](https://leetcode.com/problems/minimum-number-of-arrows-to-burst-balloons/) · Medium
- [ ] [986. Interval List Intersections](https://leetcode.com/problems/interval-list-intersections/) · Medium
- [ ] [1094. Car Pooling](https://leetcode.com/problems/car-pooling/) · Medium
- [ ] [729. My Calendar I](https://leetcode.com/problems/my-calendar-i/) · Medium
- [ ] [731. My Calendar II](https://leetcode.com/problems/my-calendar-ii/) · Medium
- [ ] [2406. Divide Intervals Into Minimum Number of Groups](https://leetcode.com/problems/divide-intervals-into-minimum-number-of-groups/) · Medium

**Remember:** Merge → sort by start. Pick the most → sort by end.
