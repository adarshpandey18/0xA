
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

```
interface Notification {
    void send();
}
```

**2. Concrete Implementations**

```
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

```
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

```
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