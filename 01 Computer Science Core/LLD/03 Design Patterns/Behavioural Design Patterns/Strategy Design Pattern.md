**Definition:** Strategy is a behavioural pattern that puts each way of doing a job in its **own class**, so you can swap them at runtime.

## **Problem**

```java
long price(String type, long amount) {
    if (type.equals("FESTIVAL")) return amount * 80 / 100;
    else if (type.equals("MEMBER")) return amount * 90 / 100;
    // every new offer edits this method → breaks OCP
    return amount;
}
```

## **Solution**

```mermaid
classDiagram
    class DiscountStrategy {
        <<interface>>
        +apply(long amount) long
    }
    class BillingService {
        -DiscountStrategy strategy
        +bill(long amount) long
    }
    BillingService o-- DiscountStrategy
    DiscountStrategy <|.. NoDiscount
    DiscountStrategy <|.. PercentDiscount
    DiscountStrategy <|.. FlatDiscount
```

## **Implementation**

```java
interface DiscountStrategy { long apply(long amount); }

class NoDiscount implements DiscountStrategy {
    public long apply(long amount) { return amount; }
}

class PercentDiscount implements DiscountStrategy {
    private final int percent;
    PercentDiscount(int percent) { this.percent = percent; }
    public long apply(long amount) { return amount - amount * percent / 100; }
}

class FlatDiscount implements DiscountStrategy {
    private final long off;
    FlatDiscount(long off) { this.off = off; }
    public long apply(long amount) { return Math.max(0, amount - off); }
}

class BillingService {
    private final DiscountStrategy strategy;
    BillingService(DiscountStrategy strategy) { this.strategy = strategy; }
    long bill(long amount) { return strategy.apply(amount); }
}

public class Main {
    public static void main(String[] args) {
        System.out.println(new BillingService(new NoDiscount()).bill(1000));
        System.out.println(new BillingService(new PercentDiscount(20)).bill(1000));
        System.out.println(new BillingService(new FlatDiscount(150)).bill(1000));
        // A strategy with one method can also be a lambda
        System.out.println(new BillingService(a -> a / 2).bill(1000));
    }
}
```

**Output**

```text
1000
800
850
500
```

## **In Spring Boot**

Spring can inject all implementations as a map: key = bean name, value = bean. So no `if-else` is needed to choose.

```java
@Service
class PaymentService {
    private final Map<String, PaymentStrategy> strategies; // filled by Spring

    PaymentService(Map<String, PaymentStrategy> strategies) { this.strategies = strategies; }

    void pay(String type, long amount) {
        PaymentStrategy s = strategies.get(type);
        if (s == null) throw new IllegalArgumentException("Unknown type: " + type);
        s.pay(amount);
    }
}
```

## **Real-World Examples**

- `Comparator` passed to `list.sort()`
- Payment types, shipping rates, parking fees, seat pricing

## **Interview Questions**

- **Who picks the strategy?** The client, a factory, or a map by type.
- **When not to use it?** When there is only one way and no sign of a second.

**Remember:** The most used pattern in LLD interviews. If you see "different types of X rule", think Strategy.
