---
title: Java Concurrency and Multithreading
tags:
  - java
  - concurrency
  - multithreading
aliases:
  - Java Multithreading
  - Java Threads
---

##  Agenda

**Basics**
- [[#1. Thread]]
- [[#2. Process]]
- [[#3. Process vs Threads]]
- [[#4. The Thread class]]
- [[#5. Types of threads]]
- [[#6. Thread life cycle]]
- [[#7. Sleep, join and interrupt]]
- [[#8. Concurrency vs Parallelism]]

**Safety**
- [[#9. Race conditions]]
- [[#10. Synchronization]]
- [[#11. Liveness]]
- [[#12. The volatile keyword]]
- [[#13. ThreadLocal]]

**Advanced concurrency APIs**
- [[#14. Unstructured locks]]
- [[#15. Executor service]]
- [[#16. Callable, Future and CompletableFuture]]
- [[#17. Semaphores]]
- [[#18. Fork Join framework]]

---

## 1. Thread

- A thread is a **single sequential flow of control** within a program.
- It is a sequence of programmed instructions that can be managed independently.
- It allows the program to split into simultaneously running tasks.

---

## 2. Process

**Running an application**

```mermaid
flowchart LR
    A["Load program<br/>to memory"] --> B["Allocate<br/>resources"] --> C["Execute<br/>the program"] --> D(["Process"])
    classDef step fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef done fill:#dcfce7,stroke:#16a34a,color:#14532d
    class A,B,C step
    class D done
```

**A process**
- Is binary instructions loaded into memory.
- Gets access to resources like memory (its stack, heap, registers).
- Has resources that are protected from other processes.
- Can access shared resources.

> [!note] Processes are independent
> They can be started and stopped without affecting others.

---

## 3. Process vs Threads

**A thread**
- Is a unit of execution within a process.
- Does the work of a process.
- Usually has a shared objective.
- Has shared resources like memory (heap storage).

| Process type | Meaning |
|---|---|
| **Single-threaded** | All instructions are executed sequentially |
| **Multithreaded** | Process can "spawn" threads that could run in parallel |

```mermaid
flowchart TB
    subgraph P1["Process with a single thread"]
        H1[("Heap")]
        M1["Main thread<br/>+ its own stack"]
        M1 --- H1
    end
    subgraph P2["Process with multiple threads"]
        H2[("Heap<br/>shared by all threads")]
        M2["Main thread<br/>+ own stack"]
        T1["Thread 1<br/>+ own stack"]
        T2["Thread 2<br/>+ own stack"]
        T3["Thread 3<br/>+ own stack"]
        M2 --- H2
        T1 --- H2
        T2 --- H2
        T3 --- H2
    end
    classDef heap fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef main fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef thr fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    class H1,H2 heap
    class M1,M2 main
    class T1,T2,T3 thr
```


**A Java application**
- Is a single process (the JVM).
- Consists of various threads.
- Application (main) thread: responsible for running the `main` method.

> [!question] Need more threads?
> They are created using the language API.

---

## 4. The Thread class

*Classical concurrent APIs*

### Runnable

- An interface in Java: something that can be run.
- Has a `run` method.
- Should be implemented by any class whose instances are intended to be executed by a thread.
- The class must define a method with no arguments called `run`.

```java
@FunctionalInterface
public interface Runnable {
    void run();
}
```

**Implementing a Runnable**

```java
public class MyRunnable implements Runnable {
    @Override
    public void run() {
        System.out.println("I am running");
    }
}
```

```java
Runnable r = new MyRunnable();
r.run();   // normal method call: runs in the CURRENT thread
```

### Steps to execute code in a separate thread

```mermaid
flowchart LR
    A["Identify the code<br/>to run separately"] --> B["Put it into<br/>a Runnable"] --> C["Create a Thread<br/>from that Runnable"] --> D["Start<br/>the thread"]
    classDef step fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    class A,B,C,D step
```

```java
Runnable r = new MyRunnable();
Thread t = new Thread(r);
t.start();   // a new thread gets created, which executes run()
```

### Thread class

- A thread is a thread of execution in a program.
- The JVM allows an application to have multiple threads of execution running concurrently.
- **How this works:** the JVM calls the underlying OS threading APIs.

**When does a thread end?**
- When the `run` method returns.
- When an exception is thrown out of the `run` method.

### Syntax alternatives

**1. Anonymous class**

```java
Runnable r = new Runnable() {
    @Override
    public void run() {
        System.out.println("Running");
    }
};
```

**2. Lambda**

```java
Runnable r = () -> System.out.println("Running");
```

**3. One line**

```java
new Thread(() -> System.out.println("Running")).start();
```

**4. Extending Thread**

```java
class MyThread extends Thread {
    @Override
    public void run() {
        System.out.println("Running");
    }
}
```

```java
new MyThread().start();
```


> [!summary] Summary
> - `Runnable` is a functional interface.
> - Lambdas can be used instead of `Runnable` instances.
> - `Thread` can be subclassed, with `run()` overridden.
> - **Recommended:** create a new `Runnable` instead of subclassing `Thread`.

### Practical usage

**Requirement:** calculate the nth prime number.
- Get the input for `n`
- Calculate the nth prime number
- Repeat
- Quit when user input (`n`) is zero

```java
while (true) {
    Scanner sc = new Scanner(System.in);
    System.out.println("Enter the nth prime number:");
    int n = sc.nextInt();
    if (n == 0) break;

    Runnable r = new Runnable() {
        @Override
        public void run() {
            int number = PrimeNumberUtil.calculatePrime(n);
            System.out.println("Result: " + number);
        }
    };
    Thread t = new Thread(r);
    t.start();
}
```


---

## 5. Types of threads

```mermaid
flowchart TB
    T["Types of threads"] --> U["👤 User thread"]
    T --> D["👻 Daemon thread"]
    U --> U1["Example: main method,<br/>new Thread(runnable).start()"]
    U --> U2["JVM waits for it to finish"]
    D --> D1["JVM does not wait for it"]
    D --> D2["Stops when all user<br/>threads are done"]
    classDef root fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    classDef user fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef dae fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    class T root
    class U,U1,U2 user
    class D,D1,D2 dae
```

**When does an application end?**
- Usual answer: when the main thread ends.
- When you spawn threads: when the last **user** thread ends.


**What if you don't want the application exit to wait for a thread?** Use a daemon thread.

```java
Thread t = new Thread(r);
t.setDaemon(true);   // must be before start()
t.start();
```

---

## 6. Thread life cycle

Every thread goes through a life cycle, with stages.

| High-level thread states | Actual thread states (`Thread.State` enum) |
|---|---|
| Just created | `NEW` |
| Running | `RUNNABLE` |
| Blocked | `BLOCKED`, `WAITING`, `TIMED_WAITING` |
| Terminated | `TERMINATED` |

```mermaid
stateDiagram-v2
    direction LR
    [*] --> NEW : new Thread()
    NEW --> RUNNABLE : start()
    RUNNABLE --> BLOCKED
    BLOCKED --> RUNNABLE
    RUNNABLE --> WAITING
    WAITING --> RUNNABLE
    RUNNABLE --> TIMED_WAITING
    TIMED_WAITING --> RUNNABLE
    RUNNABLE --> TERMINATED : run() returns
    TERMINATED --> [*]
```

> [!question] Why is it called Runnable and not Running?
> The JVM is not responsible for running the thread. The OS is.

### Coding with thread states

**Printing thread status**

```java
private static void print(List<Thread> threads) {
    threads.forEach(thread -> System.out.println(thread.getState()));
}
```

**Calling print threads**

```java
Runnable statusReporter = () -> {
    while (true) {
        print(threads);
    }
};
Thread reporterThread = new Thread(statusReporter);
reporterThread.start();
```

---

## 7. Sleep, join and interrupt

### 😴 Sleep

- We can have threads sleep/pause for some time.
- `sleep` can throw `InterruptedException`, so it must be handled.

```java
Runnable statusReporter = () -> {
    try {
        while (true) {
            Thread.sleep(2000);   // 2000 ms = 2 seconds
            print(threads);
        }
    } catch (InterruptedException e) {
        System.out.println("Interrupted");
    }
};
```

### 🤝 Joining threads

- **What if we need to wait?** Use case: print a message after the last thread ends.
- `join` "joins" a certain thread with the currently running thread.

```java
myThread.start();
// ...
myThread.join();
// this executes after myThread has ended
```

```mermaid
sequenceDiagram
    participant M as Main thread
    participant T as myThread
    M->>T: start()
    activate T
    M->>M: other work
    M->>T: join()
    Note over M: waits
    T-->>M: run() returns
    deactivate T
    Note over M: continues
```

**Example: wait for all threads (barrier synchronization)**

```java
private static void waitForThreads(List<Thread> threads)
        throws InterruptedException {
    for (Thread thread : threads) {
        thread.join();
    }
}
```

### 🛑 Stopping a thread

- Interrupt the thread.
- Have it voluntarily clean up and shut down.

```java
Thread t = new Thread(r);
t.start();
// ...
t.interrupt();
```

**Interrupts**
- They are "soft" interrupts.
- Very different from hardware interrupts.
- The result depends on what the implementation (your `run` code) does.

---

## 8. Concurrency vs Parallelism

**Scheduler**
- Is part of the OS.
- Is responsible for scheduling a thread on an available processor core.
- Unschedules a running thread as needed.

```mermaid
flowchart LR
    subgraph APP["Application threads"]
        T1["Thread 1"]
        T2["Thread 2"]
        T3["Thread 3"]
        T4["Thread 4"]
    end
    S{{"OS scheduler"}}
    subgraph CPU["Processor"]
        C1["Core 1"]
        C2["Core 2"]
    end
    T1 --> S
    T2 --> S
    T3 --> S
    T4 --> S
    S --> C1
    S --> C2
    classDef thr fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef sch fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    classDef core fill:#dcfce7,stroke:#16a34a,color:#14532d
    class T1,T2,T3,T4 thr
    class S sch
    class C1,C2 core
```

| | Parallelism | Concurrency |
|---|---|---|
| **Meaning** | Running many different tasks at the same time | Multiple tasks in progress at the same time |
| **Example** | 2 threads running on 2 cores | 10 threads running on 1 core |
| **Threads and cores** | threads ≤ cores (all run at once) | threads > cores (they take turns) |
| **Single-core CPU** | ❌ Multiple cores needed | ✅ Can be done |
| **Multi-core CPU** | ✅ | ✅ Can be done |


---

## 9. Race conditions

*The need for synchronization: two race condition patterns.*

### Pattern 1: **check-then-act**

```java
if (value == 0) {
    System.out.println(value + 1);
}
```

**What value is printed?** Not always `1`. It can also be `11`:

```mermaid
sequenceDiagram
    participant T1 as Thread 1
    participant V as value
    participant T2 as Thread 2
    Note over V: value = 0
    T1->>V: check value == 0 (true)
    T2->>V: value = 10
    T1->>V: read value for printing
    V-->>T1: 10
    Note over T1: prints 11, not 1
```

### Pattern 2: **read-modify-write**

`value++`: is the behaviour just value + 1? True for sequential code, but **not for concurrent** code. It is really three steps:

1. Fetch value from memory/cache
2. Increment value
3. Write incremented value to memory

```mermaid
sequenceDiagram
    participant T1 as Thread 1
    participant V as value
    participant T2 as Thread 2
    Note over V: value = 0
    T1->>V: read
    V-->>T1: 0
    T2->>V: value = 10
    T1->>T1: 0 + 1 = 1
    T1->>V: write 1
    Note over V: value = 1<br/>Thread 2 update is lost
```



### Solving race conditions

> [!tip] The solution
> Make sure only one thread can "pick up" a data element at a time.

---

## 10. Synchronization

- Makes sure two threads don't simultaneously access a critical data element.
- It protects **data, not code**.
- It is a JVM feature.

```java
// Thread A
counterA.increment();

// Thread B
counterB.increment();   // different object, so no need to wait
```

> [!example] Hotel analogy
> - ❌ Only one guest can use any hotel room at any time.
> - ✅ Given a hotel room, only one guest can use that room at a time.

**Writing synchronization**
- Programmer marks a data element as a lock.
- Programmer marks a piece of code accessible only by the lock holder.

### How synchronization works

```mermaid
flowchart TB
    A["Thread reaches<br/>synchronized block"] --> B{"Is the monitor<br/>lock free?"}
    B -- Yes --> C["Acquire lock"]
    B -- No --> W["Wait"]
    W --> B
    C --> D["Execute the block"]
    D --> E["Exit block and<br/>release lock"]
    classDef step fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef good fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef bad fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef ask fill:#fef3c7,stroke:#d97706,color:#78350f
    class A step
    class C,D,E good
    class W bad
    class B ask
```

- JVM has a virtual "lock" (monitor) for the data element (object).
- Thread tries to "acquire" the lock.
- If it acquires it, it can execute the synchronized code.
- Thread finishes executing the block and "releases" the lock.
- All other threads that need to execute the block have to wait.


### Using synchronization

**The problem**

```java
class Counter implements Runnable {
    private int value = 0;

    public void increment() {
        try {
            Thread.sleep(10);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
        value++;
    }

    public void decrement() { value--; }

    public int getValue() { return value; }

    @Override
    public void run() {
        this.increment();
        System.out.println(Thread.currentThread().getName()
                + " increment " + this.getValue());
        this.decrement();
        System.out.println(Thread.currentThread().getName()
                + " decrement " + this.getValue());
    }
}
```

```java
public class SynchronizedDemo {
    public static void main(String[] args) {
        Counter counter = new Counter();   // one object, shared by all
        new Thread(counter, "one").start();
        new Thread(counter, "two").start();
        new Thread(counter, "three").start();
        new Thread(counter, "four").start();
    }
}
```

**The fix**

```java
@Override
public void run() {
    synchronized (this) {
        this.increment();
        System.out.println(Thread.currentThread().getName()
                + " increment " + this.getValue());
        this.decrement();
        System.out.println(Thread.currentThread().getName()
                + " decrement " + this.getValue());
    }
}
```


### Synchronized block

```java
synchronized (objectRef) {
    // code to be executed by one thread at a time
}
```

| Lock | Locks on | Use when |
|---|---|---|
| `synchronized (this)` | Current object | Multiple threads work on the same object |
| `synchronized (Counter.class)` | Class (class-level lock) | Static data is accessed by multiple threads |
| `synchronized (customLock)` | A separate object you create | Only specific operations need locking |

**1. `synchronized (this)`**

```java
class Counter {
    int value = 0;

    void increment() {
        synchronized (this) {
            value++;
        }
    }
}
```

**2. `synchronized (ClassName.class)`**

```java
class Counter {
    static int value = 0;

    void increment() {
        synchronized (Counter.class) {
            value++;
        }
    }
}
```

**3. Object lock (custom lock)**

- A custom lock is a separate object created by the developer to control access to a separate section of code.
- It allows us to synchronize specific operations instead of locking the entire object.
- Threads using the **same** lock must wait for each other.
- Threads using **different** locks can execute simultaneously.

```java
class Bank {
    private int balance = 1000;
    private final Object balanceLock = new Object();

    void deposit() {
        synchronized (balanceLock) {
            balance += 500;
        }
    }

    void withdraw() {
        synchronized (balanceLock) {   // same data, so same lock
            balance -= 500;
        }
    }
}
```

```java
public class Main {
    public static void main(String[] args) {
        Bank bank = new Bank();
        Thread t1 = new Thread(() -> bank.deposit(), "Thread-1");
        Thread t2 = new Thread(() -> bank.withdraw(), "Thread-2");
        Thread t3 = new Thread(() -> bank.deposit(), "Thread-3");
        t1.start();
        t2.start();
        t3.start();
    }
}
```



How two locks behave (safe only if each lock guards its own data):

```mermaid
sequenceDiagram
    participant T1 as Thread 1
    participant A as Lock A
    participant B as Lock B
    participant T2 as Thread 2
    participant T3 as Thread 3
    T1->>A: acquire
    T2->>B: acquire
    Note over T1,T2: run simultaneously
    T3->>A: try to acquire
    Note over T3: waits for Thread 1
    T1->>A: release
    A-->>T3: acquired
    T2->>B: release
    T3->>A: release
```

### What does synchronization achieve?

- **Mutual exclusion** (mutex): one thread at a time.
- **Visibility**
	- Value is read from memory before execution.
	- Value is written to memory after execution completes.

### Structured lock

1. Block structure using `synchronized`.
2. Acquiring and releasing the lock are implicit (automatic).

### How to handle concurrency issues

1. Don't have shared state.
2. Share only immutable values (values that cannot change).
3. Use synchronization.

---

## 11. Liveness

**A property of a software application**
- State of general activity and motion.
- Requires a system to make progress.
- Not "stuck".
- Something good will eventually occur.

**What can cause liveness issues?** An infinite loop, for example.

```mermaid
flowchart TB
    L["Liveness issues<br/>with concurrency"] --> D["🔒 Deadlock"]
    L --> V["🔁 Livelock"]
    L --> S["🍽️ Starvation"]
    D --> D1["Threads wait for<br/>each other forever"]
    V --> V1["Threads are active<br/>but make no progress"]
    S --> S1["Thread is ready but<br/>never gets a chance"]
    classDef root fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    classDef bad fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    class L root
    class D,V,S,D1,V1,S1 bad
```

### Deadlock

- Multiple threads are waiting for other threads.
- The dependency is circular.

```java
// Thread 1
synchronized (objRef1) {
    synchronized (objRef2) {
        // ...
    }
}

// Thread 2 (opposite order)
synchronized (objRef2) {
    synchronized (objRef1) {
        // ...
    }
}
```

```mermaid
flowchart LR
    T1["Thread 1"] -- holds --> R1[("objRef1")]
    R1 -- wanted by --> T2["Thread 2"]
    T2 -- holds --> R2[("objRef2")]
    R2 -- wanted by --> T1
    classDef thr fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef res fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    class T1,T2 thr
    class R1,R2 res
```

### Livelock: a "smarter" deadlock

- Potential deadlock.
- Steps taken to mitigate deadlock cause perpetual "corrective" action.
- Not completely "dead", but all the activity is just to get the lock.

### Starvation

- Thread is ready to run but is never given a chance.
- Example: a lower-priority thread not scheduled by the **scheduler**.

### How do you avoid them?

- No Java/JVM feature avoids these **automatically**.
- Careful use of locks.
- Example: avoid using more than one lock.


---

## 12. The volatile keyword

### The visibility problem

```mermaid
flowchart TB
    subgraph P["Processor"]
        subgraph C0["Core 0"]
            R0["Registers"] --- L0["L1, L2 cache"]
        end
        subgraph C1["Core 1"]
            R1["Registers"] --- L1["L1, L2 cache"]
        end
        L3["L3 cache (shared)"]
        L0 --- L3
        L1 --- L3
    end
    L3 <-->|System bus| M[("System memory")]
    classDef core fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef cache fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef mem fill:#dcfce7,stroke:#16a34a,color:#14532d
    class R0,R1 core
    class L0,L1,L3 cache
    class M mem
```

**Explanation**
- Each thread may work with its own copy of a variable, held close to its core.
- Thread 1 changes the variable.
- Thread 2 may keep using the old value, because it does not see the change.

### What volatile does

Simple way to remember it: **mark the variable as "do not cache"**.
- Each read by a thread is as if directly from main memory.
- Every write by a thread is as if made directly to main memory.

**Behaviour, given this order:**

```mermaid
sequenceDiagram
    participant T1 as Thread 1
    participant M as Memory
    participant T2 as Thread 2
    T1->>M: 1. writes variable (to memory)
    T2->>M: 2. reads variable
    M-->>T2: latest value (from memory)
```

**It also applies to other variables visible in the thread**

```java
public class Foo {
    public volatile int value;
    public boolean hasValueUpdated;

    void update() {
        hasValueUpdated = true;   // normal write, done first
        value = 20;               // volatile write, done last
    }
}
```

A thread that reads `value` as `20` will also see `hasValueUpdated` as `true`.

---

## 13. ThreadLocal

**Use case:** access a variable in multiple places in a thread.

```java
Runnable r = () -> processUserData(userId);
```

```java
public void processUserData(Integer userId) {
    doSomeStuff(userId);
    doOtherStuff(userId);
    moreStuff(userId);
}
```

**Options:** we need to access the user ID in multiple places in the thread.
1. Pass the variable around everywhere.
2. Use a class member variable.
3. **Another option:** use a thread-local variable.

### Thread local

1. Scope is thread local.
2. "Global" in the context of a thread instance.
3. Each thread just sees its own thread-local variable.
4. Generic class.
5. Almost like a wrapper.
6. Each thread sets and gets a different value.

```mermaid
flowchart LR
    TL{{"threadLocalUserId"}}
    T1["Thread 1"] -->|"get()"| TL
    T2["Thread 2"] -->|"get()"| TL
    TL -->|for Thread 1| V1["1234"]
    TL -->|for Thread 2| V2["5678"]
    classDef thr fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef tl fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    classDef val fill:#dcfce7,stroke:#16a34a,color:#14532d
    class T1,T2 thr
    class TL tl
    class V1,V2 val
```

```java
// Declaring
ThreadLocal<Integer> threadLocalUserId = new ThreadLocal<>();

// Accessing
threadLocalUserId.set(1234);
Integer userId = threadLocalUserId.get();
```

---

## 14. Unstructured locks

### Interface Lock

`Lock` implementations provide more extensive locking operations **than** can be obtained using `synchronized` methods and statements.

```java
class Counter implements Runnable {
    private int value = 0;
    private final Lock lock = new ReentrantLock();

    void increment() { value++; }

    void decrement() { value--; }

    @Override
    public void run() {
        lock.lock();
        try {
            this.increment();
            this.decrement();
        } finally {
            lock.unlock();   // always release in finally
        }
    }
}
```


| Method | What it does |
|---|---|
| `lock()` | Acquires the lock |
| `unlock()` | Releases the lock |
| `tryLock()` | Acquires the lock only if it is free at the time of invocation |
| `lockInterruptibly()` | Acquires the lock unless the current thread is interrupted |

### ReentrantLock: extra features

`ReentrantLock` provides some additional features that `synchronized` doesn't directly provide.

**1. `tryLock()`**

```java
if (lock.tryLock()) {
    try {
        // critical section
    } finally {
        lock.unlock();
    }
} else {
    System.out.println("Lock unavailable");
}
```

- Checks whether the lock is available.
- If available, it acquires the lock.
- If unavailable, it returns `false` instead of waiting.

**2. Timeout while acquiring a lock**

```java
if (lock.tryLock(2, TimeUnit.SECONDS)) {
    try {
        // critical section
    } finally {
        lock.unlock();
    }
}
```

- Waits for a maximum of 2 seconds.
- If the lock is not available within 2 seconds, it returns `false`.

**3. Interruptible lock acquisition**

```java
lock.lockInterruptibly();
```

- A **thread** waiting for a lock can be interrupted.
- Useful when we want to cancel a waiting thread.

**4. Fairness**

```java
ReentrantLock lock = new ReentrantLock(true);
```

- `true` enables fair locking.
- Threads generally get the lock in the order they requested it.

### When should we use which?

```mermaid
flowchart TB
    Q{"Need timeout, tryLock,<br/>interruptible waiting<br/>or fairness?"}
    Q -- No --> S["synchronized<br/>normal case, one thread at a time"]
    Q -- Yes --> R["ReentrantLock"]
    classDef ask fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef a fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef b fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    class Q ask
    class S a
    class R b
```

---

## 15. Executor service

1. Manages runnables (or "tasks") for you.
2. Provides extra abilities (like a thread pool).
3. Enables results.

```java
public class PrimeNumberThreadPool {
    public static void main(String[] args) {
        ExecutorService executorService = Executors.newFixedThreadPool(3);

        while (true) {
            Scanner sc = new Scanner(System.in);
            System.out.println("Enter nth prime no:");
            int n = sc.nextInt();
            if (n == 0) break;

            Runnable r = new Runnable() {
                @Override
                public void run() {
                    int number = PrimeNumberUtil.calculatePrime(n);
                    System.out.println("Result: " + number);
                }
            };
            executorService.execute(r);
        }
        executorService.shutdown();
    }
}
```

### Types of executors

| # | Type | Queue | How it works |
|---|---|---|---|
| 1 | **Fixed** thread pool | Blocking queue | Fixed number of threads. Extra tasks wait in the queue |
| 2 | **Single-threaded** | Blocking queue | Only one thread |
| 3 | **Cached** thread pool | Synchronous queue | New thread is created for a new task if none is available. Idle threads expire in 60 sec |
| 4 | **Scheduled** thread pool | Delay queue | Runs tasks after a delay or repeatedly |
| 5 | **Work-stealing** thread pool | One queue per thread | Free threads take tasks from busy threads |

```mermaid
flowchart TB
    subgraph F["Fixed"]
        direction LR
        FQ["Blocking queue<br/>▢ ▢ ▢ ▢"] --> FP["Thread pool<br/>↓ ↓ ↓"]
    end
    subgraph C["Cached"]
        direction LR
        CQ["Synchronous queue<br/>hands over 1 task"] --> CP["Thread pool<br/>↓ ↓ ↓ ↓ … grows"]
    end
    subgraph S["Scheduled"]
        direction LR
        SQ["Delay queue<br/>▢ ▢ ▢ ▢"] --> SP["Thread pool<br/>↓ ↓ ↓"]
    end
    F ~~~ C ~~~ S
    classDef q fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef p fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    class FQ,CQ,SQ q
    class FP,CP,SP p
```

**Creating them**

```java
// Cached
ExecutorService cached = Executors.newCachedThreadPool();
cached.execute(r);

// Single
ExecutorService single = Executors.newSingleThreadExecutor();
single.execute(r);

// Fixed
ExecutorService fixed = Executors.newFixedThreadPool(3);
fixed.execute(r);

// Scheduled: first run after 1 sec, then every 5 sec
ScheduledExecutorService scheduled = Executors.newScheduledThreadPool(1);
scheduled.scheduleAtFixedRate(r, 1, 5, TimeUnit.SECONDS);
```


---

## 16. Callable, Future and CompletableFuture

### Callable

- Similar to `Runnable`, but gives the ability to return a value.
- Can't work directly with `Thread`.

```java
Callable<String> c = new Callable<String>() {
    @Override
    public String call() throws Exception {
        return "string";
    }
};

ExecutorService executorService = Executors.newFixedThreadPool(1);
executorService.submit(c);
```

| | `Runnable` | `Callable` |
|---|---|---|
| Method | `run()` | `call()` |
| Returns a value | ❌ | ✅ |
| `execute()` | ✅ | ❌ |
| `submit()` | ✅ | ✅ |

### Future

**How to store the value from a Callable?** Use a `Future`.

```java
Future<String> ret = executorService.submit(c);
String retStr = ret.get();   // waits until the result is ready
```

### CompletableFuture

- Used to perform asynchronous (non-blocking) operations in Java.
- Allows a task to run in the background without making the main thread wait.

```java
CompletableFuture
        .supplyAsync(() -> PrimeNumberUtil.calculatePrime(n))
        .thenAccept(System.out::println);
```

| Method | What it does |
|---|---|
| `supplyAsync()` | Runs a task and returns a result |
| `runAsync()` | Runs a task without returning a result |
| `thenApply()` | Processes the previous result and returns a new result |
| `thenAccept()` | Consumes the result without returning anything |
| `thenCombine()` | Combines the results of two futures |
| `exceptionally()` | Handles exceptions |

```mermaid
flowchart LR
    A["supplyAsync()<br/>get result"] --> B["thenApply()<br/>change result"] --> C["thenAccept()<br/>use result"]
    A -. error .-> E["exceptionally()<br/>handle exception"]
    B -. error .-> E
    classDef ok fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef bad fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    class A,B,C ok
    class E bad
```

---

## 17. Semaphores

- "Permit-based" access.
- Used for managing limited resources in a concurrent environment.

| Lock | Semaphore |
|---|---|
| One thread at a time | Limited number of threads at a time |

```mermaid
flowchart LR
    T1["Thread 1"] --> S{{"Semaphore<br/>3 permits"}}
    T2["Thread 2"] --> S
    T3["Thread 3"] --> S
    T4["Thread 4<br/>waits"] -. no permit left .-> S
    S --> R[("Limited<br/>resource")]
    classDef ok fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef wait fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef sem fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    classDef res fill:#fef3c7,stroke:#d97706,color:#78350f
    class T1,T2,T3 ok
    class T4 wait
    class S sem
    class R res
```

```java
Semaphore semaphore = new Semaphore(3);   // 3 permits

Runnable r = new Runnable() {
    @Override
    public void run() {
        try {
            semaphore.acquire();
        } catch (InterruptedException e) {
            System.out.println("Interrupted");
            return;   // no permit taken, so nothing to release
        }
        try {
            int number = PrimeNumberUtil.calculatePrime(n);
            System.out.println("Result: " + number);
        } finally {
            semaphore.release();
        }
    }
};
```


---

## 18. Fork Join framework

Designed for work that can be broken into smaller pieces **recursively**.

```mermaid
flowchart TB
    A["Task"] -->|fork| B["Task"]
    A -->|fork| C["Task"]
    B -->|fork| D["Task"]
    B -->|fork| E["Task"]
    C -->|fork| F["Task"]
    C -->|fork| G["Task"]
    classDef big fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    classDef mid fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef small fill:#dcfce7,stroke:#16a34a,color:#14532d
    class A big
    class B,C mid
    class D,E,F,G small
```

**Problems it solves** (one thread per task)
- Too many thread instances.
- Existing mechanism is too resource intensive.
- Need something lightweight.

| Part | What it is |
|---|---|
| `ForkJoinPool` | Special implementation of `ExecutorService` for this specific use case |
| `ForkJoinTask` | Special type of task designed to run in a `ForkJoinPool` |

**Steps**
1. Create an implementation of `ForkJoinTask`.
2. Get an instance of `ForkJoinPool`.
3. Submit an instance of the `ForkJoinTask` implementation to the `ForkJoinPool`.

### Example code: sum of an array

```java
import java.util.concurrent.ForkJoinPool;
import java.util.concurrent.RecursiveTask;

// Step 1: create the task
class SumTask extends RecursiveTask<Long> {
    private static final int LIMIT = 1000;
    private final int[] numbers;
    private final int start;
    private final int end;

    SumTask(int[] numbers, int start, int end) {
        this.numbers = numbers;
        this.start = start;
        this.end = end;
    }

    @Override
    protected Long compute() {
        if (end - start <= LIMIT) {          // small enough: do the work
            long sum = 0;
            for (int i = start; i < end; i++) {
                sum += numbers[i];
            }
            return sum;
        }
        int mid = start + (end - start) / 2; // too big: split in two
        SumTask left = new SumTask(numbers, start, mid);
        SumTask right = new SumTask(numbers, mid, end);
        left.fork();                         // run left in the pool
        long rightSum = right.compute();     // run right in this thread
        return left.join() + rightSum;       // wait for left, then combine
    }
}

public class ForkJoinDemo {
    public static void main(String[] args) {
        int[] numbers = new int[10_000];
        for (int i = 0; i < numbers.length; i++) {
            numbers[i] = i + 1;
        }
        ForkJoinPool pool = ForkJoinPool.commonPool();                     // Step 2
        long sum = pool.invoke(new SumTask(numbers, 0, numbers.length));   // Step 3
        System.out.println("Sum: " + sum);   // Sum: 50005000
    }
}
```

---


