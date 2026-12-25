**Definition:** Architecture inside a service decides **where each kind of code lives** and **which way dependencies point**.

## **1. Layered (most common in Spring Boot)**

```mermaid
flowchart TD
    C["Controller<br/>HTTP in and out"] --> S["Service<br/>business steps"]
    S --> R["Repository<br/>data access"]
    R --> D[("Database")]
```

|Layer|Does|Must not do|
|---|---|---|
|Controller|Read the request, check format, return a response|Business rules, SQL|
|Service|Business steps, transactions|Know about HTTP|
|Domain|Rules of the business objects|Know about database or HTTP|
|Repository|Save and load|Business rules|

## **2. Hexagonal (Ports and Adapters)**

Business code sits in the centre. It owns **interfaces (ports)**. Outside tools plug in as **adapters**.

```mermaid
flowchart LR
    W["REST adapter"] --> IP(["Input port"])
    K["Kafka adapter"] --> IP
    IP --> D["Domain + use cases"]
    D --> OP1(["OrderRepository port"])
    D --> OP2(["PaymentGateway port"])
    DB["JPA adapter"] -. implements .-> OP1
    PG["Vendor adapter"] -. implements .-> OP2
```

## **3. Clean Architecture**

Same core idea as hexagonal: **dependencies point inward**. Business rules do not know about the framework or database. This is [[Dependency Inversion Principle (DIP)]] for a whole service.

## **Which One?**

- Simple create/read/update/delete app → **Layered**.
- Many rules or many outside systems → **Hexagonal / Clean**.
- Cost of hexagonal: more classes and more mapping code.

## **Package by Feature**

```
com.shop
├── order
│   ├── OrderController.java
│   ├── OrderService.java
│   ├── Order.java
│   └── OrderRepository.java
├── payment
└── shipping
```

- Related code stays together. This gives high cohesion.
- The other way, `controllers/`, `services/`, `repositories/`, is fine for small apps.

**Remember:** Business rules in the centre. Database, HTTP and vendors at the edge.
