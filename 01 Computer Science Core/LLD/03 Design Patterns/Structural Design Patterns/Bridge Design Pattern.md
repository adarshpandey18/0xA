**Definition:** Bridge is a structural pattern that splits one big class into **two parts that can change separately**, joined by composition.

## **Problem**

Notifications have a **type** (Alert, Reminder) and a **channel** (Email, SMS). With inheritance you need `EmailAlert`, `SmsAlert`, `EmailReminder`, `SmsReminder`...

- Inheritance: types × channels classes (3 × 4 = 12)
- Bridge: types + channels classes (3 + 4 = 7)

```mermaid
classDiagram
    class Message {
        <<abstract>>
        #Channel channel
        +send(String text)* void
    }
    class Channel {
        <<interface>>
        +deliver(String text) void
    }
    Message o-- Channel : bridge
    Message <|-- Alert
    Message <|-- Reminder
    Channel <|.. EmailChannel
    Channel <|.. SmsChannel
```

## **Implementation**

```java
interface Channel { void deliver(String text); }
class EmailChannel implements Channel { public void deliver(String t) { System.out.println("Email: " + t); } }
class SmsChannel implements Channel { public void deliver(String t) { System.out.println("SMS: " + t); } }

abstract class Message {
    protected final Channel channel;
    Message(Channel channel) { this.channel = channel; }
    abstract void send(String text);
}

class Alert extends Message {
    Alert(Channel c) { super(c); }
    void send(String text) { channel.deliver("[URGENT] " + text); }
}

class Reminder extends Message {
    Reminder(Channel c) { super(c); }
    void send(String text) { channel.deliver("Reminder: " + text); }
}

public class Main {
    public static void main(String[] args) {
        new Alert(new SmsChannel()).send("Server down");
        new Reminder(new EmailChannel()).send("Meeting at 5");
        new Alert(new EmailChannel()).send("Disk full"); // any mix, no new class
    }
}
```

**Output**

```text
SMS: [URGENT] Server down
Email: Reminder: Meeting at 5
Email: [URGENT] Disk full
```

## **Bridge vs Strategy**

The code looks alike. **Strategy** swaps one algorithm. **Bridge** splits a design into two growing families.

## **Real-World Examples**

- JDBC: your code uses the `java.sql` interfaces; each database gives its own driver. Often described as a Bridge.

**Remember:** Two things growing separately → Bridge.
