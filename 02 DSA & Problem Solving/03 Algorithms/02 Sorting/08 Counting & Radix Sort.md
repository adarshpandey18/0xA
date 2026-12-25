**Definition:** These sorts do not compare items. They count them. So they can be faster than $O(n \log n)$ for small whole numbers.

- **Counting sort:** count each value, then write them in order. Time $O(n + k)$, where k = range of values.
- **Radix sort:** sort by last digit, then the next digit, and so on. Each pass must be **stable**. Time $O(d(n + 10))$, where d = number of digits.

```java
import java.util.Arrays;

public class Main {
	static int[] countingSort(int[] nums) {
		int min = Arrays.stream(nums).min().orElse(0), max = Arrays.stream(nums).max().orElse(-1);
		int[] count = new int[max - min + 1];
		for (int x : nums) count[x - min]++;
		int[] out = new int[nums.length];
		int k = 0;
		for (int v = 0; v < count.length; v++) while (count[v]-- > 0) out[k++] = v + min;
		return out;
	}
	static int[] radixSort(int[] nums) { // numbers >= 0
		int max = Arrays.stream(nums).max().orElse(0);
		for (long place = 1; max / place > 0; place *= 10) {
			int[] end = new int[10], out = new int[nums.length];
			for (int x : nums) end[(int) (x / place % 10)]++;
			for (int d = 1; d < 10; d++) end[d] += end[d - 1];
			for (int i = nums.length - 1; i >= 0; i--) // from the back = stable
				out[--end[(int) (nums[i] / place % 10)]] = nums[i];
			nums = out;
		}
		return nums;
	}
	public static void main(String[] args) {
		System.out.println(Arrays.toString(countingSort(new int[]{4, -1, 2, 2, 0})));
		System.out.println(Arrays.toString(radixSort(new int[]{170, 45, 75, 90, 802, 24, 2, 66})));
	}
}
```

**Output**

```text
[-1, 0, 2, 2, 4]
[2, 24, 45, 66, 75, 90, 170, 802]
```

- **Don't use** counting sort when the range is very big (for example, 1 to $10^9$).

## Practice

- [ ] [1122. Relative Sort Array](https://leetcode.com/problems/relative-sort-array/) · Easy
- [ ] [274. H-Index](https://leetcode.com/problems/h-index/) · Medium
- [ ] [451. Sort Characters By Frequency](https://leetcode.com/problems/sort-characters-by-frequency/) · Medium
- [ ] [164. Maximum Gap](https://leetcode.com/problems/maximum-gap/) · Medium
- [ ] [347. Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/) · Medium
