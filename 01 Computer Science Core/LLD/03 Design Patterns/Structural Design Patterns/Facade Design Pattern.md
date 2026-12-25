**Definition:** Facade is a structural pattern that gives **one simple entry point** to a group of complex classes.

## **Problem**

To place an order, the client must call inventory, payment and shipping in the right order. Every client repeats these steps.

```mermaid
flowchart LR
    C["Client"] --> F["OrderFacade<br/>placeOrder()"]
    F --> I["InventoryService"]
    F --> P["PaymentService"]
    F --> S["ShippingService"]
```

## **Implementation**

```java
class InventoryService {
    boolean reserve(String item) { System.out.println("Reserved " + item); return true; }
    void release(String item) { System.out.println("Released " + item); }
}
class PaymentService {
    boolean pay(long amount) { return amount <= 1000; } // sample rule
}
class ShippingService {
    String ship(String item) { return "TRACK-" + item; }
}

class OrderFacade {
    private final InventoryService inventory;
    private final PaymentService payment;
    private final ShippingService shipping;

    OrderFacade(InventoryService i, PaymentService p, ShippingService s) {
        inventory = i; payment = p; shipping = s;
    }

    String placeOrder(String item, long amount) {
        if (!inventory.reserve(item)) return "Out of stock";
        if (!payment.pay(amount)) {
            inventory.release(item);
            return "Payment failed";
        }
        return shipping.ship(item);
    }
}

public class Main {
    public static void main(String[] args) {
        OrderFacade orders = new OrderFacade(new InventoryService(), new PaymentService(), new ShippingService());
        System.out.println(orders.placeOrder("book", 500));
        System.out.println(orders.placeOrder("laptop", 50000));
    }
}
```

**Output**

```text
Reserved book
TRACK-book
Reserved laptop
Released laptop
Payment failed
```

## **Watch Out**

- A facade can grow into a "god class". Keep it for joining steps. Business rules stay in the inner classes.

## **Real-World Examples**

- A service class called by a controller
- Spring `JdbcTemplate`: hides connection, statement and closing work

**Remember:** Facade does not add new power. It makes existing power easy to use.
