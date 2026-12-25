**Definition:** Interpreter is a behavioural pattern that turns each rule of a **small language** into a class and then runs it.

## **Example: Offer Rule**

`total > 1000 AND member`

```mermaid
flowchart TD
    A["And"] --> B["TotalAbove(1000)"]
    A --> C["IsMember"]
```

## **Implementation**

```java
record Customer(long total, boolean member) {}

interface Rule {
    boolean test(Customer c);
    default Rule and(Rule other) { return new And(this, other); }
    default Rule or(Rule other) { return new Or(this, other); }
}

record TotalAbove(long limit) implements Rule {
    public boolean test(Customer c) { return c.total() > limit; }
}
record IsMember() implements Rule {
    public boolean test(Customer c) { return c.member(); }
}
record And(Rule a, Rule b) implements Rule {
    public boolean test(Customer c) { return a.test(c) && b.test(c); }
}
record Or(Rule a, Rule b) implements Rule {
    public boolean test(Customer c) { return a.test(c) || b.test(c); }
}

public class Main {
    public static void main(String[] args) {
        Rule offer = new TotalAbove(1000).and(new IsMember());
        System.out.println(offer.test(new Customer(1500, true)));
        System.out.println(offer.test(new Customer(1500, false)));
        System.out.println(offer);
    }
}
```

**Output**

```text
true
false
And[a=TotalAbove[limit=1000], b=IsMember[]]
```

- This tree of rules is also a [[Composite Design Pattern]].
- Joining business rules like this is also called the **Specification pattern**.

## **Real-World Examples**

- Regular expressions, SQL, Spring Expression Language (SpEL)

**Remember:** Rare in interviews. For a big language, use a parser library.
