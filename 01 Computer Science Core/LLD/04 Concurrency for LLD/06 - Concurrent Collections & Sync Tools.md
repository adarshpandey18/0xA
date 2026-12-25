**Definition:** Java gives ready-made, tested tools for threads. Use them before writing your own locks.

## **HashMap vs ConcurrentHashMap**

|Point|HashMap|Hashtable|ConcurrentHashMap|
|---|---|---|---|
|Thread-safe|No|Yes, one lock for all|Yes, locks small parts|
|`null` key or value|Allowed|Not allowed|Not allowed|
|Speed with many threads|Unsafe|Slow|Fast|

- One method call is safe. **Two calls together are not.** Use `putIfAbsent`, `computeIfAbsent`, `merge`.

## **Which Collection?**

|Need|Use|
|---|---|
|Shared map|`ConcurrentHashMap`|
|Shared list, read often, changed rarely|`CopyOnWriteArrayList`|
|Pass work between threads|`ArrayBlockingQueue`|
|Counter|`AtomicInteger`, or `LongAdder` for very heavy use|

## **Wait-for-Others Tools**

|Tool|Meaning|Reuse?|
|---|---|---|
|`CountDownLatch`|Wait until the count reaches 0|No|
|`CyclicBarrier`|N threads wait for each other, then all go on|Yes|
|`Semaphore`|Only N threads may enter|Yes|

## **Implementation**

```java
import java.util.*;
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicInteger;

public class Main {
    public static void main(String[] args) throws Exception {
        ExecutorService pool = Executors.newFixedThreadPool(8);

        // ConcurrentHashMap + CountDownLatch
        Map<String, Integer> words = new ConcurrentHashMap<>();
        CountDownLatch done = new CountDownLatch(1000);
        for (int i = 0; i < 1000; i++) {
            pool.submit(() -> { words.merge("java", 1, Integer::sum); done.countDown(); });
        }
        done.await();
        System.out.println(words);

        // Semaphore: at most 3 inside
        Semaphore gate = new Semaphore(3);
        AtomicInteger inside = new AtomicInteger(), max = new AtomicInteger();
        List<Future<?>> jobs = new ArrayList<>();
        for (int i = 0; i < 20; i++) {
            jobs.add(pool.submit(() -> {
                gate.acquire();
                try {
                    max.accumulateAndGet(inside.incrementAndGet(), Math::max);
                    Thread.sleep(5);
                    return null;
                } finally { inside.decrementAndGet(); gate.release(); }
            }));
        }
        for (Future<?> j : jobs) j.get();
        System.out.println("Limit kept: " + (max.get() <= 3));

        // CyclicBarrier: 3 threads finish step 1 before step 2
        CyclicBarrier barrier = new CyclicBarrier(3, () -> System.out.println("All reached step 2"));
        List<Future<?>> team = new ArrayList<>();
        for (int i = 0; i < 3; i++) team.add(pool.submit(() -> barrier.await()));
        for (Future<?> t : team) t.get();
        pool.shutdown();
    }
}
```

**Output**

```text
{java=1000}
Limit kept: true
All reached step 2
```

**Remember:** `CountDownLatch` = wait for tasks. `CyclicBarrier` = wait for each other. `Semaphore` = limit entry.
