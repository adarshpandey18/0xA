**Definition:** DP on a tree. Each node builds its answer from its children (postorder).

**Trick:** return more than one value, for example `{skip this node, take this node}`.

```java
import java.util.*;

class TreeNode {
    int val; TreeNode left, right;
    TreeNode(int val, TreeNode l, TreeNode r) { this.val = val; left = l; right = r; }
}

public class Main {
    // House Robber III: parent and child cannot both be taken
    static int[] rob(TreeNode n) { // {skip, take}
        if (n == null) return new int[]{0, 0};
        int[] l = rob(n.left), r = rob(n.right);
        int skip = Math.max(l[0], l[1]) + Math.max(r[0], r[1]);
        int take = n.val + l[0] + r[0];
        return new int[]{skip, take};
    }
    // Sum of distances from every node to all others in O(n): "rerooting"
    static int[] sumOfDistances(int n, int[][] edges) {
        List<List<Integer>> g = new ArrayList<>();
        for (int i = 0; i < n; i++) g.add(new ArrayList<>());
        for (int[] e : edges) { g.get(e[0]).add(e[1]); g.get(e[1]).add(e[0]); }
        int[] size = new int[n], ans = new int[n];
        down(g, 0, -1, size, ans);
        move(g, 0, -1, size, ans);
        return ans;
    }
    static void down(List<List<Integer>> g, int x, int parent, int[] size, int[] ans) {
        size[x] = 1;
        for (int c : g.get(x)) if (c != parent) {
            down(g, c, x, size, ans);
            size[x] += size[c];
            ans[x] += ans[c] + size[c];
        }
    }
    static void move(List<List<Integer>> g, int x, int parent, int[] size, int[] ans) {
        for (int c : g.get(x)) if (c != parent) {
            // go to c: size[c] nodes get closer, the others get farther
            ans[c] = ans[x] - size[c] + (size.length - size[c]);
            move(g, c, x, size, ans);
        }
    }
    public static void main(String[] args) {
        TreeNode root = new TreeNode(3,
                new TreeNode(2, null, new TreeNode(3, null, null)),
                new TreeNode(3, null, new TreeNode(1, null, null)));
        int[] r = rob(root);
        System.out.println(Math.max(r[0], r[1]));
        System.out.println(Arrays.toString(sumOfDistances(6, new int[][]{{0, 1}, {0, 2}, {2, 3}, {2, 4}, {2, 5}})));
    }
}
```

**Output**

```text
7
[8, 12, 6, 10, 10, 10]
```

## Practice

- [ ] [337. House Robber III](https://leetcode.com/problems/house-robber-iii/) · Medium
- [ ] [543. Diameter of Binary Tree](https://leetcode.com/problems/diameter-of-binary-tree/) · Easy
- [ ] [124. Binary Tree Maximum Path Sum](https://leetcode.com/problems/binary-tree-maximum-path-sum/) · Hard
- [ ] [687. Longest Univalue Path](https://leetcode.com/problems/longest-univalue-path/) · Medium
- [ ] [968. Binary Tree Cameras](https://leetcode.com/problems/binary-tree-cameras/) · Hard
- [ ] [834. Sum of Distances in Tree](https://leetcode.com/problems/sum-of-distances-in-tree/) · Hard
- [ ] [2246. Longest Path With Different Adjacent Characters](https://leetcode.com/problems/longest-path-with-different-adjacent-characters/) · Hard

**Remember:** Ask the children, combine, return to the parent.
