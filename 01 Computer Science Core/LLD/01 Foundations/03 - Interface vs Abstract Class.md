**Definition:** An interface says *what a class can do*. An abstract class is a *half-built parent* that shares state and code.

|Point|Interface|Abstract class|
|---|---|---|
|Meaning|"can do"|"is a"|
|How many|A class can implement many|A class can extend only one|
|Fields|Only constants (`public static final`)|Any fields, including changing state|
|Constructor|No|Yes (called by the child)|
|Method body|`default`, `static`, `private` methods|Any method|
|Use when|Different classes share an ability|Close classes share data and code|

## **Using Both Together**

A common real-world shape: interface for the contract, abstract class for shared code.

```mermaid
classDiagram
    class Exporter {
        <<interface>>
        +export(List~String~ rows) String
    }
    class BaseExporter {
        <<abstract>>
        +export(List~String~ rows) String
        #format(List~String~ rows)* String
    }
    Exporter <|.. BaseExporter
    BaseExporter <|-- CsvExporter
    BaseExporter <|-- JsonExporter
```

```java
import java.util.List;

interface Exporter {
    String export(List<String> rows);
}

abstract class BaseExporter implements Exporter {
    // Shared check lives in one place
    public final String export(List<String> rows) {
        if (rows.isEmpty()) return "";
        return format(rows);
    }
    protected abstract String format(List<String> rows);
}

class CsvExporter extends BaseExporter {
    protected String format(List<String> rows) { return String.join(",", rows); }
}

class JsonExporter extends BaseExporter {
    protected String format(List<String> rows) {
        return "[\"" + String.join("\",\"", rows) + "\"]";
    }
}

public class Main {
    public static void main(String[] args) {
        List<String> rows = List.of("a", "b");
        for (Exporter e : List.of(new CsvExporter(), new JsonExporter())) {
            System.out.println(e.export(rows));
        }
    }
}
```

**Output**

```text
a,b
["a","b"]
```

## **How to Choose**

- Start with an **interface**. It keeps coupling low and is easy to replace in tests.
- Add an **abstract class** only when several classes repeat the same code or state.

## **Interview Questions**

- **Why were `default` methods added in Java 8?** So new methods can be added to an interface without breaking classes that already implement it.
- **Two interfaces have the same default method. What happens?** The class must override it, or the code does not compile. It can call one with `InterfaceA.super.method()`.

**Remember:** Interface = contract. Abstract class = contract + shared code.
