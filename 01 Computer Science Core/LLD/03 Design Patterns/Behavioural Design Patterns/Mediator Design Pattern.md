**Definition:** Mediator is a behavioural pattern where objects **talk through a central object**, not directly to each other.

## **Problem**

5 users that each know the other 4 = 20 links. With a mediator, each knows only the centre = 5 links.

```mermaid
flowchart LR
    A["User A"] <--> R(("ChatRoom"))
    B["User B"] <--> R
    C["User C"] <--> R
```

## **Implementation**

```java
import java.util.*;

interface ChatMediator {
    void join(User user);
    void send(String message, User from);
}

class ChatRoom implements ChatMediator {
    private final List<User> users = new ArrayList<>();
    public void join(User user) { users.add(user); }
    public void send(String message, User from) {
        for (User u : users) if (u != from) u.receive(from.name() + ": " + message);
    }
}

class User {
    private final String name;
    private final ChatMediator room; // knows only the room
    User(String name, ChatMediator room) { this.name = name; this.room = room; room.join(this); }
    String name() { return name; }
    void send(String message) { room.send(message, this); }
    void receive(String message) { System.out.println(name + " got -> " + message); }
}

public class Main {
    public static void main(String[] args) {
        ChatRoom room = new ChatRoom();
        User a = new User("Asha", room);
        new User("Ravi", room);
        new User("Meera", room);
        a.send("Hello");
    }
}
```

**Output**

```text
Ravi got -> Asha: Hello
Meera got -> Asha: Hello
```

## **Watch Out**

- The mediator can grow into a "god class".

## **Real-World Examples**

- Air traffic control tower
- Spring `DispatcherServlet`: sits between requests, controllers and views. It is often called a Front Controller, a close idea.

**Remember:** Many-to-many links → put one object in the centre.
