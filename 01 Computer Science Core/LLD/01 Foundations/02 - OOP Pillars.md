**Definition:** Object-Oriented Programming (OOP) groups data and the methods that use that data into objects.

## **Class vs Object**

- **Class:** the blueprint.
- **Object:** a real thing made from the blueprint, with its own data.

## **The 4 Pillars**

|Pillar|Simple meaning|Java tool|
|---|---|---|
|**Encapsulation**|Protect data. Change it only through methods that check rules.|`private` fields + methods|
|**Abstraction**|Show what it does. Hide how it does it.|`interface`, `abstract class`|
|**Inheritance**|A child class gets the parent's behaviour.|`extends`|
|**Polymorphism**|Same call, different behaviour.|overriding, overloading|

### **Encapsulation: common mistake**

Private fields with a public setter for everything is **not** good encapsulation. Anyone can still put the object in a wrong state.

```java
// Weak: rule can be skipped
account.setBalance(-500);

// Strong: the object protects its own rule
account.withdraw(500);
```

This idea is called **Tell, Don't Ask**: tell the object what to do; don't take its data out and decide outside.

### **Two types of polymorphism**

|Compile-time|Runtime|
|---|---|
|Method **overloading**|Method **overriding**|
|Same name, different parameters|Same method, child class gives new body|
|Chosen by the compiler|Chosen by the real object type while running|

## **Implementation**

```java
import java.util.List;

// Abstraction
interface Shape {
    double area();
}

// Polymorphism: each class gives its own area()
class Circle implements Shape {
    private final double radius;
    Circle(double radius) { this.radius = radius; }
    public double area() { return Math.PI * radius * radius; }
}

class Rectangle implements Shape {
    private final double width, height;
    Rectangle(double width, double height) { this.width = width; this.height = height; }
    public double area() { return width * height; }
}

// Encapsulation: balance can never become wrong
class BankAccount {
    private long balance;

    void deposit(long amount) {
        if (amount <= 0) throw new IllegalArgumentException("Amount must be positive");
        balance += amount;
    }

    void withdraw(long amount) {
        if (amount <= 0) throw new IllegalArgumentException("Amount must be positive");
        if (amount > balance) throw new IllegalStateException("Not enough balance");
        balance -= amount;
    }

    long getBalance() { return balance; }
}

public class Main {
    public static void main(String[] args) {
        for (Shape s : List.of(new Circle(1), new Rectangle(2, 3))) {
            System.out.printf("%s area = %.2f%n", s.getClass().getSimpleName(), s.area());
        }

        BankAccount acc = new BankAccount();
        acc.deposit(1000);
        try {
            acc.withdraw(5000);
        } catch (IllegalStateException e) {
            System.out.println(e.getMessage() + ", balance = " + acc.getBalance());
        }
    }
}
```

**Output**

```text
Circle area = 3.14
Rectangle area = 6.00
Not enough balance, balance = 1000
```

## **Interview Questions**

- **Abstraction vs encapsulation?** Abstraction hides *complexity* (what vs how). Encapsulation protects *data* (who can change it).
- **Can we override a `static` or `private` method?** No. A static method with the same name in the child is *hiding*, not overriding. A private method is not visible to the child.
- **Can we override a `final` method?** No.

**Remember:** Encapsulation protects, abstraction hides, inheritance shares, polymorphism switches behaviour.
