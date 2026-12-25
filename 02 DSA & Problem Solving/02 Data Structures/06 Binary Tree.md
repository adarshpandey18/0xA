## Read : [[23. Binary Tree.pdf]]

**Definition:** A binary tree is a set of nodes where each node has at most two children: left and right.

```mermaid
flowchart TD
    A((1)) --> B((2))
    A --> C((3))
    B --> D((4))
    B --> E((5))
```

## Traversals (for the tree above)

|Name|Order|Result|Use|
|---|---|---|---|
|Preorder|Node, Left, Right|1 2 4 5 3|Copy or save a tree|
|Inorder|Left, Node, Right|4 2 5 1 3|Sorted order in a BST|
|Postorder|Left, Right, Node|4 5 2 3 1|Need children's answers first|
|Level order|Row by row|1 2 3 4 5|Shortest depth, views|

## How to Think ⭐

Ask: **"If my left and right children give me their answers, can I make mine?"**

- **Yes** → postorder: return a value up (height, diameter, balanced).
- **Need information from parents** → pass it down as a parameter (path sum, valid BST).
- **Row by row** → BFS with a queue.

**Return one thing, update another:** in Diameter, the method *returns* height but *updates* the best diameter.

## Implementation

```java
import java.util.*;

class TreeNode {
    int val; TreeNode left, right;
    TreeNode(int val) { this.val = val; }
    TreeNode(int val, TreeNode l, TreeNode r) { this.val = val; left = l; right = r; }
}

public class Main {
    static void inorder(TreeNode n, List<Integer> out) {
        if (n == null) return;
        inorder(n.left, out);
        out.add(n.val);
        inorder(n.right, out);
    }
    static List<Integer> inorderLoop(TreeNode n) { // same, without recursion
        List<Integer> out = new ArrayList<>();
        Deque<TreeNode> stack = new ArrayDeque<>();
        while (n != null || !stack.isEmpty()) {
            while (n != null) { stack.push(n); n = n.left; }
            n = stack.pop();
            out.add(n.val);
            n = n.right;
        }
        return out;
    }
    static List<List<Integer>> levels(TreeNode root) {
        List<List<Integer>> out = new ArrayList<>();
        Queue<TreeNode> q = new ArrayDeque<>();
        if (root != null) q.offer(root);
        while (!q.isEmpty()) {
            List<Integer> row = new ArrayList<>();
            for (int i = q.size(); i > 0; i--) { // only this level
                TreeNode n = q.poll();
                row.add(n.val);
                if (n.left != null) q.offer(n.left);
                if (n.right != null) q.offer(n.right);
            }
            out.add(row);
        }
        return out;
    }
    static int diameter; // longest path, counted in edges
    static int height(TreeNode n) {
        if (n == null) return 0;
        int l = height(n.left), r = height(n.right);
        diameter = Math.max(diameter, l + r);
        return 1 + Math.max(l, r);
    }
    static int bestPath; // maximum path sum
    static int gain(TreeNode n) {
        if (n == null) return 0;
        int l = Math.max(0, gain(n.left)), r = Math.max(0, gain(n.right)); // drop bad sides
        bestPath = Math.max(bestPath, n.val + l + r);
        return n.val + Math.max(l, r); // parent can use only one side
    }
    static TreeNode lca(TreeNode n, TreeNode p, TreeNode q) { // lowest common ancestor
        if (n == null || n == p || n == q) return n;
        TreeNode l = lca(n.left, p, q), r = lca(n.right, p, q);
        if (l != null && r != null) return n;
        return l != null ? l : r;
    }
    static TreeNode build(int[] pre, int[] in) { // from preorder + inorder
        Map<Integer, Integer> at = new HashMap<>();
        for (int i = 0; i < in.length; i++) at.put(in[i], i);
        return build(pre, new int[]{0}, 0, in.length - 1, at);
    }
    private static TreeNode build(int[] pre, int[] next, int l, int r, Map<Integer, Integer> at) {
        if (l > r) return null;
        TreeNode n = new TreeNode(pre[next[0]++]);
        int mid = at.get(n.val);
        n.left = build(pre, next, l, mid - 1, at);
        n.right = build(pre, next, mid + 1, r, at);
        return n;
    }
    public static void main(String[] args) {
        TreeNode four = new TreeNode(4), five = new TreeNode(5);
        TreeNode root = new TreeNode(1, new TreeNode(2, four, five), new TreeNode(3));
        List<Integer> in = new ArrayList<>();
        inorder(root, in);
        System.out.println("Inorder " + in + ", same without recursion: " + in.equals(inorderLoop(root)));
        System.out.println("Levels " + levels(root));
        System.out.println("Height " + height(root) + ", diameter " + diameter);
        bestPath = Integer.MIN_VALUE;
        gain(root);
        System.out.println("Best path sum " + bestPath);
        System.out.println("LCA of 4 and 5: " + lca(root, four, five).val);
        System.out.println("Rebuilt " + levels(build(new int[]{1, 2, 4, 5, 3}, new int[]{4, 2, 5, 1, 3})));
    }
}
```

