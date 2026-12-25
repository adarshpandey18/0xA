**Definition:** Null Object gives a **"do nothing" object** in place of `null`, so callers need no `null` checks. It is not in the original 23 GoF patterns, but it is common.

## **Implementation**

```java
interface Logger { void log(String message); }

class ConsoleLogger implements Logger {
    public void log(String message) { System.out.println("LOG " + message); }
}
class NoLogger implements Logger {
    public void log(String message) { } // does nothing, on purpose
}

class Task {
    private final Logger logger;
    Task(Logger logger) { this.logger = logger == null ? new NoLogger() : logger; }
    void run() {
        logger.log("started"); // no null check
        System.out.println("working");
    }
}

public class Main {
    public static void main(String[] args) {
        new Task(new ConsoleLogger()).run();
        new Task(null).run();
    }
}
```

**Output**

```text
LOG started
working
working
```

## **When to Use**

- "Do nothing" is a correct action: logging, discounts, notifications.

**Avoid when** a missing value is a real problem. Hiding it makes bugs hard to find. Use an exception or `Optional` there.

## **Real-World Examples**

- `Collections.emptyList()` in place of `null`

**Remember:** Safe default behaviour in place of `null`.
