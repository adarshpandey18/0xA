## Quick Sort : [[18. Quick Sort.pdf]]

```java
import java.util.Arrays;

public class Main {
	public static void main(String[] args) {
		int[] nums = {5, 4, 3, 2, 1};
		quickSort(nums, 0, nums.length-1);
		System.out.println(Arrays.toString(nums));
	}
	public static void quickSort(int[]nums, int start, int end) {
		if(start >= end) {
			return;
		}

		int s = start;
		int e = end;
		int mid = s + (e - s)/2;
		int pivot = nums[mid];
		
		while(s <= e) {
			while(nums[s] < pivot) s++;
			while(nums[e] > pivot) e--;

			if(s <= e) {
				int temp = nums[s];
				nums[s] = nums[e];
				nums[e] = temp;
				s++;
				e--;
			}
		}
		quickSort(nums, start, e);
		quickSort(nums, s, end);
	}
	
}

```

---

## More Details

**Definition:** Choose a **pivot**. Put smaller items on the left and bigger on the right. Repeat for both sides.

|Case|Time|When|
|---|---|---|
|Best, average|$O(n \log n)$|Pivot splits near the middle|
|Worst|$O(n^2)$|Pivot is always the smallest or biggest|

- **Space:** $O(\log n)$ average for recursion · **Stable:** no
- **Avoid the worst case:** choose a random pivot.
- In the code above, use `<` and `>` (not `<=`), so the pointers stop at the pivot and never leave the array.

## Quick Select: Kth Largest Without Full Sort ⭐

Go only into the side that has the answer. **Average $O(n)$**, worst $O(n^2)$.

```java
import java.util.concurrent.ThreadLocalRandom;

public class Main {
	static int kthLargest(int[] nums, int k) {
		int target = nums.length - k; // its index when sorted
		int start = 0, end = nums.length - 1;
		while (start < end) {
			int pivot = nums[ThreadLocalRandom.current().nextInt(start, end + 1)];
			int s = start, e = end;
			while (s <= e) {
				while (nums[s] < pivot) s++;
				while (nums[e] > pivot) e--;
				if (s <= e) {
					int temp = nums[s];
					nums[s++] = nums[e];
					nums[e--] = temp;
				}
			}
			if (target <= e) end = e;
			else if (target >= s) start = s;
			else break; // between the parts: already in place
		}
		return nums[target];
	}
	public static void main(String[] args) {
		System.out.println(kthLargest(new int[]{3, 2, 1, 5, 6, 4}, 2));
	}
}
```

**Output**

```text
5
```

## Practice

- [ ] [912. Sort an Array](https://leetcode.com/problems/sort-an-array/) · Medium
- [ ] [215. Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/) · Medium
- [ ] [75. Sort Colors](https://leetcode.com/problems/sort-colors/) · Medium
- [ ] [973. K Closest Points to Origin](https://leetcode.com/problems/k-closest-points-to-origin/) · Medium

Compare all sorts: [[09 Sorting Comparison]]
