**Definition:** Observer is a behavioural pattern where one object (**subject**) tells many others (**observers**) when something happens.

## **Problem**

When an order is placed: send email, update stock, add points. If `OrderService` calls each one directly, every new action edits `OrderService`.

```mermaid
classDiagram
    class OrderEvents {
        -List~OrderListener~ listeners
        +subscribe(OrderListener l) void
        +unsubscribe(OrderListener l) void
        +publish(OrderPlaced e) void
    }
    class OrderListener {
        <<interface>>
        +onOrderPlaced(OrderPlaced e) void
    }
    OrderEvents o-- OrderListener
    OrderListener <|.. EmailListener
    OrderListener <|.. StockListener
```

## **Implementation**

```java
import java.util.*;
import java.util.concurrent.CopyOnWriteArrayList;

record OrderPlaced(String orderId, String email) {}

interface OrderListener { void onOrderPlaced(OrderPlaced e); }

class EmailListener implements OrderListener {
    public void onOrderPlaced(OrderPlaced e) { System.out.println("Email to " + e.email()); }
}
class BrokenListener implements OrderListener {
    public void onOrderPlaced(OrderPlaced e) { throw new RuntimeException("points service down"); }
}
class StockListener implements OrderListener {
    public void onOrderPlaced(OrderPlaced e) { System.out.println("Stock reduced for " + e.orderId()); }
}

class OrderEvents {
    // Safe if someone subscribes while we are publishing
    private final List<OrderListener> listeners = new CopyOnWriteArrayList<>();
    void subscribe(OrderListener l) { listeners.add(l); }
    void unsubscribe(OrderListener l) { listeners.remove(l); }

    void publish(OrderPlaced e) {
        for (OrderListener l : listeners) {
            try {
                l.onOrderPlaced(e);
            } catch (RuntimeException ex) { // one failure must not stop the others
                System.out.println("Listener failed: " + ex.getMessage());
            }
        }
    }
}

public class Main {
    public static void main(String[] args) {
        OrderEvents events = new OrderEvents();
        events.subscribe(new EmailListener());
        events.subscribe(new BrokenListener());
        events.subscribe(new StockListener());
        events.publish(new OrderPlaced("O1", "a@mail.com"));
    }
}
```

**Output**

```text
Email to a@mail.com
Listener failed: points service down
Stock reduced for O1
```

## **Watch Out**

- **Memory leak:** observers that never unsubscribe stay in memory.
- **Slow observer** blocks the rest if calls run in the same thread. Use a thread pool or a queue.
- Don't depend on the order of observers.

## **Push vs Pull**

- **Push:** subject sends the data (used above).
- **Pull:** subject says "changed", and the observer asks for the data.

## **Real-World Examples**

- Spring `ApplicationEventPublisher` + `@EventListener`
- UI button click listeners
- Kafka uses a similar idea between services (publish–subscribe, with a broker in the middle)

**Remember:** "When X happens, also do A, B, C" → Observer.
