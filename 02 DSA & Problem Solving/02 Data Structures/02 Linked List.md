## Read : [[20. Linked List.pdf]]

**Definition:** A linked list is a chain of nodes. Each node has a value and a link to the next node.

```mermaid
flowchart LR
    H["head"] --> A["1"] --> B["2"] --> C["3"] --> N["null"]
```

|Action|Array|Linked list|
|---|---|---|
|Read item i|$O(1)$|$O(n)$|
|Add or remove at the start|$O(n)$|$O(1)$|
|Add or remove after a known node|$O(n)$|$O(1)$|

## 4 Tools for Almost Every Problem ⭐

1. **Dummy node:** a fake node before the head. No special case for the head.
2. **Slow and fast pointers:** middle, cycle → [[03. Floyd's Cycle Detection Algorithm]]
3. **Reverse:** three pointers: `prev`, `current`, `next`.
4. **Gap of n:** move one pointer `n` steps first → nth node from the end.

## Implementation

```java
class ListNode {
    int val; ListNode next;
    ListNode(int val) { this.val = val; }
}

public class Main {
    static ListNode reverse(ListNode head) {
        ListNode prev = null;
        while (head != null) {
            ListNode next = head.next; // save
            head.next = prev;          // turn
            prev = head;               // move
            head = next;
        }
        return prev;
    }
    static ListNode middle(ListNode head) { // second middle if even
        ListNode slow = head, fast = head;
        while (fast != null && fast.next != null) { slow = slow.next; fast = fast.next.next; }
        return slow;
    }
    static ListNode merge(ListNode a, ListNode b) {
        ListNode dummy = new ListNode(0), tail = dummy;
        while (a != null && b != null) {
            if (a.val <= b.val) { tail.next = a; a = a.next; }
            else { tail.next = b; b = b.next; }
            tail = tail.next;
        }
        tail.next = a != null ? a : b;
        return dummy.next;
    }
    static ListNode removeNthFromEnd(ListNode head, int n) {
        ListNode dummy = new ListNode(0);
        dummy.next = head;
        ListNode first = dummy, second = dummy;
        for (int i = 0; i <= n; i++) first = first.next;
        while (first != null) { first = first.next; second = second.next; }
        second.next = second.next.next;
        return dummy.next;
    }
    static ListNode reverseKGroup(ListNode head, int k) {
        ListNode node = head;
        for (int i = 0; i < k; i++) {
            if (node == null) return head;       // fewer than k left
            node = node.next;
        }
        ListNode prev = reverseKGroup(node, k);  // solve the rest
        for (int i = 0; i < k; i++) {
            ListNode next = head.next;
            head.next = prev;
            prev = head;
            head = next;
        }
        return prev;
    }
    static ListNode of(int... values) {
        ListNode dummy = new ListNode(0), tail = dummy;
        for (int v : values) tail = tail.next = new ListNode(v);
        return dummy.next;
    }
    static String show(ListNode n) {
        StringBuilder sb = new StringBuilder();
        for (; n != null; n = n.next) sb.append(n.val).append(n.next == null ? "" : " -> ");
        return sb.toString();
    }
    public static void main(String[] args) {
        System.out.println(show(reverse(of(1, 2, 3))));
        System.out.println(middle(of(1, 2, 3, 4, 5)).val);
        System.out.println(show(merge(of(1, 4), of(2, 3, 5))));
        System.out.println(show(removeNthFromEnd(of(1, 2, 3, 4), 2)));
        System.out.println(show(reverseKGroup(of(1, 2, 3, 4, 5), 2)));
    }
}
```

**Output**

```text
3 -> 2 -> 1
3
1 -> 2 -> 3 -> 4 -> 5
1 -> 2 -> 4
2 -> 1 -> 4 -> 3 -> 5
```

## Common Mistakes

- Losing the rest of the list. Save `next` **before** changing a link.
- Not checking `fast != null && fast.next != null`.
- Forgetting to set the last `next` to `null` (makes a cycle).

## Practice

- [ ] [206. Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/) · Easy
- [ ] [876. Middle of the Linked List](https://leetcode.com/problems/middle-of-the-linked-list/) · Easy
- [ ] [21. Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/) · Easy
- [ ] [141. Linked List Cycle](https://leetcode.com/problems/linked-list-cycle/) · Easy
- [ ] [19. Remove Nth Node From End of List](https://leetcode.com/problems/remove-nth-node-from-end-of-list/) · Medium
- [ ] [234. Palindrome Linked List](https://leetcode.com/problems/palindrome-linked-list/) · Easy
- [ ] [160. Intersection of Two Linked Lists](https://leetcode.com/problems/intersection-of-two-linked-lists/) · Easy
- [ ] [2. Add Two Numbers](https://leetcode.com/problems/add-two-numbers/) · Medium
- [ ] [143. Reorder List](https://leetcode.com/problems/reorder-list/) · Medium
- [ ] [138. Copy List with Random Pointer](https://leetcode.com/problems/copy-list-with-random-pointer/) · Medium
- [ ] [92. Reverse Linked List II](https://leetcode.com/problems/reverse-linked-list-ii/) · Medium
- [ ] [148. Sort List](https://leetcode.com/problems/sort-list/) · Medium
- [ ] [25. Reverse Nodes in k-Group](https://leetcode.com/problems/reverse-nodes-in-k-group/) · Hard
- [ ] [23. Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/) · Hard

**Remember:** Draw boxes and arrows on paper before you code.
