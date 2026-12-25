Cover the answer, say yours aloud, then check.

## Basics

1. **Array vs linked list?** Array: fast index, slow insert in the middle. Linked list: slow index, fast insert at a known node.
2. **Stack vs queue?** Last in, first out vs first in, first out.
3. **What is amortized $O(1)$?** Most operations are cheap and a few are costly; the average stays constant.
4. **Time vs space trade-off?** Use more memory to be faster, for example a hash map in Two Sum.

## Hashing

5. **How does `HashMap` work?** `hashCode` → bucket → `equals` to find the key.
6. **What is a collision?** Two keys in the same bucket.
7. **`HashMap` vs `TreeMap`?** $O(1)$ average with no order vs $O(\log n)$ with sorted keys.

## Trees & Heaps

8. **Binary tree vs BST?** At most two children vs also left < node < right.
9. **Why balanced trees?** To keep the height at $\log n$, so operations stay fast.
10. **Heap vs BST?** Heap: only the top is known. BST: full order and search.
11. **Why is building a heap $O(n)$?** Most nodes are near the bottom and move only a little.

## Sorting & Searching

12. **Merge vs quick sort?** Merge: always $O(n \log n)$, stable, extra memory. Quick: in place, worst $O(n^2)$.
13. **What is a stable sort?** Equal items keep their old order.
14. **When does binary search work?** When the answer changes only once, from "no" to "yes". Sorted data is the common case.

## Graphs

15. **BFS vs DFS?** Queue and levels vs recursion and depth. BFS gives the shortest path without weights.
16. **Why does Dijkstra fail with negative weights?** It treats a node as final, but a later negative edge could make it cheaper.
17. **How to find a cycle?** Directed: DFS with 3 states, or topological sort. Undirected: DFS with parent, or Union Find.
18. **List vs matrix for graphs?** $O(V + E)$ space vs $O(V^2)$ space but $O(1)$ edge check.

## Techniques

19. **Greedy vs DP?** One local choice vs all choices with saved answers.
20. **Memo vs table?** Recursion + saved answers vs loops from small to big.
21. **Backtracking vs plain recursion?** Backtracking undoes a choice and tries another.
22. **Why is sliding window $O(n)$ with a `while` inside?** Each item enters and leaves once.

## Real Use (good to mention in interviews)

|Idea|Real use|
|---|---|
|Hash map|Cache, database hash index|
|B-tree (many children per node)|Database index|
|Heap|Task scheduler|
|Graph + Dijkstra|Maps, routing|
|Topological sort|Maven build order|
|Trie|Search suggestions|
|Queue|Message systems|
|LRU|Page and web cache|

Database index details belong with DBMS: [[02 - Introduction to DBMS]]
