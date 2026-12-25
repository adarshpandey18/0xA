**Definition:** Prefer building a class from smaller objects (has-a) instead of extending a parent (is-a).

## **Problem With Inheritance**

```java
class Bird { void fly() { } }

class Penguin extends Bird {
    void fly() { throw new UnsupportedOperationException(); } // breaks LSP
}
```

- **Class explosion:** `FlyingSwimmingBird`, `FlyingBird`, `SwimmingBird`...
- **Tight coupling:** a change in the parent can break all children.
- **Fixed at compile time:** behaviour cannot change while running.
- Java allows only one parent class.

## **Fix With Composition**

```mermaid
classDiagram
    class Bird {
        -String name
        -MoveBehaviour move
        +move() void
    }
    class MoveBehaviour {
        <<interface>>
        +move() String
    }
    Bird o-- MoveBehaviour
    MoveBehaviour <|.. Fly
    MoveBehaviour <|.. Swim
```

```java
interface MoveBehaviour { String move(); }

class Fly implements MoveBehaviour { public String move() { return "flies"; } }
class Swim implements MoveBehaviour { public String move() { return "swims"; } }

class Bird {
    private final String name;
    private MoveBehaviour move;

    Bird(String name, MoveBehaviour move) { this.name = name; this.move = move; }
    void setMove(MoveBehaviour move) { this.move = move; }
    void move() { System.out.println(name + " " + move.move()); }
}

public class Main {
    public static void main(String[] args) {
        new Bird("Sparrow", new Fly()).move();
        new Bird("Penguin", new Swim()).move();

        Bird duck = new Bird("Duck", new Fly());
        duck.move();
        duck.setMove(new Swim()); // behaviour changes at runtime
        duck.move();
    }
}
```

**Output**

```text
Sparrow flies
Penguin swims
Duck flies
Duck swims
```

## **When Inheritance Is Fine**

- It is truly "is-a", and the child keeps every promise of the parent ([[Liskov Substitution Principle (LSP)]]).
- The parent is made to be extended, as in [[Template Method Design Pattern]].

## **Real-World Warning**

`java.util.Stack` extends `Vector`. So a stack also lets you insert in the middle with `add(index, item)`. That breaks the idea of a stack. Use `ArrayDeque` instead.

**Remember:** Inherit for *type*. Compose for *behaviour*. [[Strategy Design Pattern]], [[Decorator Design Pattern]] and [[Bridge Design Pattern]] are all built on composition.
