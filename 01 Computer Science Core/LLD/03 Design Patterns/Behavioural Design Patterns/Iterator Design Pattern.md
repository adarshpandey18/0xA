**Definition:** Iterator is a behavioural pattern that walks through a collection **one item at a time, without showing how it is stored**.

```mermaid
classDiagram
    class Iterable~T~ {
        <<interface>>
        +iterator() Iterator~T~
    }
    class Iterator~T~ {
        <<interface>>
        +hasNext() boolean
        +next() T
    }
    class NumberRange {
        -int start
        -int end
    }
    Iterable <|.. NumberRange
    NumberRange ..> Iterator : creates
```

## **Implementation**

```java
import java.util.*;

class NumberRange implements Iterable<Integer> {
    private final int start, end;
    NumberRange(int start, int end) { this.start = start; this.end = end; }

    public Iterator<Integer> iterator() {
        return new Iterator<>() {
            private int current = start; // each iterator has its own position
            public boolean hasNext() { return current <= end; }
            public Integer next() {
                if (!hasNext()) throw new NoSuchElementException();
                return current++;
            }
        };
    }
}

public class Main {
    public static void main(String[] args) {
        int sum = 0;
        for (int n : new NumberRange(1, 5)) sum += n; // for-each uses the iterator
        System.out.println("Sum = " + sum);

        List<Integer> list = new ArrayList<>(List.of(1, 2, 3, 4));
        list.removeIf(n -> n % 2 == 0); // safe way to remove
        System.out.println(list);
    }
}
```

**Output**

```text
Sum = 15
[1, 3]
```

## **Interview Questions**

- **Fail-fast vs weakly consistent?**
	- `ArrayList` and `HashMap` iterators are **fail-fast**: they throw `ConcurrentModificationException` if the collection changes during the walk (best effort).
	- `ConcurrentHashMap` iterators are **weakly consistent**: no exception, but they may or may not show new changes.
- **How to remove while looping?** Use `iterator.remove()` or `removeIf()`.

## **Real-World Examples**

- Every Java collection
- Reading a database or API page by page

**Remember:** Implement `Iterable`, and your class works in a for-each loop.
