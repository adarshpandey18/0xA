## Read :  [[08. Binary Search.pdf]]

```java
public static int binarySearch(int[]nums, int target) {
	int start = 0;
	int end = nums.length - 1;
		
	while(start <= end) {
		int mid = start + (end - start)/2;
		if(nums[mid] == target) {
			return mid;
		} else if(nums[mid] < target) {
			start = mid + 1;
		} else {
			end = mid -1;
		}
	}
		
	return -1;
}

```

## Time Complexity
Worst Case - $\mathcal{O}(\log{}n)$

---

## More Details

**Definition:** In a **sorted** array, look at the middle item and throw away half each time.

- **Best case:** $O(1)$. **Space:** $O(1)$ with a loop.
- 1,000,000 items need only about 20 steps.

**Why `start + (end - start) / 2`?** `start + end` can be bigger than an `int` can hold (overflow).

## Dry Run: find 7 in `[1, 3, 5, 7, 9]`

|start|end|mid|nums[mid]|Action|
|---|---|---|---|---|
|0|4|2|5|5 < 7 → go right|
|3|4|3|7|Found at index 3|

## Common Mistakes

- `while (start < end)` here misses the last item. Use `<=`.
- `start = mid` can loop forever. Use `mid + 1`.
- Using it on data that is not sorted.

## Practice

- [ ] [704. Binary Search](https://leetcode.com/problems/binary-search/) · Easy
- [ ] [374. Guess Number Higher or Lower](https://leetcode.com/problems/guess-number-higher-or-lower/) · Easy
- [ ] [35. Search Insert Position](https://leetcode.com/problems/search-insert-position/) · Easy
- [ ] [367. Valid Perfect Square](https://leetcode.com/problems/valid-perfect-square/) · Easy
- [ ] [69. Sqrt(x)](https://leetcode.com/problems/sqrtx/) · Easy

**Next:** [[03 Binary Search Variations]] and [[04 Binary Search on Answer]]
