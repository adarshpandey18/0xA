**Definition:** When many app servers run, a Java lock works only inside **one** server. Use the database (or another shared store) to protect shared data.

## **Three Ways**

|Way|How|Good when|
|---|---|---|
|**Optimistic lock**|Keep a `version` number. Update only if it did not change.|Conflicts are rare|
|**Pessimistic lock**|Lock the row first: `SELECT ... FOR UPDATE`|Conflicts are common|
|**Unique constraint**|The database refuses a duplicate row|"Only one booking per seat"|

### **Optimistic**

```sql
UPDATE product
SET stock = stock - 1, version = version + 1
WHERE id = 7 AND version = 3;
-- 1 row changed: success
-- 0 rows changed: someone else changed it. Read again and retry.
```

In JPA, put `@Version` on a field. JPA adds the check and throws an exception on conflict.

### **Pessimistic**

```sql
BEGIN;
SELECT * FROM seat WHERE id = 12 FOR UPDATE;  -- others wait here
UPDATE seat SET status = 'BOOKED' WHERE id = 12;
COMMIT;
```

### **One-Step Update (simple and strong)**

```sql
UPDATE product SET stock = stock - 1
WHERE id = 7 AND stock > 0;   -- 0 rows = out of stock
```

### **Unique Constraint**

```sql
ALTER TABLE booking ADD CONSTRAINT one_seat_per_show UNIQUE (show_id, seat_id);
```

## **How the Version Check Works**

```java
import java.util.*;
import java.util.concurrent.*;

record Product(int id, int stock, int version) {}

class ProductTable { // acts like a database table
    private final Map<Integer, Product> rows = new ConcurrentHashMap<>();
    void insert(Product p) { rows.put(p.id(), p); }
    Product read(int id) { return rows.get(id); }

    // Same idea as: UPDATE ... WHERE id = ? AND version = ?
    boolean update(Product old, int newStock) {
        return rows.replace(old.id(), old, new Product(old.id(), newStock, old.version() + 1));
    }
}

public class Main {
    static boolean buyOne(ProductTable table, int id) {
        while (true) {
            Product p = table.read(id);
            if (p.stock() == 0) return false;
            if (table.update(p, p.stock() - 1)) return true;
            // version changed: read again and retry
        }
    }

    public static void main(String[] args) throws Exception {
        ProductTable table = new ProductTable();
        table.insert(new Product(7, 10, 0));
        ExecutorService pool = Executors.newFixedThreadPool(16);
        List<Future<Boolean>> results = new ArrayList<>();
        for (int i = 0; i < 100; i++) results.add(pool.submit(() -> buyOne(table, 7)));
        int sold = 0;
        for (Future<Boolean> r : results) if (r.get()) sold++;
        pool.shutdown();
        System.out.println("100 buyers, 10 items, sold = " + sold);
        System.out.println(table.read(7));
    }
}
```

**Output**

```text
100 buyers, 10 items, sold = 10
Product[id=7, stock=0, version=10]
```

In real code, limit the number of retries.

**Remember:** One server → Java lock is fine. Many servers → use the database or a shared lock.
