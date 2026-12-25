**Definition:** A window is a part of the array between `left` and `right`. Move it across the array and update the answer, instead of counting again each time. This often changes $O(n^2)$ to $O(n)$.

---
## When to use - Pattern Recognition

- The problem asks about a **subarray** or **substring** (side by side).
- "Longest", "shortest", "maximum sum of size k", "at most k"
- When the window grows, the count only moves one way.

⚠️ For **sums with negative numbers**, the window does not work. Use [[04 Prefix Sum & Difference Array]].

---
## Two Types

|Type|Window size|Example|
|---|---|---|
|**Fixed**|Always k|Maximum sum of k items|
|**Variable**|Grows and shrinks|Longest substring without repeat|

```mermaid
flowchart LR
    A["Add right item"] --> B{"Window valid?"}
    B -- No --> C["Remove left item<br/>left++"] --> B
    B -- Yes --> D["Update answer"] --> A
```

## Template

```java
int left = 0;
for (int right = 0; right < n; right++) {
    add(right);
    while (windowIsBad()) remove(left++);
    best = Math.max(best, right - left + 1); // longest
}
```

- **Longest:** shrink while bad, update **after** the loop.
- **Shortest:** shrink while good, update **inside** the loop.

## Implementation

```java
import java.util.*;

public class Main {
    static int maxSumOfK(int[] a, int k) {            // fixed
        int sum = 0, best = Integer.MIN_VALUE;
        for (int i = 0; i < a.length; i++) {
            sum += a[i];
            if (i >= k) sum -= a[i - k];              // item leaving the window
            if (i >= k - 1) best = Math.max(best, sum);
        }
        return best;
    }
    static int longestUnique(String s) {              // variable, longest
        Map<Character, Integer> lastIndex = new HashMap<>();
        int left = 0, best = 0;
        for (int right = 0; right < s.length(); right++) {
            Integer last = lastIndex.put(s.charAt(right), right);
            if (last != null) left = Math.max(left, last + 1);
            best = Math.max(best, right - left + 1);
        }
        return best;
    }
    static int shortestWithSum(int[] a, int target) { // variable, shortest, items > 0
        int left = 0, sum = 0, best = Integer.MAX_VALUE;
        for (int right = 0; right < a.length; right++) {
            sum += a[right];
            while (sum >= target) {
                best = Math.min(best, right - left + 1);
                sum -= a[left++];
            }
        }
        return best == Integer.MAX_VALUE ? 0 : best;
    }
    static String minWindow(String s, String t) {     // hard: smallest part with all letters of t
        int[] need = new int[128];
        for (char c : t.toCharArray()) need[c]++;
        int missing = t.length(), left = 0, start = 0, best = Integer.MAX_VALUE;
        for (int right = 0; right < s.length(); right++) {
            if (need[s.charAt(right)]-- > 0) missing--;
            while (missing == 0) {
                if (right - left + 1 < best) { best = right - left + 1; start = left; }
                if (++need[s.charAt(left++)] > 0) missing++;
            }
        }
        return best == Integer.MAX_VALUE ? "" : s.substring(start, start + best);
    }
    static int atMost(int[] a, int k) {               // subarrays with at most k different values
        Map<Integer, Integer> count = new HashMap<>();
        int left = 0, total = 0;
        for (int right = 0; right < a.length; right++) {
            count.merge(a[right], 1, Integer::sum);
            while (count.size() > k) {
                if (count.merge(a[left], -1, Integer::sum) == 0) count.remove(a[left]);
                left++;
            }
            total += right - left + 1;                // all subarrays that end at right
        }
        return total;
    }
    public static void main(String[] args) {
        System.out.println(maxSumOfK(new int[]{2, 1, 5, 1, 3, 2}, 3));
        System.out.println(longestUnique("abcabcbb"));
        System.out.println(shortestWithSum(new int[]{2, 3, 1, 2, 4, 3}, 7));
        System.out.println(minWindow("ADOBECODEBANC", "ABC"));
        int[] a = {1, 2, 1, 2, 3};
        System.out.println("Exactly 2 different: " + (atMost(a, 2) - atMost(a, 1)));
    }
}
```

**Output**

```text
9
3
2
BANC
Exactly 2 different: 7
```

✅ **Trick:** exactly k = at most k − at most (k − 1)

**Time:** $O(n)$. Each item enters once and leaves once.

---
## Common Mistakes

- Using `if` where `while` is needed to shrink.
- Forgetting to remove a key when its count becomes 0.
- Window length is `right - left + 1`, not `right - left`.

---
## 🧪 Practice Problems (LeetCode)

- [ ] [643. Maximum Average Subarray I](https://leetcode.com/problems/maximum-average-subarray-i/) · Easy
- [ ] [1456. Maximum Number of Vowels in a Substring of Given Length](https://leetcode.com/problems/maximum-number-of-vowels-in-a-substring-of-given-length/) · Medium
- [ ] [3. Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/) · Medium
- [ ] [209. Minimum Size Subarray Sum](https://leetcode.com/problems/minimum-size-subarray-sum/) · Medium
- [ ] [424. Longest Repeating Character Replacement](https://leetcode.com/problems/longest-repeating-character-replacement/) · Medium
- [ ] [1004. Max Consecutive Ones III](https://leetcode.com/problems/max-consecutive-ones-iii/) · Medium
- [ ] [904. Fruit Into Baskets](https://leetcode.com/problems/fruit-into-baskets/) · Medium
- [ ] [567. Permutation in String](https://leetcode.com/problems/permutation-in-string/) · Medium
- [ ] [438. Find All Anagrams in a String](https://leetcode.com/problems/find-all-anagrams-in-a-string/) · Medium
- [ ] [713. Subarray Product Less Than K](https://leetcode.com/problems/subarray-product-less-than-k/) · Medium
- [ ] [992. Subarrays with K Different Integers](https://leetcode.com/problems/subarrays-with-k-different-integers/) · Hard
- [ ] [76. Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/) · Hard
- [ ] [239. Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/) · Hard

**Remember:** Subarray + longest/shortest + no negative sum → sliding window.
