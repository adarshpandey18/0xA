**Definition:** Class relationships show how objects know, own, or use each other.

|Relationship|Meaning|Example|Life|UML|
|---|---|---|---|---|
|**Dependency**|Uses for a short time|`OrderService` uses `Printer` as a method parameter|Only during the call|`A ..> B`|
|**Association**|Knows and keeps a link|`Teacher` – `Student`|Independent|`A --> B`|
|**Aggregation**|Has-a, but does not own|`Team` has `Player`|Part lives without the whole|`A o-- B`|
|**Composition**|Has-a and owns|`Order` has `OrderItem`|Part dies with the whole|`A *-- B`|
|**Inheritance**|Is-a|`Car` is a `Vehicle`|–|`Parent <\|-- Child`|
|**Realization**|Implements a contract|`UpiPayment` implements `Payment`|–|`Interface <\|.. Class`|

```mermaid
classDiagram
    Vehicle <|-- Car : inheritance
    Payment <|.. UpiPayment : realization
    Teacher --> Student : association
    Team o-- Player : aggregation
    Order *-- OrderItem : composition
    OrderService ..> Printer : dependency
    class Payment {
        <<interface>>
    }
```

## **How It Looks in Code**

```java
import java.util.ArrayList;
import java.util.List;

record Player(String name) {}

// Aggregation: players are made outside and passed in
class Team {
    private final List<Player> players = new ArrayList<>();
    void add(Player p) { players.add(p); }
    int size() { return players.size(); }
}

// Composition: Order makes and owns its items
class Order {
    private record OrderItem(String product, int qty) {}
    private final List<OrderItem> items = new ArrayList<>();

    void addItem(String product, int qty) { items.add(new OrderItem(product, qty)); }
    int totalQuantity() { return items.stream().mapToInt(OrderItem::qty).sum(); }
}

class Printer {
    void print(String text) { System.out.println(text); }
}

// Dependency: Printer is used only inside this method
class OrderService {
    void printSummary(Order order, Printer printer) {
        printer.print("Total quantity: " + order.totalQuantity());
    }
}

public class Main {
    public static void main(String[] args) {
        Player p = new Player("Asha");
        Team a = new Team();
        Team b = new Team();
        a.add(p);
        b.add(p); // same player can be in two teams
        System.out.println("Team sizes: " + a.size() + ", " + b.size());

        Order order = new Order();
        order.addItem("Pen", 3);
        order.addItem("Book", 2);
        new OrderService().printSummary(order, new Printer());
    }
}
```

**Output**

```text
Team sizes: 1, 1
Total quantity: 5
```

## **Multiplicity (how many)**

- `1` one, `0..1` zero or one, `*` many, `1..*` one or more.
- Example: `Order "1" *-- "1..*" OrderItem`.

## **Quick Test**

1. "A **is a** B" always true? → inheritance.
2. If the whole is deleted, should the part be deleted too? Yes → composition. No → aggregation.
3. Only used inside one method? → dependency.

## **Interview Questions**

- **Aggregation vs composition in Java?** The language has no keyword for them. The difference is **ownership**: who creates the part and whether it has meaning alone.

**Remember:** Composition = owns. Aggregation = has. Association = knows. Dependency = uses.
