**Definition:** SOLID is 5 rules that make classes easy to change, test and extend.

|Letter|Rule|One line|Sign it is broken|Usual fix|
|---|---|---|---|---|
|**S**|[[Single Responsibility Principle (SRP)]]|One reason to change|Class name needs "and"|Split the class|
|**O**|[[Open Closed Principle (OCP)]]|Add new code, don't edit old code|`if-else` or `switch` on type|Strategy, Factory|
|**L**|[[Liskov Substitution Principle (LSP)]]|Child must work in place of parent|`UnsupportedOperationException` in a child|Smaller interfaces, composition|
|**I**|[[Interface Segregation Principle (ISP)]]|Small interfaces|Empty methods|Split the interface|
|**D**|[[Dependency Inversion Principle (DIP)]]|Depend on abstractions|`new MySqlRepo()` inside a service|Pass an interface in the constructor|

## **All 5 in One Example**

A checkout that supports many payment types and saves orders.

```java
import java.util.*;

// I: small interfaces. Not every payment type can refund.
interface PaymentMethod { String pay(long amount); }
interface Refundable { String refund(long amount); }

// O: a new payment type is a new class
// L: every PaymentMethod really can pay
class UpiPayment implements PaymentMethod, Refundable {
    public String pay(long amount) { return "UPI paid " + amount; }
    public String refund(long amount) { return "UPI refunded " + amount; }
}

class GiftCardPayment implements PaymentMethod {
    public String pay(long amount) { return "Gift card paid " + amount; }
}

interface OrderRepository { void save(String orderId); }

class InMemoryOrderRepository implements OrderRepository {
    final List<String> saved = new ArrayList<>();
    public void save(String orderId) { saved.add(orderId); }
}

// S: only runs the checkout steps
// D: depends on interfaces, not on UPI or MySQL
class CheckoutService {
    private final OrderRepository repository;
    CheckoutService(OrderRepository repository) { this.repository = repository; }

    void checkout(String orderId, long amount, PaymentMethod method) {
        System.out.println(method.pay(amount));
        repository.save(orderId);
    }
}

public class Main {
    public static void main(String[] args) {
        InMemoryOrderRepository repo = new InMemoryOrderRepository();
        CheckoutService service = new CheckoutService(repo);
        service.checkout("O1", 500, new UpiPayment());
        service.checkout("O2", 200, new GiftCardPayment());
        System.out.println("Saved: " + repo.saved);
    }
}
```

**Output**

```text
UPI paid 500
Gift card paid 200
Saved: [O1, O2]
```

## **Interview Questions**

- **OCP vs DIP?** OCP is the goal (extend without editing). DIP is a common way to reach it (depend on an interface).
- **DIP vs DI vs IoC?**
	- **DIP:** a design rule: depend on abstractions.
	- **DI (Dependency Injection):** a technique: pass the needed object from outside.
	- **IoC (Inversion of Control):** the wider idea: a framework controls the flow or creates the objects. The Spring container does this.
- **Can SOLID be overused?** Yes. Too many tiny classes make code hard to follow. See [[DRY, KISS, YAGNI & Law of Demeter]].

**Remember:** If you find yourself editing old code for every new type, check O and D first.
