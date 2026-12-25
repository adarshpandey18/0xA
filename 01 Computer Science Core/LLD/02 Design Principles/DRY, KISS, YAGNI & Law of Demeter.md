**Definition:** Small rules that keep code simple.

|Rule|Meaning|Common mistake|
|---|---|---|
|**DRY** – Don't Repeat Yourself|One piece of knowledge lives in one place|Joining two codes that only *look* the same but change for different reasons|
|**KISS** – Keep It Simple|Choose the simplest design that works|Adding patterns to look smart|
|**YAGNI** – You Aren't Gonna Need It|Don't build for a future that may not come|Ten interfaces with one class each "for later"|
|**Law of Demeter**|Talk only to close friends, not to friends of friends|`a.getB().getC().doIt()`|
|**Separation of Concerns**|Different jobs go in different parts|SQL inside a controller|
|**Tell, Don't Ask**|Tell the object to act; don't pull its data and decide outside|`if (acc.getBalance() > x) acc.setBalance(...)`|
|**Fail Fast**|Check input early and stop with a clear error|Bad data travels deep and fails later|
|**Program to an Interface**|Depend on the contract, not the class|`ArrayList<X> list` as a parameter type|
|**Encapsulate What Varies**|Find what changes and put it behind an interface|`if-else` for each new type|

## **Law of Demeter Example**

```java
// Bad: caller knows the inside of customer and wallet
if (order.getCustomer().getWallet().getBalance() >= amount) {
    order.getCustomer().getWallet().setBalance(...);
}

// Good: caller only knows order
order.payWithWallet(amount);
```

- Builder and Stream chains are fine. They return the same kind of object, not a stranger's inside.

## **When Rules Fight**

- **DRY vs KISS:** two copies are often cheaper than a wrong shared class. A common habit is the **rule of three**: join them when the third copy appears.
- **OCP vs YAGNI:** add the interface when a second type is real or clearly planned. In an interview, say: "This part is likely to change, so I put an interface here."

**Remember:** The best design is the simplest one that handles today's needs and the next likely change.
