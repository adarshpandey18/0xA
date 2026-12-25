**Definition:** State is a behavioural pattern where an object **changes its behaviour when its stage changes**. Each stage is its own class.

## **Problem**

Every method has `if (status == PAID) ... else if (status == SHIPPED) ...`. A new status means editing every method.

## **Solution**

```mermaid
stateDiagram-v2
    [*] --> Created
    Created --> Paid : pay
    Created --> Cancelled : cancel
    Paid --> Shipped : ship
    Paid --> Cancelled : cancel
    Shipped --> [*]
    Cancelled --> [*]
```

## **Implementation**

```java
interface OrderState {
    // Default: action not allowed. Each state overrides only what it allows.
    default OrderState pay() { throw notAllowed("pay"); }
    default OrderState ship() { throw notAllowed("ship"); }
    default OrderState cancel() { throw notAllowed("cancel"); }
    String name();

    private IllegalStateException notAllowed(String action) {
        return new IllegalStateException("Cannot " + action + " when " + name());
    }
}

class Created implements OrderState {
    public OrderState pay() { return new Paid(); }
    public OrderState cancel() { return new Cancelled(); }
    public String name() { return "CREATED"; }
}
class Paid implements OrderState {
    public OrderState ship() { return new Shipped(); }
    public OrderState cancel() { System.out.println("Refund started"); return new Cancelled(); }
    public String name() { return "PAID"; }
}
class Shipped implements OrderState { public String name() { return "SHIPPED"; } }
class Cancelled implements OrderState { public String name() { return "CANCELLED"; } }

class Order {
    private OrderState state = new Created();
    void pay() { state = state.pay(); }
    void ship() { state = state.ship(); }
    void cancel() { state = state.cancel(); }
    String status() { return state.name(); }
}

public class Main {
    public static void main(String[] args) {
        Order order = new Order();
        order.pay();
        order.ship();
        System.out.println(order.status());
        try {
            order.cancel();
        } catch (IllegalStateException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

**Output**

```text
SHIPPED
Cannot cancel when SHIPPED
```

## **Simple Version: Enum With Allowed Moves**

If stages differ only in *where they can go next*, an enum is enough.

```java
enum OrderStatus {
    CREATED, PAID, SHIPPED, CANCELLED;

    boolean canMoveTo(OrderStatus next) {
        return switch (this) {
            case CREATED -> next == PAID || next == CANCELLED;
            case PAID -> next == SHIPPED || next == CANCELLED;
            case SHIPPED, CANCELLED -> false;
        };
    }
}
```

## **Real-World Examples**

- Order, ticket, vending machine ([[04 - Vending Machine LLD]]), ATM, document approval

**Remember:** Draw the state diagram first. Then each circle becomes a class and each arrow a method.
