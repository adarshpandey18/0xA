**Definition:** Singleton is a creational pattern that makes sure a class has only one object and gives one common way to reach it.

## **Problem**

Some things should exist once: app settings, a connection pool, a registry. Many copies waste memory or give different values.

## **Solution**

- Private constructor.
- One static method that returns the only object.

```mermaid
classDiagram
    class AppConfig {
        -AppConfig()
        +getInstance()$ AppConfig
        +get(String key) String
    }
```

## **Ways to Write It**

|Way|Lazy?|Thread-safe?|Note|
|---|---|---|---|
|Eager static field|No|Yes|Simple|
|Lazy with `if (x == null)`|Yes|**No**|Two threads can make two objects|
|`synchronized` method|Yes|Yes|Lock on every call|
|Double-checked locking|Yes|Yes, **only with `volatile`**|More code|
|Static holder class|Yes|Yes|Good default|
|Enum|No|Yes|Safest against reflection and serialization|

"Lazy" means the object is made only when first needed.

## **Implementation**

```java
import java.util.*;
import java.util.concurrent.*;

// 1. Double-checked locking
class DclSingleton {
    private static volatile DclSingleton instance;
    private DclSingleton() {}

    static DclSingleton getInstance() {
        if (instance == null) {                    // fast check, no lock
            synchronized (DclSingleton.class) {
                if (instance == null) {            // check again inside the lock
                    instance = new DclSingleton();
                }
            }
        }
        return instance;
    }
}

// 2. Static holder: the JVM loads Holder only on first use
class HolderSingleton {
    private HolderSingleton() {}
    private static class Holder {
        static final HolderSingleton INSTANCE = new HolderSingleton();
    }
    static HolderSingleton getInstance() { return Holder.INSTANCE; }
}

// 3. Enum
enum EnumSingleton {
    INSTANCE;
    String get(String key) { return "value of " + key; }
}

public class Main {
    public static void main(String[] args) throws Exception {
        ExecutorService pool = Executors.newFixedThreadPool(20);
        Set<Object> seen = ConcurrentHashMap.newKeySet();
        for (int i = 0; i < 1000; i++) {
            pool.submit(() -> {
                seen.add(DclSingleton.getInstance());
                seen.add(HolderSingleton.getInstance());
            });
        }
        pool.shutdown();
        pool.awaitTermination(5, TimeUnit.SECONDS);
        System.out.println("Objects made by 2 singleton classes: " + seen.size());
        System.out.println(EnumSingleton.INSTANCE.get("url"));
    }
}
```

**Output**

```text
Objects made by 2 singleton classes: 2
value of url
```

## **Why `volatile`?**

`new` has several steps: get memory, fill the object, set the reference. Without `volatile`, another thread may see the reference before the object is fully filled.

## **How a Singleton Can Break**

- **Reflection:** calls the private constructor.
- **Serialization:** reading the object back makes a new one (fix: `readResolve()`).
- **Cloning:** if it supports `clone()`.
- **Many class loaders:** each can load its own copy.

An enum protects against the first three.

## **Drawbacks**

- Works like a global variable, so dependencies are hidden.
- Hard to replace in tests.
- Often holds shared changing state, which causes thread problems.

**Better in real projects:** create one object and pass it in with dependency injection. Spring beans are singletons by default, but it is **one per Spring container**, not one per JVM. Keep them free of changing state.

## **Real-World Examples**

- `Runtime.getRuntime()`
- Spring beans (default scope)

**Remember:** For interviews, know double-checked locking and why it needs `volatile`. For projects, prefer dependency injection.
