**Definition:**

- **Coupling:** how much one class depends on another. **Keep it low.**
- **Cohesion:** how closely the things inside one class belong together. **Keep it high.**

|  |Good|Bad|
|---|---|---|
|Coupling|Low: talks through an interface|High: uses another class's inner details|
|Cohesion|High: one clear job|Low: `Utils` class that does everything|

## **Example**

```java
// High coupling: hard to test, hard to replace
class OrderService {
    private final MySqlOrderDao dao = new MySqlOrderDao("localhost", 3306);
}

// Low coupling: any implementation can be passed in
class OrderService {
    private final OrderRepository repository;
    OrderService(OrderRepository repository) { this.repository = repository; }
}
```

## **Signs of High Coupling**

- One small change needs edits in many files.
- You cannot test a class without a real database or network.
- Long chains like `order.getCustomer().getAddress().getCity()`.

## **Signs of Low Cohesion**

- Class names with `Manager`, `Helper` or `Util` that keep growing.
- Methods in one class use completely different fields.
- You need the word "and" to explain the class.

## **How to Fix**

- Lower coupling: interfaces, dependency injection, events ([[Observer Design Pattern]]).
- Raise cohesion: split by reason to change ([[Single Responsibility Principle (SRP)]]).

**Remember:** Low coupling + high cohesion is the goal. SOLID and design patterns are ways to reach it.
