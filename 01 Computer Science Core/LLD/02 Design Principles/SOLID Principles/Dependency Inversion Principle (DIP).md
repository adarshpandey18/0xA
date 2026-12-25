**Definition:** High-level modules should not depend on low-level modules. Both should depend on abstractions (interfaces).

- High-level modules: Business logic (Service).
    
- Low-level modules: Implementation details (SQL Repository, MongoDB Repository).
    
- Abstractions: Interfaces.
    

## **Violation of DIP**

The Service directly depends on `SqlRepository`.


```mermaid
flowchart TB
    W["Website"] -->|"API: /api/user/id"| C["UserController"]
    C --> S["UserService"]
    S --> R1["SQLRepository<br/>get(id)"]
    R1 --> DB1["SQL Database"]

    R2["MongoRepository<br/>find(id)"] --> DB2["MongoDB"]
```

**Problem:**

- `UserService` is tightly coupled to `SqlRepository`.
    
- Switching to MongoDB requires changing the repository dependency and potentially the method call (`get()` to `find()`).
    
- Business logic becomes dependent on database implementation details.
    

## **Achieving DIP**

Create a common interface (`IRepository`) that both the Service and repository implementations depend on.


```mermaid
flowchart TB
    S["UserService<br/>IRepository repo<br/>repo.get(id)"]
    I["IRepository<br/>get(id)"]

    S --> I

    R1["SQLRepository<br/>get(id)"]
    R2["MongoRepository<br/>get(id)"]

    R1 -.-> I
    R2 -.-> I

    R1 --> DB1["SQL Database"]
    R2 --> DB2["MongoDB"]
```
## **Implementation**

**IRepository.java** — Abstraction

```java
interface IRepository {
    User get(Integer id);
}
```

**SqlRepository.java**

```java
class SqlRepository implements IRepository {

    @Override
    public User get(Integer id) {
        // Fetch user from SQL database
        return null;
    }
}
```

**MongoRepository.java**

```java
class MongoRepository implements IRepository {

    @Override
    public User get(Integer id) {
        // Fetch user from MongoDB
        return null;
    }
}
```

**UserService.java** — High-level module

```java
class UserService {

    private final IRepository repository;

    public UserService(IRepository repository) {
        this.repository = repository;
    }

    public User getUser(Integer id) {
        return repository.get(id);
    }
}
```

**UserController.java**

```java
class UserController {

    private final UserService service;

    public UserController(UserService service) {
        this.service = service;
    }

    public User getUser(Integer id) {
        return service.getUser(id);
    }
}
```

**Main.java** — Dependency Injection

```java
public class Main {
    public static void main(String[] args) {

        IRepository repository = new MongoRepository();

        UserService service = new UserService(repository);

        UserController controller = new UserController(service);

        controller.getUser(1);
    }
}
```

---

## **Interview Add-on**

- **What is "inverted"?** Before: Service → SQL class. After: SQL class → interface ← Service. The low-level class now depends on the abstraction.
- **DIP vs DI:** DIP is the rule. Dependency Injection is the technique of passing the object in (as `Main` does above). In Spring, the container does this for you.
- **Big benefit:** test `UserService` with a fake repository, without a database. See [[07 - Designing for Tests]].
- **Do I need an interface for every class?** No. Use one where the implementation may change, or at the edge of the system (database, vendor, time).

**Remember:** Business code should not know which database it uses. Summary: [[SOLID Summary]]
