# Exception Handling in Java

[Overview](#overview) | [Exception Hierarchy](#exception-hierarchy) | [Types of Exceptions](#types-of-exceptions) | [5 Keywords](#the-5-exception-handling-keywords) | [Common Exceptions](#common-built-in-exceptions) | [User-Defined Exceptions](#user-defined-custom-exceptions) | [Try-with-Resources](#try-with-resources-java-7) | [Rules & Comparisons](#important-rules--comparisons) | [Interview Questions](#interview-questions) | [Final Revision Points](#final-revision-points) 

---

## Overview

### What is an Exception?

An **exception** is an unexpected event that occurs during **program execution (runtime)** and disrupts the normal flow of the program.

### What is Exception Handling?

**Exception handling** is a mechanism to detect runtime problems, handle them gracefully, and prevent abnormal termination of the program.

**Goals of Exception Handling:**

- Detect and handle runtime errors cleanly
- Maintain normal program flow for the rest of the application
- Provide meaningful error messages to users/logs
- Perform resource cleanup (closing files, DB connections, scanners)

### How the JVM Handles an Exception

```text
Exception occurs in method()
        │
        ▼
JVM creates an Exception object (type, message, stack trace)
        │
        ▼
Is there a matching try-catch in method()?
   ├── Yes ──► Control jumps to catch block (handled)
   └── No  ──► Exception propagates up the call stack to caller
                    │
                    ▼
           If main() also does not handle it:
           Default Exception Handler prints stack trace & terminates program
```

---

## Exception Hierarchy

At the top of the hierarchy is **`java.lang.Throwable`**:

- Every error and exception in Java is a subclass of `Throwable`.
- Only subclasses of `Throwable` can be thrown using `throw` or caught using `catch`.

```text
java.lang.Object
    └── java.lang.Throwable
            ├── java.lang.Error (Unchecked — JVM / System failures)
            │       ├── OutOfMemoryError
            │       ├── StackOverflowError
            │       └── VirtualMachineError
            │
            └── java.lang.Exception
                    ├── Checked Exceptions (Compile-time checked)
                    │       ├── IOException
                    │       ├── SQLException
                    │       ├── ClassNotFoundException
                    │       └── InterruptedException
                    │
                    └── java.lang.RuntimeException (Unchecked — Runtime)
                            ├── ArithmeticException
                            ├── NullPointerException
                            ├── ArrayIndexOutOfBoundsException
                            ├── StringIndexOutOfBoundsException
                            ├── NumberFormatException
                            ├── NegativeArraySizeException
                            └── InputMismatchException
```

---

## Types of Exceptions

### 1. Checked Exceptions

- **Checked by the compiler at compile time** (they still *occur* at runtime, but the compiler forces you to handle them).
- Must either be caught using `try-catch` or declared using `throws`.
- Direct subclasses of `Exception` (excluding `RuntimeException`).
- **Examples:** `IOException`, `FileNotFoundException`, `SQLException`, `ClassNotFoundException`, `InterruptedException`.

### 2. Unchecked Exceptions (`RuntimeException`)

- **Not checked by the compiler** at compile time; detected only at runtime.
- Subclasses of `RuntimeException`.
- Usually caused by programming mistakes (dividing by zero, null reference, invalid array index).
- **Examples:** `ArithmeticException`, `NullPointerException`, `ArrayIndexOutOfBoundsException`, `NumberFormatException`.

### 3. Errors (`java.lang.Error`)

- Serious **system/JVM-level failures** that an application should not try to catch or recover from.
- Also unchecked at compile time.
- **Examples:** `OutOfMemoryError`, `StackOverflowError`, `NoClassDefFoundError`.

### Comparison Table

| Feature | Checked Exception | Unchecked Exception | Error |
| --- | --- | --- | --- |
| Base Class | `Exception` (not `RuntimeException`) | `RuntimeException` | `Error` |
| Compile-time Check | Yes (mandatory handling) | No | No |
| Recoverable? | Yes | Usually yes (fix logic / catch) | No (JVM/system failure) |
| Examples | `IOException`, `SQLException` | `NullPointerException`, `ArithmeticException` | `OutOfMemoryError`, `StackOverflowError` |

---

## The 5 Exception Handling Keywords

Java provides 5 keywords for exception handling: **`try`**, **`catch`**, **`finally`**, **`throw`**, and **`throws`**.

### 1. `try`

Contains the risky code that might throw an exception. A `try` block must be followed by at least one `catch` block, a `finally` block, or both.

```java
try {
    int a = 10 / 0;
}
```

### 2. `catch`

Catches and handles the exception thrown inside the `try` block.

```java
catch (ArithmeticException e) {
    System.out.println("Cannot divide by zero: " + e.getMessage());
}
```

#### Multiple `catch` Blocks & Ordering Rule

A single `try` block can have multiple `catch` blocks.

> **Important Rule:** Always place **child (specific) exceptions before parent (general) exceptions**. Putting `catch (Exception e)` before `catch (ArithmeticException e)` causes a **compile-time error** (unreachable catch block).

```java
try {
    int[] arr = new int[3];
    arr[5] = 10 / 0;
} catch (ArithmeticException e) {
    System.out.println("Arithmetic error: " + e.getMessage());
} catch (ArrayIndexOutOfBoundsException e) {
    System.out.println("Array index error: " + e.getMessage());
} catch (Exception e) {
    System.out.println("General error: " + e.getMessage());
}
```

#### Multi-Catch Block (Java 7+)

Handle multiple unrelated exceptions in a single `catch` block using `|`:

```java
try {
    // risky code
} catch (ArithmeticException | NullPointerException e) {
    System.out.println("Handled: " + e);
}
```

*(Note: Exceptions in a multi-catch cannot have a parent-child relationship, and the parameter `e` is implicitly `final`.)*

---

### 3. `finally`

The `finally` block **always executes** whether an exception occurs or not, and whether it is caught or not. It is used for cleanup (closing files, database connections, releasing locks).

> **Key Note:** `finally` does **not** handle exceptions — it only guarantees cleanup code execution.

#### `try-catch-finally` Order

Order must always be: **`try` → `catch` → `finally`**.

```java
import java.util.*;

public class TryCatchFinallyDemo {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        try {
            System.out.print("Enter two numbers: ");
            int a = sc.nextInt();
            int b = sc.nextInt();
            int c = a / b;
            System.out.println("Division is: " + c);
        } catch (ArithmeticException ex) {
            System.out.println("Error: Cannot divide by zero");
        } finally {
            sc.close();
            System.out.println("finally block always executes");
        }
    }
}
```

#### When does `finally` NOT execute?

1. `System.exit(0)` (or non-zero) is called before or inside `try`/`catch`.
2. The JVM crashes (`Runtime.getRuntime().halt()`, fatal OS signal, power loss).
3. An infinite loop or deadlock inside `try` or `catch` never finishes.
4. A daemon thread terminates when all non-daemon threads finish.

---

### 4. `throw`

Used inside a method or block to **explicitly create and throw a single exception object** (built-in or user-defined).

```java
public class ThrowDemo {
    static void checkAge(int age) {
        if (age < 18) {
            throw new IllegalArgumentException("Age must be 18 or above");
        }
        System.out.println("Eligible");
    }

    public static void main(String[] args) {
        checkAge(15);
    }
}
```

---

### 5. `throws`

Used in a **method signature** to declare that the method might throw one or more exceptions, delegating responsibility to the **caller** of that method. Primarily required for **checked exceptions**.

```java
import java.io.*;

public class ThrowsDemo {

    // Declares checked exception to the caller
    static void readFile(String path) throws IOException {
        FileReader fr = new FileReader(path);
        fr.close();
    }

    public static void main(String[] args) {
        try {
            readFile("data.txt");
        } catch (IOException ex) {
            System.out.println("Handled in main: " + ex.getMessage());
        }
    }
}
```

---

### `throw` vs `throws`

| Feature | `throw` | `throws` |
| --- | --- | --- |
| Purpose | Explicitly throws an exception object | Declares exceptions a method may pass to its caller |
| Location | Inside a method or block | In the method signature |
| Followed By | An exception **instance** (`new ...`) | Exception **class name(s)** |
| Count | Throws **one** exception at a time | Can declare **multiple** exceptions (`throws IOException, SQLException`) |
| Typical Use | Triggering custom/validation errors | Propagating checked exceptions |

---

## Common Built-in Exceptions

### 1. `ArithmeticException` (Unchecked)

Occurs on illegal arithmetic operations such as integer division by zero (`10 / 0`).

```java
import java.util.*;

public class ArithmeticDemo {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.print("Enter two numbers: ");
        int a = sc.nextInt();
        int b = sc.nextInt();

        try {
            int c = a / b;
            System.out.println("Division: " + c);
        } catch (ArithmeticException ex) {
            System.out.println("Error: " + ex.getMessage());
        }

        System.out.println("Program continues normally...");
    }
}
```

### 2. `NullPointerException` (Unchecked)

Occurs when calling a method or accessing a field/index on a `null` reference.

```java
public class NullPointerDemo {
    static int[] a; // null by default

    public static void main(String[] args) {
        try {
            a[0] = 100;
            System.out.println(a[0]);
        } catch (NullPointerException ex) {
            System.out.println("Object/array is null: " + ex);
        }
    }
}
```

### 3. `ArrayIndexOutOfBoundsException` (Unchecked)

Occurs when accessing an array index `< 0` or `>= array.length`.

```java
public class ArrayIndexDemo {
    public static void main(String[] args) {
        try {
            int[] a = new int[2]; // valid indices: 0, 1
            a[0] = 100;
            a[1] = 200;
            a[2] = 300; // invalid index
        } catch (ArrayIndexOutOfBoundsException ex) {
            System.out.println("Array limit crossed: " + ex.getMessage());
        }
    }
}
```

### 4. `StringIndexOutOfBoundsException` (Unchecked)

Occurs when accessing an invalid index in a `String` (e.g., `charAt()` or `substring()`).

```java
public class StringIndexDemo {
    public static void main(String[] args) {
        try {
            String s = "Java";
            System.out.println(s.charAt(10));
        } catch (StringIndexOutOfBoundsException ex) {
            System.out.println("Invalid index for string: " + ex.getMessage());
        }
    }
}
```

### 5. `NumberFormatException` (Unchecked)

Occurs when converting a non-numeric `String` into a number (`Integer.parseInt`, `Double.parseDouble`).

```java
public class NumberFormatDemo {
    public static void main(String[] args) {
        try {
            String s = "1234abc";
            int val = Integer.parseInt(s);
            System.out.println(val);
        } catch (NumberFormatException ex) {
            System.out.println("Invalid number format: " + ex.getMessage());
        }
    }
}
```

### 6. `NegativeArraySizeException` (Unchecked)

Occurs when creating an array with a negative size.

```java
public class NegativeArrayDemo {
    public static void main(String[] args) {
        try {
            int size = -5;
            int[] arr = new int[size];
        } catch (NegativeArraySizeException ex) {
            System.out.println("Array size cannot be negative");
        }
    }
}
```

### 7. `InputMismatchException` (Unchecked)

Occurs when `Scanner` receives input of a different type than expected (e.g., typing `"abc"` for `sc.nextInt()`).

---

## User-Defined (Custom) Exceptions

### Why Create a Custom Exception?

- No built-in exception matches the business rule.
- Need meaningful domain-specific error names and messages (e.g., `VoterException`, `InsufficientBalanceException`, `ResourceNotFoundException`).

### How to Create

- Extend **`RuntimeException`** → creates an **unchecked** custom exception.
- Extend **`Exception`** → creates a **checked** custom exception (caller must handle or declare `throws`).

### Example 1: Custom Unchecked Exception (`extends RuntimeException`)

```java
import java.util.*;

class VoterException extends RuntimeException {
    public VoterException(String msg) {
        super(msg);
    }
}

public class VoterTest {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.print("Enter age: ");
        int age = sc.nextInt();

        try {
            if (age < 18) {
                throw new VoterException("You are not eligible for voting");
            }
            System.out.println("You can vote");
        } catch (VoterException ex) {
            System.out.println("Custom Exception: " + ex.getMessage());
        }
    }
}
```

### Example 2: Custom Checked Exception (`extends Exception`)

```java
class InsufficientBalanceException extends Exception {
    public InsufficientBalanceException(String msg) {
        super(msg);
    }
}

class BankAccount {
    private double balance = 1000;

    void withdraw(double amount) throws InsufficientBalanceException {
        if (amount > balance) {
            throw new InsufficientBalanceException("Insufficient funds! Available: " + balance);
        }
        balance -= amount;
        System.out.println("Withdrawn: " + amount + ", Remaining: " + balance);
    }
}

public class BankTest {
    public static void main(String[] args) {
        BankAccount acc = new BankAccount();
        try {
            acc.withdraw(1500);
        } catch (InsufficientBalanceException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

---

## Try-with-Resources (Java 7+)

Introduced in **Java 7**, `try-with-resources` automatically closes any resource declared inside `try(...)` as soon as the block finishes (even if an exception occurs) — removing the need for manual `finally { resource.close(); }`.

- Any class implementing `java.lang.AutoCloseable` (or `Closeable`) can be used (`Scanner`, `BufferedReader`, `Connection`, `PreparedStatement`).
- Resources are closed in **reverse order** of declaration.

```java
import java.util.*;

public class TryWithResourcesDemo {
    public static void main(String[] args) {
        try (Scanner sc = new Scanner(System.in)) {
            System.out.print("Enter two values: ");
            int a = sc.nextInt();
            int b = sc.nextInt();
            int c = a / b;
            System.out.println("Division: " + c);
        } catch (ArithmeticException | InputMismatchException ex) {
            System.out.println("Error: " + ex);
        }
        // sc.close() is called automatically here
    }
}
```

---

## Important Rules & Comparisons

### 1. Printing Exception Details

| Method | Output |
| --- | --- |
| `e.getMessage()` | Only the error description message |
| `e.toString()` | Exception class name + description message |
| `e.printStackTrace()` | Class name + message + full stack trace (line numbers & methods) |

### 2. `catch` vs `finally`

| `catch` | `finally` |
| --- | --- |
| Handles an exception | Does **not** handle exceptions |
| Executes **only** when a matching exception occurs | Executes **always** (exception or not) |
| Requires an exception parameter | Takes no parameter |

### 3. `final` vs `finally` vs `finalize()`

| Keyword / Method | Category | Purpose |
| --- | --- | --- |
| `final` | Keyword (modifier) | Constant variable, prevents method overriding, prevents class inheritance |
| `finally` | Block (keyword) | Cleanup block in exception handling; always executes after `try`/`catch` |
| `finalize()` | Method (`Object` class) | Legacy hook called by Garbage Collector before reclaiming an object (deprecated in Java 9+) |

### 4. Exception Handling with Method Overriding

1. **If superclass method declares NO exception:**
   - Overriding subclass method **cannot** declare a checked exception, **but can** declare any unchecked (`RuntimeException`).
2. **If superclass method declares an exception:**
   - Overriding subclass method can declare the **same**, a **subclass (narrower)** checked exception, or **no exception** — but **cannot** declare a broader/parent checked exception.

---

## Interview Questions

### Q1. What is the difference between Checked and Unchecked Exceptions?

Checked exceptions are checked at compile time by the compiler and must be handled with `try-catch` or `throws` (e.g., `IOException`, `SQLException`). Unchecked exceptions extend `RuntimeException` and are not checked at compile time (e.g., `NullPointerException`, `ArithmeticException`).

### Q2. What is the difference between `Error` and `Exception`?

`Exception` represents conditions an application can catch and recover from (e.g., `IOException`). `Error` represents serious JVM/system-level failures that applications should not try to catch (e.g., `OutOfMemoryError`, `StackOverflowError`).

### Q3. Can we have a `try` block without a `catch` block?

Yes, if it is followed by a `finally` block (`try { ... } finally { ... }`) or uses `try-with-resources`.

### Q4. Can a `catch` block handle `Throwable`?

Yes, because `Throwable` is the superclass of all errors and exceptions, though catching `Throwable` or `Error` is bad practice in application code.

### Q5. What happens if both `try` and `finally` have a `return` statement?

The `return` inside `finally` overrides the return value from `try` (or `catch`). Therefore, returning inside `finally` is strongly discouraged.

### Q6. Why should specific exceptions be caught before `Exception`?

If `catch (Exception e)` appears first, it catches all exceptions, making subsequent specific `catch` blocks unreachable — causing a compile-time error.

### Q7. How do you create a custom exception in Java?

Create a class extending `Exception` (checked) or `RuntimeException` (unchecked) and pass the error message to `super(msg)`.

### Q8. What is `try-with-resources`?

A Java 7 feature that automatically closes resources implementing `AutoCloseable` at the end of the `try` block, preventing resource leaks.

### Q9. What is Exception Propagation?

When an exception is thrown in a method and not caught there, it automatically moves down the call stack to the calling method until a matching `catch` block is found or the program terminates. (Unchecked exceptions propagate automatically; checked exceptions require `throws`.)

### Q10. When does a `finally` block not execute?

When `System.exit()` is called, the JVM crashes, or an infinite loop prevents exiting the `try`/`catch` block.

---

## Final Revision Points

- `Throwable` is the root class of all errors and exceptions (`Error` + `Exception`).
- Checked exceptions are verified at compile time; unchecked (`RuntimeException`) occur at runtime.
- Order of blocks: `try` → specific `catch` → general `catch` → `finally`.
- `finally` always runs for cleanup (unless `System.exit()` or JVM crash) and does **not** handle exceptions.
- `throw` throws one exception object inside a method; `throws` declares exceptions in the method signature.
- Custom exceptions extend `RuntimeException` (unchecked) or `Exception` (checked).
- Use `try-with-resources` (Java 7+) for `AutoCloseable` resources like `Scanner`, files, and DB connections.
