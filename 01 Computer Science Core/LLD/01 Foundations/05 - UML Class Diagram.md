**Definition:** A class diagram is a picture of classes, their data, their methods, and their links.

## **Symbols**

|Symbol|Meaning|
|---|---|
|`+`|public|
|`-`|private|
|`#`|protected|
|`~`|package-private|
|`*` after method|abstract (Mermaid)|
|`$` after member|static (Mermaid)|
|`<<interface>>`|label for type|

## **Example**

```mermaid
classDiagram
    class Order {
        -String id
        -OrderStatus status
        +addItem(Product p, int qty) void
        +total() long
    }
    class OrderItem {
        -int quantity
        +subtotal() long
    }
    class Product {
        -String name
        -long price
    }
    class OrderStatus {
        <<enumeration>>
        CREATED
        PAID
        SHIPPED
    }
    Order "1" *-- "1..*" OrderItem
    OrderItem "*" --> "1" Product
    Order --> OrderStatus
```

## **Mermaid Arrows for Obsidian**

```
Parent <|-- Child        inheritance
Interface <|.. Class     realization
A *-- B                  composition
A o-- B                  aggregation
A --> B                  association
A ..> B                  dependency
```

## **Tips for Interviews**

- Draw only the **main** classes, fields and methods. Skip getters and setters.
- Show interfaces clearly. They show where the design can grow.
- Write multiplicity (`1`, `*`) on important links.
- Diagram and code must match. If you change one, change the other.

**Remember:** Boxes are classes. Arrows are relationships. See [[04 - Class Relationships]].
