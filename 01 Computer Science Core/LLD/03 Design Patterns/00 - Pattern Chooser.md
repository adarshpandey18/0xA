**Definition:** A design pattern is a known, reusable way to solve a common design problem. The 23 classic patterns come from the 1994 "Gang of Four" (GoF) book.

|Group|Solves|Patterns|
|---|---|---|
|**Creational**|How objects are made|Singleton, Factory Method, Abstract Factory, Builder, Prototype|
|**Structural**|How objects are joined|Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy|
|**Behavioural**|How objects talk and share work|Strategy, Observer, State, Command, Template Method, Chain of Responsibility, Iterator, Mediator, Memento, Visitor, Interpreter|

## **Problem → Pattern**

|You see this|Use|
|---|---|
|Many ways to do one job; choose at runtime|[[Strategy Design Pattern]]|
|Behaviour changes with the object's stage|[[State Design Pattern]]|
|One change must inform many others|[[Observer Design Pattern]]|
|Need undo, queue or log of actions|[[Command Design Pattern]]|
|Request passes through many checks|[[Chain of Responsibility Design Pattern]]|
|Same steps, some steps differ|[[Template Method Design Pattern]]|
|Create an object from a type value|[[Factory Design Pattern]]|
|Create families of matching objects|[[Abstract Factory Design Pattern]]|
|Many optional fields|[[Builder Design Pattern]]|
|Only one object allowed|[[Singleton Design Pattern]]|
|Making a copy is cheaper than building new|[[Prototype Design Pattern]]|
|Outside library has a different interface|[[Adapter Design Pattern]]|
|Add features in any mix|[[Decorator Design Pattern]]|
|Control access: cache, security, lazy load|[[Proxy Design Pattern]]|
|One easy entry to a complex system|[[Facade Design Pattern]]|
|Tree: single item and group treated the same|[[Composite Design Pattern]]|
|Two things vary independently|[[Bridge Design Pattern]]|
|Millions of similar objects use too much memory|[[Flyweight Design Pattern]]|
|Many objects talk to each other in a mess|[[Mediator Design Pattern]]|
|Save and restore old state|[[Memento Design Pattern]]|
|New operations on a fixed set of classes|[[Visitor Design Pattern]]|
|Walk through a collection without showing its inside|[[Iterator Design Pattern]]|
|Read a small rule language|[[Interpreter Design Pattern]]|
|Avoid `null` checks|[[Null Object Design Pattern]]|

## **Easily Confused Pairs**

|Pair|Difference|
|---|---|
|Strategy vs State|Strategy: the *caller* picks the way. State: the *object* moves between stages by itself.|
|Strategy vs Template Method|Strategy uses composition. Template Method uses inheritance.|
|Decorator vs Proxy|Decorator *adds features*. Proxy *controls access*.|
|Adapter vs Facade|Adapter *changes* an interface to fit. Facade *simplifies* many classes.|
|Adapter vs Bridge|Adapter fixes things after they exist. Bridge is planned from the start.|
|Factory Method vs Abstract Factory|One product vs a family of products.|
|Observer vs Mediator|Observer: one-to-many news. Mediator: many-to-many through a centre.|
|Command vs Strategy|Command: *what* to do, saved as an object. Strategy: *how* to do it.|

## **Learn in This Order**

1. **Must know:** Strategy, Factory, Singleton, Builder, Observer, State, Decorator, Adapter
2. **Should know:** Facade, Proxy, Command, Chain of Responsibility, Template Method, Composite, Abstract Factory, Iterator
3. **Good to know:** Prototype, Bridge, Flyweight, Mediator, Memento, Visitor, Interpreter, Null Object

**Remember:** Find the problem first, then the pattern. Never start with "I will use pattern X".
