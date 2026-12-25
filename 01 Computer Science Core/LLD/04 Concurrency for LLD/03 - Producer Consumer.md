**Definition:** Producers add work to a queue, and consumers take work from it. The queue lets both run at their own speed.

```mermaid
flowchart LR
    P1["Producer 1"] --> Q[["BlockingQueue<br/>limited size"]]
    P2["Producer 2"] --> Q
    Q --> C1["Consumer 1"]
    Q --> C2["Consumer 2"]
```

- Queue **full** → producer waits. This is called **backpressure**: slow down the sender.
- Queue **empty** → consumer waits.

## **Version 1: Build the Queue (common interview question)**

```java
import java.util.*;

class BoundedQueue<T> {
    private final Queue<T> items = new ArrayDeque<>();
    private final int capacity;
    BoundedQueue(int capacity) { this.capacity = capacity; }

    synchronized void put(T item) throws InterruptedException {
        while (items.size() == capacity) wait();  // full
        items.add(item);
        notifyAll();
    }
    synchronized T take() throws InterruptedException {
        while (items.isEmpty()) wait();           // empty
        T item = items.remove();
        notifyAll();
        return item;
    }
}

public class Main {
    public static void main(String[] args) throws Exception {
        BoundedQueue<Integer> queue = new BoundedQueue<>(5);
        final int STOP = -1; // special value that says "no more work"

        Thread producer = new Thread(() -> {
            try {
                for (int i = 1; i <= 100; i++) queue.put(i);
                queue.put(STOP);
            } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
        });

        int[] sum = {0};
        Thread consumer = new Thread(() -> {
            try {
                for (int n = queue.take(); n != STOP; n = queue.take()) sum[0] += n;
            } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
        });

        producer.start(); consumer.start();
        producer.join(); consumer.join();
        System.out.println("Sum of 1..100 = " + sum[0]);
    }
}
```

**Output**

```text
Sum of 1..100 = 5050
```

## **Version 2: Real Projects**

Use `ArrayBlockingQueue` or `LinkedBlockingQueue` with a size limit. `put()` and `take()` already wait for you.

## **Interview Questions**

- **Why `while` and not `if` around `wait()`?** A thread can wake up without a reason (spurious wakeup), or another thread may take the item first. So check again.
- **Why `notifyAll()` and not `notify()`?** `notify()` may wake the wrong kind of thread, for example another producer when a consumer is needed.
- **Difference between `wait()` and `sleep()`?** `wait()` releases the lock. `sleep()` keeps it.

**Remember:** `while (condition) wait();` then change the data, then `notifyAll()`.
