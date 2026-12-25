**Definition:** A trie (prefix tree) stores words letter by letter. Words with the same start share the same path.

```mermaid
flowchart TD
    R(("root")) --> C((c))
    C --> A((a))
    A --> T(("t ✔ cat"))
    A --> R2(("r ✔ car"))
    R2 --> D(("d ✔ card"))
```

- Insert, search and prefix check: $O(L)$, where L = word length. It does not depend on how many words exist.

## When to Use (signals)

- "Starts with", autocomplete, dictionary
- Search many words in a grid
- Maximum XOR (trie of bits)

## Implementation

```java
import java.util.*;

class Trie {
    private static class Node { final Node[] next = new Node[26]; boolean end; }
    private final Node root = new Node();

    void insert(String word) {
        Node n = root;
        for (char c : word.toCharArray()) {
            if (n.next[c - 'a'] == null) n.next[c - 'a'] = new Node();
            n = n.next[c - 'a'];
        }
        n.end = true;
    }
    boolean search(String word) { Node n = walk(word); return n != null && n.end; }
    boolean startsWith(String prefix) { return walk(prefix) != null; }

    List<String> suggest(String prefix) {
        List<String> out = new ArrayList<>();
        collect(walk(prefix), new StringBuilder(prefix), out);
        return out;
    }
    private void collect(Node n, StringBuilder path, List<String> out) {
        if (n == null) return;
        if (n.end) out.add(path.toString());
        for (int i = 0; i < 26; i++) {
            if (n.next[i] == null) continue;
            path.append((char) ('a' + i));
            collect(n.next[i], path, out);
            path.deleteCharAt(path.length() - 1);
        }
    }
    private Node walk(String s) {
        Node n = root;
        for (char c : s.toCharArray()) {
            n = n.next[c - 'a'];
            if (n == null) return null;
        }
        return n;
    }
}

public class Main {
    public static void main(String[] args) {
        Trie t = new Trie();
        for (String w : List.of("cat", "car", "card", "dog")) t.insert(w);
        System.out.println(t.search("car") + " " + t.search("ca") + " " + t.startsWith("ca"));
        System.out.println(t.suggest("car"));
    }
}
```

**Output**

```text
true false true
[car, card]
```

## Practice

- [ ] [208. Implement Trie (Prefix Tree)](https://leetcode.com/problems/implement-trie-prefix-tree/) · Medium
- [ ] [211. Design Add and Search Words Data Structure](https://leetcode.com/problems/design-add-and-search-words-data-structure/) · Medium
- [ ] [1268. Search Suggestions System](https://leetcode.com/problems/search-suggestions-system/) · Medium
- [ ] [648. Replace Words](https://leetcode.com/problems/replace-words/) · Medium
- [ ] [720. Longest Word in Dictionary](https://leetcode.com/problems/longest-word-in-dictionary/) · Medium
- [ ] [421. Maximum XOR of Two Numbers in an Array](https://leetcode.com/problems/maximum-xor-of-two-numbers-in-an-array/) · Medium
- [ ] [212. Word Search II](https://leetcode.com/problems/word-search-ii/) · Hard

**Remember:** Prefix problem → trie. The `end` flag shows a full word.