**Output**

```text
Inorder [4, 2, 5, 1, 3], same without recursion: true
Levels [[1], [2, 3], [4, 5]]
Height 3, diameter 3
Best path sum 11
LCA of 4 and 5: 2
Rebuilt [[1], [2, 3], [4, 5]]
```

## Complexity

- Time $O(n)$: each node once.
- Space $O(h)$ for recursion, where `h` is the height. Balanced: $\log n$. One long line: $n$.

## Practice

- [ ] [144. Binary Tree Preorder Traversal](https://leetcode.com/problems/binary-tree-preorder-traversal/) · Easy
- [ ] [94. Binary Tree Inorder Traversal](https://leetcode.com/problems/binary-tree-inorder-traversal/) · Easy
- [ ] [145. Binary Tree Postorder Traversal](https://leetcode.com/problems/binary-tree-postorder-traversal/) · Easy
- [ ] [104. Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/) · Easy
- [ ] [226. Invert Binary Tree](https://leetcode.com/problems/invert-binary-tree/) · Easy
- [ ] [100. Same Tree](https://leetcode.com/problems/same-tree/) · Easy
- [ ] [101. Symmetric Tree](https://leetcode.com/problems/symmetric-tree/) · Easy
- [ ] [543. Diameter of Binary Tree](https://leetcode.com/problems/diameter-of-binary-tree/) · Easy
- [ ] [110. Balanced Binary Tree](https://leetcode.com/problems/balanced-binary-tree/) · Easy
- [ ] [112. Path Sum](https://leetcode.com/problems/path-sum/) · Easy
- [ ] [102. Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/) · Medium
- [ ] [199. Binary Tree Right Side View](https://leetcode.com/problems/binary-tree-right-side-view/) · Medium
- [ ] [103. Binary Tree Zigzag Level Order Traversal](https://leetcode.com/problems/binary-tree-zigzag-level-order-traversal/) · Medium
- [ ] [236. Lowest Common Ancestor of a Binary Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/) · Medium
- [ ] [105. Construct Binary Tree from Preorder and Inorder Traversal](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/) · Medium
- [ ] [114. Flatten Binary Tree to Linked List](https://leetcode.com/problems/flatten-binary-tree-to-linked-list/) · Medium
- [ ] [437. Path Sum III](https://leetcode.com/problems/path-sum-iii/) · Medium
- [ ] [297. Serialize and Deserialize Binary Tree](https://leetcode.com/problems/serialize-and-deserialize-binary-tree/) · Hard
- [ ] [124. Binary Tree Maximum Path Sum](https://leetcode.com/problems/binary-tree-maximum-path-sum/) · Hard

**Remember:** Solve for one node. Trust recursion for the rest.
