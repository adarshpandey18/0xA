## Read : [[11. Insertion Sort.pdf]]

```java
import java.util.Arrays;

public class Main {
	public static void main(String[]args) {
		int[] nums = {5,4,3,2,1};
		insertionSort(nums);
		System.out.println(Arrays.toString(nums));
	}
	public static void insertionSort(int[]nums) {
		for(int i = 0; i < nums.length-1; i++) {
			for(int j = i+1; j > 0; j--) {
				if(nums[j] < nums[j-1]) {
					swap(nums,j,j-1);
				} else {
					break;
				}
			}
		}
	}
	public static void swap(int[]nums, int first, int second) {
		int temp = nums[first];
		nums[first] = nums[second];
		nums[second] = temp;
	}
}
```

Time Complexity : $\mathcal{O}({N}^{2})$

---

## More Details

**Definition:** Take the next item and move it left until it is in the right place. Like sorting cards in your hand.

**Dry run** `[3, 1, 2]`: insert 1 → `[1, 3, 2]`, insert 2 → `[1, 2, 3]`

|Case|Time|
|---|---|
|Worst, average|$O(n^2)$|
|Best (already sorted)|$O(n)$|

- **Space:** $O(1)$ · **Stable:** yes
- **Use when** the array is small or almost sorted. Real sort libraries use it for small parts.

## Practice

- [ ] [147. Insertion Sort List](https://leetcode.com/problems/insertion-sort-list/) · Medium

Compare all sorts: [[09 Sorting Comparison]]
