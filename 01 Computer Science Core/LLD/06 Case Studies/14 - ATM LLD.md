**Level:** Medium · **Main idea:** State + cash logic

## **1. Requirements**

- Insert card → PIN → withdraw → take cash and card.
- 3 wrong PINs block the card.
- Give the amount with the notes that are present.

## **2. States**

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> CARD_IN : insert card
    CARD_IN --> READY : correct PIN
    CARD_IN --> CARD_IN : wrong PIN
    CARD_IN --> IDLE : 3 wrong PINs, card blocked
    READY --> IDLE : cash given / eject
```

## **3. Classes**

```mermaid
classDiagram
    Atm --> BankService
    Atm *-- CashBox
    class BankService {
        <<interface>>
        +checkPin(String card, String pin) boolean
        +debit(String card, int amount) boolean
        +credit(String card, int amount) void
        +block(String card) void
    }
    class CashBox {
        +plan(int amount) Optional
        +take(Map notes) void
    }
```

## **4. Hard Part: Choosing Notes**

- **Greedy** (biggest note first) can fail when notes are limited. Example: amount 600, box has 1 × 500 and 3 × 200. Greedy takes 500 and is stuck at 100. The right answer is 3 × 200.
- **Fix:** try the most big notes first; if stuck, use one less and try again (backtracking).
- Many answers use [[Chain of Responsibility Design Pattern]] (2000 → 500 → 100). It is greedy, so it has the same problem. Say so.

## **5. Safe Order**

1. Check that notes can be given.
2. Debit the account.
3. Give cash. If the machine fails, credit the money back.

## **6. Implementation**

```java
import java.util.*;

class CashBox {
    private final TreeMap<Integer, Integer> notes = new TreeMap<>(Comparator.reverseOrder());
    void load(int note, int count) { notes.merge(note, count, Integer::sum); }

    Optional<Map<Integer, Integer>> plan(int amount) {
        Map<Integer, Integer> chosen = new LinkedHashMap<>();
        boolean ok = amount > 0 && fill(new ArrayList<>(notes.keySet()), 0, amount, chosen);
        return ok ? Optional.of(chosen) : Optional.empty();
    }
    private boolean fill(List<Integer> kinds, int i, int left, Map<Integer, Integer> chosen) {
        if (left == 0) return true;
        if (i == kinds.size()) return false;
        int note = kinds.get(i);
        for (int n = Math.min(left / note, notes.get(note)); n >= 0; n--) {
            if (n > 0) chosen.put(note, n); else chosen.remove(note);
            if (fill(kinds, i + 1, left - n * note, chosen)) return true;
        }
        return false;
    }
    void take(Map<Integer, Integer> plan) { plan.forEach((note, n) -> notes.merge(note, -n, Integer::sum)); }
}

interface BankService {
    boolean checkPin(String card, String pin);
    boolean debit(String card, int amount);
    void credit(String card, int amount);
    void block(String card);
}

class FakeBank implements BankService {
    private int balance = 1000;
    public boolean checkPin(String card, String pin) { return pin.equals("1234"); }
    public boolean debit(String card, int amount) {
        if (balance < amount) return false;
        balance -= amount;
        return true;
    }
    public void credit(String card, int amount) { balance += amount; }
    public void block(String card) { System.out.println(card + " blocked"); }
}

class Atm {
    private enum State { IDLE, CARD_IN, READY }
    private final BankService bank;
    private final CashBox cash;
    private State state = State.IDLE;
    private String card;
    private int wrongPins;
    Atm(BankService bank, CashBox cash) { this.bank = bank; this.cash = cash; }

    void insertCard(String card) { need(State.IDLE); this.card = card; wrongPins = 0; state = State.CARD_IN; }

    void enterPin(String pin) {
        need(State.CARD_IN);
        if (bank.checkPin(card, pin)) { state = State.READY; return; }
        System.out.println("Wrong PIN");
        if (++wrongPins == 3) { bank.block(card); reset(); } // real bank keeps this count on its server
    }

    void withdraw(int amount) {
        need(State.READY);
        Optional<Map<Integer, Integer>> plan = cash.plan(amount);
        if (plan.isEmpty()) System.out.println("Cannot give " + amount);
        else if (!bank.debit(card, amount)) System.out.println("Not enough balance");
        else { cash.take(plan.get()); System.out.println("Take cash " + plan.get()); }
        reset();
    }
    private void need(State s) { if (state != s) throw new IllegalStateException("Need " + s + ", now " + state); }
    private void reset() { card = null; state = State.IDLE; }
}

public class Main {
    public static void main(String[] args) {
        CashBox box = new CashBox();
        box.load(500, 1);
        box.load(200, 3);
        Atm atm = new Atm(new FakeBank(), box);

        for (int amount : new int[]{600, 700, 500, 500}) {
            atm.insertCard("CARD-1");
            atm.enterPin("1234");
            atm.withdraw(amount);
        }
        atm.insertCard("CARD-2");
        for (int i = 0; i < 3; i++) atm.enterPin("0000");
        try { atm.withdraw(100); } catch (IllegalStateException e) { System.out.println(e.getMessage()); }
    }
}
```

**Output**

```text
Take cash {200=3}
Cannot give 700
Not enough balance
Not enough balance
Wrong PIN
Wrong PIN
Wrong PIN
CARD-2 blocked
Need READY, now IDLE
```

## **7. Follow-up Questions**

- **Power fails after debit, before cash?** Save each step in a log. On restart, find open transactions and reverse them.
- **Network timeout on debit?** You don't know if it worked. Send the same transaction id again; the bank must do it only once.
- **Add deposit, balance, mini statement?** Make a `Transaction` interface with one class each ([[Command Design Pattern]]).
