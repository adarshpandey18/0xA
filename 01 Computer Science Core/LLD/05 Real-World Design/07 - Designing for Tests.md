**Definition:** If a class is hard to test, its design usually has a problem.

|Hard to test because|Fix|
|---|---|
|`new` inside the class|Pass it in the constructor|
|Static calls (`LocalDateTime.now()`)|Pass a `Clock`|
|Random values|Pass the random source|
|Does many jobs|Split it (SRP)|
|Needs a real database|Use a repository interface + in-memory version|

## **Implementation: Control Time With `Clock`**

```java
import java.time.*;

class CouponService {
    private final Clock clock;
    CouponService(Clock clock) { this.clock = clock; }

    boolean isValid(LocalDate expiry) { return !LocalDate.now(clock).isAfter(expiry); }
}

public class Main {
    static Clock on(String day) { return Clock.fixed(Instant.parse(day + "T10:00:00Z"), ZoneOffset.UTC); }

    public static void main(String[] args) {
        LocalDate expiry = LocalDate.of(2026, 1, 31);
        System.out.println("On the last day: " + new CouponService(on("2026-01-31")).isValid(expiry));
        System.out.println("One day later: " + new CouponService(on("2026-02-01")).isValid(expiry));
    }
}
```

**Output**

```text
On the last day: true
One day later: false
```

In the real app, pass `Clock.systemDefaultZone()`.

## **Test Types**

|Type|Checks|Speed|
|---|---|---|
|Unit|One class|Very fast|
|Integration|Classes + real database or API|Slower|
|End-to-end|Whole app|Slowest; keep few|

## **Stub vs Mock vs Fake**

- **Stub:** gives fixed answers.
- **Mock:** checks that a method was called.
- **Fake:** a small working version (in-memory repository).

More: [[JUnit]], [[Mockito]]

**Remember:** Test behaviour, not private details. Then you can change the inside safely.
