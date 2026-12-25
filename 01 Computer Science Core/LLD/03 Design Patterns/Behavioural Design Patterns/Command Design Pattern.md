**Definition:** Command is a behavioural pattern that turns an **action into an object**, so you can store it, queue it, log it or undo it.

```mermaid
classDiagram
    class Command {
        <<interface>>
        +execute() void
        +undo() void
    }
    class Editor {
        -Deque~Command~ undoStack
        -Deque~Command~ redoStack
        +run(Command c) void
        +undo() void
        +redo() void
    }
    class Document {
        -StringBuilder text
    }
    Command <|.. AppendCommand
    AppendCommand --> Document : receiver
    Editor o-- Command : invoker
```

- **Invoker:** asks for the action (`Editor`)
- **Command:** the action object
- **Receiver:** does the real work (`Document`)

## **Implementation**

```java
import java.util.*;

interface Command { void execute(); void undo(); }

class Document {
    private final StringBuilder text = new StringBuilder();
    void append(String s) { text.append(s); }
    void removeLast(int n) { text.setLength(text.length() - n); }
    @Override public String toString() { return "\"" + text + "\""; }
}

class AppendCommand implements Command {
    private final Document doc;
    private final String added;
    AppendCommand(Document doc, String added) { this.doc = doc; this.added = added; }
    public void execute() { doc.append(added); }
    public void undo() { doc.removeLast(added.length()); }
}

class Editor {
    private final Deque<Command> undoStack = new ArrayDeque<>();
    private final Deque<Command> redoStack = new ArrayDeque<>();

    void run(Command c) {
        c.execute();
        undoStack.push(c);
        redoStack.clear(); // a new action removes the old redo path
    }
    void undo() {
        if (undoStack.isEmpty()) return;
        Command c = undoStack.pop();
        c.undo();
        redoStack.push(c);
    }
    void redo() {
        if (redoStack.isEmpty()) return;
        Command c = redoStack.pop();
        c.execute();
        undoStack.push(c);
    }
}

public class Main {
    public static void main(String[] args) {
        Document doc = new Document();
        Editor editor = new Editor();
        editor.run(new AppendCommand(doc, "Hello"));
        editor.run(new AppendCommand(doc, " World"));
        System.out.println(doc);
        editor.undo();
        System.out.println(doc);
        editor.redo();
        System.out.println(doc);
    }
}
```

**Output**

```text
"Hello World"
"Hello"
"Hello World"
```

## **Real-World Examples**

- Undo/redo in editors
- `Runnable` given to a thread pool
- Job queues, smart home remote

**Remember:** Undo, queue, retry, history → Command.
