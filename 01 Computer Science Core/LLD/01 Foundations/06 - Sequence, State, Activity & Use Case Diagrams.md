**Definition:** These diagrams show **behaviour** (what happens). A class diagram shows **structure** (what exists).

|Diagram|Answers|Use when|
|---|---|---|
|Use case|Who can do what?|Collecting requirements|
|Activity|What are the steps?|A flow with decisions|
|Sequence|Who calls whom, in what order?|Explaining one feature|
|State|What stages does one object go through?|Order, ticket, vending machine|

## **Use Case Diagram**

Mermaid has no special use case diagram, so a flowchart is used.

```mermaid
flowchart LR
    C(("Customer")) --> U1(["Search movie"])
    C --> U2(["Book seat"])
    A(("Admin")) --> U3(["Add show"])
```

## **Activity Diagram**

```mermaid
flowchart TD
    S(["Start"]) --> A["Select seats"]
    A --> B{"Seats free?"}
    B -- No --> A
    B -- Yes --> C["Hold seats"]
    C --> D{"Payment done?"}
    D -- Yes --> E["Confirm booking"]
    D -- No --> F["Release seats"]
    E --> Z(["End"])
    F --> Z
```

## **Sequence Diagram**

```mermaid
sequenceDiagram
    actor User
    participant C as OrderController
    participant S as OrderService
    participant P as PaymentGateway
    participant R as OrderRepository
    User->>C: POST /orders
    C->>S: placeOrder(request)
    S->>P: charge(amount)
    alt payment success
        P-->>S: SUCCESS
        S->>R: save(order)
        S-->>C: orderId
        C-->>User: 201 Created
    else payment failed
        P-->>S: FAILED
        S-->>C: PaymentFailedException
        C-->>User: 402 Payment Required
    end
```

- Solid arrow = call. Dotted arrow = reply.
- `alt` = if/else. `loop` = repeat. `opt` = optional.

## **State Diagram**

```mermaid
stateDiagram-v2
    [*] --> CREATED
    CREATED --> PAID : pay
    CREATED --> CANCELLED : cancel
    PAID --> SHIPPED : ship
    PAID --> CANCELLED : cancel + refund
    SHIPPED --> DELIVERED : deliver
    DELIVERED --> [*]
    CANCELLED --> [*]
```

If an object has many stages and rules, draw this first. It leads directly to the [[State Design Pattern]].

**Remember:** In an interview, draw one class diagram, plus one sequence or state diagram for the hardest flow.
