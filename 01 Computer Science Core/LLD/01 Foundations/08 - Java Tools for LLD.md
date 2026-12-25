**Definition:** These are the Java features that make LLD code short, safe and clean. Code in these notes needs **Java 17 or newer**.

## **1. Enum: fixed set of values, with behaviour**

Use an enum instead of strings like `"PAID"`. The compiler catches spelling mistakes.

```java
enum VehicleType {
    BIKE(20), CAR(50), TRUCK(100);

    private final int hourlyRate;
    VehicleType(int hourlyRate) { this.hourlyRate = hourlyRate; }
    int hourlyRate() { return hourlyRate; }
}
```

## **2. Immutable Class: cannot change after creation**

Rules:

1. Make the class `final`.
2. Make fields `private final`.
3. No setters.
4. Copy lists and other changeable objects when taking them in and giving them out.

Benefit: safe to share between threads and safe as a `Map` key.

## **3. Record: short immutable data class**

A record gives constructor, accessors, `equals`, `hashCode` and `toString`.

- Its fields are final, but a `List` inside can still change. Use `List.copyOf()`.

## **4. equals and hashCode**

- If two objects are equal, they **must** have the same `hashCode`.
- Override both together, or `HashMap` and `HashSet` will give wrong results.
- Do not use changeable fields as a map key.

## **5. Optional: a value that may be missing**

- Use it as a **return type** for "maybe not found".
- Avoid it for fields and method parameters.

## **6. Generics: one class, many types**

`Repository<Order, String>` and `Repository<User, Long>` share the same code safely.

## **7. Money**

- Never use `double` for money. `0.1 + 0.2` is not exactly `0.3`.
- Use `BigDecimal`, or `long` in the smallest unit (paise).

## **Full Example**

```java
import java.util.*;

record Money(long paise) {
    Money {
        if (paise < 0) throw new IllegalArgumentException("Money cannot be negative");
    }
    Money plus(Money other) { return new Money(paise + other.paise); }
    @Override public String toString() { return "Rs " + paise / 100 + "." + String.format("%02d", paise % 100); }
}

record Cart(String id, List<Money> prices) {
    Cart { prices = List.copyOf(prices); } // safe copy
    Money total() { return prices.stream().reduce(new Money(0), Money::plus); }
}

class Repository<T, ID> {
    private final Map<ID, T> store = new HashMap<>();
    void save(ID id, T item) { store.put(id, item); }
    Optional<T> findById(ID id) { return Optional.ofNullable(store.get(id)); }
}

public class Main {
    public static void main(String[] args) {
        List<Money> prices = new ArrayList<>(List.of(new Money(9950), new Money(5025)));
        Cart cart = new Cart("c1", prices);
        prices.clear(); // does not change the cart

        Repository<Cart, String> repo = new Repository<>();
        repo.save(cart.id(), cart);

        System.out.println(repo.findById("c1").map(Cart::total).orElseThrow());
        System.out.println(repo.findById("c2").isPresent());
        System.out.println(new Money(100).equals(new Money(100)));
        System.out.println(0.1 + 0.2);
    }
}
```

**Output**

```text
Rs 149.75
false
true
0.30000000000000004
```

**Remember:** Enum for fixed values, record for data, `Optional` for maybe-missing, `long` or `BigDecimal` for money.
