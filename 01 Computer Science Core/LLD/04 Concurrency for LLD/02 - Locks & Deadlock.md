**Definition:** A lock lets only one thread (or a limited group) enter a part of the code at a time.

## **Lock Types**

|Tool|Use when|
|---|---|
|`synchronized`|Simple locking; unlocks by itself|
|`ReentrantLock`|Need `tryLock()`, a timeout, or fair order|
|`ReentrantReadWriteLock`|Many readers, few writers|
|`Semaphore`|Allow only N threads (for example, 10 connections)|
|`CountDownLatch`|Wait until N tasks finish|

With `ReentrantLock`, always unlock in `finally`:

```java
lock.lock();
try {
    // work
} finally {
    lock.unlock();
}
```

## **Lock Size**

- **One big lock:** simple but slow. All users wait.
- **Small lock per item:** faster. For example, one lock per account or per show.

## **Deadlock**

Thread A holds lock 1 and waits for lock 2. Thread B holds lock 2 and waits for lock 1. Both wait forever.

**4 conditions (all are needed):**

1. Mutual exclusion: only one can hold the lock
2. Hold and wait: holds one, waits for another
3. No preemption: a lock cannot be taken away
4. Circular wait: A waits for B, B waits for A

**Fixes:** always lock in the **same order**, use `tryLock` with a timeout, or hold only one lock at a time.

## **Implementation: Safe Money Transfer**

```java
import java.util.concurrent.*;

class Account {
    final int id;
    private long balance;
    Account(int id, long balance) { this.id = id; this.balance = balance; }
    long balance() { return balance; }
    void change(long amount) { balance += amount; }
}

class TransferService {
    boolean transfer(Account from, Account to, long amount) {
        if (from.id == to.id) return false;
        // Always lock the smaller id first → no circular wait
        Account first = from.id < to.id ? from : to;
        Account second = first == from ? to : from;
        synchronized (first) {
            synchronized (second) {
                if (from.balance() < amount) return false;
                from.change(-amount);
                to.change(amount);
                return true;
            }
        }
    }
}

public class Main {
    public static void main(String[] args) throws Exception {
        Account a = new Account(1, 10_000), b = new Account(2, 10_000);
        TransferService service = new TransferService();
        ExecutorService pool = Executors.newFixedThreadPool(8);
        for (int i = 0; i < 10_000; i++) {
            pool.submit(() -> service.transfer(a, b, 3)); // both directions at once
            pool.submit(() -> service.transfer(b, a, 3));
        }
        pool.shutdown();
        System.out.println("Finished: " + pool.awaitTermination(10, TimeUnit.SECONDS));
        System.out.println("Total money: " + (a.balance() + b.balance()));
    }
}
```

**Output**

```text
Finished: true
Total money: 20000
```

**Remember:** Same lock order everywhere → no deadlock.
