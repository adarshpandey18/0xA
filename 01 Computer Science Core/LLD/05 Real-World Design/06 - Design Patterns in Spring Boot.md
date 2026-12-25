**Definition:** Spring Boot already uses many patterns. Knowing them helps you explain your real project in interviews.

|Pattern|Where in Spring|
|---|---|
|[[Singleton Design Pattern]]|Default bean scope (one per container)|
|[[Factory Design Pattern]]|`BeanFactory`, `@Bean` methods|
|[[Proxy Design Pattern]]|`@Transactional`, `@Cacheable`, `@Async`|
|[[Template Method Design Pattern]]|`OncePerRequestFilter`: you write `doFilterInternal()`|
|[[Facade Design Pattern]]|`JdbcTemplate`|
|[[Strategy Design Pattern]]|`PasswordEncoder`; injecting `Map<String, YourInterface>`|
|[[Observer Design Pattern]]|`ApplicationEventPublisher`, `@EventListener`|
|[[Chain of Responsibility Design Pattern]]|Security filter chain|
|[[Adapter Design Pattern]]|`HandlerAdapter` in Spring MVC|
|[[Builder Design Pattern]]|`ResponseEntity.ok().header(...).body(...)`|
|Repository|`JpaRepository`|
|Dependency Injection|Constructor injection|

## **Useful Tips**

- Prefer **constructor injection**: fields can be `final`, and tests need no Spring.
- Beans are shared by many threads. **Don't keep request data in bean fields.**
- `@TransactionalEventListener` runs after commit by default. Use it for emails, so no email goes out if the save fails.

## **Real Example: Pick a Class by Type, No `if-else`**

```java
interface CarrierClient {
    CarrierType type();
    Label createLabel(Shipment shipment);
}

@Component
class CarrierRegistry {
    private final Map<CarrierType, CarrierClient> clients;

    CarrierRegistry(List<CarrierClient> all) { // Spring gives every implementation
        this.clients = all.stream().collect(Collectors.toMap(CarrierClient::type, c -> c));
    }

    CarrierClient get(CarrierType type) {
        CarrierClient client = clients.get(type);
        if (client == null) throw new IllegalArgumentException("Unsupported carrier: " + type);
        return client;
    }
}
```

A new carrier = one new `@Component` class. Nothing else changes (OCP).

**Remember:** In an interview, say the pattern **and** where you used it.
