
**Definition:** A class should not be forced to implement methods it does not use.

**Fix:** Break large interfaces into smaller, more specific interfaces.

## **Violation of ISP**

```java
interface RestaurantWorkers {
    void cook();
    void serve();
    void washDishes();
}
```

All workers must implement every method, even if they don't need it.

- **DishWasher:** `cook()` and `serve()` are not required.
    
- **Waiter:** `cook()` and `washDishes()` are not required.
    
- **Chef:** `serve()` and `washDishes()` are not required.
    


```mermaid
classDiagram
    class RestaurantWorkers {
        <<interface>>
        +cook() void
        +serve() void
        +washDishes() void
    }

    class Dishwasher
    class Waiter
    class Chef

    RestaurantWorkers <|.. Dishwasher
    RestaurantWorkers <|.. Waiter
    RestaurantWorkers <|.. Chef
```


## **Achieving ISP**

Break the large interface into smaller interfaces.


```mermaid
classDiagram
    class DishwasherDuties {
        <<interface>>
        +washDishes() void
    }

    class WaiterDuties {
        <<interface>>
        +serve() void
    }

    class ChefDuties {
        <<interface>>
        +cook() void
    }

    class Dishwasher
    class Waiter
    class Chef

    DishwasherDuties <|.. Dishwasher
    WaiterDuties <|.. Waiter
    ChefDuties <|.. Chef
```

### **Implementation**

**DishwasherDuties.java**

```java
interface DishwasherDuties {
    void washDishes();
}
```

**WaiterDuties.java**

```java
interface WaiterDuties {
    void serve();
}
```

**ChefDuties.java**

```java
interface ChefDuties {
    void cook();
}
```

**Dishwasher.java**

```java
class Dishwasher implements DishwasherDuties {
    public void washDishes() {
        System.out.println("Washing dishes");
    }
}
```

**Waiter.java**

```java
class Waiter implements WaiterDuties {
    public void serve() {
        System.out.println("Serving food");
    }
}
```

**Chef.java**

```java
class Chef implements ChefDuties {
    public void cook() {
        System.out.println("Cooking food");
    }
}
```

## **3. Difference Between ISP & LSP**

|ISP|LSP|
|---|---|
|Focuses on segregating large interfaces into smaller ones.|Focuses on replacing parent objects with child objects without breaking correctness.|
|Classes should not implement methods they don't use.|Child classes must follow the parent's contract.|

- **LSP:** Child classes must honour the contract of the parent (e.g., printing a document).
    
- **ISP:** Segregate large interfaces into smaller, specific interfaces.
    
- **Important:** Classes implementing interfaces under ISP must still follow LSP for the methods they implement.

---

## **Interview Add-on**

- **One person does two jobs?** A class can implement many small interfaces: `class Helper implements WaiterDuties, DishwasherDuties`.
- **How small?** Group methods that are always used together. One method per interface is not a rule.
- **Real example:** Java has separate `Readable`, `Closeable` and `Flushable` interfaces.

**Remember:** Many small interfaces are better than one big one. Next: [[Dependency Inversion Principle (DIP)]]
