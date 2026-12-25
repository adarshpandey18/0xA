---
title: Java Memory Management
tags:
  - java
  - jvm
  - memory-management
  - garbage-collection
aliases:
  - Java Garbage Collection
  - Stack and Heap
---
## Agenda

- [[#1. Stack and Heap]]
- [[#2. Example: what goes where]]
- [[#3. Types of references]]
- [[#4. Heap structure]]
- [[#5. Life of an object in the heap]]
- [[#6. Metaspace]]
- [[#7. Garbage Collector algorithms]]
- [[#8. Versions of GC]]

---

## 1. Stack and Heap

Java creates 2 types of memory. The JVM manages both.

```mermaid
flowchart TB
    J["JVM memory"] --> S["📚 Stack<br/>one for each thread"]
    J --> H["🗄️ Heap<br/>shared by all threads"]
    S --> S1["Method blocks"]
    S --> S2["Local primitive<br/>variables"]
    S --> S3["References to<br/>heap objects"]
    H --> H1["Objects"]
    H --> H2["String Pool"]
    classDef violet fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    class J violet
    classDef blue fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    class S,S1,S2,S3 blue
    classDef amber fill:#fef3c7,stroke:#d97706,color:#78350f
    class H,H1,H2 amber
```

| | Stack | Heap |
|---|---|---|
| **Stores** | Temporary variables, method blocks, references | Objects |
| **Shared?** | No. Each thread has its own stack | Yes. Shared with all threads |
| **Order** | LIFO (last in, first out) | No order of allocating memory |
| **Cleaned by** | Automatically, when the scope ends | Garbage Collector (GC) |
| **When full** | `java.lang.StackOverflowError` | `java.lang.OutOfMemoryError` |

### Stack memory

- Stores temporary variables and a separate memory block for each method.
- Stores primitive data types (local variables).
- Stores references of heap objects:
	- Strong reference
	- Weak reference
	- Soft reference
- Each thread has its own stack memory.
- Variables are only visible within their scope. As soon as a variable goes out of scope, it gets deleted from the stack (in LIFO order).
- When stack memory gets full, it throws `java.lang.StackOverflowError`.

### Heap memory

- Stores objects. There is no order of allocating the memory.
- The Garbage Collector deletes unreferenced objects from the heap.
	- It uses the Mark and Sweep algorithm.
	- Types: Serial GC, Parallel GC, CMS (Concurrent Mark and Sweep) and G1.
- Heap memory is shared with all the threads.

> [!tip] Related
> [[Java Concurrency and Multithreading]]

---

## 2. Example: what goes where

```java
public class MemoryManagement {

    public static void main(String[] args) {
        int primitiveVariable1 = 10;                      // primitive data type
        Person personObj = new Person();                  // object
        String stringLiteral = "24";                      // string literal
        MemoryManagement memObj = new MemoryManagement();
        memObj.memoryManagementTest(personObj);
    }

    private void memoryManagementTest(Person personObj) {
        Person personObj2 = personObj;                    // reference to the same object
        String stringLiteral2 = "24";                     // string literal
        String stringLiteral3 = new String("24");         // String object
    }
}
```

### Step 1: inside memoryManagementTest()

```mermaid
flowchart LR
    subgraph ST["Stack"]
        subgraph F2["Scope of memoryManagementTest()"]
            A3["stringLiteral3"]
            A2["stringLiteral2"]
            A1["personObj2"]
            A0["personObj"]
        end
        subgraph F1["Scope of main()"]
            B3["memObj"]
            B2["stringLiteral"]
            B1["personObj"]
            B0["primitiveVariable1 = 10"]
        end
    end
    subgraph HP["Heap"]
        N["String object<br/>#quot;24#quot;"]
        P["String Pool<br/>#quot;24#quot;"]
        PO["Person object"]
        MO["MemoryManagement<br/>object"]
    end
    A3 --> N
    A2 --> P
    B2 --> P
    A1 --> PO
    A0 --> PO
    B1 --> PO
    B3 --> MO
    classDef blue fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    class A0,A1,A2,A3 blue
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d
    class B0,B1,B2,B3 green
    classDef amber fill:#fef3c7,stroke:#d97706,color:#78350f
    class N,PO,MO amber
    classDef violet fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    class P violet
```


### Step 2: memoryManagementTest() ends

At the closing bracket of the method, its scope ends. Its part of the stack gets deleted in LIFO order.

```mermaid
flowchart LR
    subgraph ST["Stack"]
        X["❌ memoryManagementTest()<br/>scope deleted"]
        subgraph F1["Scope of main()"]
            B3["memObj"]
            B2["stringLiteral"]
            B1["personObj"]
            B0["primitiveVariable1 = 10"]
        end
    end
    subgraph HP["Heap"]
        N["String object #quot;24#quot;<br/>no reference now"]
        P["String Pool<br/>#quot;24#quot;"]
        PO["Person object"]
        MO["MemoryManagement<br/>object"]
    end
    B2 --> P
    B1 --> PO
    B3 --> MO
    classDef red fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    class X,N red
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d
    class B0,B1,B2,B3 green
    classDef amber fill:#fef3c7,stroke:#d97706,color:#78350f
    class PO,MO amber
    classDef violet fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    class P violet
```

### Step 3: main() ends

- Control comes back to `main()`. Nothing is left after the method call, so the scope of `main()` also ends.
- Its part of the stack is deleted in LIFO order.
- Now the stack is empty and all references are gone, **but the objects are still in the heap**.

```mermaid
flowchart LR
    subgraph ST["Stack"]
        X["empty"]
    end
    subgraph HP["Heap"]
        N["String object #quot;24#quot;"]
        PO["Person object"]
        MO["MemoryManagement<br/>object"]
        P["String Pool<br/>#quot;24#quot;"]
    end
    GC(["🧹 Garbage Collector"])
    X ~~~ N
    N -->|deleted by| GC
    PO -->|deleted by| GC
    MO -->|deleted by| GC
    classDef blue fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    class X blue
    classDef red fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    class N,PO,MO red
    classDef violet fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    class P violet
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d
    class GC green
```

This is where the Garbage Collector's work comes in. It deletes all the unreferenced objects from the heap.


### When does GC run?

- GC runs periodically. The **JVM controls** when to run it.
- We can ask the JVM to run it with `System.gc()`, but this **doesn't guarantee** that GC will run.
- That is why this is known as **automatic memory management**.
- GC runs more often when the heap is filling up.

---

## 3. Types of references

```mermaid
flowchart LR
    subgraph ST["Stack"]
        A["pobj"]
        B["weakPobj"]
        S["softPobj"]
    end
    subgraph HP["Heap"]
        P1["Person object<br/>✅ kept by GC"]
        P2["Person object<br/>❌ deleted at next GC"]
        P3["Person object<br/>⚠️ deleted only if<br/>memory is short"]
    end
    A ==>|Strong| P1
    B -.->|Weak| P2
    S -.->|Soft| P3
    classDef blue fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    class A,B,S blue
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d
    class P1 green
    classDef red fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    class P2 red
    classDef amber fill:#fef3c7,stroke:#d97706,color:#78350f
    class P3 amber
```

| Reference | When can GC delete the object? |
|---|---|
| **Strong** | Never, while the reference exists |
| **Soft** | Only when there is a shortage of space in the heap |
| **Weak** | As soon as GC runs |

### Strong reference

- A variable in the stack refers to an object in heap memory.
- As long as the reference exists, GC can't delete the object.

```java
Person pobj = new Person();
```

`pobj` has a strong reference to a `Person` object in the heap.

### Weak reference

- A reference to the object exists, but as soon as GC runs, the object is deleted from heap memory.
- After that, trying to access the object gives `null`.

```java
WeakReference<Person> weakPobj = new WeakReference<>(new Person());
Person p = weakPobj.get();   // the Person, or null if GC already deleted it
```


### Soft reference

- Like a weak reference, but the object is deleted only when there is a shortage of space in the heap.
- GC is allowed to delete it, but keeps it if there is sufficient space.

```java
SoftReference<Person> softPobj = new SoftReference<>(new Person());
```

### Changing a reference

A variable can be changed to refer to another object.

```java
Person obj1 = new Person();   // created new object
Person obj2 = new Person();   // created another object
obj1 = obj2;
```

```mermaid
flowchart LR
    O1["obj1"] -. old reference removed .-> A["Person object 1<br/>❌ deleted when GC runs"]
    O1 ==> B["Person object 2"]
    O2["obj2"] ==> B
    classDef blue fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    class O1,O2 blue
    classDef red fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    class A red
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d
    class B green
```

Now `obj1` refers to the object of `obj2`. The earlier object of `obj1` has no reference, so it is deleted when GC runs.

---

## 4. Heap structure

```mermaid
flowchart TB
    subgraph HEAP["HEAP"]
        Y["Young Generation"]
        O["Old Generation"]
        Y --> E["Eden"]
        Y --> S0["S0"]
        Y --> S1["S1"]
    end
    subgraph NON["NON HEAP"]
        M["Metaspace"]
    end
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d
    class Y,E green
    classDef blue fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    class S0,S1 blue
    classDef amber fill:#fef3c7,stroke:#d97706,color:#78350f
    class O amber
    classDef violet fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    class M violet
```

- Heap memory is divided into two parts: **Young Generation** and **Old Generation**.
- Young Generation is divided into 3 parts: **Eden**, **S0** (S zero) and **S1**.
- S0 and S1 are known as **survivor spaces**.
- There is one more part, known as **Non Heap (Metaspace)**.



---

## 5. Life of an object in the heap

```mermaid
flowchart TB
    N(["New object"]) --> E["Eden"]
    E -->|survives GC| S["Survivor space<br/>Each GC: age + 1 and<br/>moves between S0 and S1"]
    S -->|age reaches threshold| O["Old Generation"]
    E -->|no reference| D["🗑️ Deleted"]
    S -->|no reference| D
    O -->|no reference| D
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d
    class N,E green
    classDef blue fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    class S blue
    classDef amber fill:#fef3c7,stroke:#d97706,color:#78350f
    class O amber
    classDef red fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    class D red
```

### Mark and Sweep

1. **Mark:** GC finds which objects are still in use.
2. **Sweep:**
	- Removes the unreferenced objects from memory.
	- Moves the surviving objects into a survivor space (S0 or S1) and adds **age** to them.



### Step 1: create 5 objects

Every new object goes to Eden first.

```mermaid
flowchart LR
    subgraph Y["Young Generation"]
        E["<b>Eden</b><br/>O1, O2, O3, O4, O5"] ~~~ S0["<b>S0</b><br/>empty"] ~~~ S1["<b>S1</b><br/>empty"]
    end
    S1 ~~~ O["<b>Old Generation</b><br/>empty"]
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d
    class E green
    classDef blue fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    class S0,S1 blue
    classDef amber fill:#fef3c7,stroke:#d97706,color:#78350f
    class O amber
```

### Step 2: first GC

There is no reference to **O2** and **O5**.
- O2 and O5 are deleted.
- O1, O3 and O4 survive. They move to S0 with age 1.

```mermaid
flowchart LR
    subgraph Y["Young Generation"]
        E["<b>Eden</b><br/>empty"] ~~~ S0["<b>S0</b><br/>O1 (age 1)<br/>O3 (age 1)<br/>O4 (age 1)"] ~~~ S1["<b>S1</b><br/>empty"]
    end
    S1 ~~~ O["<b>Old Generation</b><br/>empty"]
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d
    class E green
    classDef blue fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    class S0,S1 blue
    classDef amber fill:#fef3c7,stroke:#d97706,color:#78350f
    class O amber
```

> [!note] Minor GC
> This process is called **minor GC**. It happens often and is very fast.

### Step 3: create O6 and O7

```mermaid
flowchart LR
    subgraph Y["Young Generation"]
        E["<b>Eden</b><br/>O6, O7"] ~~~ S0["<b>S0</b><br/>O1 (age 1)<br/>O3 (age 1)<br/>O4 (age 1)"] ~~~ S1["<b>S1</b><br/>empty"]
    end
    S1 ~~~ O["<b>Old Generation</b><br/>empty"]
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d
    class E green
    classDef blue fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    class S0,S1 blue
    classDef amber fill:#fef3c7,stroke:#d97706,color:#78350f
    class O amber
```

### Step 4: second GC

There is no reference to **O4** and **O7**.
- O4 and O7 are deleted.
- O1, O3 and O6 survive. They move to S1 with their ages.

```mermaid
flowchart LR
    subgraph Y["Young Generation"]
        E["<b>Eden</b><br/>empty"] ~~~ S0["<b>S0</b><br/>empty"] ~~~ S1["<b>S1</b><br/>O1 (age 2)<br/>O3 (age 2)<br/>O6 (age 1)"]
    end
    S1 ~~~ O["<b>Old Generation</b><br/>empty"]
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d
    class E green
    classDef blue fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    class S0,S1 blue
    classDef amber fill:#fef3c7,stroke:#d97706,color:#78350f
    class O amber
```



> [!tip] Remember
> After each minor GC, Eden and **one** survivor space are free. Data goes into S0 and S1 alternately.

### Step 5: create O8 and O9

```mermaid
flowchart LR
    subgraph Y["Young Generation"]
        E["<b>Eden</b><br/>O8, O9"] ~~~ S0["<b>S0</b><br/>empty"] ~~~ S1["<b>S1</b><br/>O1 (age 2)<br/>O3 (age 2)<br/>O6 (age 1)"]
    end
    S1 ~~~ O["<b>Old Generation</b><br/>empty"]
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d
    class E green
    classDef blue fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    class S0,S1 blue
    classDef amber fill:#fef3c7,stroke:#d97706,color:#78350f
    class O amber
```

### Step 6: third GC, with promotion

- Suppose the **threshold age is 3**. Objects that reach age 3 need to be promoted.
- **Promotion** means moving an object to the Old Generation.

There is no reference to **O3** and **O8**.
- O3 and O8 are deleted.
- O6 and O9 move to S0.
- O1 reaches age 3, so it is promoted to the Old Generation.

```mermaid
flowchart LR
    subgraph Y["Young Generation"]
        E["<b>Eden</b><br/>empty"] ~~~ S0["<b>S0</b><br/>O9 (age 1)<br/>O6 (age 2)"] ~~~ S1["<b>S1</b><br/>empty"]
    end
    S1 ~~~ O["<b>Old Generation</b><br/>O1"]
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d
    class E green
    classDef blue fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    class S0,S1 blue
    classDef amber fill:#fef3c7,stroke:#d97706,color:#78350f
    class O amber
```

### Minor GC vs Major GC

| | Minor GC | Major GC |
|---|---|---|
| **Where** | Young Generation | Old Generation |
| **How often** | Often | Less often |
| **Speed** | Very fast | Slower |
| **Objects** | New objects | Long-lived objects |

==

---

## 6. Metaspace

**It contains**
- Class metadata: information about the class, from which objects can be created.
- Constants (the constant pool of each class).

| | PermGen | Metaspace |
|---|---|---|
| **Java version** | Up to Java 7 | From Java 8 |
| **Size** | Fixed maximum, not expandable | Expandable |
| **Location** | Managed by the JVM next to the heap | Outside the heap, in native memory (the computer's own memory) |
| **When full** | `OutOfMemoryError` | Grows. Error only if a limit or the computer's memory is reached |


---

## 7. Garbage Collector algorithms

### Mark and Sweep

Already covered in [[#Mark and Sweep]].

### Mark and Sweep with compaction

After GC runs, the remaining objects are put in one continuous memory block. This leaves another continuous block free for new objects.

```mermaid
flowchart TB
    subgraph A["1. Before: ❌ = to be deleted"]
        direction LR
        A1["❌"] ~~~ A2["Obj"] ~~~ A3["❌"] ~~~ A4["Obj"] ~~~ A5["❌"] ~~~ A6["Obj"]
    end
    subgraph B["2. Objects deleted: gaps are left"]
        direction LR
        B1["free"] ~~~ B2["Obj"] ~~~ B3["free"] ~~~ B4["Obj"] ~~~ B5["free"] ~~~ B6["Obj"]
    end
    subgraph D["3. Compacted: survivors are together"]
        direction LR
        D1["Obj"] ~~~ D2["Obj"] ~~~ D3["Obj"] ~~~ D4["free"] ~~~ D5["free"] ~~~ D6["free"]
    end
    A --> B --> D
    classDef red fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    class A1,A3,A5 red
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d
    class A2,A4,A6,B2,B4,B6,D1,D2,D3 green
    classDef blue fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    class B1,B3,B5,D4,D5,D6 blue
```

---

## 8. Versions of GC

> [!note] Why GC is expensive
> When GC work starts, application threads pause.

| GC | How it works | App threads | Compaction |
|---|---|---|---|
| **1. Serial** | Only one GC thread, for both minor and major GC | Paused for longer, because one thread is slower | ✅ |
| **2. Parallel** | Many GC threads, based on the CPU configuration | Paused for less time, because GC is faster | ✅ |
| **3. CMS** (Concurrent Mark and Sweep) | Tries to run together with application threads. No guarantee | Short pauses | ❌ |
| **4. G1** (Garbage First) | Better version of CMS. Tries not to pause application threads | Short pauses | ✅ |

```mermaid
flowchart LR
    A["<b>Java 8</b><br/>Parallel GC<br/>is default"] --> B["<b>Java 9</b><br/>G1 is default<br/>CMS deprecated"] --> C["<b>Java 14</b><br/>CMS removed"]
    classDef amber fill:#fef3c7,stroke:#d97706,color:#78350f
    class A amber
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d
    class B green
    classDef red fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    class C red
```

- **Throughput** = how much work the application gets done.
- **Latency** = how long the application has to wait (pause).
- With G1, pause time is small, so latency is lower.


---


