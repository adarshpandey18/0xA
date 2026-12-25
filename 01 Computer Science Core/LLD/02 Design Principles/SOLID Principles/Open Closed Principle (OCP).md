**Definition:** Software entities (classes, modules, functions, etc.) should be **open for extension but closed for modification**.

- **Open for Extension:** We should be able to add new features or behaviours.
    
- **Closed for Modification:** Adding new features should not require modifying existing, working code.
    

## **Violation of OCP**

```java
class PaymentProcessor {

    void processPayment(String paymentType) {
        if (paymentType.equals("paypal")) {
            // Pay using PayPal
        } else if (paymentType.equals("stripe")) {
            // Pay using Stripe
        } else {
            throw new IllegalArgumentException("Invalid payment type");
        }
    }
}
```

**Problem:** Adding a new payment method requires modifying the existing class and adding another condition.

## **Achieving OCP**

Use **interfaces and polymorphism** to add new behaviours without modifying existing payment logic.

```mermaid
classDiagram
    class PaymentMethod {
        <<interface>>
        +pay() void
    }

    class PayPalPayment {
        +pay() void
    }

    class StripePayment {
        +pay() void
    }

    class GooglePayPayment {
        +pay() void
    }

    class Payment {
        -PaymentMethod paymentMethod
        +pay() void
    }

    PaymentMethod <|.. PayPalPayment
    PaymentMethod <|.. StripePayment
    PaymentMethod <|.. GooglePayPayment
    Payment --> PaymentMethod
```

### **Implementation**

**PaymentMethod.java**

```java
interface PaymentMethod {
    void pay();
}
```

**PayPalPayment.java**

```java
class PayPalPayment implements PaymentMethod {
    public void pay() {
        System.out.println("Paying through PayPal");
    }
}
```

**StripePayment.java**

```java
class StripePayment implements PaymentMethod {
    public void pay() {
        System.out.println("Paying through Stripe");
    }
}
```

**GooglePayPayment.java**

```java
class GooglePayPayment implements PaymentMethod {
    public void pay() {
        System.out.println("Paying through Google Pay");
    }
}
```

**Payment.java**

```java
class Payment {
    private final PaymentMethod paymentMethod;

    public Payment(PaymentMethod paymentMethod) {
        this.paymentMethod = paymentMethod;
    }

    public void pay() {
        paymentMethod.pay();
    }
}
```

**Main.java**

```java
public class Main {
    public static void main(String[] args) {
        Payment payment = new Payment(new GooglePayPayment());
        payment.pay();
    }
}
```

---

## **Interview Add-on**

- **Who picks the right class then?** A factory, a `Map<Type, PaymentMethod>`, or Spring injection. See [[06 - Design Patterns in Spring Boot]].
- **Is every `if` bad?** No. The problem is an `if-else` on **type** that grows with each new feature.
- **Does old code never change?** Bug fixes still change it. OCP is about adding new behaviour.
- **Patterns that help:** [[Strategy Design Pattern]], [[Decorator Design Pattern]], [[Factory Method Design Pattern]].

**Remember:** New feature = new class, not a new `else if`. Next: [[Liskov Substitution Principle (LSP)]]
