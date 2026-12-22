**Definition:** A class should have only one reason to change.

- A class should have one responsibility.
    
- One responsibility != One function
    

## **Violation of SRP**

```java
class User {
    String name;
    String email;
    String password;

    boolean hasPassword() { }

    User saveToDatabase() { }

    void sendWelcomeEmail() { }

    void log(String message) { }
}
```

**Problem:** `User` handles multiple responsibilities:

- User data management
    
- Database operations
    
- Email services
    
- Logging
    

## **Drawbacks of Not Following SRP**

1. **Tight Coupling:** Changes in one responsibility may affect others.
    
2. **Increased Testing:** Changes may require testing unrelated functionalities.
    
3. **Merge Conflicts:** Multiple developers modifying the same class can cause conflicts.
    
4. **Reduced Reusability:** Difficult to reuse individual functionalities independently.
    

## **Achieving SRP**

Separate responsibilities into different classes.

**User.java** — User data management

```java
class User {
    private String name;
    private String email;
    private String password;

    // Getters and setters
}
```

**UserRepository.java** — Database operations

```java
class UserRepository {
    User save(User user) { }

    void delete(User user) { }

    User update(User user) { }

    User findById(Integer id) { }
}
```

**Logger.java** — Logging operations

```java
class Logger {
    void logToFile(String message) { }

    void logToConsole(String message) { }

    void clearLogs() { }
}
```

**EmailService.java** — Email operations

```java
class EmailService {
    void sendEmail(String email) { }

    boolean validateEmail(String email) { }
}
```



```mermaid
flowchart TD
    A["User.java<br/>User Data + Database + Email + Logging"]

    A --> B["User.java<br/>User Data"]
    A --> C["UserRepository.java<br/>Database Operations"]
    A --> D["EmailService.java<br/>Email Operations"]
    A --> E["Logger.java<br/>Logging Operations"]

    style A fill:#ffcccc,stroke:#cc6666,color:#000
    style B fill:#ccffcc,stroke:#66aa66,color:#000
    style C fill:#ccffcc,stroke:#66aa66,color:#000
    style D fill:#ccffcc,stroke:#66aa66,color:#000
    style E fill:#ccffcc,stroke:#66aa66,color:#000
```


