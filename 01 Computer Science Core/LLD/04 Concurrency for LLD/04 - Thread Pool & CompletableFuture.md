**Definition:** A thread pool keeps a fixed group of threads and reuses them for many tasks. Making a new thread per task is costly and can crash the app.

## **How `ThreadPoolExecutor` Handles a New Task**

```mermaid
flowchart TD
    T["New task"] --> A{"Core threads busy?"}
    A -- No --> B["Start a core thread"]
    A -- Yes --> C{"Queue full?"}
    C -- No --> D["Put in queue"]
    C -- Yes --> E{"Max threads reached?"}
    E -- No --> F["Start an extra thread"]
    E -- Yes --> G["Reject the task"]
```

**Trap:** extra threads start only when the **queue is full**. `Executors.newFixedThreadPool()` uses a queue with no practical limit, so under heavy load it can use up memory. In production, give the queue a limit.

## **Pool Size (starting point, then measure)**

- **CPU work** (calculation): about the number of cores.
- **Waiting work** (database, API): more than the number of cores.
- Java 21 **virtual threads** suit work that mostly waits.

## **CompletableFuture: run tasks together, join results**

```java
import java.util.List;
import java.util.concurrent.*;

public class Main {
    static int priceFrom(String carrier) {
        return switch (carrier) {
            case "A" -> 120;
            case "B" -> 90;
            default -> throw new IllegalStateException(carrier + " is down");
        };
    }

    public static void main(String[] args) {
        ExecutorService pool = new ThreadPoolExecutor(
                4, 8, 30, TimeUnit.SECONDS,
                new ArrayBlockingQueue<>(100),                 // limited queue
                new ThreadPoolExecutor.CallerRunsPolicy());    // caller helps when full
        try {
            List<CompletableFuture<Integer>> calls = List.of("A", "B", "C").stream()
                    .map(c -> CompletableFuture.supplyAsync(() -> priceFrom(c), pool)
                            .orTimeout(2, TimeUnit.SECONDS)
                            .exceptionally(e -> Integer.MAX_VALUE)) // ignore failed carrier
                    .toList();

            int best = calls.stream().mapToInt(CompletableFuture::join).min().orElseThrow();
            System.out.println("Best price: " + best);
        } finally {
            pool.shutdown();
        }
    }
}
```

**Output**

```text
Best price: 90
```

- `orTimeout` makes the *future* fail. It does not stop the running task.

## **Interview Questions**

- **`submit()` vs `execute()`?** `submit()` returns a `Future`, and errors stay hidden inside it until you call `get()`. `execute()` returns nothing.
- **How to shut down?** `shutdown()` → `awaitTermination()` → `shutdownNow()` if needed.

**Remember:** Limit threads, limit the queue, set timeouts, always shut down.
