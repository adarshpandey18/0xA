**Level:** Hard · **Main idea:** append-only log + own position for each subscriber

## **1. Requirements**

- Producers send messages to a topic.
- Each subscriber gets **every** message, in order.
- A slow subscriber must not stop others.
- A subscriber can read old messages again.

## **2. Key Idea**

Don't delete a message after reading. Keep a list (log). Each subscriber remembers its own **offset** (position).

```mermaid
flowchart LR
    P["Producer"] --> L["Topic log<br/>0 | 1 | 2 | 3"]
    L --> A["Billing<br/>offset 4"]
    L --> B["Email<br/>offset 2 (slow)"]
```

## **3. Implementation**

```java
import java.util.*;
import java.util.concurrent.*;

interface Handler { void handle(String message) throws Exception; }

class Topic {
    private final List<String> log = new ArrayList<>();

    synchronized void publish(String message) {
        log.add(message);
        notifyAll(); // wake waiting subscribers
    }
    synchronized String read(int offset) throws InterruptedException {
        while (offset >= log.size()) wait();
        return log.get(offset);
    }
}

class Subscriber implements Runnable {
    private final String name;
    private final Topic topic;
    private final Handler handler;
    private int offset;
    Subscriber(String name, Topic topic, int startOffset, Handler handler) {
        this.name = name; this.topic = topic; this.offset = startOffset; this.handler = handler;
    }
    public void run() {
        try {
            while (true) {
                String message = topic.read(offset);
                try { handler.handle(message); }
                catch (InterruptedException e) { throw e; }
                catch (Exception e) { System.out.println(name + " failed on " + message); }
                offset++; // move only after the work is done
            }
        } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
    }
}

class Broker implements AutoCloseable {
    private final Map<String, Topic> topics = new ConcurrentHashMap<>();
    private final ExecutorService pool = Executors.newCachedThreadPool();

    void publish(String topic, String message) { topic(topic).publish(message); }
    void subscribe(String topic, String name, int startOffset, Handler h) {
        pool.submit(new Subscriber(name, topic(topic), startOffset, h));
    }
    private Topic topic(String name) { return topics.computeIfAbsent(name, n -> new Topic()); }
    public void close() { pool.shutdownNow(); }
}

public class Main {
    public static void main(String[] args) throws Exception {
        List<String> billing = new CopyOnWriteArrayList<>(), email = new CopyOnWriteArrayList<>(), late = new CopyOnWriteArrayList<>();
        CountDownLatch all = new CountDownLatch(8);
        try (Broker broker = new Broker()) {
            broker.subscribe("orders", "billing", 0, m -> { billing.add(m); all.countDown(); });
            broker.subscribe("orders", "email", 0, m -> { Thread.sleep(20); email.add(m); all.countDown(); });
            for (int i = 0; i < 3; i++) broker.publish("orders", "order-" + i);
            broker.subscribe("orders", "late", 1, m -> { late.add(m); all.countDown(); }); // starts from 1
            System.out.println("All handled: " + all.await(5, TimeUnit.SECONDS));
        }
        System.out.println("billing " + billing);
        System.out.println("email   " + email);
        System.out.println("late    " + late);
    }
}
```

**Output**

```text
All handled: true
billing [order-0, order-1, order-2]
email   [order-0, order-1, order-2]
late    [order-1, order-2]
```

## **4. Delivery Types**

|Type|Offset moves|Risk|
|---|---|---|
|At most once|Before the work|Message may be lost|
|At least once|After the work|Message may come twice|
|Effectively once|At least once + idempotent handler|More work for you|

## **5. Follow-up Questions**

- **Log grows forever?** Delete by age or size (retention). Keep a base offset.
- **More speed?** Split the topic into partitions. Order is kept only inside one partition. Same key → same partition.
- **Bad message fails always?** Try N times, then move it to a dead-letter topic.
- **Push or pull?** Here subscribers **pull** at their own speed. Kafka consumers also pull.
