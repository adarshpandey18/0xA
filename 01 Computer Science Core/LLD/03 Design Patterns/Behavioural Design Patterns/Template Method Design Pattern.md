**Definition:** Template Method is a behavioural pattern where a parent class **fixes the steps**, and child classes fill in some steps.

```mermaid
classDiagram
    class DataImporter {
        <<abstract>>
        +importData(String raw) void
        #parse(String raw)* List~String~
        #validate(List~String~ rows) void
        -save(List~String~ rows) void
    }
    DataImporter <|-- CsvImporter
    DataImporter <|-- LineImporter
```

## **Implementation**

```java
import java.util.*;

abstract class DataImporter {
    // Template method: final, so the order cannot change
    public final void importData(String raw) {
        List<String> rows = parse(raw);
        validate(rows);
        save(rows);
    }

    protected abstract List<String> parse(String raw); // child must give

    protected void validate(List<String> rows) {}      // hook: child may change

    private void save(List<String> rows) {             // same for all
        System.out.println("Saved " + rows);
    }
}

class CsvImporter extends DataImporter {
    protected List<String> parse(String raw) { return List.of(raw.split(",")); }
}

class LineImporter extends DataImporter {
    protected List<String> parse(String raw) { return raw.lines().toList(); }
    @Override protected void validate(List<String> rows) {
        System.out.println("Checking " + rows.size() + " lines");
    }
}

public class Main {
    public static void main(String[] args) {
        new CsvImporter().importData("a,b,c");
        new LineImporter().importData("x\ny");
    }
}
```

**Output**

```text
Saved [a, b, c]
Checking 2 lines
Saved [x, y]
```

## **Template Method vs Strategy**

|Template Method|Strategy|
|---|---|
|Inheritance|Composition|
|Changes *some steps*|Changes the *whole algorithm*|
|Fixed at compile time|Can swap at runtime|

## **Real-World Examples**

- `HttpServlet.service()` calls `doGet()`, `doPost()`
- `AbstractList`: you give `get()` and `size()`; it gives the rest

**Remember:** Same order of steps, different details. Parent calls the child: "Don't call us, we'll call you."
