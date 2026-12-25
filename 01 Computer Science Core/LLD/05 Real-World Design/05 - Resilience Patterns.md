**Definition:** Resilience patterns keep your service working when another service is slow or down.

|Pattern|Meaning|
|---|---|
|**Timeout**|Never wait forever|
|**Retry with backoff**|Try again, waiting longer each time|
|**Circuit breaker**|After many failures, stop calling for some time|
|**Bulkhead**|Separate thread pools, so one slow vendor cannot block all|
|**Fallback**|Give a safe default (cached price)|
|**Idempotency key**|Same request twice → done only once|
|**Outbox**|Save data and the event in one transaction; send the event later|

## **Retry Rules**

- Retry only **temporary** errors (timeout, 503). Not 400.
- Retry only if the action is **idempotent** (safe to repeat), or use an idempotency key.
- Add small random time (jitter), so clients don't all retry together.

## **Circuit Breaker**

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> OPEN : too many failures
    OPEN --> HALF_OPEN : wait time over
    HALF_OPEN --> CLOSED : test call works
    HALF_OPEN --> OPEN : test call fails
```

- **CLOSED:** calls go through. **OPEN:** calls fail at once. **HALF_OPEN:** a test call is allowed.

## **Implementation**

A small version for learning. It lets one thread run at a time. In projects, use a library such as Resilience4j.

```java
import java.util.function.*;

class CircuitBreaker {
    enum State { CLOSED, OPEN, HALF_OPEN }
    private final int maxFailures;
    private final long waitMillis;
    private final LongSupplier clock; // passed in, so tests need no sleep
    private State state = State.CLOSED;
    private int failures;
    private long openedAt;

    CircuitBreaker(int maxFailures, long waitMillis, LongSupplier clock) {
        this.maxFailures = maxFailures; this.waitMillis = waitMillis; this.clock = clock;
    }

    synchronized <T> T call(Supplier<T> action, T fallback) {
        if (state == State.OPEN) {
            if (clock.getAsLong() - openedAt < waitMillis) return fallback;
            state = State.HALF_OPEN;
        }
        try {
            T result = action.get();
            state = State.CLOSED;
            failures = 0;
            return result;
        } catch (RuntimeException e) {
            failures++;
            if (state == State.HALF_OPEN || failures >= maxFailures) {
                state = State.OPEN;
                openedAt = clock.getAsLong();
            }
            return fallback;
        }
    }
    synchronized State state() { return state; }
}

public class Main {
    public static void main(String[] args) {
        long[] now = {0};
        CircuitBreaker cb = new CircuitBreaker(2, 1000, () -> now[0]);
        Supplier<String> down = () -> { throw new RuntimeException("down"); };

        cb.call(down, "cached");
        cb.call(down, "cached");
        System.out.println("After 2 failures: " + cb.state());
        System.out.println("Call while open: " + cb.call(() -> "live", "cached"));
        now[0] = 1500;
        System.out.println("After waiting: " + cb.call(() -> "live", "cached") + ", " + cb.state());
    }
}
```

**Output**

```text
After 2 failures: OPEN
Call while open: cached
After waiting: live, CLOSED
```

**Remember:** Every outside call needs a timeout. Every retry needs idempotency.
