Cover the answer, say yours aloud, then check.

## **OOP**

1. **Abstraction vs encapsulation?** Abstraction hides how it works. Encapsulation protects the data.
2. **Overloading vs overriding?** Same name with different parameters (compile time) vs child changes the parent's method (runtime).
3. **Interface vs abstract class?** Contract vs contract + shared code and state. [[03 - Interface vs Abstract Class]]
4. **Why composition over inheritance?** Less coupling, can change at runtime, no class explosion. [[07 - Composition over Inheritance]]
5. **Aggregation vs composition?** Part can live alone vs part is owned. [[04 - Class Relationships]]
6. **Is Java pass-by-reference?** No, always pass-by-value. For objects, the reference is copied.
7. **Why override `hashCode` with `equals`?** Equal objects must have the same hash, or `HashMap` cannot find them.
8. **How to make a class immutable?** `final` class, `private final` fields, no setters, copy changeable inputs and outputs.

## **SOLID**

9. **SRP: does it mean one method per class?** No. One reason to change.
10. **Give an OCP example.** New payment type = new class, no edit in checkout.
11. **Classic LSP break?** `Square extends Rectangle`: setting the width also changes the height, so code that expects a rectangle breaks.
12. **ISP vs SRP?** SRP is about the job of a class. ISP is about what a client is forced to depend on.
13. **DIP vs DI?** Rule vs technique. [[SOLID Summary]]

## **Patterns**

14. **Strategy vs State?** Caller chooses the way vs object moves through stages.
15. **Factory vs Abstract Factory?** One product vs a matching family.
16. **Decorator vs Proxy?** Adds features vs controls access.
17. **Adapter vs Facade?** Changes an interface vs makes many classes simple.
18. **Why `volatile` in double-checked locking?** So no thread sees a half-built object.
19. **Problems with Singleton?** Global state, hidden dependency, hard tests.
20. **Pattern for undo?** Command, or Memento for full snapshots.
21. **Which pattern does `@Transactional` use?** Proxy. A call inside the same class skips it.
22. **When not to use a pattern?** When simple code does the job and no change is expected.

## **Concurrency**

23. **Is `volatile int i; i++` safe?** No. `volatile` gives visibility, not atomicity.
24. **How to stop double booking?** One server: lock per show + check and set together. Many servers: unique constraint or row lock.
25. **Optimistic vs pessimistic lock?** Version check at save vs lock before reading. Rare conflicts vs common conflicts.
26. **How to avoid deadlock?** Same lock order, `tryLock` with a timeout, fewer locks.
27. **Why `while` around `wait()`?** Thread may wake without the condition being true.
28. **`HashMap` in many threads?** Unsafe: lost updates and broken structure. Use `ConcurrentHashMap`.
29. **When does a thread pool add threads above the core size?** Only when the queue is full.

## **Real-World Design**

30. **Where do business rules go?** Domain and service, not in the controller or SQL.
31. **Why DTOs?** To hide inner fields and keep the API stable.
32. **What is idempotency?** Doing the same request many times has the same effect as once.
33. **When is retry dangerous?** When the action is not idempotent, such as payment.
34. **What is N+1?** One query for the list + one more for each row.
35. **How do you handle an outside API that is often down?** Timeout, limited retry, circuit breaker, fallback, queue.
36. **What makes code testable?** Dependencies come from outside; time and random values too.

## **Open Questions: Prepare Your Own Answers**

- [ ] Tell me about a design you made. What did you choose not to do?
- [ ] Which pattern did you use at work, and what problem did it solve?
- [ ] Tell me about a design mistake and how you fixed it.
- [ ] How would you review a teammate's design?

**Tip:** Use this order: problem → options → choice → result.
