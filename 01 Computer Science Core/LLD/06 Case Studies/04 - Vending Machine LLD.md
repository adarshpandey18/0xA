**Level:** Medium · **Main idea:** [[State Design Pattern]]

## **1. Requirements**

- Insert money → select product → get product + change.
- Cancel gives the money back.
- Handle: out of stock, not enough money.

## **2. States**

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> HasMoney : insert
    HasMoney --> HasMoney : insert more / not enough / out of stock
    HasMoney --> Idle : select ok (give product + change)
    HasMoney --> Idle : cancel (refund)
```

## **3. Classes**

```mermaid
classDiagram
    VendingMachine o-- MachineState
    VendingMachine *-- Inventory
    MachineState <|.. IdleState
    MachineState <|.. HasMoneyState
    class MachineState {
        <<interface>>
        +insert(VendingMachine m, int amount) void
        +select(VendingMachine m, String code) void
        +cancel(VendingMachine m) void
    }
```

## **4. Implementation**

```java
import java.util.*;

record Product(String code, String name, int price) {}

class Inventory {
    private final Map<String, Product> products = new HashMap<>();
    private final Map<String, Integer> stock = new HashMap<>();
    void add(Product p, int qty) { products.put(p.code(), p); stock.merge(p.code(), qty, Integer::sum); }
    Optional<Product> find(String code) { return Optional.ofNullable(products.get(code)); }
    boolean inStock(String code) { return stock.getOrDefault(code, 0) > 0; }
    void takeOne(String code) { stock.merge(code, -1, Integer::sum); }
}

interface MachineState {
    void insert(VendingMachine m, int amount);
    void select(VendingMachine m, String code);
    void cancel(VendingMachine m);
}

class IdleState implements MachineState {
    public void insert(VendingMachine m, int amount) {
        m.addMoney(amount);
        m.setState(new HasMoneyState());
    }
    public void select(VendingMachine m, String code) { m.show("Insert money first"); }
    public void cancel(VendingMachine m) { m.show("Nothing to cancel"); }
}

class HasMoneyState implements MachineState {
    public void insert(VendingMachine m, int amount) { m.addMoney(amount); }

    public void select(VendingMachine m, String code) {
        Optional<Product> found = m.inventory().find(code);
        if (found.isEmpty()) { m.show("Wrong code"); return; }
        Product p = found.get();
        if (!m.inventory().inStock(code)) { m.show(p.name() + " is out of stock"); return; }
        if (m.balance() < p.price()) { m.show("Need " + (p.price() - m.balance()) + " more"); return; }
        m.inventory().takeOne(code);
        m.show("Take " + p.name() + ", change " + (m.balance() - p.price()));
        m.reset();
    }
    public void cancel(VendingMachine m) { m.show("Refund " + m.balance()); m.reset(); }
}

class VendingMachine {
    private final Inventory inventory;
    private MachineState state = new IdleState();
    private int balance;
    VendingMachine(Inventory inventory) { this.inventory = inventory; }

    // Buttons: work is given to the current state
    synchronized void insert(int amount) {
        if (amount <= 0) throw new IllegalArgumentException("Amount must be positive");
        state.insert(this, amount);
    }
    synchronized void select(String code) { state.select(this, code); }
    synchronized void cancel() { state.cancel(this); }

    // Used by states
    Inventory inventory() { return inventory; }
    int balance() { return balance; }
    void addMoney(int amount) { balance += amount; show("Balance " + balance); }
    void setState(MachineState s) { state = s; }
    void reset() { balance = 0; state = new IdleState(); }
    void show(String text) { System.out.println(text); }
}

public class Main {
    public static void main(String[] args) {
        Inventory inv = new Inventory();
        inv.add(new Product("A1", "Chips", 20), 1);
        VendingMachine m = new VendingMachine(inv);
        m.select("A1");
        m.insert(10);
        m.select("A1");
        m.insert(20);
        m.select("A1");
        m.insert(50);
        m.select("A1");
        m.cancel();
    }
}
```

**Output**

```text
Insert money first
Balance 10
Need 10 more
Balance 30
Take Chips, change 10
Balance 50
Chips is out of stock
Refund 50
```

## **5. Follow-up Questions**

- **Machine has no coins for change?** Check change **before** giving the product. Reuse the note logic from [[14 - ATM LLD]].
- **Card or UPI payment?** Add a `PaymentMethod` interface.
- **Product stuck?** Add a `Dispensing` state; refund if the sensor sees nothing.
- **Why State, not `if-else`?** Each stage's rules are in one class, and a new stage is a new class.
