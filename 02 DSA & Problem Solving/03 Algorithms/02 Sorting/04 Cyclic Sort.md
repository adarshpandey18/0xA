## Read : [[12. Cyclic Sort.pdf]]

```java
import java.util.Arrays;

public class Main {
	public static void main(String[] args) {
		int[] nums = {5, 4, 3, 2, 1};
		cyclicSort(nums);
		System.out.println(Arrays.toString(nums));
	}
	public static void cyclicSort(int[]nums) {
		int index = 0;
		while(index != nums.length) {
			int rightIndex = nums[index] - 1;
			if(nums[rightIndex] != nums[index]) {
				swap(nums, rightIndex, index);
			} else {
				index++;
			}
		}
	}
	public static void swap(int[]nums, int i, int j) {
		int temp = nums[i];
		nums[i] = nums[j];
		nums[j] = temp;
	}
}

```

---

## More Details

**Definition:** When the numbers are `1..n` (or `0..n-1`), each number has a fixed place: value `v` goes to index `v - 1`.

- **Time:** $O(n)$. Each swap puts one number in its final place.
- **Space:** $O(1)$

## When to Use (signals) ⭐

- Array of size `n` with numbers from `1` to `n`
- Find the **missing**, **duplicate** or **first missing positive** number
- No extra memory allowed

After sorting, the first index where `nums[i] != i + 1` shows the answer.

```java
public class Main {
	static int firstMissingPositive(int[] nums) {
		int i = 0;
		while (i < nums.length) {
			int right = nums[i] - 1;
			// skip numbers that have no place in the array
			if (nums[i] > 0 && nums[i] <= nums.length && nums[right] != nums[i]) {
				int temp = nums[i];
				nums[i] = nums[right];
				nums[right] = temp;
			} else {
				i++;
			}
		}
		for (i = 0; i < nums.length; i++) {
			if (nums[i] != i + 1) return i + 1;
		}
		return nums.length + 1;
	}
	public static void main(String[] args) {
		System.out.println(firstMissingPositive(new int[]{3, 4, -1, 1}));
		System.out.println(firstMissingPositive(new int[]{1, 2, 3}));
	}
}
```

**Output**

```text
2
4
```

## Practice

- [ ] [268. Missing Number](https://leetcode.com/problems/missing-number/) · Easy
- [ ] [448. Find All Numbers Disappeared in an Array](https://leetcode.com/problems/find-all-numbers-disappeared-in-an-array/) · Easy
- [ ] [442. Find All Duplicates in an Array](https://leetcode.com/problems/find-all-duplicates-in-an-array/) · Medium
- [ ] [645. Set Mismatch](https://leetcode.com/problems/set-mismatch/) · Easy
- [ ] [287. Find the Duplicate Number](https://leetcode.com/problems/find-the-duplicate-number/) · Medium
- [ ] [41. First Missing Positive](https://leetcode.com/problems/first-missing-positive/) · Hard
