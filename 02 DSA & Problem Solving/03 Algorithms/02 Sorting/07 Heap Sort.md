**Definition:** Build a max heap. Move the biggest item to the end, fix the heap, and repeat. Needs [[08 Heap & Priority Queue]].

```java
import java.util.Arrays;

public class Main {
	static void heapSort(int[] nums) {
		int n = nums.length;
		for (int i = n / 2 - 1; i >= 0; i--) down(nums, i, n); // build: O(n)
		for (int end = n - 1; end > 0; end--) {
			swap(nums, 0, end);  // biggest goes to the end
			down(nums, 0, end);
		}
	}
	static void down(int[] nums, int i, int size) {
		while (true) {
			int big = i, l = 2 * i + 1, r = 2 * i + 2;
			if (l < size && nums[l] > nums[big]) big = l;
			if (r < size && nums[r] > nums[big]) big = r;
			if (big == i) return;
			swap(nums, i, big);
			i = big;
		}
	}
	static void swap(int[] nums, int i, int j) {
		int temp = nums[i];
		nums[i] = nums[j];
		nums[j] = temp;
	}
	public static void main(String[] args) {
		int[] nums = {5, 4, 3, 2, 1};
		heapSort(nums);
		System.out.println(Arrays.toString(nums));
	}
}
```

**Output**

```text
[1, 2, 3, 4, 5]
```

- **Time:** $O(n \log n)$ in all cases · **Space:** $O(1)$ · **Stable:** no

## Practice

- [ ] [912. Sort an Array](https://leetcode.com/problems/sort-an-array/) · Medium
- [ ] [215. Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/) · Medium
