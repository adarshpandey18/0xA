**Definition:** Objects of a superclass should be replaceable with objects of its subclasses without breaking the correctness of the program.

- **Correctness:** No unexpected behaviour, errors, or exceptions.
    
- Child classes must honour the parent's contract.
    
- Parent can be a class or an interface.
    

## **Violation of LSP**

All document types inherit from `Document`, which requires printing.

```java
class Document {
    void open(String fileName) { }
    void save(String fileName) { }
    void print(String fileName) { }
}
```

`PDFDocument` and `WordDocument` support all operations, but `TextDocument` cannot print.

```java
class TextDocument extends Document {
    void print(String fileName) {
        throw new UnsupportedOperationException();
    }
}
```

**Problem:**

```java
Document doc = new TextDocument();
doc.print("abc.txt"); // Throws exception
```

`TextDocument` cannot fulfil its parent's contract. This violates LSP.

## **Achieving LSP**

Separate printing functionality using an interface.



```mermaid
classDiagram
    Document <|-- TextDocument
    Document <|-- PDFDocument
    Document <|-- WordDocument

    PrintableDocument <|.. PDFDocument
    PrintableDocument <|.. WordDocument

    class Document {
        open()
        save()
    }

    class PrintableDocument {
        <<interface>>
        print()
    }
```


### **Implementation**

**Document.java**

```java
class Document {
    String title;
    String content;

    void open(String fileName) { }
    void save(String fileName) { }
}
```

**PrintableDocument.java**

```java
interface PrintableDocument {
    void print(String fileName);
}
```

**TextDocument.java**

```java
class TextDocument extends Document {
    // Only open and save
}
```

**PDFDocument.java**

```java
class PDFDocument extends Document implements PrintableDocument {
    public void print(String fileName) {
        // Print PDF
    }
}
```

**WordDocument.java**

```java
class WordDocument extends Document implements PrintableDocument {
    public void print(String fileName) {
        // Print Word document
    }
}
```

---

## **Contract Rules for a Child Class**

1. **Don't ask for more:** if the parent accepts any amount, the child must not accept only amounts above 100.
2. **Don't give less:** if the parent never returns `null`, the child must not return `null`.
3. **Don't surprise:** no new exceptions the caller does not expect.
4. **Keep the parent's rules true:** if balance is never negative in the parent, the same holds in the child.

## **Classic Interview Example: Square and Rectangle**

```java
class Rectangle {
    protected int width, height;
    void setWidth(int w) { width = w; }
    void setHeight(int h) { height = h; }
    int area() { return width * height; }
}

class Square extends Rectangle {
    @Override void setWidth(int w) { width = height = w; }
    @Override void setHeight(int h) { width = height = h; }
}

public class Main {
    static void resize(Rectangle r) {
        r.setWidth(5);
        r.setHeight(4);
        System.out.println(r.getClass().getSimpleName() + " area = " + r.area() + ", expected 20");
    }
    public static void main(String[] args) {
        resize(new Rectangle());
        resize(new Square()); // breaks the caller's expectation
    }
}
```

**Output**

```text
Rectangle area = 20, expected 20
Square area = 16, expected 20
```

**Fix:** a common `Shape` interface with `area()`. No inheritance between the two. Immutable shapes also remove the problem.

## **Signs of an LSP Break**

- `throw new UnsupportedOperationException()` in a child
- `if (x instanceof SomeChild)` in the caller
- Empty overridden methods

**Remember:** A child must keep every promise of its parent. Next: [[Interface Segregation Principle (ISP)]]
