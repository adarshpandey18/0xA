**Level:** Medium · **Main idea:** split Strategy + balances

## **1. Requirements**

- Add an expense paid by one person and shared by many.
- Split types: equal, exact, percent.
- Show who owes whom, and settle with few payments.

## **2. Classes**

```mermaid
classDiagram
    ExpenseService o-- SplitStrategy
    ExpenseService *-- BalanceSheet
    SplitStrategy <|.. EqualSplit
    SplitStrategy <|.. ExactSplit
    SplitStrategy <|.. PercentSplit
    class SplitStrategy {
        <<interface>>
        +split(long total) Map~String, Long~
    }
    class BalanceSheet {
        -Map~String, Long~ net
        +record(String payer, Map shares) void
        +settle() List~Payment~
    }
```

## **3. Key Ideas**

- **Net balance:** paid − own share. Plus = should get money. Minus = should pay. All balances add up to 0.
- **Rounding:** ₹100 split by 3 = 33.33 × 3 = 99.99. One paisa is lost. Use `long` paise and give the leftover paise to the first people.
- **Settle:** match the biggest payer with the biggest receiver. At most (people − 1) payments. This is simple, but not always the smallest possible number.

## **4. Implementation**

```java
import java.util.*;

interface SplitStrategy { Map<String, Long> split(long total); }

class EqualSplit implements SplitStrategy {
    private final List<String> people;
    EqualSplit(List<String> people) {
        if (people.isEmpty()) throw new IllegalArgumentException("No people");
        this.people = List.copyOf(people);
    }
    public Map<String, Long> split(long total) {
        long each = total / people.size(), extra = total % people.size();
        Map<String, Long> shares = new LinkedHashMap<>();
        for (int i = 0; i < people.size(); i++) shares.put(people.get(i), each + (i < extra ? 1 : 0));
        return shares;
    }
}

class ExactSplit implements SplitStrategy {
    private final Map<String, Long> amounts;
    ExactSplit(Map<String, Long> amounts) { this.amounts = new LinkedHashMap<>(amounts); }
    public Map<String, Long> split(long total) {
        long sum = amounts.values().stream().mapToLong(Long::longValue).sum();
        if (sum != total) throw new IllegalArgumentException("Amounts add to " + sum + ", not " + total);
        return amounts;
    }
}

class PercentSplit implements SplitStrategy {
    private final Map<String, Integer> percents;
    PercentSplit(Map<String, Integer> percents) {
        if (percents.values().stream().mapToInt(Integer::intValue).sum() != 100)
            throw new IllegalArgumentException("Percents must add to 100");
        this.percents = new LinkedHashMap<>(percents);
    }
    public Map<String, Long> split(long total) {
        Map<String, Long> shares = new LinkedHashMap<>();
        long given = 0;
        for (var e : percents.entrySet()) {
            long part = total * e.getValue() / 100;
            shares.put(e.getKey(), part);
            given += part;
        }
        String first = percents.keySet().iterator().next();
        shares.merge(first, total - given, Long::sum); // leftover paise
        return shares;
    }
}

record Payment(String from, String to, long paise) {
    @Override public String toString() { return from + " pays " + to + " " + paise; }
}

class BalanceSheet {
    private final Map<String, Long> net = new TreeMap<>();
    void record(String payer, long total, Map<String, Long> shares) {
        net.merge(payer, total, Long::sum);
        shares.forEach((person, share) -> net.merge(person, -share, Long::sum));
    }
    Map<String, Long> net() { return Collections.unmodifiableMap(net); }

    List<Payment> settle() {
        record Entry(String name, long amount) {}
        Comparator<Entry> biggest = Comparator.comparingLong(Entry::amount).reversed();
        PriorityQueue<Entry> get = new PriorityQueue<>(biggest), pay = new PriorityQueue<>(biggest);
        net.forEach((name, amt) -> {
            if (amt > 0) get.add(new Entry(name, amt));
            if (amt < 0) pay.add(new Entry(name, -amt));
        });
        List<Payment> result = new ArrayList<>();
        while (!pay.isEmpty()) {
            Entry p = pay.poll(), g = get.poll();
            long amt = Math.min(p.amount(), g.amount());
            result.add(new Payment(p.name(), g.name(), amt));
            if (p.amount() > amt) pay.add(new Entry(p.name(), p.amount() - amt));
            if (g.amount() > amt) get.add(new Entry(g.name(), g.amount() - amt));
        }
        return result;
    }
}

class ExpenseService {
    private final BalanceSheet sheet = new BalanceSheet();
    synchronized void add(String payer, long total, SplitStrategy strategy) {
        if (total <= 0) throw new IllegalArgumentException("Total must be positive");
        sheet.record(payer, total, strategy.split(total));
    }
    BalanceSheet sheet() { return sheet; }
}

public class Main {
    public static void main(String[] args) {
        ExpenseService service = new ExpenseService();
        service.add("Asha", 10000, new EqualSplit(List.of("Asha", "Ravi", "Meera"))); // Rs 100
        Map<String, Integer> percents = new LinkedHashMap<>();
        percents.put("Asha", 50);
        percents.put("Ravi", 50);
        service.add("Ravi", 3000, new PercentSplit(percents));
        System.out.println("Net (paise): " + service.sheet().net());
        service.sheet().settle().forEach(System.out::println);
        try {
            service.add("Asha", 500, new ExactSplit(Map.of("Ravi", 400L)));
        } catch (IllegalArgumentException e) { System.out.println(e.getMessage()); }
    }
}
```

**Output**

```text
Net (paise): {Asha=5166, Meera=-3333, Ravi=-1833}
Meera pays Asha 3333
Ravi pays Asha 1833
Amounts add to 400, not 500
```

## **5. Follow-up Questions**

- **Groups?** One `BalanceSheet` per group.
- **Show exact "A owes B" history?** Save each expense with its shares. Balances can be calculated from expenses.
- **Edit or delete an expense?** Add a reverse entry; don't change old history.
- **Many currencies?** Keep a balance per currency. Convert only when settling.
