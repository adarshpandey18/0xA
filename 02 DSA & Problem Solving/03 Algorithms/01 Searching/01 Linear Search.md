## Read : [[07. Linear Search.pdf]]

```java
public static int linearSearch(int[]nums, int target) {
	for(int i = 0; i < nums.length; i++) {
		if(nums[i] == target) {
			return i;
		}		
	}
	return -1;
}
```

## Time Complexity
Worst case - $\mathcal{O}(n)$

---

## More Details

**Definition:** Check each item one by one until you find the target.

- **Best case:** $O(1)$ (first item). **Space:** $O(1)$.
- **Use when** the data is not sorted and you search only once.
- If you search many times, use a `HashSet` or sort first and use [[02 Binary Search]].

## Practice

- [ ] [1295. Find Numbers with Even Number of Digits](https://leetcode.com/problems/find-numbers-with-even-number-of-digits/) · Easy
- [ ] [1672. Richest Customer Wealth](https://leetcode.com/problems/richest-customer-wealth/) · Easy
- [ ] [1431. Kids With the Greatest Number of Candies](https://leetcode.com/problems/kids-with-the-greatest-number-of-candies/) · Easy
