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

