
**Definition:** Factory Design Pattern is a creational design pattern that provides an interface for creating objects without exposing the object creation logic to the client.

## **Problem Without Factory Pattern**

- Client directly creates objects using `new`.
    
- Object creation logic is scattered across the application.
    
- Adding new types requires modifying client code.
    
- Creates tight coupling between client and concrete classes.
    

## **Achieving Factory Pattern**

Move object creation logic into a separate Factory class.

### **Example: Notification Factory**

Suppose we support Email, SMS and Push notifications.

```mermaid
classDiagram
    class Notification {
        <<interface>>
        +send() void
    }

    class EmailNotification {
        +send() void
    }

    class SMSNotification {
        +send() void
    }

    class PushNotification {
        +send() void
    }

    class NotificationFactory {
        +createNotification(String type) Notification
    }

    class Main {
        +main(String[] args) void
    }

    Notification <|.. EmailNotification
    Notification <|.. SMSNotification
    Notification <|.. PushNotification

    NotificationFactory ..> Notification : creates
    Main --> NotificationFactory : uses
    Main --> Notification : uses
```

## **Implementation**

**1. Notification.java**

```java
interface Notification {
    void send();
}
```

**2. Concrete Implementations**

```java
class EmailNotification implements Notification {
    public void send() {
        System.out.println("Sending Email");
    }
}

class SMSNotification implements Notification {
    public void send() {
        System.out.println("Sending SMS");
    }
}

class PushNotification implements Notification {
    public void send() {
        System.out.println("Sending Push Notification");
    }
}
```

**3. NotificationFactory.java**

```java
class NotificationFactory {

    public static Notification createNotification(String type) {

        if (type.equalsIgnoreCase("email")) {
            return new EmailNotification();
        } 
        else if (type.equalsIgnoreCase("sms")) {
            return new SMSNotification();
        } 
        else if (type.equalsIgnoreCase("push")) {
            return new PushNotification();
        }

        throw new IllegalArgumentException("Invalid notification type");
    }
}
```

**4. Main.java**

```java
public class Main {
    public static void main(String[] args) {

        Notification notification =
            NotificationFactory.createNotification("email");

        notification.send();
    }
}
```

## **How It Works**

1. Client requests an object from `NotificationFactory`.
    
2. Factory decides which concrete object to create.
    
3. Factory returns the object through the `Notification` interface.
    
4. Client calls `send()` without knowing the concrete implementation.
    

## **Advantages**

- Centralizes object creation logic.
    
- Reduces coupling between client and concrete classes.
    
- Makes object creation easier to manage.
    
- Hides concrete implementation details from the client.
    

## **Real-World Examples**

- Payment Gateway Factory (Razorpay, Stripe, PayPal).
    
- Database Connection Factory (MySQL, PostgreSQL).
    
- Notification Factory (Email, SMS, Push).
    

**Remember:** Factory Pattern separates object creation from object usage. It is a creational design pattern.

---

## **Important: This Is a "Simple Factory"**

The code above is a **Simple Factory**. It is very useful, but it is **not** one of the 23 GoF patterns. Interviewers often ask this.

|Type|Who decides|Makes|Note|
|---|---|---|---|
|**Simple Factory**|One `if`/`switch` method|One product|This note|
|**Factory Method**|Child class|One product|[[Factory Method Design Pattern]]|
|**Abstract Factory**|Factory object|Family of products|[[Abstract Factory Design Pattern]]|

## **Problem: Each New Type Edits the Factory**

This breaks [[Open Closed Principle (OCP)]]. Use a **registry** (a map of type → maker) and an enum in place of `String`.

```java
import java.util.*;
import java.util.function.Supplier;

enum NotificationType { EMAIL, SMS, PUSH }

interface Notification { void send(); }
class EmailNotification implements Notification { public void send() { System.out.println("Sending Email"); } }
class SmsNotification implements Notification { public void send() { System.out.println("Sending SMS"); } }

class NotificationFactory {
    private final Map<NotificationType, Supplier<Notification>> makers = new EnumMap<>(NotificationType.class);

    void register(NotificationType type, Supplier<Notification> maker) { makers.put(type, maker); }

    Notification create(NotificationType type) {
        Supplier<Notification> maker = makers.get(type);
        if (maker == null) throw new IllegalArgumentException("Not supported: " + type);
        return maker.get();
    }
}

public class Main {
    public static void main(String[] args) {
        NotificationFactory factory = new NotificationFactory();
        factory.register(NotificationType.EMAIL, EmailNotification::new);
        factory.register(NotificationType.SMS, SmsNotification::new);

        factory.create(NotificationType.SMS).send();
        try { factory.create(NotificationType.PUSH); }
        catch (IllegalArgumentException e) { System.out.println(e.getMessage()); }
    }
}
```

**Output**

```text
Sending SMS
Not supported: PUSH
```

In Spring Boot, the container can fill this map for you. See [[06 - Design Patterns in Spring Boot]].
