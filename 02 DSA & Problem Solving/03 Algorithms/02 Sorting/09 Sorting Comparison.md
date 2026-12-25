|Sort|Best|Average|Worst|Space|Stable|
|---|---|---|---|---|---|
|[[01 Bubble Sort]]|$O(n)$ with early stop|$O(n^2)$|$O(n^2)$|$O(1)$|Yes|
|[[02 Selection Sort]]|$O(n^2)$|$O(n^2)$|$O(n^2)$|$O(1)$|No|
|[[03 Insertion Sort]]|$O(n)$|$O(n^2)$|$O(n^2)$|$O(1)$|Yes|
|[[06 Merge Sort]]|$O(n \log n)$|$O(n \log n)$|$O(n \log n)$|$O(n)$|Yes|
|[[05 Quick Sort]]|$O(n \log n)$|$O(n \log n)$|$O(n^2)$|$O(\log n)$ average|No|
|[[07 Heap Sort]]|$O(n \log n)$|$O(n \log n)$|$O(n \log n)$|$O(1)$|No|
|[[08 Counting & Radix Sort\|Counting]]|$O(n + k)$|$O(n + k)$|$O(n + k)$|$O(n + k)$|Can be|
|[[04 Cyclic Sort]]|$O(n)$|$O(n)$|$O(n)$|$O(1)$|Only for 1..n|

**Stable** = equal items keep their old order. This matters when you sort by name, then by age.

## Which One?

- Almost sorted or small → Insertion
- Need stable → Merge
- General, in memory → Quick
- Low memory + sure speed → Heap
- Small whole numbers → Counting
- Numbers 1..n → Cyclic

## What Java Uses

- `Arrays.sort(int[])`: a dual-pivot quicksort type
- `Arrays.sort(Object[])`, `Collections.sort()`: TimSort (merge + insertion), stable

## Interview Questions

- **Can a compare-based sort be faster than $O(n \log n)$ in the worst case?** No. This is proven.
- **Why is quick sort often faster than merge sort?** It works inside the same array, so it uses the CPU cache well and needs little extra memory.
- **How to sort a file bigger than memory?** Sort small parts, save them, then merge them with a heap ([[12. K-Way Merge]]). This is external sort.

## Custom Order Practice

- [ ] [179. Largest Number](https://leetcode.com/problems/largest-number/) · Medium
- [ ] [937. Reorder Data in Log Files](https://leetcode.com/problems/reorder-data-in-log-files/) · Medium
- [ ] [1636. Sort Array by Increasing Frequency](https://leetcode.com/problems/sort-array-by-increasing-frequency/) · Easy
- [ ] [791. Custom Sort String](https://leetcode.com/problems/custom-sort-string/) · Medium
- [ ] [1029. Two City Scheduling](https://leetcode.com/problems/two-city-scheduling/) · Medium
