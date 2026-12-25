**Definition:** Domain modelling means turning real business ideas into classes with the right data and rules.

## **Building Blocks**

|Type|Meaning|Example|
|---|---|---|
|**Entity**|Has an id. Same id = same thing, even if data changes|`Order`, `User`|
|**Value Object**|No id. Same values = equal. Immutable|`Money`, `Address`|
|**Aggregate**|Group of objects changed together through one main object (root)|`Order` + `OrderItem`|
|**Domain Service**|A rule that fits no single entity|`PriceCalculator`|
|**Repository**|Saves and loads aggregates|`OrderRepository`|
|**DTO**|Carries data in or out of the API|`OrderResponse`|
|**Domain Event**|Something that happened|`OrderPlaced`|

## **Weak Model vs Rich Model**

- **Weak (anemic):** the entity has only getters and setters. All rules are in services. Rules get copied or forgotten.
- **Rich:** the entity protects its own rules.

## **Implementation**

```java
import java.util.*;

record Money(long paise) {
    Money plus(Money o) { return new Money(paise + o.paise); }
    Money times(int n) { return new Money(paise * n); }
}

class Order { // aggregate root
    enum Status { DRAFT, PLACED }
    private record Item(String sku, int qty, Money price) {}

    private final String id;
    private final List<Item> items = new ArrayList<>();
    private Status status = Status.DRAFT;
    Order(String id) { this.id = Objects.requireNonNull(id); }

    void addItem(String sku, int qty, Money price) {
        if (status != Status.DRAFT) throw new IllegalStateException("Order already placed");
        if (qty <= 0) throw new IllegalArgumentException("Quantity must be positive");
        items.add(new Item(sku, qty, price));
    }
    void place() {
        if (items.isEmpty()) throw new IllegalStateException("Order is empty");
        status = Status.PLACED;
    }
    Money total() { return items.stream().map(i -> i.price().times(i.qty())).reduce(new Money(0), Money::plus); }

    // Entity: equal when the id is equal
    @Override public boolean equals(Object o) { return o instanceof Order other && id.equals(other.id); }
    @Override public int hashCode() { return id.hashCode(); }
}

public class Main {
    public static void main(String[] args) {
        Order order = new Order("O1");
        try { order.place(); } catch (IllegalStateException e) { System.out.println(e.getMessage()); }
        order.addItem("pen", 2, new Money(1000));
        order.place();
        System.out.println(order.total());
        try { order.addItem("cap", 1, new Money(500)); } catch (IllegalStateException e) { System.out.println(e.getMessage()); }
    }
}
```

**Output**

```text
Order is empty
Money[paise=2000]
Order already placed
```

## **Why Not Return the Entity From the API?**

- It may leak private fields (password hash).
- A database change would break the API.
- Lazy fields can fail or run extra queries.

So map: `Request DTO → Entity → Response DTO`.

**Remember:** Put the rule next to the data it protects.
