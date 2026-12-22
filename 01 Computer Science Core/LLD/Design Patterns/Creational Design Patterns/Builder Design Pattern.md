**Definition:** Builder is a creational design pattern that allows us to construct complex objects step by step, separating object construction from its representation.

## **Problem Without Builder Pattern**

Consider a `User` class with multiple fields:

```
class User {
    String name;
    String email;
    String phone;
    String address;
    int age;
}
```

Creating objects using constructors can become difficult:

```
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

```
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

```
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