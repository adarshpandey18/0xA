## Read : [[17. Merge Sort.pdf]]

**Definition:** Split the array in half, sort each half, then merge the two sorted halves.

```mermaid
flowchart TD
    A["5 2 4 1"] --> B["5 2"]
    A --> C["4 1"]
    B --> D["2 5"]
    C --> E["1 4"]
    D --> F["1 2 4 5"]
    E --> F
```

```java
import java.util.Arrays;

public class Main {
	public static void main(String[] args) {
		int[] nums = {5, 4, 3, 2, 1};
		mergeSort(nums, 0, nums.length - 1);
		System.out.println(Arrays.toString(nums));
	}
	public static void mergeSort(int[] nums, int start, int end) {
		if (start >= end) {
			return;
		}
		int mid = start + (end - start) / 2;
		mergeSort(nums, start, mid);
		mergeSort(nums, mid + 1, end);
		merge(nums, start, mid, end);
	}
	public static void merge(int[] nums, int start, int mid, int end) {
		int[] merged = new int[end - start + 1];
		int i = start, j = mid + 1, k = 0;
		while (i <= mid && j <= end) {
			if (nums[i] <= nums[j]) { // <= keeps it stable
				merged[k++] = nums[i++];
			} else {
				merged[k++] = nums[j++];
			}
		}
		while (i <= mid) merged[k++] = nums[i++];
		while (j <= end) merged[k++] = nums[j++];
		System.arraycopy(merged, 0, nums, start, merged.length);
	}
}
```

**Output**

```text
[1, 2, 3, 4, 5]
```

## Complexity

- **Time:** $O(n \log n)$ in **all** cases: about $\log n$ levels, $n$ work on each level
- **Space:** $O(n)$ · **Stable:** yes

## When to Use

- Need a stable sort, or a sure $O(n \log n)$
- **Linked list** sort (no index needed)
- Count pairs while merging. See [[13. Divide and Conquer]].

## Practice

- [ ] [912. Sort an Array](https://leetcode.com/problems/sort-an-array/) · Medium
- [ ] [88. Merge Sorted Array](https://leetcode.com/problems/merge-sorted-array/) · Easy
- [ ] [148. Sort List](https://leetcode.com/problems/sort-list/) · Medium
- [ ] [21. Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/) · Easy
- [ ] [493. Reverse Pairs](https://leetcode.com/problems/reverse-pairs/) · Hard

Compare all sorts: [[09 Sorting Comparison]]
