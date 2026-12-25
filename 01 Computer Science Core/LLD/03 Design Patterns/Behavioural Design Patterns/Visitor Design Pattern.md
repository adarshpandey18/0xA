**Definition:** Visitor is a behavioural pattern that lets you **add new operations** to a group of classes without changing those classes.

## **When It Helps**

|Change|Without Visitor|With Visitor|
|---|---|---|
|New operation (tax, export)|Edit every class|Add one visitor class ✅|
|New type (Toy)|Add one class|Edit every visitor ❌|

So use it when **types are fixed** but **operations grow**.

```mermaid
classDiagram
    class Item {
        <<interface>>
        +accept(ItemVisitor v) R
    }
    class ItemVisitor {
        <<interface>>
        +visit(Book b) R
        +visit(Food f) R
    }
    Item <|.. Book
    Item <|.. Food
    ItemVisitor <|.. TaxVisitor
    ItemVisitor <|.. LabelVisitor
    Item ..> ItemVisitor
```

## **Implementation**

Tax rates are only sample numbers.

```java
import java.util.List;

interface ItemVisitor<R> { R visit(Book b); R visit(Food f); }
interface Item { <R> R accept(ItemVisitor<R> v); }

record Book(String title, long price) implements Item {
    public <R> R accept(ItemVisitor<R> v) { return v.visit(this); }
}
record Food(String name, long price) implements Item {
    public <R> R accept(ItemVisitor<R> v) { return v.visit(this); }
}

class TaxVisitor implements ItemVisitor<Long> {
    public Long visit(Book b) { return 0L; }
    public Long visit(Food f) { return f.price() * 5 / 100; }
}
class LabelVisitor implements ItemVisitor<String> {
    public String visit(Book b) { return "Book: " + b.title(); }
    public String visit(Food f) { return "Food: " + f.name(); }
}

public class Main {
    public static void main(String[] args) {
        List<Item> cart = List.of(new Book("Java", 500), new Food("Rice", 200));
        for (Item i : cart) {
            System.out.println(i.accept(new LabelVisitor()) + ", tax " + i.accept(new TaxVisitor()));
        }
    }
}
```

**Output**

```text
Book: Java, tax 0
Food: Rice, tax 10
```

## **Interview Questions**

- **What is double dispatch?** Java picks an overloaded method using the compile-time type. `accept()` fixes this: first the item type is chosen, then the visitor type.
- **Modern option?** In Java 21, a `sealed` interface + `switch` with patterns does a similar job with less code.

## **Real-World Examples**

- `Files.walkFileTree()` with a `FileVisitor`
- Compilers walking a code tree

**Remember:** Fixed types, growing operations → Visitor.
