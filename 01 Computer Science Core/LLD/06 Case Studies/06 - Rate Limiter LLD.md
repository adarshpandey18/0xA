**Level:** Medium · **Main idea:** Strategy + time-based math

## **1. Requirements**

- Limit requests per user (for example, 5 per second).
- Allow different algorithms.
- Safe with many threads.

## **2. Algorithms**

|Algorithm|How|Good|Bad|
|---|---|---|---|
|**Fixed window**|Count per clock window|Very simple|Up to 2× the limit around the window edge|
|**Sliding log**|Save the time of each request|Exact|Uses more memory|
|**Token bucket**|Tokens refill at a steady rate; each request takes one|Allows short bursts, small memory|Two values to tune|
|**Leaky bucket**|Requests leave at a steady rate|Smooth output|No bursts|

```mermaid
classDiagram
    class RateLimiter {
        <<interface>>
        +allow(String user) boolean
    }
    RateLimiter <|.. TokenBucketLimiter
    RateLimiter <|.. SlidingLogLimiter
    TokenBucketLimiter *-- Bucket : one per user
```

## **3. Implementation**

```java
import java.util.*;
import java.util.concurrent.*;
import java.util.function.LongSupplier;

interface RateLimiter { boolean allow(String user); }

class TokenBucketLimiter implements RateLimiter {
    private class Bucket {
        double tokens = capacity;
        long last = clock.getAsLong();
        synchronized boolean take() {
            long now = clock.getAsLong();
            tokens = Math.min(capacity, tokens + (now - last) * perMilli); // refill only when asked
            last = now;
            if (tokens < 1) return false;
            tokens -= 1;
            return true;
        }
    }
    private final int capacity;
    private final double perMilli;
    private final LongSupplier clock;
    private final Map<String, Bucket> buckets = new ConcurrentHashMap<>();

    TokenBucketLimiter(int capacity, double perSecond, LongSupplier clock) {
        this.capacity = capacity; this.perMilli = perSecond / 1000; this.clock = clock;
    }
    public boolean allow(String user) { return buckets.computeIfAbsent(user, u -> new Bucket()).take(); }
}

class SlidingLogLimiter implements RateLimiter {
    private final int limit;
    private final long windowMillis;
    private final LongSupplier clock;
    private final Map<String, Deque<Long>> logs = new ConcurrentHashMap<>();

    SlidingLogLimiter(int limit, long windowMillis, LongSupplier clock) {
        this.limit = limit; this.windowMillis = windowMillis; this.clock = clock;
    }
    public boolean allow(String user) {
        Deque<Long> log = logs.computeIfAbsent(user, u -> new ArrayDeque<>());
        synchronized (log) { // lock per user, not for everyone
            long now = clock.getAsLong();
            while (!log.isEmpty() && now - log.peekFirst() >= windowMillis) log.pollFirst();
            if (log.size() >= limit) return false;
            log.addLast(now);
            return true;
        }
    }
}

public class Main {
    static int allowed(RateLimiter limiter, String user, int tries) {
        int ok = 0;
        for (int i = 0; i < tries; i++) if (limiter.allow(user)) ok++;
        return ok;
    }
    public static void main(String[] args) {
        long[] now = {0};
        RateLimiter bucket = new TokenBucketLimiter(5, 2, () -> now[0]);
        RateLimiter log = new SlidingLogLimiter(3, 1000, () -> now[0]);
        System.out.println("Bucket, 10 tries: " + allowed(bucket, "asha", 10));
        System.out.println("Bucket, other user: " + allowed(bucket, "ravi", 1));
        System.out.println("Log, 10 tries: " + allowed(log, "asha", 10));
        now[0] = 1000;
        System.out.println("Bucket after 1s: " + allowed(bucket, "asha", 10));
        System.out.println("Log after 1s: " + allowed(log, "asha", 10));
    }
}
```

**Output**

```text
Bucket, 10 tries: 5
Bucket, other user: 1
Log, 10 tries: 3
Bucket after 1s: 2
Log after 1s: 3
```

- In the real app, pass `() -> System.nanoTime() / 1_000_000` as the clock. It never goes backwards.

## **4. Follow-up Questions**

- **Many servers?** Keep counters in Redis. Do read + update in one atomic step, for example with a Lua script.
- **Old users fill memory?** Remove buckets not used for some time.
- **What to send back?** HTTP `429 Too Many Requests`, with a `Retry-After` header.
- **Different limits per plan?** Get the limit from a `RuleProvider`.
