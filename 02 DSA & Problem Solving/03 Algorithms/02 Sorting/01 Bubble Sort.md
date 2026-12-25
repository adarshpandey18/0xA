## Read : [[09. Bubble Sort.pdf]]

```java
import java.util.Arrays;

public class Main {
	public static void main(String[] args) {
		int[] nums = {5, 4, 3, 2, 1};
		bubbleSort(nums);
		System.out.println(Arrays.toString(nums));
	}
	public static void bubbleSort(int[]nums) {
		for(int i = 0; i < nums.length; i++) {
			for(int j = 1; j < nums.length-i; j++) {
				if(nums[j] < nums[j-1]) {
					swap(nums, j, j-1);
				}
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

Time Complexity : $\mathcal{O}({N}^{2})$

---

## More Details

**Definition:** Compare neighbours and swap if they are in the wrong order. The biggest item moves to the end in each round.

**Dry run** `[3, 1, 2]`: → `[1, 3, 2]` → `[1, 2, 3]`

|Case|Time|
|---|---|
|Worst, average|$O(n^2)$|
|Best (already sorted)|$O(n)$ **only with the early stop below**|

- **Space:** $O(1)$ · **Stable:** yes (equal items keep their order)

## Better Version: Early Stop

```java
import java.util.Arrays;

public class Main {
	static void bubbleSort(int[] nums) {
		for (int i = 0; i < nums.length; i++) {
			boolean swapped = false;
			for (int j = 1; j < nums.length - i; j++) {
				if (nums[j] < nums[j - 1]) {
					int temp = nums[j];
					nums[j] = nums[j - 1];
					nums[j - 1] = temp;
					swapped = true;
				}
			}
			if (!swapped) return; // no swap = already sorted
		}
	}
	public static void main(String[] args) {
		int[] nums = {5, 4, 3, 2, 1};
		bubbleSort(nums);
		System.out.println(Arrays.toString(nums));
	}
}
```

**Output**

```text
[1, 2, 3, 4, 5]
```

Compare all sorts: [[09 Sorting Comparison]]
