## Read : [[10. Selection Sort.pdf]]

```java
import java.util.Arrays;

public class Main {
	public static void main(String[] args) {
		int[] nums = {5, 4, 3, 2, 1};
		selectionSort(nums);
		System.out.println(Arrays.toString(nums));
	}
	public static void selectionSort(int[]nums) {
		for(int i = 0; i < nums.length; i++) {
			int minIndex = findMin(nums, i);
			if(minIndex != i) {
				swap(nums, i, minIndex);
			}
		}
	}
	public static int findMin(int[]nums, int start) {
		int ans = start;
		for(int i = start+1; i < nums.length; i++) {
			if(nums[i] < nums[ans]) {
				ans = i;
			}
		}

		return ans;
	}
	public static void swap(int[]nums, int i, int j) {
		int temp = nums[i];
		nums[i] = nums[j];
		nums[j] = temp;
	}
}
```

Time Complexity : $\mathcal{O}({N}^{2})$

---

## More Details

**Definition:** Find the smallest item in the unsorted part and put it at the front of that part.

**Dry run** `[3, 1, 2]`: smallest 1 → `[1, 3, 2]`, smallest 2 → `[1, 2, 3]`

- **Time:** $O(n^2)$ in **all** cases, even if already sorted
- **Space:** $O(1)$ · **Stable:** no (a far swap can change the order of equal items)
- **Good point:** at most `n - 1` swaps

Compare all sorts: [[09 Sorting Comparison]]
