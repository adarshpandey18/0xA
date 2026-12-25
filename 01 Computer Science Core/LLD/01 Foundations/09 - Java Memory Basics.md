**Definition:** Java keeps method calls and local variables in the **stack**, and objects in the **heap**.

|Stack|Heap|
|---|---|
|One per thread|Shared by all threads|
|Local variables, references, method calls|Objects and arrays|
|Cleared when the method ends|Cleared by the garbage collector|
|Full → `StackOverflowError`|Full → `OutOfMemoryError`|

```mermaid
flowchart LR
    subgraph Stack
        U["user (reference)"]
        A["age = 22"]
    end
    subgraph Heap
        O["User object"]
    end
    U --> O
```

- Local variables are private to a thread. Heap objects are shared, so thread problems happen there.

## **Java Is Always Pass-by-Value**

For objects, the value passed is a **copy of the reference**. So a method can change the object, but cannot make the caller's variable point to a new object.

```java
public class Main {
    static class User { String name; User(String name) { this.name = name; } }

    static void rename(User u) { u.name = "Ravi"; }      // changes the same object
    static void replace(User u) { u = new User("New"); } // changes only the local copy

    public static void main(String[] args) {
        User user = new User("Asha");
        rename(user);
        System.out.println(user.name);
        replace(user);
        System.out.println(user.name);
    }
}
```

**Output**

```text
Ravi
Ravi
```

## **Garbage Collection**

- An object can be removed when no running code can reach it.
- You cannot force it. `System.gc()` is only a request.

**Common memory leaks in Java:**

- A `static` map or cache that only grows
- Listeners never removed ([[Observer Design Pattern]])
- `ThreadLocal` values not removed in thread pools

**Remember:** Stack = calls. Heap = objects. Everything is passed by value.
