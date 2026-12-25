## Read : [[14. Bitwise Operators .pdf]]

**Definition:** Bit manipulation works directly on the 0s and 1s of a number. It is fast and uses little memory.

|Operator|Rule|Example (5 = 101, 3 = 011)|
|---|---|---|
|`&` AND|1 if both are 1|`5 & 3 = 1`|
|`\|` OR|1 if any is 1|`5 \| 3 = 7`|
|`^` XOR|1 if different|`5 ^ 3 = 6`|
|`~` NOT|Flips all bits|`~5 = -6`|
|`<<`|Left shift = × 2|`5 << 1 = 10`|
|`>>`|Right shift = ÷ 2, keeps sign|`5 >> 1 = 2`|
|`>>>`|Right shift, fills with 0|for unsigned work|

## Tricks to Remember ⭐

|Goal|Code|
|---|---|
|Is odd?|`(n & 1) == 1`|
|Read bit i|`(n >> i) & 1`|
|Set bit i|`n \| (1 << i)`|
|Clear bit i|`n & ~(1 << i)`|
|Flip bit i|`n ^ (1 << i)`|
|Remove the lowest 1|`n & (n - 1)`|
|Get the lowest 1|`n & -n`|
|Power of two?|`n > 0 && (n & (n - 1)) == 0`|

**XOR rules:** `a ^ a = 0`, `a ^ 0 = a`, order does not matter. So pairs cancel.

## Implementation

```java
import java.util.*;

public class Main {
    static int singleNumber(int[] nums) {      // others appear twice
        int x = 0;
        for (int n : nums) x ^= n;
        return x;
    }
    static int countOnes(int n) {
        int count = 0;
        while (n != 0) { n &= n - 1; count++; }
        return count;
    }
    static List<List<Integer>> subsets(int[] nums) { // each mask = one subset
        List<List<Integer>> all = new ArrayList<>();
        for (int mask = 0; mask < (1 << nums.length); mask++) {
            List<Integer> one = new ArrayList<>();
            for (int i = 0; i < nums.length; i++) if (((mask >> i) & 1) == 1) one.add(nums[i]);
            all.add(one);
        }
        return all;
    }
    static int[] twoSingles(int[] nums) {      // two numbers appear once
        int xor = 0;
        for (int n : nums) xor ^= n;
        int bit = xor & -xor;                  // a bit where the two differ
        int a = 0;
        for (int n : nums) if ((n & bit) != 0) a ^= n;
        return new int[]{a, xor ^ a};
    }
    public static void main(String[] args) {
        System.out.println(singleNumber(new int[]{4, 1, 2, 1, 2}));
        System.out.println(countOnes(11));
        System.out.println(subsets(new int[]{1, 2, 3}));
        int[] two = twoSingles(new int[]{1, 2, 1, 3, 2, 5});
        Arrays.sort(two);
        System.out.println(Arrays.toString(two));
    }
}
```

**Output**

```text
4
3
[[], [1], [2], [1, 2], [3], [1, 3], [2, 3], [1, 2, 3]]
[3, 5]
```

## Common Mistakes

- `1 << 31` is negative in `int`. Use `1L << i` for big shifts.
- `==` runs before `&` in Java. Write `(n & 1) == 1` with brackets.

## Practice

- [ ] [136. Single Number](https://leetcode.com/problems/single-number/) · Easy
- [ ] [191. Number of 1 Bits](https://leetcode.com/problems/number-of-1-bits/) · Easy
- [ ] [231. Power of Two](https://leetcode.com/problems/power-of-two/) · Easy
- [ ] [268. Missing Number](https://leetcode.com/problems/missing-number/) · Easy
- [ ] [338. Counting Bits](https://leetcode.com/problems/counting-bits/) · Easy
- [ ] [190. Reverse Bits](https://leetcode.com/problems/reverse-bits/) · Easy
- [ ] [137. Single Number II](https://leetcode.com/problems/single-number-ii/) · Medium
- [ ] [260. Single Number III](https://leetcode.com/problems/single-number-iii/) · Medium
- [ ] [371. Sum of Two Integers](https://leetcode.com/problems/sum-of-two-integers/) · Medium
- [ ] [201. Bitwise AND of Numbers Range](https://leetcode.com/problems/bitwise-and-of-numbers-range/) · Medium

**Remember:** "Appears once, others twice" → XOR.
