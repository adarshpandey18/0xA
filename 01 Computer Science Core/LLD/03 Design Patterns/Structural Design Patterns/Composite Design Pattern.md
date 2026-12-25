**Definition:** Composite is a structural pattern that builds a **tree** and lets you treat one item and a group of items the same way.

## **Problem**

A folder has files and other folders. To find the size, the caller should not check "is this a file or a folder?" each time.

```mermaid
classDiagram
    class FileNode {
        <<interface>>
        +name() String
        +size() long
    }
    class FileItem {
        +size() long
    }
    class Folder {
        -List~FileNode~ children
        +add(FileNode node) Folder
        +size() long
    }
    FileNode <|.. FileItem
    FileNode <|.. Folder
    Folder o-- FileNode : contains
```

## **Implementation**

```java
import java.util.*;

interface FileNode { String name(); long size(); }

record FileItem(String name, long size) implements FileNode {} // leaf

class Folder implements FileNode {                             // group
    private final String name;
    private final List<FileNode> children = new ArrayList<>();
    Folder(String name) { this.name = name; }

    Folder add(FileNode node) { children.add(node); return this; }
    public String name() { return name; }
    public long size() { return children.stream().mapToLong(FileNode::size).sum(); }
}

public class Main {
    public static void main(String[] args) {
        Folder photos = new Folder("photos").add(new FileItem("a.jpg", 300)).add(new FileItem("b.jpg", 200));
        Folder root = new Folder("root").add(photos).add(new FileItem("notes.txt", 10));
        System.out.println(photos.name() + " = " + photos.size());
        System.out.println(root.name() + " = " + root.size());
    }
}
```

**Output**

```text
photos = 500
root = 510
```

## **Design Choice**

- `add()` only in `Folder` (used here): **safe**, a file can never get children.
- `add()` in the common interface: same methods everywhere, but a file must throw an error, which breaks LSP.

## **Real-World Examples**

- File systems, company charts, menus with sub-menus
- HTML page tree (DOM)
- Cart with single products and bundles

**Remember:** If you see a tree, think Composite.
