**Definition:** Decorator is a structural pattern that **adds features to an object by wrapping it**, without changing its class.

## **Problem**

Coffee with milk, with sugar, with milk + sugar... One class per mix leads to too many classes.

## **Solution**

The wrapper has the **same interface** as the thing it wraps, so wrappers can be stacked.

```mermaid
classDiagram
    class Coffee {
        <<interface>>
        +cost() int
        +name() String
    }
    class CoffeeDecorator {
        <<abstract>>
        #Coffee inner
    }
    Coffee <|.. PlainCoffee
    Coffee <|.. CoffeeDecorator
    CoffeeDecorator o-- Coffee : wraps
    CoffeeDecorator <|-- Milk
    CoffeeDecorator <|-- Sugar
```

## **Implementation**

```java
interface Coffee { int cost(); String name(); }

class PlainCoffee implements Coffee {
    public int cost() { return 50; }
    public String name() { return "Coffee"; }
}

abstract class CoffeeDecorator implements Coffee {
    protected final Coffee inner;
    CoffeeDecorator(Coffee inner) { this.inner = inner; }
}

class Milk extends CoffeeDecorator {
    Milk(Coffee inner) { super(inner); }
    public int cost() { return inner.cost() + 20; }
    public String name() { return inner.name() + " + Milk"; }
}

class Sugar extends CoffeeDecorator {
    Sugar(Coffee inner) { super(inner); }
    public int cost() { return inner.cost() + 5; }
    public String name() { return inner.name() + " + Sugar"; }
}

public class Main {
    public static void main(String[] args) {
        Coffee c = new Sugar(new Milk(new PlainCoffee()));
        System.out.println(c.name() + " = " + c.cost());
    }
}
```

**Output**

```text
Coffee + Milk + Sugar = 75
```

## **When to Use**

- Features can be mixed in many ways.
- You want to add logging, caching or retry around an existing service.

## **Watch Out**

- **Order matters.** Retry around logging logs each try. Logging around retry logs once.
- Many small wrappers can be hard to debug.

## **Real-World Examples**

- `new BufferedReader(new InputStreamReader(System.in))`: `BufferedReader` adds buffering
- `Collections.unmodifiableList(list)`

**Remember:** Same interface outside, extra feature inside.
