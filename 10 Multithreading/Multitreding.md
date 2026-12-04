# Java Multithreading Notes

[Overview](#overview) | [Creating Threads](#creating-threads) | [Thread Methods](#thread-methods) | [Thread Priority & Daemon](#thread-priority--daemon-threads) | [Thread Life Cycle](#thread-life-cycle) | [Synchronization & Race Conditions](#synchronization--race-conditions) | [Thread Communication](#thread-intercommunication) | [ThreadGroup](#threadgroup-concept) | [Thread Pooling & ExecutorService](#thread-pooling--executorservice) | [Volatile Keyword](#volatile-keyword) | [Modern Concurrency APIs](#modern-concurrency-apis) | [Interview Cheat Sheet](#interview-cheat-sheet)

---

## Overview

### 1. What is a Process?

A **process** is an independent program currently executing in memory (RAM).

- Each process has its own separate memory space and OS resources.
- Processes are **heavyweight** because creating and switching between them requires significant memory and OS overhead.
- **Examples:** Browser, VS Code, Music Player.

### 2. What is a Thread?

A **thread** is the smallest unit of execution inside a process (a sub-part of a process, also called a **lightweight process**).

- Multiple threads inside the same process **share the same memory** (Heap and Method Area) while keeping their own Stack and Program Counter.
- **Example (Browser):** One thread loads the page, another plays video, another handles mouse clicks.

### 3. What is Multithreading?

**Multithreading** is the concurrent execution of two or more threads inside a single process to utilize the CPU's idle time efficiently.

- Multithreading is fundamentally an **Operating System concept**; Java provides built-in language and API support to implement it.
- **Benefits:** Better CPU utilization, faster execution, improved UI/server responsiveness, background task execution.
- **Trade-off:** Requires careful synchronization when threads share mutable data.

### 4. Can we create a Java program without a thread?

**No.** Every Java program starts with at least one default thread created by the JVM called the **`main` thread** (with default priority `5`).

```java
public class MainThreadDemo {
    public static void main(String[] args) {
        Thread t = Thread.currentThread();
        System.out.println("Default Thread: " + t.getName());     // main
        System.out.println("Default Priority: " + t.getPriority()); // 5
    }
}
```

---

## Creating Threads

Java provides two primary ways to create a thread:

1. **Extending the `Thread` class** (`java.lang.Thread`)
2. **Implementing the `Runnable` interface** (`java.lang.Runnable`)

> **Important Point:** `run()` is originally declared in the `Runnable` interface. The `Thread` class itself implements `Runnable`.

### Method 1: Extending `Thread` Class

Steps:
1. Import `java.lang.*` (imported implicitly in every Java file).
2. Create a class that extends `Thread`.
3. Override the `public void run()` method with the thread's logic.
4. Create an object of the subclass and call `start()`.

```java
class First extends Thread {
    @Override
    public void run() {
        for (int i = 1; i <= 5; i++) {
            System.out.printf("First = %d\n", i);
        }
    }
}

public class ThreadClassDemo {
    public static void main(String[] args) {
        First ref = new First();
        ref.start(); // Internally calls run() on a new thread
    }
}
```

### Method 2: Implementing `Runnable` Interface (Preferred)

#### Why is `Runnable` preferred over `Thread`?

- Java does **not** support multiple class inheritance. If your class already extends another class (e.g., `class Student extends Person`), it cannot extend `Thread`, so implementing `Runnable` is the only option.
- It separates the **task** (`Runnable`) from the **runner** (`Thread` / `ExecutorService`), making it cleaner and reusable with thread pools.

#### Important `Thread` Constructors for `Runnable`

- `public Thread()` — default constructor
- `public Thread(Runnable target)` — accepts a `Runnable` implementation
- `public Thread(String name)` — assigns a custom thread name
- `public Thread(Runnable target, String name)` — accepts both `Runnable` and custom name

#### Example Using `Runnable`

```java
class Demo implements Runnable {
    @Override
    public void run() {
        try {
            for (int i = 1; i <= 5; i++) {
                System.out.println(Thread.currentThread().getName() + " -> " + i);
                Thread.sleep(1000);
            }
        } catch (InterruptedException ex) {
            System.out.println("Error: " + ex);
        }
    }
}

public class RunnableDemo {
    public static void main(String[] args) {
        Runnable r = new Demo();
        Thread t = new Thread(r, "Worker-1");
        t.start();
    }
}
```

#### Using Anonymous Inner Class or Lambda Expression (Java 8+)

```java
public class AnonymousAndLambdaThread {
    public static void main(String[] args) {
        // Anonymous inner class
        Thread t1 = new Thread(new Runnable() {
            @Override
            public void run() {
                System.out.println("Running via Anonymous Runnable");
            }
        });

        // Lambda expression (since Runnable is a FunctionalInterface)
        Thread t2 = new Thread(() -> System.out.println("Running via Lambda"), "Lambda-Thread");

        t1.start();
        t2.start();
    }
}
```

### `Thread` Class vs `Runnable` Interface

| Feature | `extends Thread` | `implements Runnable` |
| --- | --- | --- |
| Inheritance | Cannot extend any other class | Can still extend another class |
| Reusability | Tightly couples task and thread | Task can be shared with `Thread` or `ExecutorService` |
| Memory / Design | Creates full `Thread` subclass object | Lightweight task object (preferred in real projects) |

---

## Thread Methods

### Common `Thread` & `Object` Methods

| Method | Class | Purpose |
| --- | --- | --- |
| `start()` | `Thread` | Starts a new thread and invokes `run()` asynchronously |
| `run()` | `Runnable` / `Thread` | Contains thread execution logic (calling directly runs on same thread!) |
| `sleep(long millis)` | `Thread` (static) | Pauses current thread for `millis` ms (does **not** release lock) |
| `join()` / `join(long millis)` | `Thread` | Current thread waits until target thread completes (or timeout) |
| `isAlive()` | `Thread` | Returns `true` if thread is started and not yet terminated |
| `setPriority(int p)` / `getPriority()` | `Thread` | Sets or gets priority (`1` to `10`, default `5`) |
| `setDaemon(boolean)` / `isDaemon()` | `Thread` | Marks or checks if thread is a background daemon thread |
| `interrupt()` | `Thread` | Signals a thread to stop/wake from `sleep`/`wait` |
| `stop()` *(Deprecated)* | `Thread` | Unsafe legacy method to force-kill a thread (removed/throws in modern JDKs) |
| `wait()` / `wait(long millis)` | `Object` | Releases monitor lock and waits until `notify()`/`notifyAll()` |
| `notify()` / `notifyAll()` | `Object` | Wakes one or all waiting threads on the same object monitor |

### 1. `start()` vs `run()`

| `start()` | `run()` |
| --- | --- |
| Registers thread with JVM & creates new call stack | Just a normal method call on the current thread |
| Executes asynchronously | Executes sequentially |
| Can only be called **once** per `Thread` instance (`IllegalThreadStateException` if called twice) | Can be called multiple times like a normal method |

### 2. `sleep(long millis)` Example

Pauses execution of the currently running thread for a specified duration.

```java
class First extends Thread {
    @Override
    public void run() {
        try {
            for (int i = 1; i <= 5; i++) {
                System.out.printf("First = %d\n", i);
                Thread.sleep(2000); // 2 seconds
            }
        } catch (InterruptedException ex) {
            System.out.println("Error: " + ex);
        }
    }
}

class Second extends Thread {
    @Override
    public void run() {
        try {
            for (int i = 1; i <= 10; i++) {
                System.out.printf("Second = %d\n", i);
                Thread.sleep(500); // 0.5 seconds
            }
        } catch (InterruptedException ex) {
            System.out.println("Error: " + ex);
        }
    }
}

public class SleepDemo {
    public static void main(String[] args) {
        new First().start();
        new Second().start();
    }
}
```

### 3. `isAlive()` and `stop()` (vs Safe Interruption)

- `isAlive()` returns `true` after `start()` is called and before the thread finishes (`TERMINATED`).
- `stop()` is **deprecated and unsafe** because it terminates a thread abruptly, potentially leaving shared objects corrupted (in newer JDKs like JDK 21+, calling `stop()` throws `UnsupportedOperationException`).
- **Preferred approach:** Use `interrupt()` or a `volatile boolean` flag to stop a thread gracefully.

```java
class SafeWorker extends Thread {
    @Override
    public void run() {
        for (int i = 1; i <= 5; i++) {
            if (Thread.currentThread().isInterrupted()) {
                System.out.println("Worker stopped safely.");
                break;
            }
            System.out.printf("First = %d | Alive: %b\n", i, isAlive());
            try {
                Thread.sleep(1000);
            } catch (InterruptedException ex) {
                System.out.println("Interrupted during sleep, exiting...");
                break;
            }
        }
    }
}
```

### 4. `join()` Method

`join()` pauses the **current thread** until the thread on which `join()` was called finishes execution.

- **Unconditional `join()`:** `t1.join()` — waits until `t1` completes completely.
- **Conditional `join(long millis)`:** `t1.join(3000)` — waits at most 3 seconds for `t1`, then continues.

#### Why use `join()`?

- When one thread must wait for another thread's result before proceeding.
- When execution order matters in a multi-threaded program.

```java
public class JoinDemo {
    public static void main(String[] args) throws InterruptedException {
        Thread first = new Thread(() -> {
            for (int i = 1; i <= 3; i++) {
                System.out.println("First = " + i);
                try { Thread.sleep(500); } catch (InterruptedException ignored) {}
            }
        });

        Thread second = new Thread(() -> {
            for (int i = 1; i <= 3; i++) {
                System.out.println("Second = " + i);
            }
        });

        first.start();
        first.join(); // main waits here until 'first' finishes!
        second.start();
    }
}
```

---

## Thread Priority & Daemon Threads

### Thread Priority

Thread priority is a **hint** to the OS/JVM thread scheduler (not a strict guarantee across all operating systems).

- Valid range: **`1` to `10`**
- Constants in `Thread` class:
  - `Thread.MIN_PRIORITY` = `1`
  - `Thread.NORM_PRIORITY` = `5` *(default)*
  - `Thread.MAX_PRIORITY` = `10`

```java
class PriorityTask extends Thread {
    @Override
    public void run() {
        for (int i = 1; i <= 3; i++) {
            System.out.println(Thread.currentThread().getName() + " : " + i);
        }
    }
}

public class ThreadPriorityDemo {
    public static void main(String[] args) {
        PriorityTask t1 = new PriorityTask();
        t1.setName("Normal-Thread");
        t1.setPriority(Thread.NORM_PRIORITY);

        PriorityTask t2 = new PriorityTask();
        t2.setName("Min-Thread");
        t2.setPriority(Thread.MIN_PRIORITY);

        PriorityTask t3 = new PriorityTask();
        t3.setName("Max-Thread");
        t3.setPriority(Thread.MAX_PRIORITY);

        t1.start();
        t2.start();
        t3.start();
    }
}
```

### User Thread vs Daemon Thread

A **daemon thread** is a low-priority background service thread (such as the Garbage Collector) that supports user threads.

- Call `t.setDaemon(true)` **before** calling `t.start()` (otherwise `IllegalThreadStateException`).
- The **JVM exits automatically** as soon as all non-daemon (user) threads finish, even if daemon threads are still running.

| Feature | User Thread | Daemon Thread |
| --- | --- | --- |
| Purpose | Core application tasks (e.g., `main`) | Background support (e.g., GC, cleanup) |
| JVM Behavior | JVM waits for all user threads to finish | JVM terminates immediately once user threads exit |

---

## Thread Life Cycle

The **`Thread.State`** enum defines **6 states** in a Java thread's life cycle:

```text
                ┌──────────────────────────────┐
                │             NEW              │  (new Thread())
                └──────────────┬───────────────┘
                               │ start()
                               ▼
    ┌──────────────►     RUNNABLE       ◄──────────────────┐
    │               (Ready / Running)                      │
    │                 │     │     │                        │
    │   wait()/join() │     │     │ sleep(t)/wait(t)/      │ lock acquired /
    │                 ▼     │     │ join(t)                │ notify() /
    │             WAITING   │     ▼                        │ timeout expires
    │                       │  TIMED_WAITING               │
    │     waiting for lock  ▼                              │
    └──────────────────  BLOCKED  ─────────────────────────┘
                            │
                            │ run() completes or uncaught exception
                            ▼
                       TERMINATED
```

1. **`NEW`**: Thread object created (`new Thread()`), `start()` not yet called.
2. **`RUNNABLE`**: After `start()`; thread is either executing or ready for the scheduler to allocate CPU time (Java does not have a separate `RUNNING` enum constant).
3. **`BLOCKED`**: Waiting to acquire a monitor lock currently held by another thread (`synchronized`).
4. **`WAITING`**: Waiting indefinitely (`wait()`, `join()` without timeout) until notified or target completes.
5. **`TIMED_WAITING`**: Waiting for a fixed time (`Thread.sleep(ms)`, `wait(ms)`, `join(ms)`).
6. **`TERMINATED`**: Execution completed normally or ended due to an uncaught exception.

### Observing `Thread.State` in Code

```java
public class ThreadStateDemo {
    public static void main(String[] args) throws InterruptedException {
        Thread t = new Thread(() -> {
            try {
                Thread.sleep(500);
            } catch (InterruptedException ignored) {}
        });

        System.out.println("After creation: " + t.getState()); // NEW
        t.start();
        System.out.println("After start():  " + t.getState()); // RUNNABLE

        Thread.sleep(100);
        System.out.println("During sleep(): " + t.getState()); // TIMED_WAITING

        t.join();
        System.out.println("After finish:   " + t.getState()); // TERMINATED
    }
}
```

---

## Synchronization & Race Conditions

### Asynchronization vs Synchronization

When two or more threads share a **single resource** (an object in memory, file, bank account, or database connection):

- **Asynchronization (Unsynchronized):** Multiple threads access the shared resource simultaneously without coordination. Fast, but causes **race conditions** and **data inconsistency**.
- **Synchronization:** Only **one thread at a time** can execute the critical section using that resource's monitor lock; other threads wait in the `BLOCKED` state until the lock is released.

#### Example: Asynchronized vs Synchronized `Table`

```java
class Table {
    // Remove 'synchronized' to see interleaved (asynchronized) output
    public synchronized void showTable(int x) {
        try {
            for (int i = 1; i <= 5; i++) {
                System.out.printf("%d X %d = %d\n", i, x, i * x);
                Thread.sleep(300);
            }
        } catch (InterruptedException ex) {
            System.out.println("Error: " + ex);
        }
    }
}

public class TableSyncDemo {
    public static void main(String[] args) {
        Table t = new Table();
        Thread t1 = new Thread(() -> t.showTable(2));
        Thread t2 = new Thread(() -> t.showTable(3));
        t1.start();
        t2.start();
    }
}
```

### Race Condition & Data Inconsistency

A **race condition** occurs when multiple threads read and modify shared mutable data concurrently, making the final result depend on thread execution timing.

**Scenario:** Bank account starts with `$100`.
- `Dep` thread reads `100`, plans to write `100 + 50 = 150`.
- Before `Dep` writes, `Wid` thread reads `100`, plans to write `100 - 50 = 50`.
- Whichever writes last overwrites the other's update → **lost update / data inconsistency!**

```java
class BankAccount {
    private int balance = 100;

    // Add 'synchronized' here to fix the race condition!
    public synchronized void updateBalance(int amount) {
        int temp = balance;
        System.out.println(Thread.currentThread().getName() + " read balance: " + balance);
        temp = temp + amount;
        try { Thread.sleep(100); } catch (InterruptedException ignored) {}
        balance = temp;
        System.out.println(Thread.currentThread().getName() + " wrote new balance: " + balance);
    }

    public int getBalance() { return balance; }
}

public class RaceConditionDemo {
    public static void main(String[] args) throws InterruptedException {
        BankAccount account = new BankAccount();

        Thread deposit = new Thread(() -> account.updateBalance(50), "Dep");
        Thread withdraw = new Thread(() -> account.updateBalance(-50), "Wid");

        deposit.start();
        withdraw.start();
        deposit.join();
        withdraw.join();

        System.out.println("Final balance: " + account.getBalance()); // With synchronized: always 100
    }
}
```

### Synchronized Method vs Synchronized Block

- **Synchronized Method:** Locks the entire method on `this` (or `ClassName.class` for `static synchronized` methods).
- **Synchronized Block:** Locks **only the critical section** (`synchronized (lockObject) { ... }`), allowing non-critical code (like preparing data) to run concurrently for better performance.

```java
class Printer {
    void printDocument(String document) {
        // Non-critical work can run in parallel
        System.out.println(Thread.currentThread().getName() + " preparing: " + document);

        // Only actual printing is synchronized
        synchronized (this) {
            System.out.println(Thread.currentThread().getName() + " printing:  " + document);
            try { Thread.sleep(500); } catch (InterruptedException ignored) {}
        }
    }
}

public class SyncBlockDemo {
    public static void main(String[] args) {
        Printer printer = new Printer();
        new Thread(() -> printer.printDocument("First.doc"), "FIRST").start();
        new Thread(() -> printer.printDocument("Second.doc"), "SECOND").start();
    }
}
```

### Deadlock

**Deadlock** occurs when two or more threads wait forever for locks held by each other:
- Thread A holds `Lock1` and waits for `Lock2`.
- Thread B holds `Lock2` and waits for `Lock1`.

**How to avoid Deadlock:**
1. Acquire locks in a **consistent global order** across all threads.
2. Avoid unnecessary nested locks.
3. Use `ReentrantLock.tryLock(timeout, unit)` so threads don't wait forever.

---

## Thread Intercommunication

**Thread intercommunication** allows synchronized threads to coordinate by sending signals using `Object` class methods:

- `wait()` — releases the monitor lock and pauses until notified (**unconditional wait**).
- `wait(long millis)` — pauses up to `millis` ms or until notified (**conditional wait**).
- `notify()` — wakes **one** waiting thread on that object's monitor.
- `notifyAll()` — wakes **all** waiting threads on that object's monitor.

> **Rule:** `wait()`, `notify()`, and `notifyAll()` belong to **`Object`** (not `Thread`) and **must be called inside a `synchronized` context** (otherwise `IllegalMonitorStateException` is thrown). Always check wait conditions inside a `while` loop to guard against spurious wakeups.

### Example: Pause & Resume Using `wait()` and `notifyAll()`

```java
import java.util.Scanner;

class TableController {
    private boolean paused = false;

    public synchronized void showTable(int x) {
        try {
            for (int i = 1; i <= 10; i++) {
                System.out.printf("%d X %d = %d\n", i, x, i * x);
                if (i == 5) {
                    paused = true;
                    while (paused) {
                        wait(); // releases lock and waits
                    }
                }
                Thread.sleep(500);
            }
        } catch (InterruptedException ex) {
            System.out.println("Error: " + ex);
        }
    }

    public synchronized void recallThreads() {
        paused = false;
        notifyAll(); // wakes all waiting threads
    }
}

public class WaitNotifyDemo {
    public static void main(String[] args) {
        TableController table = new TableController();
        new Thread(() -> table.showTable(2)).start();
        new Thread(() -> table.showTable(3)).start();

        Scanner sc = new Scanner(System.in);
        while (true) {
            String cmd = sc.nextLine();
            if (cmd.equalsIgnoreCase("restart")) {
                table.recallThreads();
            } else if (cmd.equalsIgnoreCase("stop")) {
                System.exit(0);
            }
        }
    }
}
```

### `wait()` vs `sleep()`

| Feature | `wait()` | `sleep()` |
| --- | --- | --- |
| Defined In | `java.lang.Object` | `java.lang.Thread` (static) |
| Lock Behavior | **Releases** the monitor lock | **Does NOT release** the lock |
| Context Required | Must be inside `synchronized` block/method | Can be called anywhere |
| Purpose | Inter-thread communication | Delay / pause execution |
| Wake-up | `notify()` / `notifyAll()` (or timeout) | Timeout expires (or `interrupt()`) |

---

## `ThreadGroup` Concept

`ThreadGroup` allows grouping multiple threads into a single tree-like unit to inspect active counts, set max priority, or interrupt all threads in the group together.

```java
public class ThreadGroupDemo {
    public static void main(String[] args) {
        ThreadGroup group = new ThreadGroup("WorkerGroup");

        Runnable task = () -> {
            System.out.println(Thread.currentThread().getName() + " in " +
                    Thread.currentThread().getThreadGroup().getName());
            try { Thread.sleep(500); } catch (InterruptedException ignored) {}
        };

        Thread t1 = new Thread(group, task, "T1");
        Thread t2 = new Thread(group, task, "T2");
        t1.start();
        t2.start();

        System.out.println("Active threads in group: " + group.activeCount());
    }
}
```

> **Note:** `ThreadGroup` is an older Java 1.0 API and is rarely used in modern code; **`ExecutorService`** is preferred for managing groups of threads.

---

## Thread Pooling & `ExecutorService`

### What is Thread Pooling?

A **thread pool** maintains a collection of reusable worker threads. Instead of creating a new thread per task:

1. Submitted tasks go into a **work queue**.
2. Idle worker threads pick tasks from the queue and execute them.
3. Once a task finishes, the thread returns to the pool to handle the next task.

### Advantages of Thread Pooling

- **Saves thread creation overhead** (no repeated allocation of stack, program counter, OS thread).
- **Removes manual lifecycle management** complexity.
- **Improves performance and stability** by bounding active threads and preventing excessive context switching or `OutOfMemoryError`.

### `ThreadPoolExecutor` Parameters

```java
public ThreadPoolExecutor(
    int corePoolSize,
    int maximumPoolSize,
    long keepAliveTime,
    TimeUnit unit,
    BlockingQueue<Runnable> workQueue,
    ThreadFactory threadFactory,
    RejectedExecutionHandler handler
)
```

| Parameter | Description |
| --- | --- |
| `corePoolSize` | Minimum number of threads kept alive in the pool (even when idle) |
| `maximumPoolSize` | Maximum threads allowed when the work queue is full |
| `keepAliveTime` + `unit` | Time idle threads above `corePoolSize` wait before terminating |
| `workQueue` | Queue holding pending tasks: bounded (`ArrayBlockingQueue`) or unbounded (`LinkedBlockingQueue`) |
| `threadFactory` | Customizes thread creation (custom names, priority, daemon flag) |
| `handler` | `RejectedExecutionHandler` invoked when both pool and queue are full |

### Executor Lifecycle

1. **Running:** Accepts new tasks via `execute()` / `submit()`.
2. **Shutting Down (`shutdown()`):** Stops accepting new tasks, finishes already submitted/queued tasks, then terminates.
3. **Force Stop (`shutdownNow()`):** Stops accepting new tasks, attempts to interrupt running tasks, and returns queued tasks.
4. **Terminated:** All tasks completed and worker threads stopped (`executor.isTerminated() == true`).

### Example 1: Custom `ThreadPoolExecutor`

```java
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicInteger;

public class CustomThreadPoolDemo {
    public static void main(String[] args) {
        AtomicInteger threadCount = new AtomicInteger(1);

        ThreadFactory customFactory = r -> {
            Thread t = new Thread(r);
            t.setName("MyPool-Worker-" + threadCount.getAndIncrement());
            return t;
        };

        RejectedExecutionHandler customRejection = (r, executor) ->
                System.out.println("Task rejected because pool and queue are full!");

        ThreadPoolExecutor executor = new ThreadPoolExecutor(
                2,                       // corePoolSize
                4,                       // maximumPoolSize
                5L, TimeUnit.SECONDS,    // keepAliveTime
                new ArrayBlockingQueue<>(2),
                customFactory,
                customRejection
        );

        for (int i = 1; i <= 8; i++) {
            final int taskId = i;
            executor.execute(() -> {
                System.out.println(Thread.currentThread().getName() + " executing task " + taskId);
                try { Thread.sleep(500); } catch (InterruptedException ignored) {}
            });
        }

        executor.shutdown();
    }
}
```

### Example 2: Banking Transactions Simulation (`ExecutorService`)

```java
import java.util.*;
import java.util.concurrent.*;

class Account {
    private final int accountId;
    private int balance;

    public Account(int accountId, int initialBalance) {
        this.accountId = accountId;
        this.balance = initialBalance;
    }

    public synchronized void deposit(int amount) {
        balance += amount;
        System.out.println("Account " + accountId + ": deposit " + amount + ", New Balance: " + balance);
    }

    public synchronized void withdraw(int amount) {
        if (amount <= balance) {
            balance -= amount;
            System.out.println("Account " + accountId + ": withdraw " + amount + ", New Balance: " + balance);
        } else {
            System.out.println("Account " + accountId + ": insufficient funds");
        }
    }

    public int getAccountId() { return accountId; }
    public int getBalance() { return balance; }
}

class Transaction implements Runnable {
    private final Account account;
    private final boolean isDeposit;
    private final int amount;

    public Transaction(Account account, boolean isDeposit, int amount) {
        this.account = account;
        this.isDeposit = isDeposit;
        this.amount = amount;
    }

    @Override
    public void run() {
        if (isDeposit) account.deposit(amount);
        else account.withdraw(amount);
    }
}

public class BankingSystemApplication {
    public static void main(String[] args) throws InterruptedException {
        List<Account> accounts = new ArrayList<>();
        for (int i = 1; i <= 3; i++) {
            accounts.add(new Account(i, 1000));
        }

        ExecutorService executor = Executors.newFixedThreadPool(5);
        Random random = new Random();

        for (int i = 1; i <= 20; i++) {
            Account account = accounts.get(random.nextInt(3));
            boolean isDeposit = random.nextBoolean();
            int amount = random.nextInt(500) + 1;
            executor.submit(new Transaction(account, isDeposit, amount));
        }

        executor.shutdown();
        executor.awaitTermination(20, TimeUnit.SECONDS);

        System.out.println("Final balances:");
        for (Account ac : accounts) {
            System.out.println("Account " + ac.getAccountId() + " -> " + ac.getBalance());
        }
    }
}
```

### Common `Executors` Factory Methods

- `Executors.newFixedThreadPool(n)` — fixed number of threads
- `Executors.newCachedThreadPool()` — creates threads on demand, reuses idle ones
- `Executors.newSingleThreadExecutor()` — single worker thread (sequential task execution)
- `Executors.newScheduledThreadPool(n)` — schedules delayed or periodic tasks

---

## `volatile` Keyword

### What is `volatile`?

`volatile` is a variable modifier that guarantees **visibility** of changes across threads:

- Without `volatile`, each CPU core/thread may cache a variable locally in its CPU cache, so updates made by one thread may not be immediately visible to another thread reading from its stale cache.
- Marking a variable `volatile` forces reads and writes directly against **main memory (RAM)** (and prevents instruction reordering).

```text
Without volatile:
Thread 1 (Admin) ──► updates accountActive = false in CPU Cache 1 (stale in RAM / Cache 2!)
Thread 2 (Customer) ──► keeps reading accountActive = true from CPU Cache 2 (infinite loop!)

With volatile:
Thread 1 (Admin) ──► writes accountActive = false directly to Main Memory (RAM)
Thread 2 (Customer) ──► reads latest accountActive = false from Main Memory (stops immediately!)
```

### Example: Account Freeze Flag Using `volatile`

```java
class VolatileBankAccount {
    volatile boolean accountActive = true;

    public void withdraw() {
        try {
            while (accountActive) {
                System.out.println(Thread.currentThread().getName() + " withdrawing money");
                Thread.sleep(500);
            }
            System.out.println(Thread.currentThread().getName() + " stopped: account is frozen");
        } catch (InterruptedException ex) {
            System.out.println("Error: " + ex);
        }
    }

    public void freezeAccount() {
        System.out.println("Admin is freezing the account...");
        accountActive = false;
    }
}

public class VolatileApp {
    public static void main(String[] args) {
        VolatileBankAccount account = new VolatileBankAccount();

        Thread customer = new Thread(account::withdraw, "Customer");
        Thread admin = new Thread(() -> {
            try {
                Thread.sleep(2000);
                account.freezeAccount();
            } catch (InterruptedException ignored) {}
        }, "BankAdmin");

        customer.start();
        admin.start();
    }
}
```

### `synchronized` vs `volatile`

| Feature | `synchronized` | `volatile` |
| --- | --- | --- |
| Guarantees | Mutual exclusion + Visibility | Visibility only (not atomicity) |
| Locking | Acquires monitor lock | Lock-free |
| Compound Operations (`count++`) | Thread-safe | **Not** thread-safe (use `AtomicInteger` or `synchronized`) |
| Applied To | Methods and blocks | Variables only |

---

## Modern Concurrency APIs

### 1. `Callable` & `Future`

Unlike `Runnable` (`void run()`), `Callable<V>` has `V call() throws Exception`, allowing tasks to **return a value** and **throw checked exceptions**.

```java
ExecutorService service = Executors.newSingleThreadExecutor();
Callable<Integer> task = () -> 10 + 20;
Future<Integer> future = service.submit(task);

Integer result = future.get(); // blocks until result is ready -> 30
service.shutdown();
```

### 2. `CompletableFuture` (Java 8+)

Supports non-blocking asynchronous pipelines with chaining (`thenApply`, `thenAccept`, `exceptionally`):

```java
CompletableFuture.supplyAsync(() -> "Hello")
        .thenApply(s -> s + " World")
        .thenAccept(System.out::println);
```

### 3. `ReentrantLock`

Explicit lock offering `tryLock()`, timed lock acquisition, and fairness policies. **Always unlock in a `finally` block.**

```java
ReentrantLock lock = new ReentrantLock();
lock.lock();
try {
    // critical section
} finally {
    lock.unlock();
}
```

### 4. Other Essential Utilities

| Utility | Purpose |
| --- | --- |
| `AtomicInteger` / `AtomicLong` | Lock-free atomic counters (`incrementAndGet()`) |
| `ConcurrentHashMap` | Thread-safe high-concurrency map |
| `Semaphore` | Limits concurrent access using a fixed number of permits (`acquire()` / `release()`) |
| `CountDownLatch` | One-time gate: threads `await()` until counter hits `0` via `countDown()` |
| `CyclicBarrier` | Reusable sync point where a group of threads wait for each other (`await()`) |
| `ForkJoinPool` | Work-stealing pool for recursive divide-and-conquer tasks |

---

## Interview Cheat Sheet

### Quick Comparisons

1. **Process vs Thread:** Process = independent program with separate memory (heavyweight); Thread = lightweight sub-unit sharing process memory.
2. **`Thread` vs `Runnable`:** `Runnable` is preferred because Java supports single class inheritance and separates task from thread execution.
3. **`start()` vs `run()`:** `start()` creates a new thread; `run()` executes synchronously like a normal method call.
4. **`sleep()` vs `wait()`:** `sleep()` (`Thread`) pauses without releasing the lock; `wait()` (`Object`) releases the monitor lock inside a `synchronized` block.
5. **`notify()` vs `notifyAll()`:** `notify()` wakes one waiting thread; `notifyAll()` wakes all waiting threads.
6. **`synchronized` Method vs Block:** Block locks only the critical section, improving performance.
7. **`volatile` vs `synchronized`:** `volatile` gives visibility for flags (`boolean`); `synchronized` gives atomicity + visibility.
8. **`Runnable` vs `Callable`:** `Runnable` returns `void` and cannot throw checked exceptions; `Callable<V>` returns `V` and can throw checked exceptions.
9. **`CountDownLatch` vs `CyclicBarrier`:** `CountDownLatch` is one-time use (wait for count to hit 0); `CyclicBarrier` is reusable (threads wait for each other).

### Final Revision Points

- Every Java program runs on at least one thread: the `main` thread.
- Thread life cycle states: `NEW → RUNNABLE → BLOCKED / WAITING / TIMED_WAITING → TERMINATED`.
- Avoid `Thread.stop()` (deprecated/unsafe); use `interrupt()` or a `volatile` flag.
- Use `join()` when one thread must wait for another thread to finish.
- Synchronization prevents **race conditions** and **data inconsistency** on shared resources.
- Prefer **`ExecutorService`**, **`ThreadPoolExecutor`**, **`CompletableFuture`**, and **`java.util.concurrent`** collections over manually spawning raw threads in production.
