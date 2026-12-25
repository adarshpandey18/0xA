**Definition:** Flyweight is a structural pattern that saves memory by **sharing the common part** of many similar objects.

## **Two Kinds of Data**

|Shared (intrinsic)|Not shared (extrinsic)|
|---|---|
|Same for many objects|Different for each object|
|Tree type: name, colour, picture|Tree position: x, y|
|Must be **immutable**|Kept outside or passed in|

```mermaid
classDiagram
    class Tree {
        -int x
        -int y
        -TreeType type
    }
    class TreeType {
        -String name
        -String colour
    }
    class TreeTypeFactory {
        -Map~String, TreeType~ cache
        +get(String name, String colour) TreeType
    }
    Tree "*" --> "1" TreeType : shares
    TreeTypeFactory o-- TreeType
```

## **Implementation**

```java
import java.util.*;

record TreeType(String name, String colour) {}      // shared, immutable
record Tree(int x, int y, TreeType type) {}         // one per tree

class TreeTypeFactory {
    private final Map<String, TreeType> cache = new HashMap<>();
    TreeType get(String name, String colour) {
        return cache.computeIfAbsent(name + "|" + colour, k -> new TreeType(name, colour));
    }
    int count() { return cache.size(); }
}

public class Main {
    public static void main(String[] args) {
        TreeTypeFactory types = new TreeTypeFactory();
        List<Tree> forest = new ArrayList<>();
        for (int i = 0; i < 100_000; i++) {
            forest.add(new Tree(i, i, i % 2 == 0 ? types.get("Oak", "green") : types.get("Pine", "dark")));
        }
        System.out.println("Trees: " + forest.size() + ", shared types: " + types.count());
    }
}
```

**Output**

```text
Trees: 100000, shared types: 2
```

## **Real-World Examples**

- `Integer.valueOf()` reuses objects from -128 to 127. So `==` works for small `Integer` values but not always for bigger ones. Always use `equals()`.
- String pool

**Remember:** Use it only when there are very many objects and memory is a real problem.
