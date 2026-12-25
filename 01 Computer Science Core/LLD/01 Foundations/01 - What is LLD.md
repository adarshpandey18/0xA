**Definition:** Low-Level Design (LLD) is the plan of the code inside one system: classes, interfaces, methods, and how they work together.

## **HLD vs LLD**

|HLD (High-Level Design)|LLD (Low-Level Design)|
|---|---|
|Whole system view|Inside one service or module|
|Services, databases, queues, caches|Classes, interfaces, methods, patterns|
|"Which parts do we need?"|"How do we write this part?"|
|Output: architecture diagram|Output: class diagram + code|

```mermaid
flowchart LR
    R["Requirements"] --> H["HLD<br/>services, DB, queue"]
    H --> L["LLD<br/>classes, interfaces, tables"]
    L --> C["Code + tests"]
```

## **Goals of Good LLD**

- **Easy to change:** a new feature touches few classes.
- **Easy to read:** names tell what the code does.
- **Easy to test:** each class can be tested alone.
- **Reusable:** parts can be used in other places.
- **Correct under load:** safe when many threads use it.

## **What You Must Know**

1. OOP and class relationships → [[02 - OOP Pillars]], [[04 - Class Relationships]]
2. Design principles → [[Single Responsibility Principle (SRP)]] and the rest of SOLID
3. Design patterns → [[Strategy Design Pattern]] and others
4. Concurrency → [[01 - Thread Safety Basics]]
5. Solving a problem in limited time → [[01 - How to Solve an LLD Interview]]

## **Interview Questions**

- **Is LLD only design patterns?** No. Patterns are tools. The main work is finding the right classes and giving each a clear job.
- **Does LLD include the database?** Often yes. Table design follows from your classes. See [[03 - From Classes to Database Tables]].

**Remember:** HLD says *what parts exist*. LLD says *how each part is built in code*.
