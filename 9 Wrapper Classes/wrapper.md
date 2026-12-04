# Wrapper Classes, Conversions & String Handling in Java

[Overview](#wrapper-classes-overview) | [Hierarchy & 8 Wrappers](#wrapper-class-hierarchy) | [Primitive Conversion](#primitive-conversion) | [Autoboxing & Unboxing](#autoboxing-and-unboxing) | [Number Class](#number-class) | [valueOf(), parseXXX() & toString()](#valueof-parsexxx-and-tostring) | [Referential Conversion](#referential-conversion-upcasting--downcasting) | [String Handling](#string-handling) | [StringBuffer & StringBuilder](#stringbuffer-and-stringbuilder) | [Interview Questions](#interview-questions) | [Final Revision](#final-revision)

---

## Wrapper Classes Overview

Wrapper classes are predefined classes in `java.lang` used to convert:

- **Primitive data type → Reference (Object) type**
- **Reference (Object) type → Primitive data type**

### Why Use Wrapper Classes?

- **Collections Framework:** `ArrayList`, `HashMap`, `HashSet`, etc. store objects, not primitives (`ArrayList<Integer>`, not `ArrayList<int>`).
- **Nullability:** Wrapper references can hold `null` (useful for optional DB/DTO fields); primitives cannot.
- **Utility Methods:** Helper methods for conversion and parsing (`Integer.parseInt()`, `Integer.valueOf()`, `Character.isDigit()`).
- **Serialization & Generics:** Generics (`List<T>`, `Optional<T>`) only work with reference types.

### All 8 Primitive Types & Their Wrapper Classes

| Primitive Type | Wrapper Class | Package | Default Value (Primitive / Wrapper) |
| --- | --- | --- | --- |
| `byte` | `Byte` | `java.lang` | `0` / `null` |
| `short` | `Short` | `java.lang` | `0` / `null` |
| `int` | `Integer` | `java.lang` | `0` / `null` |
| `long` | `Long` | `java.lang` | `0L` / `null` |
| `float` | `Float` | `java.lang` | `0.0f` / `null` |
| `double` | `Double` | `java.lang` | `0.0d` / `null` |
| `char` | `Character` | `java.lang` | `'\u0000'` / `null` |
| `boolean` | `Boolean` | `java.lang` | `false` / `null` |

---

## Wrapper Class Hierarchy

All numeric wrapper classes extend the abstract **`java.lang.Number`** class, while `Character` and `Boolean` extend `Object` directly.

```text
java.lang.Object
├── java.lang.Number (abstract)
│   ├── Byte
│   ├── Short
│   ├── Integer
│   ├── Long
│   ├── Float
│   └── Double
├── java.lang.Character
└── java.lang.Boolean
```

> All 8 wrapper classes are **`final`** and **immutable** (once created, the wrapped value cannot be modified).

---

## Primitive Conversion

Primitive conversion means converting one primitive data type into another (e.g., `int` to `long`, `double` to `int`).

### 1. Implicit Conversion (Widening)

Performed **automatically by the compiler** when assigning a smaller data type to a larger data type (no data loss).

`byte → short → int → long → float → double` (and `char → int`)

```java
int a = 100;
long b = a;     // implicit (widening) conversion
double d = b;   // implicit conversion
```

### 2. Explicit Conversion (Narrowing)

Performed **manually by the developer** using type casting when assigning a larger type to a smaller type (possible data loss).

```java
long b = 20L;
int a = (int) b; // explicit (narrowing) conversion

double d = 99.75;
int x = (int) d; // x = 99 (fractional part truncated)
```

### Important Limitation

Primitive casting (`(int)`) **cannot** convert between a reference type (like `String`) and a primitive type:

```java
String s = "1234";
// int b = (int) s; // Compile-time error!

int b = Integer.parseInt(s); // Correct way using wrapper class
```

---

## Autoboxing and Unboxing

Introduced in **Java 5**, Java automatically converts between primitives and their corresponding wrapper classes.

### Autoboxing (Primitive → Wrapper Object)

```java
int a = 100;
Integer b = a; // compiler converts to Integer.valueOf(a)
```

### Unboxing (Wrapper Object → Primitive)

```java
Integer b = 200;
int a = b; // compiler converts to b.intValue()
```

### Common Mistakes to Avoid

- `int a = 100; Long b = a;` → **Compile-time error!** Autoboxing only works for the matching wrapper (`int` → `Integer`), not across different types (`int` → `Long`). Use `Long b = (long) a;` or `Long.valueOf(a)`.
- `Int a = b;` → **Compile-time error!** Java is case-sensitive; the primitive keyword is `int`, not `Int`.
- **Unboxing `null`:** If `Integer obj = null; int x = obj;`, Java throws **`NullPointerException`** at runtime!

### Integer Caching (`-128` to `127`)

Java caches `Integer` objects for values from **`-128` to `127`**:

```java
Integer a = 100, b = 100;
System.out.println(a == b); // true (cached in IntegerCache)

Integer x = 200, y = 200;
System.out.println(x == y); // false (two distinct objects in Heap)
System.out.println(x.equals(y)); // true (always use .equals() for wrapper comparison)
```

---

## Number Class

`java.lang.Number` is an **abstract class** that acts as the parent of all 6 numeric wrapper classes (`Byte`, `Short`, `Integer`, `Long`, `Float`, `Double`).

When autoboxing/unboxing doesn't convert between *different* numeric types (e.g., `Double` → `int`), `Number` provides **`xxxValue()`** methods:

| Method | Return Type | Purpose |
| --- | --- | --- |
| `byteValue()` | `byte` | Converts numeric wrapper to primitive `byte` |
| `shortValue()` | `short` | Converts numeric wrapper to primitive `short` |
| `intValue()` | `int` | Converts numeric wrapper to primitive `int` |
| `longValue()` | `long` | Converts numeric wrapper to primitive `long` |
| `floatValue()` | `float` | Converts numeric wrapper to primitive `float` |
| `doubleValue()` | `double` | Converts numeric wrapper to primitive `double` |

### Example

```java
public class NumberDemo {
    public static void main(String[] args) {
        Double obj = 125.75;

        byte b = obj.byteValue();
        short s = obj.shortValue();
        int i = obj.intValue();       // 125
        long l = obj.longValue();     // 125
        float f = obj.floatValue();   // 125.75f
        double d = obj.doubleValue(); // 125.75

        System.out.println("int: " + i + ", float: " + f + ", byte: " + b);
    }
}
```

---

## `valueOf()`, `parseXXX()` and `toString()`

### 1. `valueOf()` — Primitive / String → Wrapper Object

`valueOf()` is a `static` method present in wrapper classes (and `String`) that returns an **object/reference**.

```java
int a = 10;
Integer i = Integer.valueOf(a);       // primitive -> Integer object
Integer i2 = Integer.valueOf("123");  // String -> Integer object
Float f = Float.valueOf(a);           // primitive -> Float object
String str = String.valueOf(a);       // primitive -> String object
```

### 2. `parseXXX()` — String → Primitive

`parseXXX()` is a `static` method used to convert a `String` into a **primitive** value. (Note: `Character` does not have `parseChar()`; use `str.charAt(0)`.)

```java
String s = "1234";
int val = Integer.parseInt(s);
float f = Float.parseFloat("12.5");
double d = Double.parseDouble("99.99");
boolean flag = Boolean.parseBoolean("true");
```

**Important `NumberFormatException` Cases:**

```java
Integer.parseInt("abc");       // throws NumberFormatException
Integer.parseInt(" 1234 ");    // throws NumberFormatException (leading/trailing spaces)
Integer.parseInt(" 1234 ".trim()); // 1234 (works!)
```

### 3. `toString()` — Wrapper / Primitive → String

```java
Integer obj = 100;
String s1 = obj.toString();         // "100"
String s2 = Integer.toString(200);  // "200"
String s3 = String.valueOf(300);    // "300" (null-safe for objects)
```

### Quick Conversion Summary

| Conversion | Method / Mechanism | Example |
| --- | --- | --- |
| Primitive → Wrapper | Autoboxing / `valueOf()` | `Integer i = 10;` / `Integer.valueOf(10)` |
| Wrapper → Primitive | Unboxing / `xxxValue()` | `int x = i;` / `obj.intValue()` |
| String → Primitive | `parseXXX()` | `Integer.parseInt("123")` |
| String → Wrapper | `Wrapper.valueOf()` | `Integer.valueOf("123")` |
| Primitive / Wrapper → String | `toString()` / `String.valueOf()` | `String.valueOf(123)` |

---

## Referential Conversion (Upcasting & Downcasting)

Referential conversion means converting one **object reference type** to another within an inheritance hierarchy (Parent ↔ Child).

### 1. Upcasting (Child → Parent)

- Assigning a **subclass object** to a **superclass reference**.
- Happens **implicitly** (automatic and always safe).
- Can access parent methods (and overridden methods run polymorphically), but not child-specific methods.

```java
class Animal {
    void sound() { System.out.println("Animal makes sound"); }
}

class Dog extends Animal {
    @Override
    void sound() { System.out.println("Dog barks"); }
    void fetch() { System.out.println("Dog fetches ball"); }
}

public class CastingDemo {
    public static void main(String[] args) {
        Animal a = new Dog(); // Upcasting (implicit)
        a.sound();            // Output: Dog barks
        // a.fetch();         // Compile error: Animal reference doesn't know fetch()
    }
}
```

### 2. Downcasting (Parent → Child)

- Converting a **superclass reference** back to a **subclass reference** so child-specific methods can be accessed.
- Must be done **explicitly** with a cast `(Child)`.
- **Only valid** if the actual runtime object is an instance of that child class; otherwise throws **`ClassCastException`**. Always guard with `instanceof`!

```java
if (a instanceof Dog) {
    Dog d = (Dog) a; // Downcasting (explicit)
    d.fetch();       // Output: Dog fetches ball
}

Animal rawAnimal = new Animal();
// Dog wrong = (Dog) rawAnimal; // Runtime error: ClassCastException!
```

| Feature | Upcasting | Downcasting |
| --- | --- | --- |
| Direction | Child → Parent | Parent → Child |
| Casting | Implicit (automatic) | Explicit `(ChildType)` required |
| Safety | Always safe | Unsafe unless checked with `instanceof` |
| Error if Invalid | N/A | `ClassCastException` at runtime |

---

## String Handling

### What is `String` in Java?

- `String` is a **`final`**, **immutable** class in `java.lang`.
- **Immutable** means once a `String` object is created, its value cannot be modified. Every operation (`toUpperCase()`, `concat()`, `replace()`) creates a **new `String` object**.
- Every literal written inside double quotes `"..."` in Java is treated as a `String` object.

### Creating Strings: Literal vs `new` Keyword & String Constant Pool (SCP)

1. **String Literal (Initialization Technique):**
   ```java
   String s1 = "abc";
   String s2 = "abc";
   ```
   - Stored in the **String Constant Pool (SCP)** (a special memory region inside Heap for string literals).
   - If `"abc"` already exists in SCP, JVM reuses the same object and shares its reference (`s1 == s2` is `true`).

2. **Using `new` Keyword:**
   ```java
   String s3 = new String("abc");
   String s4 = new String("abc");
   ```
   - Always creates a **new `String` object in Heap** memory each time (`s3 == s4` is `false`, `s1 == s3` is `false`).

> You can verify whether two references point to the same object using `==` or `System.identityHashCode(s)` (note: `s.hashCode()` is overridden in `String` to compute hash from characters, so `"abc".hashCode()` and `new String("abc").hashCode()` return the same value, whereas `System.identityHashCode()` reveals the actual distinct object identity).

### Important `String` Constructors

| Constructor | Purpose | Example |
| --- | --- | --- |
| `String()` | Creates an empty string `""` | `new String()` |
| `String(String value)` | Creates a copy of a string in Heap | `new String("Java")` |
| `String(char[] ch)` | Converts `char[]` to `String` | `new String(new char[]{'J','a','v','a'})` → `"Java"` |
| `String(char[] ch, int offset, int count)` | Converts `count` chars starting from `offset` | `new String(ch, 1, 2)` → `"av"` |
| `String(byte[] bytes)` | Converts ASCII/byte array to `String` | `new String(new byte[]{65, 66})` → `"AB"` |
| `String(byte[] bytes, int offset, int count)` | Converts `count` bytes starting from `offset` | `new String(bytes, 0, 1)` → `"A"` |

### Immutability in Memory (Why Reassignment Matters)

```java
public class ImmutableDemo {
    public static void main(String[] args) {
        String s = "good";
        s.toUpperCase();          // creates "GOOD" in memory, but result is NOT stored!
        System.out.println(s);    // Output: good

        s = s.toUpperCase();      // s now points to new object "GOOD"; old "good" is eligible for GC
        System.out.println(s);    // Output: GOOD
    }
}
```

```text
Step 1: String s = "good";
        s ──► [ "good" ] (addr 10000)

Step 2: s = s.toUpperCase();
        [ "good" ] (addr 10000 — unreferenced, eligible for Garbage Collection)
        s ──► [ "GOOD" ] (addr 20000 — new String object)
```

### Common `String` Methods

| Method | Purpose | Example (`s = "  Good Morning  "` or `"Java"`) |
| --- | --- | --- |
| `int length()` | Returns number of characters | `"Java".length()` → `4` |
| `char charAt(int index)` | Returns character at index | `"Java".charAt(1)` → `'a'` |
| `String toUpperCase()` | Returns new uppercase string | `"good".toUpperCase()` → `"GOOD"` |
| `String toLowerCase()` | Returns new lowercase string | `"GOOD".toLowerCase()` → `"good"` |
| `String concat(String str)` | Joins two strings into a new string | `"Good ".concat("Day")` → `"Good Day"` |
| `String trim()` | Removes leading and trailing whitespace | `"  hi  ".trim()` → `"hi"` |
| `String substring(int begin)` | Extracts from `begin` to end | `"Welcome".substring(3)` → `"come"` |
| `String substring(int start, int end)` | Extracts from `start` to `end - 1` | `"Welcome".substring(0, 3)` → `"Wel"` |
| `String[] split(String regex)` | Splits string around delimiter | `"a,b,c".split(",")` → `["a", "b", "c"]` |
| `int indexOf(String str)` | First index of match, or `-1` if absent | `"Java".indexOf("va")` → `2` |
| `boolean startsWith(String prefix)` | Checks if string starts with prefix | `"good".startsWith("go")` → `true` |
| `boolean endsWith(String suffix)` | Checks if string ends with suffix | `"good".endsWith("d")` → `true` |

#### Example Program

```java
public class SMApplication {
    public static void main(String[] args) {
        String s = "good";
        if (s.endsWith("d")) {
            System.out.println("String ends with d");
        } else {
            System.out.println("String does not end with d");
        }
    }
}
```

---

## `StringBuffer` and `StringBuilder`

`StringBuffer` and `StringBuilder` are **mutable** character sequence classes in Java:

- Modifications happen **in-place** on the same object (same `System.identityHashCode()`), avoiding extra garbage objects.
- Cannot be created with string literals; must be created using **`new`** (`new StringBuilder("Good ")`).

### Key Methods of `StringBuffer` & `StringBuilder`

| Method | Purpose | Example (`sb = "Good "`) |
| --- | --- | --- |
| `append(data)` | Adds `String`, `int`, `float`, `double`, etc. at the end | `sb.append(2026)` → `"Good 2026"` |
| `insert(int index, data)` | Inserts data at `index` and shifts existing characters right | `sb.insert(5, "India ")` → `"Good India 2026"` |
| `delete(int start, int end)` | Deletes characters from `start` to `end - 1` | `sb.delete(0, 5)` → `"India 2026"` |
| `replace(int start, int end, str)` | Replaces range with `str` | `sb.replace(0, 5, "Hello")` |
| `reverse()` | Reverses the characters in place | `sb.reverse()` |

### `StringBuffer` Example (Thread-Safe)

```java
public class StringBufferApp {
    public static void main(String[] args) {
        StringBuffer sb = new StringBuffer("Good ");
        System.out.println("Before append: " + sb + "\tID: " + System.identityHashCode(sb));

        sb.append(2026);
        System.out.println("After append:  " + sb + "\tID: " + System.identityHashCode(sb));

        sb.insert(5, "India ");
        System.out.println("After insert:  " + sb + "\tID: " + System.identityHashCode(sb));

        sb.delete(0, 5);
        System.out.println("After delete:  " + sb + "\tID: " + System.identityHashCode(sb));
    }
}
```

### `StringBuilder` Example (Faster, Single-Threaded)

```java
public class StringBuilderApp {
    public static void main(String[] args) {
        StringBuilder sb = new StringBuilder("Good ");
        System.out.println("Before append: " + sb + "\tID: " + System.identityHashCode(sb));

        sb.append(2026);
        System.out.println("After append:  " + sb + "\tID: " + System.identityHashCode(sb));

        sb.insert(5, "India ");
        System.out.println("After insert:  " + sb + "\tID: " + System.identityHashCode(sb));

        sb.delete(0, 5);
        System.out.println("After delete:  " + sb + "\tID: " + System.identityHashCode(sb));
    }
}
```

*(Notice that in both programs, `System.identityHashCode(sb)` stays **identical** across `append`, `insert`, and `delete` because the same object is mutated.)*

### `String` vs `StringBuffer` vs `StringBuilder`

| Feature | `String` | `StringBuffer` | `StringBuilder` |
| --- | --- | --- | --- |
| Mutability | Immutable | Mutable | Mutable |
| Creation | Literal (`"..."`) or `new` | `new` only | `new` only |
| Thread Safety | Thread-safe (immutable) | Thread-safe (`synchronized` methods) | Not thread-safe |
| Performance | Slow for repeated modifications | Moderate (synchronization overhead) | Fastest |
| Memory Area | SCP / Heap | Heap | Heap |
| Best Used For | Fixed strings, `HashMap` keys | Multi-threaded string mutations | Single-threaded loops & dynamic text |

---

## Interview Questions

### Q1. Why do we need Wrapper classes if Java already has primitive types?

Java Collections (`ArrayList`, `HashMap`) and Generics only work with objects, not primitives. Wrapper classes also allow `null` values and provide utility conversion methods like `parseInt()` and `valueOf()`.

### Q2. What is the difference between `Integer.parseInt()` and `Integer.valueOf()`?

- `Integer.parseInt("100")` returns a **primitive `int`**.
- `Integer.valueOf("100")` returns an **`Integer` object** (and uses `IntegerCache` for `-128` to `127`).

### Q3. Why does `Long b = 100;` work while `int a = 100; Long b = a;` fails?

`100` as a literal is implicitly widened/converted if suffixed (`100L`), whereas `int a` would require **two conversions** (widening `int → long`, then autoboxing `long → Long`), which the Java compiler does not perform automatically.

### Q4. Why does `"abc" == new String("abc")` return `false`?

`"abc"` is stored in the **String Constant Pool**, while `new String("abc")` creates a separate object in **Heap** memory. Since `==` compares memory references, it returns `false`; `.equals()` compares content and returns `true`.

### Q5. What is the difference between `StringBuffer` and `StringBuilder`?

`StringBuffer` has `synchronized` methods, making it thread-safe but slightly slower. `StringBuilder` is non-synchronized, not thread-safe, and faster — making it the preferred choice in single-threaded code.

### Q6. What is the difference between Upcasting and Downcasting?

Upcasting converts a child reference to a parent reference implicitly and is always safe. Downcasting converts a parent reference explicitly back to a child reference and throws `ClassCastException` at runtime if the actual object is not an instance of the child type.

---

## Final Revision

- **Wrapper classes** convert between primitives and objects (`int` ↔ `Integer`, `char` ↔ `Character`, etc.).
- **Primitive conversion:** Implicit (smaller → larger) is automatic; Explicit (larger → smaller) requires `(type)` casting.
- **Autoboxing / Unboxing:** Automatic conversion between matching primitive and wrapper; unboxing a `null` wrapper throws `NullPointerException`.
- **`Number` class:** Abstract parent of numeric wrappers providing `byteValue()`, `shortValue()`, `intValue()`, `longValue()`, `floatValue()`, and `doubleValue()`.
- **`valueOf()`** → returns wrapper/String object; **`parseXXX()`** → converts `String` to primitive (throws `NumberFormatException` on invalid input); **`toString()`** → converts to `String`.
- **Referential conversion:** Upcasting (Child → Parent, implicit) vs Downcasting (Parent → Child, explicit + `instanceof`).
- **`String`** is `final` and immutable (SCP for literals, Heap for `new`); **`StringBuffer`** is mutable & thread-safe; **`StringBuilder`** is mutable & fastest.
