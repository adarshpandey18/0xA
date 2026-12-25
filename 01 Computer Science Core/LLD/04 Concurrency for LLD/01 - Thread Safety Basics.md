**Definition:** Code is thread-safe if it gives correct results even when many threads use it at the same time.

## **Problem: Race Condition**

`count++` looks like one step, but it is three: read, add, write. Two threads can read the same old value, and one update is lost.

```mermaid
sequenceDiagram
    participant A as Thread A
    participant M as count = 5
    participant B as Thread B
    A->>M: read 5
    B->>M: read 5
    A->>M: write 6
    B->>M: write 6
    Note over M: Should be 7, but is 6
```

## **Two Different Problems**

|Problem|Meaning|Fix|
|---|---|---|
|**Atomicity**|Steps get mixed between threads|Lock, atomic classes|
|**Visibility**|One thread does not see another's change|`volatile`, lock, atomic classes|

`volatile` fixes visibility only. `volatile int count; count++` is still **not** safe.

## **Ways to Be Safe (best first)**

1. **Don't share:** use local variables.
2. **Don't change:** use immutable objects.
3. **Ready-made tools:** `ConcurrentHashMap`, `AtomicInteger`, `BlockingQueue`.
4. **Locks:** `synchronized`, `ReentrantLock`.

## **Implementation**

```java
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicInteger;

class SyncCounter {
    private int count;
    synchronized void add() { count++; }
    synchronized int get() { return count; }
}

public class Main {
    public static void main(String[] args) throws Exception {
        SyncCounter sync = new SyncCounter();
        AtomicInteger atomic = new AtomicInteger();

        ExecutorService pool = Executors.newFixedThreadPool(8);
        for (int i = 0; i < 100_000; i++) {
            pool.submit(() -> { sync.add(); atomic.incrementAndGet(); });
        }
        pool.shutdown();
        pool.awaitTermination(10, TimeUnit.SECONDS);
        System.out.println("synchronized: " + sync.get());
        System.out.println("atomic: " + atomic.get());
    }
}
```

**Output**

```text
synchronized: 100000
atomic: 100000
```

## **Check-Then-Act Bug**

```java
// Wrong: another thread can act between the check and the put
if (!map.containsKey(seat)) map.put(seat, user);

// Right: one atomic step
String old = concurrentMap.putIfAbsent(seat, user);
boolean booked = (old == null);
```

This is the key idea for seat booking, parking spots and stock. See [[10 - Movie Ticket Booking LLD]].

**Remember:** Find the shared, changing data first. That is the only part to protect.
