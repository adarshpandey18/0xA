**Definition:** Prototype is a creational pattern that makes new objects by **copying** an existing one.

## **Problem**

- Building the object is slow (database call, big calculation).
- You need many objects that differ only a little.

## **Shallow Copy vs Deep Copy**

|Shallow|Deep|
|---|---|
|Inner objects are **shared**|Inner objects are **also copied**|
|Fast|Slower|
|A change in the copy's list also changes the original|Fully separate|

```mermaid
classDiagram
    class Prototype~T~ {
        <<interface>>
        +copy() T
    }
    class EmailTemplate {
        -String subject
        -List~String~ attachments
        +copy() EmailTemplate
    }
    Prototype <|.. EmailTemplate
    TemplateRegistry o-- EmailTemplate
```

## **Implementation**

```java
import java.util.*;

interface Prototype<T> { T copy(); }

class EmailTemplate implements Prototype<EmailTemplate> {
    private String subject;
    private final List<String> attachments;

    EmailTemplate(String subject, List<String> attachments) {
        this.subject = subject;
        this.attachments = new ArrayList<>(attachments); // deep copy of the list
    }
    public EmailTemplate copy() { return new EmailTemplate(subject, attachments); }
    void setSubject(String s) { subject = s; }
    void attach(String file) { attachments.add(file); }
    @Override public String toString() { return subject + " " + attachments; }
}

class TemplateRegistry {
    private final Map<String, EmailTemplate> templates = new HashMap<>();
    void register(String key, EmailTemplate t) { templates.put(key, t); }
    EmailTemplate create(String key) { return templates.get(key).copy(); }
}

public class Main {
    public static void main(String[] args) {
        TemplateRegistry registry = new TemplateRegistry();
        registry.register("invoice", new EmailTemplate("Invoice", List.of("terms.pdf")));

        EmailTemplate mail = registry.create("invoice");
        mail.setSubject("Invoice for Order 42");
        mail.attach("order42.pdf");

        System.out.println("Copy:     " + mail);
        System.out.println("Original: " + registry.create("invoice"));
    }
}
```

**Output**

```text
Copy:     Invoice for Order 42 [terms.pdf, order42.pdf]
Original: Invoice [terms.pdf]
```

## **Interview Questions**

- **Why avoid Java's `clone()`?** It makes a shallow copy by default, skips the constructor, and needs the `Cloneable` marker. A copy method or copy constructor is clearer.

## **Real-World Examples**

- Spring `prototype` scope gives a **new** object each time. It has the same name, but it does not copy an existing object.
- Copying shapes in a drawing tool

**Remember:** Always ask, "Do I need a deep copy?"
