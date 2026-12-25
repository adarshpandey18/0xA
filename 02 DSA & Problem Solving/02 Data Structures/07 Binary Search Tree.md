## Read : [[23. Binary Search Tree.pdf]] · [[23. AVL Tree.pdf]]

**Definition:** In a Binary Search Tree (BST), **everything** on the left is smaller than the node, and **everything** on the right is bigger.

```mermaid
flowchart TD
    A((8)) --> B((3))
    A --> C((10))
    B --> D((1))
    B --> E((6))
    C --> F((14))
```

- Inorder gives **sorted** values. This solves many BST problems.

|Action|Balanced|Worst (one long line)|
|---|---|---|
|Search, insert, delete|$O(\log n)$|$O(n)$|

**Self-balancing trees** (AVL, Red-Black) use rotations to stay short. Java `TreeMap` is a Red-Black tree.

## Implementation

```java
import java.util.*;

class TreeNode {
    int val; TreeNode left, right;
    TreeNode(int val) { this.val = val; }
}

public class Main {
    static TreeNode insert(TreeNode n, int x) {
        if (n == null) return new TreeNode(x);
        if (x < n.val) n.left = insert(n.left, x);
        else if (x > n.val) n.right = insert(n.right, x);
        return n;
    }
    static boolean contains(TreeNode n, int x) {
        while (n != null && n.val != x) n = x < n.val ? n.left : n.right;
        return n != null;
    }
    static TreeNode delete(TreeNode n, int x) {
        if (n == null) return null;
        if (x < n.val) n.left = delete(n.left, x);
        else if (x > n.val) n.right = delete(n.right, x);
        else {
            if (n.left == null) return n.right;   // 0 or 1 child
            if (n.right == null) return n.left;
            TreeNode next = n.right;              // 2 children: next bigger value
            while (next.left != null) next = next.left;
            n.val = next.val;
            n.right = delete(n.right, next.val);
        }
        return n;
    }
    // Each node must be inside a range given by ALL its parents
    static boolean isValid(TreeNode n, long low, long high) {
        if (n == null) return true;
        return low < n.val && n.val < high && isValid(n.left, low, n.val) && isValid(n.right, n.val, high);
    }
    static int kthSmallest(TreeNode n, int k) {
        Deque<TreeNode> stack = new ArrayDeque<>();
        while (true) {
            while (n != null) { stack.push(n); n = n.left; }
            n = stack.pop();
            if (--k == 0) return n.val;
            n = n.right;
        }
    }
    static void print(TreeNode n, StringBuilder sb) {
        if (n == null) return;
        print(n.left, sb); sb.append(n.val).append(' '); print(n.right, sb);
    }
    public static void main(String[] args) {
        TreeNode root = null;
        for (int x : new int[]{8, 3, 10, 1, 6, 14}) root = insert(root, x);
        System.out.println(contains(root, 6) + " " + contains(root, 7));
        System.out.println("3rd smallest: " + kthSmallest(root, 3));
        root = delete(root, 8);
        StringBuilder sb = new StringBuilder();
        print(root, sb);
        System.out.println("After deleting 8: " + sb.toString().trim() + ", root " + root.val);
        System.out.println("Valid: " + isValid(root, Long.MIN_VALUE, Long.MAX_VALUE));
    }
}
```

**Output**

```text
true false
3rd smallest: 6
After deleting 8: 1 3 6 10 14, root 10
Valid: true
```

## Common Mistakes

- Checking only `left.val < node.val < right.val`. This misses deeper nodes. Use a range.
- Using `int` limits when a node can be `Integer.MAX_VALUE`. Use `long`.

## Practice

- [ ] [700. Search in a Binary Search Tree](https://leetcode.com/problems/search-in-a-binary-search-tree/) · Easy
- [ ] [701. Insert into a Binary Search Tree](https://leetcode.com/problems/insert-into-a-binary-search-tree/) · Medium
- [ ] [98. Validate Binary Search Tree](https://leetcode.com/problems/validate-binary-search-tree/) · Medium
- [ ] [230. Kth Smallest Element in a BST](https://leetcode.com/problems/kth-smallest-element-in-a-bst/) · Medium
- [ ] [235. Lowest Common Ancestor of a Binary Search Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree/) · Medium
- [ ] [108. Convert Sorted Array to Binary Search Tree](https://leetcode.com/problems/convert-sorted-array-to-binary-search-tree/) · Easy
- [ ] [450. Delete Node in a BST](https://leetcode.com/problems/delete-node-in-a-bst/) · Medium
- [ ] [173. Binary Search Tree Iterator](https://leetcode.com/problems/binary-search-tree-iterator/) · Medium
- [ ] [538. Convert BST to Greater Tree](https://leetcode.com/problems/convert-bst-to-greater-tree/) · Medium
- [ ] [99. Recover Binary Search Tree](https://leetcode.com/problems/recover-binary-search-tree/) · Medium

**Remember:** BST problem? First idea: inorder = sorted.
