**Definition:** Builder is a creational design pattern that allows us to construct complex objects step by step, separating object construction from its representation.

## **Problem Without Builder Pattern**

Consider a `User` class with multiple fields:

```java
class User {
    String name;
    String email;
    String phone;
    String address;
    int age;
}
```

Creating objects using constructors can become difficult:

```java
User user = new User(
    "Adarsh", "abc@gmail.com",
    "9876543210", "Mumbai", 22
);
```

**Problems:**

- Too many constructor parameters.
    
- Difficult to remember parameter order.
    
- Optional parameters make constructors complicated.
    
- Multiple constructors (telescoping constructors).
    

## **Achieving Builder Pattern**

Create a separate `Builder` class that constructs the object step by step.

### **Class Diagram (Obsidian Mermaid)**

```mermaid
classDiagram
    class User {
        -String name
        -String email
        -String phone
        -String address
        -int age
        -User(Builder builder)
    }

    class User_Builder {
        -String name
        -String email
        -String phone
        -String address
        -int age
        +name(String) Builder
        +email(String) Builder
        +phone(String) Builder
        +address(String) Builder
        +age(int) Builder
        +build() User
    }

    User *-- User_Builder : static nested class
    User_Builder ..> User : creates
```


## **Implementation**

**User.java**

```java
class User {
    private final String name;
    private final String email;
    private final String phone;
    private final String address;
    private final int age;

    private User(Builder builder) {
        this.name = builder.name;
        this.email = builder.email;
        this.phone = builder.phone;
        this.address = builder.address;
        this.age = builder.age;
    }

    static class Builder {
        private String name;
        private String email;
        private String phone;
        private String address;
        private int age;

        Builder name(String name) {
            this.name = name;
            return this;
        }

        Builder email(String email) {
            this.email = email;
            return this;
        }

        Builder phone(String phone) {
            this.phone = phone;
            return this;
        }

        Builder address(String address) {
            this.address = address;
            return this;
        }

        Builder age(int age) {
            this.age = age;
            return this;
        }

        User build() {
            return new User(this);
        }
    }
}
```

**Main.java**

```java
public class Main {
    public static void main(String[] args) {

        User user = new User.Builder()
                .name("Adarsh")
                .email("abc@gmail.com")
                .age(22)
                .build();
    }
}
```

## **How It Works**

- Create a Builder object.
    
- Set required and optional fields using setter-like methods.
    
- Each method returns `this` to support method chaining.
    
- `build()` creates and returns the final object.
    

## **Advantages**

- Avoids constructors with too many parameters.
    
- Improves readability.
    
- Supports optional parameters.
    
- Allows validation before object creation.
    
- Can create immutable objects using final fields.
    

## **Real-World Examples**

- `StringBuilder`
    
- Lombok `@Builder`
    
- Java `HttpRequest.Builder`
    

**Remember:** Builder Pattern constructs complex objects step by step using a separate builder, instead of using multiple constructors.

---

## **Add Validation in `build()`**

The code above allows a user with no name. In real projects, take required fields in the builder's constructor and check rules in `build()`.

```java
class User {
    private final String name;   // required
    private final String email;  // required
    private final int age;       // optional

    private User(Builder b) { name = b.name; email = b.email; age = b.age; }
    @Override public String toString() { return name + " " + email + " " + age; }

    static Builder builder(String name, String email) { return new Builder(name, email); }

    static class Builder {
        private final String name, email;
        private int age;
        private Builder(String name, String email) { this.name = name; this.email = email; }
        Builder age(int age) { this.age = age; return this; }
        User build() {
            if (name == null || name.isBlank()) throw new IllegalStateException("Name is required");
            if (age < 0) throw new IllegalStateException("Age cannot be negative");
            return new User(this);
        }
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println(User.builder("Adarsh", "abc@gmail.com").age(22).build());
        try { User.builder("", "x@y.com").build(); }
        catch (IllegalStateException e) { System.out.println(e.getMessage()); }
    }
}
```

**Output**

```text
Adarsh abc@gmail.com 22
Name is required
```

## **Interview Questions**

- **Builder vs Factory?** Factory chooses *which* object to make. Builder decides *how to fill* one object, step by step.
- **When not to use it?** When there are only 2–3 required fields. A constructor or `record` is enough.
- **Lombok `@Builder`:** a default value on a field is ignored unless you add `@Builder.Default`.
- **Is `StringBuilder` a true Builder?** It builds step by step, but it has no separate product with its own rules. `HttpRequest.Builder` is a better example to give.
