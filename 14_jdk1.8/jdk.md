# Java 8 (JDK 1.8) Notes — Simple Language

[Overview](#overview) | [Interface Methods](#interface-static--default-methods) | [Functional Interface & Lambda](#functional-interface--lambda-expression) | [Consumer, Predicate, Supplier & Function](#built-in-functional-interfaces) | [Stream API](#stream-api) | [Optional Class](#optional-class) | [Date & Time API](#date-and-time-api) | [Quick Revision](#quick-revision)

---

## Overview

Java 8 (JDK 1.8) made Java code much shorter, cleaner, and faster to write.

**Main Features in JDK 1.8:**

- Interface `static` and `default` methods
- Functional Interfaces (`@FunctionalInterface`)
- Lambda Expressions (`->`) & Method References (`::`)
- Built-in Functional Interfaces (`Consumer`, `Predicate`, `Supplier`, `Function`, `BiFunction`, `BinaryOperator`)
- Stream API (working with collections easily)
- `Optional` class (avoiding `NullPointerException`)
- New Date & Time API (`java.time`)
- Concurrent API improvements (`CompletableFuture`, `ConcurrentHashMap`)

---

## Interface `static` & `default` Methods

Before Java 8, interfaces could only have abstract methods (methods without body). From Java 8 onward, interfaces can also have methods **with a body** using `static` or `default`.

### 1. Interface with `static` Method

- A `static` method inside an interface belongs to the interface itself.
- Call it directly using `InterfaceName.methodName()` (cannot be overridden by child classes).

```java
interface ABC {
    static void show() {
        System.out.println("I am static show method from interface");
    }
}

public class StaticInfApp {
    public static void main(String[] args) {
        ABC.show(); // called directly with interface name
    }
}
```

### 2. Interface with `default` Method

- A `default` method provides a ready-made method body inside the interface.
- Any class implementing the interface automatically gets this method (and can optionally override it).

```java
interface ABC {
    default void show() {
        System.out.println("I am default show method from interface");
    }
}

class MNO implements ABC {
    // no need to override show(), inherits it automatically
}

public class DefaultInfApp {
    public static void main(String[] args) {
        MNO m = new MNO();
        m.show();
    }
}
```

### Why Did Java 8 Add `default` & `static` Methods to Interfaces?

In Java 8, Java wanted to add new methods like `forEach()` and `spliterator()` to the `Iterable` interface (parent of `List`, `Set`, etc.).
- If they made `forEach()` abstract, **every** collection class (`ArrayList`, `HashSet`, `Vector`, custom user classes) would break until overridden everywhere!
- By making `forEach()` a `default` method with a body inside the interface, all existing classes got the new feature automatically without breaking old code.

---

## Functional Interface & Lambda Expression

### What is a Functional Interface?

A **Functional Interface** is an interface that has **only 1 abstract method**.
- It can also have any number of `default` or `static` methods.
- We use `@FunctionalInterface` annotation so the compiler checks that there is only one abstract method.

```java
@FunctionalInterface
interface Test {
    void show(); // only 1 abstract method

    default void display() {
        System.out.println("Default method allowed");
    }

    static void info() {
        System.out.println("Static method allowed");
    }
}
```

**Why use a Functional Interface?**
To write **Lambda Expressions**! (A lambda expression only works with a functional interface.)

---

### Anonymous Inner Class vs Lambda Expression

Before Java 8, to use an abstract class or interface without creating a separate child class file, we used an **Anonymous Inner Class**.

```java
interface Test {
    void show();
}

// Old way: Anonymous Inner Class (lots of extra boilerplate code)
public class AnonymousDemo {
    public static void main(String[] args) {
        Test t = new Test() {
            public void show() {
                System.out.println("I am show method");
            }
        };
        t.show();
    }
}
```

Notice how `new Test() { public void show() ... }` is extra repetitive code (called **boilerplate code**). A **Lambda Expression (`->`)** removes this extra code and keeps only `(parameters) -> { body }`.

### Rules for Writing Lambda Expressions

1. **Single line body:** You do **not** need `{ }` curly braces.
   ```java
   Test t = () -> System.out.println("I am show method");
   t.show();
   ```

2. **Single line return:** You do **not** need to write the `return` keyword (or parameter types).
   ```java
   interface Square {
       int getSquare(int no);
   }

   public class LambdaSquareDemo {
       public static void main(String[] args) {
           Square s = no -> no * no; // short & clean!
           System.out.println("Square is " + s.getSquare(5)); // 25
       }
   }
   ```

3. **Multiple lines:** Keep `{ }` braces and write `return` if the method returns a value.

4. **Exceptions:** You do not need to write `throws` in a lambda expression.

### Example: Creating a Thread Using Lambda

**Old way (Anonymous Inner Class):**
```java
Runnable r = new Runnable() {
    public void run() {
        for (int i = 1; i <= 5; i++) {
            System.out.println("I is " + i);
        }
    }
};
new Thread(r).start();
```

**Java 8 way (Lambda Expression):**
```java
public class LambdaThreadDemo {
    public static void main(String[] args) {
        new Thread(() -> {
            try {
                for (int i = 1; i <= 5; i++) {
                    System.out.println("I is " + i);
                    Thread.sleep(500);
                }
            } catch (Exception ex) {
                System.out.println("Error: " + ex);
            }
        }).start();
    }
}
```

### Method Reference (`::`) Shortcut

When a lambda just calls one existing method, you can shorten it using `::`:

```java
list.forEach(val -> System.out.println(val)); // Lambda
list.forEach(System.out::println);            // Method Reference (even shorter!)
```

---

## Built-in Functional Interfaces

Java 8 gives ready-made functional interfaces in **`java.util.function`** so you don't have to create your own interfaces every time.

| Interface | Method | Takes Input? | Returns Output? | Simple Meaning |
| --- | --- | --- | --- | --- |
| `Consumer<T>` | `void accept(T t)` | Yes (1) | No (`void`) | Takes value and uses it (e.g., prints it) |
| `Predicate<T>` | `boolean test(T t)` | Yes (1) | Yes (`boolean`) | Checks a condition (`true` / `false`) |
| `Supplier<T>` | `T get()` | No | Yes (`T`) | Gives/supplies a value |
| `Function<T, R>` | `R apply(T t)` | Yes (1) | Yes (`R`) | Converts input `T` to output `R` |
| `BiFunction<T, U, R>` | `R apply(T t, U u)` | Yes (2) | Yes (`R`) | Takes 2 inputs, returns 1 output |
| `BinaryOperator<T>` | `T apply(T a, T b)` | Yes (2 same type) | Yes (same type `T`) | Combines 2 values (e.g., `a + b`) |

---

### 1. `Consumer<T>` (Takes input, returns nothing)

Main method: `void accept(T t)` (also has `andThen()`).

```java
import java.util.*;
import java.util.function.Consumer;

public class ConsumerDemo {
    public static void main(String[] args) {
        // 1. Direct use with Lambda
        Consumer<Integer> cube = t -> System.out.println(t * t * t);
        cube.accept(10); // 1000

        // 2. Real use: List.forEach() takes a Consumer!
        List<Integer> list = List.of(10, 20, 30, 40, 50);
        list.forEach(val -> System.out.println(val));
    }
}
```

---

### 2. `Predicate<T>` (Checks a condition → `true` / `false`)

Main method: `boolean test(T t)`
Helper methods: `and()`, `or()`, `negate()` (reverses `true` ↔ `false`), `isEqual()`.

```java
import java.util.function.Predicate;

public class PredicateDemo {
    public static void main(String[] args) {
        // Check even or odd
        Predicate<Integer> isEven = val -> val % 2 == 0;
        System.out.println(isEven.test(10) ? "EVEN" : "ODD"); // EVEN

        // Combine two conditions using and() -> check 10 <= val <= 20
        Predicate<Integer> greaterThan10 = val -> val >= 10;
        Predicate<Integer> lessThan20 = val -> val <= 20;
        boolean inRange = greaterThan10.and(lessThan20).test(15);
        System.out.println("Between 10 and 20: " + inRange); // true

        // negate() -> opposite result (checks odd instead of even)
        Predicate<Integer> isOdd = isEven.negate();
        System.out.println("Is 11 odd? " + isOdd.test(11)); // true
    }
}
```

---

### 3. `Supplier<T>` (No input, returns a value)

Main method: `T get()`

```java
import java.util.Date;
import java.util.function.Supplier;

public class SupplierDemo {
    public static void main(String[] args) {
        Supplier<Date> currentDate = () -> new Date();
        System.out.println("Today: " + currentDate.get());
    }
}
```

---

### 4. `Function<T, R>` (Takes input `T`, returns output `R`)

Main method: `R apply(T t)`
Chaining methods:
- `f1.andThen(f2)` → runs `f1` first, then passes result to `f2`.
- `f1.compose(f2)` → runs `f2` first, then passes result to `f1`.

```java
import java.util.function.Function;

public class FunctionDemo {
    public static void main(String[] args) {
        Function<Integer, Integer> square = val -> val * val;
        Function<Integer, Integer> halfIfBig = val -> (val > 1000) ? val / 2 : val;

        // First square(100) = 10000, then halfIfBig(10000) = 5000
        Integer result = square.andThen(halfIfBig).apply(100);
        System.out.println("Result: " + result); // 5000
    }
}
```

### 5. `BiFunction<T, U, R>` & `BinaryOperator<T>`

```java
import java.util.function.*;

public class BiDemo {
    public static void main(String[] args) {
        BiFunction<Integer, Integer, String> addMsg = (a, b) -> "Sum = " + (a + b);
        System.out.println(addMsg.apply(10, 20)); // Sum = 30

        BinaryOperator<Integer> add = (a, b) -> a + b;
        System.out.println(add.apply(10, 20));    // 30
    }
}
```

---

## Stream API

### What is the Stream API?

**Stream API** (`java.util.stream`) is used to process data from collections (like `List` or `Set`) cleanly using filtering, transforming, sorting, and counting.

> **Important:** `java.util.stream.Stream` is completely different from `java.io` I/O Streams (which are used for reading/writing files).

### Why Use Stream API?

- **Does NOT change the original list/collection** (creates a new result)
- **Very short and readable code** using method chaining + lambdas
- **Easy filtering, mapping, and calculations** without writing many loops

### Two Types of Stream Operations

1. **Intermediate Operations** (return a new `Stream`, can be chained):
   - `filter(Predicate)` — keeps elements matching a condition
   - `map(Function)` — transforms each element
   - `flatMap(Function)` — flattens nested lists (`List<List<T>>` → `Stream<T>`)
   - `distinct()` — removes duplicates
   - `sorted()` — sorts elements
   - `peek()` — lets you inspect elements mid-stream (for debugging)

2. **Terminal Operations** (produce the final result and close the stream):
   - `forEach(Consumer)` — loops and prints/processes each item
   - `collect(Collectors.toList())` — saves stream back into a `List` / `Set`
   - `count()` — counts elements
   - `reduce(init, BinaryOperator)` — combines all items into 1 single value (like sum)
   - `allMatch(Predicate)` — `true` if **all** items match
   - `anyMatch(Predicate)` — `true` if **at least one** item matches
   - `findFirst()` — returns first element wrapped in `Optional`

---

### Stream API Examples

#### 1. `map()` — Find Square of Each Number

```java
import java.util.List;

public class StreamMapDemo {
    public static void main(String[] args) {
        List.of(10, 20, 30, 40, 50)
            .stream()
            .map(val -> val * val)
            .forEach(System.out::println);
    }
}
```

#### 2. `filter()` + `map()` — Keep Even Numbers and Multiply by 10

```java
List.of(1, 2, 3, 4, 5)
    .stream()
    .filter(val -> val % 2 == 0) // keeps 2, 4
    .map(val -> val * 10)        // becomes 20, 40
    .forEach(System.out::println);
```

#### 3. `flatMap()` — Flatten Nested Lists Into One Stream

```java
List<List<Integer>> nested = List.of(
    List.of(1, 2, 3),
    List.of(4, 5, 6),
    List.of(7, 8, 9)
);

nested.stream()
      .flatMap(li -> li.stream())
      .forEach(System.out::println); // prints 1 to 9
```

#### 4. `distinct()`, `count()`, and `collect()`

```java
import java.util.*;
import java.util.stream.Collectors;

public class StreamCollectDemo {
    public static void main(String[] args) {
        List<Integer> list = List.of(1, 2, 3, 2, 3, 4, 5, 6);

        long uniqueCount = list.stream().distinct().count();
        System.out.println("Unique count: " + uniqueCount); // 6

        List<Integer> uniqueList = list.stream()
                                       .distinct()
                                       .collect(Collectors.toList());
        System.out.println("Unique list: " + uniqueList);
    }
}
```

#### 5. `reduce()`, `allMatch()`, `anyMatch()`, and `findFirst()`

```java
import java.util.*;

public class StreamTerminalDemo {
    public static void main(String[] args) {
        List<Integer> list = List.of(10, 20, 30, 40, 50);

        // Sum of all elements using reduce()
        int sum = list.stream().reduce(0, (a, b) -> a + b);
        System.out.println("Sum: " + sum); // 150

        // allMatch() -> true if ALL numbers <= 100
        boolean allSmall = list.stream().allMatch(val -> val <= 100);
        System.out.println("All <= 100? " + allSmall); // true

        // anyMatch() -> true if ANY number > 45
        boolean hasBig = list.stream().anyMatch(val -> val > 45);
        System.out.println("Any > 45? " + hasBig); // true

        // findFirst() -> safely find first matching number
        Optional<Integer> found = list.stream().filter(val -> val == 20).findFirst();
        System.out.println(found.isPresent() ? "Found: " + found.get() : "No data found");
    }
}
```

---

## `Optional` Class

### What is `Optional` and Why Use It?

`Optional<T>` is a wrapper/box object introduced in Java 8 that **may or may not contain a value**.
- Its main goal is to **avoid `NullPointerException`** cleanly without writing messy `if (obj != null)` checks everywhere.

### 3 Ways to Create an `Optional`

```java
Optional<String> emptyOpt = Optional.empty();             // empty box
Optional<String> nonNullOpt = Optional.of("abc");         // use ONLY when value is definitely NOT null
Optional<String> safeOpt = Optional.ofNullable(strValue); // safe: works whether strValue is null or not
```

### Useful `Optional` Methods

| Method | What It Does |
| --- | --- |
| `isPresent()` / `isEmpty()` | Checks if value is inside (`true`/`false`) |
| `get()` | Gets the value (throws `NoSuchElementException` if empty — avoid calling without checking) |
| `ifPresent(Consumer)` | Runs code only if a value is present |
| `filter(Predicate)` | Keeps value only if condition matches, otherwise returns empty `Optional` |
| `map(Function)` | Transforms the value inside if present |
| `orElse(defaultVal)` | Returns value if present, otherwise returns `defaultVal` |
| `orElseThrow(Supplier)` | Returns value if present, otherwise throws custom exception |

### Example

```java
import java.util.Optional;

public class OptionalDemo {
    public static void main(String[] args) {
        String name = null;
        Optional<String> opt = Optional.ofNullable(name);

        // Safe default value
        System.out.println(opt.orElse("Guest")); // Guest

        // Transform safely with map()
        Optional<String> upper = Optional.of("abc").map(String::toUpperCase);
        upper.ifPresent(System.out::println); // ABC

        // Throw custom error if missing
        try {
            Integer even = Optional.of(11)
                    .filter(val -> val % 2 == 0)
                    .orElseThrow(() -> new RuntimeException("No even number found"));
            System.out.println(even);
        } catch (RuntimeException ex) {
            System.out.println(ex.getMessage()); // No even number found
        }
    }
}
```

---

## Date and Time API

Old Java date classes (`java.util.Date`, `Calendar`) were **mutable (not thread-safe)** and confusing for time zones. Java 8 added a clean, **immutable and thread-safe** API in **`java.time`**.

| Class | Purpose |
| --- | --- |
| `LocalDate` | Date only (`YYYY-MM-DD`, no time) |
| `LocalTime` | Time only (`HH:MM:SS`, no date) |
| `LocalDateTime` | Both date and time (no time zone) |
| `ZonedDateTime` | Date + time + time zone |
| `Period` | Difference between two dates (years, months, days) |

### Example

```java
import java.time.*;

public class DateTimeDemo {
    public static void main(String[] args) {
        // 1. Date
        LocalDate today = LocalDate.now();
        LocalDate deliveryDate = LocalDate.of(2026, 12, 25);
        System.out.println("Today: " + today + " | Delivery: " + deliveryDate);

        // 2. Time
        LocalTime nowTime = LocalTime.now();
        LocalTime customTime = LocalTime.of(10, 30);
        System.out.println("Time: " + nowTime + " | Custom: " + customTime);

        // 3. Date + Time
        LocalDateTime dt = LocalDateTime.now();
        System.out.println("DateTime: " + dt);

        // 4. Time Zone
        ZonedDateTime indiaTime = ZonedDateTime.now(ZoneId.of("Asia/Kolkata"));
        System.out.println("India Time: " + indiaTime);

        // 5. Difference between two dates
        Period p = Period.between(today, deliveryDate);
        System.out.println("Days difference: " + p.getDays());
    }
}
```

*(Note: Java 8 also improved concurrency in `java.util.concurrent` with `CompletableFuture` for async tasks and faster `ConcurrentHashMap`.)*

---

## Quick Revision

| Feature | One-Line Meaning |
| --- | --- |
| `default` method | Method with body in an interface (keeps old classes working when adding new methods) |
| `static` method in interface | Helper method inside interface called as `InterfaceName.method()` |
| Functional Interface | Interface with **only 1 abstract method** (`@FunctionalInterface`) |
| Lambda Expression | Short form of anonymous inner class (`(args) -> body`) |
| `Consumer<T>` | Takes input, returns nothing (`accept`, used in `forEach`) |
| `Predicate<T>` | Takes input, returns `true`/`false` (`test`, used in `filter`) |
| `Supplier<T>` | Takes nothing, returns value (`get`) |
| `Function<T, R>` | Takes input, returns transformed output (`apply`, used in `map`) |
| Stream API | Processes collections (`filter`, `map`, `flatMap`, `distinct`, `collect`, `reduce`) without changing original data |
| `Optional<T>` | Safe container to prevent `NullPointerException` |
| `java.time` | Immutable, thread-safe Date & Time API (`LocalDate`, `LocalTime`, `LocalDateTime`, `Period`) |
