**Definition:** Hashing turns a key into an array position, so you can find it in $O(1)$ on average.

## How `HashMap` Works

```mermaid
flowchart LR
    K["key"] --> H["hashCode()"] --> B["bucket number"] --> L["items in this bucket<br/>check with equals()"]
```

- Two keys in the same bucket = **collision**. Java keeps them in a small list. A long list becomes a balanced tree.
- So the worst case is $O(\log n)$ when keys can be compared, not $O(n)$ (Java 8+).
- The map grows when it is 75% full (default).

## When to Use (signals)

- "Have I seen this before?"
- Count, group, find duplicates
- Find a pair in an **unsorted** array
- Need to remember an index

## Implementation

```java
import java.util.*;

public class Main {
    static int[] twoSum(int[] a, int target) {
        Map<Integer, Integer> seen = new HashMap<>(); // value -> index
        for (int i = 0; i < a.length; i++) {
            Integer j = seen.get(target - a[i]);
            if (j != null) return new int[]{j, i};
            seen.put(a[i], i);
        }
        return new int[0];
    }
    static Collection<List<String>> groupAnagrams(String[] words) {
        Map<String, List<String>> groups = new TreeMap<>();
        for (String w : words) {
            char[] c = w.toCharArray();
            Arrays.sort(c);
            groups.computeIfAbsent(new String(c), k -> new ArrayList<>()).add(w);
        }
        return groups.values();
    }
    // Longest run like 1,2,3,4 in O(n)
    static int longestConsecutive(int[] a) {
        Set<Integer> set = new HashSet<>();
        for (int x : a) set.add(x);
        int best = 0;
        for (int x : set) {
            if (set.contains(x - 1)) continue; // start only from the first number
            int end = x;
            while (set.contains(end + 1)) end++;
            best = Math.max(best, end - x + 1);
        }
        return best;
    }
    public static void main(String[] args) {
        System.out.println(Arrays.toString(twoSum(new int[]{2, 7, 11, 15}, 9)));
        System.out.println(groupAnagrams(new String[]{"eat", "tea", "tan", "ate", "nat", "bat"}));
        System.out.println(longestConsecutive(new int[]{100, 4, 200, 1, 3, 2}));
    }
}
```

**Output**

```text
[0, 1]
[[bat], [eat, tea, ate], [tan, nat]]
4
```

## Tips

- Only small letters? `int[26]` is faster than a map.
- Own class as a key: override both `equals()` and `hashCode()`.

## Practice

- [ ] [1. Two Sum](https://leetcode.com/problems/two-sum/) · Easy
- [ ] [217. Contains Duplicate](https://leetcode.com/problems/contains-duplicate/) · Easy
- [ ] [242. Valid Anagram](https://leetcode.com/problems/valid-anagram/) · Easy
- [ ] [49. Group Anagrams](https://leetcode.com/problems/group-anagrams/) · Medium
- [ ] [128. Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/) · Medium
- [ ] [383. Ransom Note](https://leetcode.com/problems/ransom-note/) · Easy
- [ ] [205. Isomorphic Strings](https://leetcode.com/problems/isomorphic-strings/) · Easy
- [ ] [290. Word Pattern](https://leetcode.com/problems/word-pattern/) · Easy
- [ ] [380. Insert Delete GetRandom O(1)](https://leetcode.com/problems/insert-delete-getrandom-o1/) · Medium
- [ ] [36. Valid Sudoku](https://leetcode.com/problems/valid-sudoku/) · Medium
- [ ] [347. Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/) · Medium

**Remember:** Hashing gives speed and takes memory.
