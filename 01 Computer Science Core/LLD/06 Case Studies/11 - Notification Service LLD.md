**Level:** Medium · **Main idea:** Factory/registry + Strategy + Decorator (retry)

## **1. Requirements**

- Channels: email, SMS, push. Easy to add more.
- Users choose their channels.
- Templates with values: `Hi {name}`.
- Retry on failure. Don't send the same one twice.

## **2. Design**

```mermaid
flowchart LR
    A["App event"] --> S["NotificationService"]
    S --> P["User preferences"]
    S --> T["Template"]
    S --> R["Registry: type → sender"]
    R --> W["RetrySender"] --> E["Email / SMS / Push sender"]
```

## **3. Implementation**

```java
import java.util.*;
import java.util.concurrent.ConcurrentHashMap;
import java.util.stream.*;

enum ChannelType { EMAIL, SMS, PUSH }
record Notification(String id, String userId, String template, Map<String, String> values) {}

interface Sender {
    ChannelType type();
    void send(String userId, String text); // throws if it fails
}

class EmailSender implements Sender {
    public ChannelType type() { return ChannelType.EMAIL; }
    public void send(String userId, String text) { System.out.println("EMAIL to " + userId + ": " + text); }
}
class UnstableSmsSender implements Sender { // fails the first 2 times
    private int calls;
    public ChannelType type() { return ChannelType.SMS; }
    public void send(String userId, String text) {
        if (++calls <= 2) throw new IllegalStateException("SMS vendor down");
        System.out.println("SMS to " + userId + ": " + text);
    }
}

class RetrySender implements Sender { // Decorator
    private final Sender inner;
    private final int maxTries;
    RetrySender(Sender inner, int maxTries) { this.inner = inner; this.maxTries = maxTries; }
    public ChannelType type() { return inner.type(); }
    public void send(String userId, String text) {
        for (int attempt = 1; ; attempt++) {
            try { inner.send(userId, text); return; }
            catch (RuntimeException e) {
                System.out.println("Try " + attempt + " failed: " + e.getMessage());
                if (attempt == maxTries) throw e;
                // real code: wait longer after each try
            }
        }
    }
}

class Template {
    static String fill(String template, Map<String, String> values) {
        String text = template;
        for (var e : values.entrySet()) text = text.replace("{" + e.getKey() + "}", e.getValue());
        return text;
    }
}

class NotificationService {
    private final Map<ChannelType, Sender> senders;
    private final Map<String, Set<ChannelType>> preferences;
    private final Set<String> done = ConcurrentHashMap.newKeySet();

    NotificationService(List<Sender> all, Map<String, Set<ChannelType>> preferences) {
        this.senders = all.stream().collect(Collectors.toMap(Sender::type, s -> s));
        this.preferences = preferences;
    }
    void notify(Notification n) {
        String text = Template.fill(n.template(), n.values());
        for (ChannelType type : preferences.getOrDefault(n.userId(), Set.of())) {
            String key = n.id() + ":" + type;
            if (!done.add(key)) { System.out.println("Skip duplicate " + key); continue; }
            Sender sender = senders.get(type);
            if (sender == null) { System.out.println("No sender for " + type); continue; }
            try { sender.send(n.userId(), text); }
            catch (RuntimeException e) {
                done.remove(key); // allow a later retry
                System.out.println("Gave up on " + key);
            }
        }
    }
}

public class Main {
    public static void main(String[] args) {
        NotificationService service = new NotificationService(
                List.of(new EmailSender(), new RetrySender(new UnstableSmsSender(), 3)),
                Map.of("asha", new TreeSet<>(Set.of(ChannelType.EMAIL, ChannelType.SMS))));
        Notification n = new Notification("n1", "asha", "Hi {name}, order {id} shipped", Map.of("name", "Asha", "id", "42"));
        service.notify(n);
        service.notify(n);
    }
}
```

**Output**

```text
EMAIL to asha: Hi Asha, order 42 shipped
Try 1 failed: SMS vendor down
Try 2 failed: SMS vendor down
SMS to asha: Hi Asha, order 42 shipped
Skip duplicate n1:EMAIL
Skip duplicate n1:SMS
```

## **4. Follow-up Questions**

- **Caller should not wait?** Put notifications in a queue; workers send them.
- **Still failing after all tries?** Move it to a dead-letter queue (a list of failed messages to check later).
- **OTP before marketing messages?** Use a priority queue, or separate queues.
- **App restarts?** Keep `done` ids in a database or Redis, not in memory.
- **Vendor timed out but did send?** A retry may send twice. Pass an idempotency key if the vendor supports it.
