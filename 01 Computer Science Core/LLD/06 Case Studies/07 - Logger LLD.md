**Level:** Medium · **Main idea:** Strategy + Observer-like appenders + producer–consumer

## **1. Requirements**

- Levels: DEBUG < INFO < WARN < ERROR.
- Many outputs: console, file.
- Changeable format.
- Logging must not slow the app.

## **2. Classes**

```mermaid
classDiagram
    Logger o-- "1..*" Appender
    Appender <|.. MemoryAppender
    Appender <|.. ConsoleAppender
    Appender <|.. AsyncAppender
    AsyncAppender o-- Appender : wraps
    ConsoleAppender o-- Formatter
    class Appender {
        <<interface>>
        +append(LogEvent e) void
    }
    class Formatter {
        <<interface>>
        +format(LogEvent e) String
    }
```

- `Formatter` → [[Strategy Design Pattern]]
- `AsyncAppender` → [[Decorator Design Pattern]] (adds "in the background" to any appender)

## **3. Implementation**

```java
import java.util.*;
import java.util.concurrent.*;

enum Level { DEBUG, INFO, WARN, ERROR }
record LogEvent(Level level, String logger, String message) {}

interface Formatter { String format(LogEvent e); }
interface Appender extends AutoCloseable {
    void append(LogEvent e);
    default void close() {}
}

class ConsoleAppender implements Appender {
    private final Formatter formatter;
    ConsoleAppender(Formatter formatter) { this.formatter = formatter; }
    public void append(LogEvent e) { System.out.println(formatter.format(e)); }
}

class MemoryAppender implements Appender {
    final List<LogEvent> events = new CopyOnWriteArrayList<>();
    public void append(LogEvent e) { events.add(e); }
}

class AsyncAppender implements Appender {
    private static final LogEvent STOP = new LogEvent(Level.DEBUG, "", "");
    private final BlockingQueue<LogEvent> queue;
    private final Thread worker;

    AsyncAppender(Appender target, int queueSize) {
        queue = new ArrayBlockingQueue<>(queueSize);
        worker = new Thread(() -> {
            try {
                for (LogEvent e = queue.take(); e != STOP; e = queue.take()) target.append(e);
            } catch (InterruptedException ex) { Thread.currentThread().interrupt(); }
            finally { target.close(); }
        }, "log-writer");
        worker.start();
    }
    public void append(LogEvent e) {
        try { queue.put(e); } // waits if full, so no log is lost
        catch (InterruptedException ex) { Thread.currentThread().interrupt(); }
    }
    public void close() {
        try { queue.put(STOP); worker.join(); }
        catch (InterruptedException ex) { Thread.currentThread().interrupt(); }
    }
}

class Logger {
    private final String name;
    private final List<Appender> appenders;
    private volatile Level minLevel;
    Logger(String name, Level minLevel, List<Appender> appenders) {
        this.name = name; this.minLevel = minLevel; this.appenders = List.copyOf(appenders);
    }
    void setLevel(Level level) { minLevel = level; }
    void log(Level level, String message) {
        if (level.compareTo(minLevel) < 0) return;
        LogEvent e = new LogEvent(level, name, message);
        for (Appender a : appenders) a.append(e);
    }
    void debug(String m) { log(Level.DEBUG, m); }
    void info(String m) { log(Level.INFO, m); }
    void error(String m) { log(Level.ERROR, m); }
}

public class Main {
    public static void main(String[] args) {
        MemoryAppender memory = new MemoryAppender();
        AsyncAppender async = new AsyncAppender(
                new ConsoleAppender(e -> "[" + e.level() + "] " + e.logger() + ": " + e.message()), 100);
        Logger log = new Logger("OrderService", Level.INFO, List.of(async, memory));

        log.debug("hidden");
        log.info("order placed");
        log.setLevel(Level.DEBUG);
        log.debug("now visible");
        log.error("payment failed");
        async.close();
        System.out.println("In memory: " + memory.events.size());
    }
}
```

**Output**

```text
[INFO] OrderService: order placed
[DEBUG] OrderService: now visible
[ERROR] OrderService: payment failed
In memory: 3
```

## **4. Follow-up Questions**

- **Queue full: wait or drop?** Waiting keeps all logs but may slow the app. Dropping is fast but loses logs. A common choice: drop DEBUG/INFO, keep ERROR.
- **File gets too big?** Rolling file: new file per day or per size.
- **App stops suddenly?** Add a shutdown hook that calls `close()`. A hard kill can still lose queued logs.
- **Where is Singleton?** `LoggerFactory` keeps one `Logger` per name in a `ConcurrentHashMap`.
