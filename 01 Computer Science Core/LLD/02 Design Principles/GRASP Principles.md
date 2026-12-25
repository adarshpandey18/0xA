**Definition:** GRASP is a set of 9 guidelines that help decide **which class should get which job**. The name means General Responsibility Assignment Software Patterns (by Craig Larman).

|Principle|Question it answers|Answer|Example|
|---|---|---|---|
|**Information Expert**|Who should do this work?|The class that has the data|`Order.total()`, because `Order` has the items|
|**Creator**|Who should create B?|The class that contains or closely uses B|`Order` creates `OrderItem`|
|**Controller**|Who gets the request first?|A class for the use case, not the UI|`BookingService`|
|**Low Coupling**|How to reduce side effects of change?|Fewer dependencies|Use interfaces|
|**High Cohesion**|How to keep classes clear?|One focused job|Split `UserManager`|
|**Polymorphism**|How to handle types that behave differently?|Overriding, not `if-else`|`PricingStrategy`|
|**Pure Fabrication**|No domain class fits the job?|Make a helper class|`OrderRepository`|
|**Indirection**|How to avoid a direct link?|Put a class in between|Adapter, Mediator|
|**Protected Variations**|How to be safe from change?|A stable interface around the changing part|`PaymentGateway`|

## **Example: Information Expert**

```java
// Bad: service pulls data out and calculates
long total = 0;
for (OrderItem i : order.getItems()) total += i.getPrice() * i.getQty();

// Good: the object that has the data does the work
long total = order.total();
```

**Remember:** SOLID tells you if a design is good. GRASP helps you decide *where to put the method*.
