**Definition:** Ready-made Java data structures for coding problems.

|Need|Use|Main methods|Cost|
|---|---|---|---|
|List with index|`ArrayList`|`get`, `add`, `set`|$O(1)$; insert in middle $O(n)$|
|Stack|`ArrayDeque`|`push`, `pop`, `peek`|$O(1)$|
|Queue|`ArrayDeque`|`offer`, `poll`, `peek`|$O(1)$|
|Fast lookup|`HashMap`, `HashSet`|`get`, `put`, `contains`|$O(1)$ average|
|Sorted keys|`TreeMap`, `TreeSet`|`floorKey`, `ceilingKey`, `firstKey`|$O(\log n)$|
|Smallest or largest first|`PriorityQueue`|`offer`, `poll`, `peek`|$O(\log n)$; `peek` $O(1)$|
|Keep insert order|`LinkedHashMap`|same as `HashMap`|$O(1)$ average|

## Useful Code

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        // Count items
        Map<Character, Integer> count = new HashMap<>();
        for (char c : "banana".toCharArray()) count.merge(c, 1, Integer::sum);
        System.out.println(count);

        // Group items
        Map<Integer, List<String>> byLength = new TreeMap<>();
        for (String w : List.of("hi", "cat", "me")) byLength.computeIfAbsent(w.length(), k -> new ArrayList<>()).add(w);
        System.out.println(byLength);

        // Max heap
        PriorityQueue<Integer> max = new PriorityQueue<>(Comparator.reverseOrder());
        max.addAll(List.of(3, 9, 4));
        System.out.println(max.poll());

        // Sort by two rules
        int[][] a = {{2, 5}, {1, 9}, {2, 1}};
        Arrays.sort(a, (x, y) -> x[0] != y[0] ? Integer.compare(x[0], y[0]) : Integer.compare(x[1], y[1]));
        System.out.println(Arrays.deepToString(a));

        // Nearest keys
        TreeMap<Integer, String> tree = new TreeMap<>(Map.of(10, "a", 20, "b"));
        System.out.println(tree.floorKey(15) + " " + tree.ceilingKey(15));

        // Character tricks
        System.out.println(('d' - 'a') + " " + (char) ('a' + 2) + " " + ('7' - '0'));
    }
}
```

**Output**

```text
{a=3, b=1, n=2}
{2=[hi, me], 3=[cat]}
9
[[1, 9], [2, 1], [2, 5]]
10 20
3 c 7
```

## Common Mistakes

- **`(a, b) -> a - b` can overflow.** Use `Integer.compare(a, b)`.
- **`==` on `Integer`** compares objects. Use `.equals()`.
- `list.remove(5)` removes **index** 5. To remove the value: `list.remove(Integer.valueOf(5))`.
- An `int[]` as a map key does not work. Use a `String`, `List` or one combined number.
- `PriorityQueue` printed or looped is **not** in sorted order. Only `poll()` is.
- `ArrayDeque` does not allow `null`.
- `Arrays.sort()` on objects is stable (equal items keep their order).
- `int` holds up to about $2.1 \times 10^9$. Use `long` for sums and products.

**Remember:** Choosing the right structure is often half of the solution.
