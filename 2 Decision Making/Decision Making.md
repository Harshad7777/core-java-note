# Decision Making Statements in Java

## Table of Contents
- [1. Simple `if` Statement](#1-simple-if-statement)
- [2. `if-else` Statement](#2-if-else-statement)
- [3. ASCII Code](#q-what-is-ascii-code)
- [4. Else-If Ladder](#3-else-if-ladder)
- [5. Nested `if` Statement](#4-nested-if-statement)
- [6. `switch` Statement](#5-switch-statement)
- [7. Quick Summary](#quick-summary)
- [8. Interview Questions](#interview-questions)

## Q. What is a Decision Making Statement?

A decision-making statement allows a program to take decisions based on certain conditions. These statements help the program execute different code blocks depending on whether a condition is true or false.

- Conditional operators like `?:` handle only single-line logic.
- For multiple lines of logic, decision-making statements are used.

---

## Types of Decision Making Statements

1. Simple `if` statement
2. `if-else` statement
3. Nested `if` statement
4. `else-if` ladder
5. `switch` statement

---

## 1️⃣ Simple `if` Statement

The simplest form of decision making. It executes a block of code only if a condition is true. There is no `else` or `else-if` involved.

Example: Check if a number is even using simple `if`.

```java
import java.util.*;

public class SimpleIfExample {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.println("Enter a number:");
        int num = sc.nextInt();

        if (num % 2 == 0) {
            System.out.println("Number is EVEN");
        }
    }
}
```

---

## 2️⃣ `if-else` Statement

Used when there are two opposite possibilities. It executes one block if the condition is true and another if it is false.

Example: Check if a number is even or odd.

```java
import java.util.*;

public class EOAPP {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.println("Enter a number:");
        int no = sc.nextInt();

        if (no % 2 == 0) {
            System.out.println("Number is EVEN");
        } else {
            System.out.println("Number is ODD");
        }
    }
}
```

---

## Q. What is ASCII Code?

ASCII stands for American Standard Code for Information Interchange.

It is a character encoding standard that assigns a unique number (decimal) to every character, symbol, and control key on the keyboard.

Computers store characters internally as numbers, and ASCII is one standard that defines which number corresponds to which character.

There are 256 ASCII codes in total (0–255).

| Characters | ASCII Range (Decimal) |
| --- | --- |
| Uppercase letters | A = 65 → Z = 90 |
| Lowercase letters | a = 97 → z = 122 |
| Digits | 0 = 48 → 9 = 57 |
| Control characters | 0 → 31 (like newline, tab) |
| Special symbols | 32 → 47, 58 → 64, 91 → 96, 123 → 126 |

```java
char ch = 'A';
int ascii = (int) ch; // typecasting char to int

System.out.println("ASCII of " + ch + " = " + ascii);
```

---

## 3️⃣ Else-If Ladder

Used when there are multiple conditions. It executes the first true condition block and ignores the rest.

Example: Find the greatest of three numbers.

```java
import java.util.*;

public class AAPP {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.println("Enter three values:");

        int a = sc.nextInt();
        int b = sc.nextInt();
        int c = sc.nextInt();

        if (a > b && a > c) {
            System.out.println("A is Greater");
        } else if (b > a && b > c) {
            System.out.println("B is Greater");
        } else {
            System.out.println("C is Greater");
        }
    }
}
```

---

## 4️⃣ Nested `if` Statement

An `if` inside another `if` is called a nested `if`. It is useful when multiple conditions depend on a previous condition.

### Example: Eligibility check based on student ID and score

```java
import java.util.*;

public class NIFAPP {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.println("Enter student ID:");
        int id = sc.nextInt();

        if (id >= 1 && id <= 100) {
            System.out.println("Enter score:");
            int score = sc.nextInt();

            if (score > 70) {
                System.out.println("Eligible for prize");
            } else {
                System.out.println("Eligible for certificate");
            }
        } else {
            System.out.println("You are not a registered candidate");
        }
    }
}
```

### Example: Find the greatest of three numbers using nested `if`

```java
import java.util.*;

public class GTAPP {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.println("Enter three values:");
        int a = sc.nextInt();
        int b = sc.nextInt();
        int c = sc.nextInt();

        if (a > b) {
            if (a > c) {
                System.out.println("A is Greater");
            } else {
                System.out.println("C is Greater");
            }
        } else {
            if (b > c) {
                System.out.println("B is Greater");
            } else {
                System.out.println("C is Greater");
            }
        }
    }
}
```

---

## 5️⃣ `switch` Statement

Ideal for menu-driven or choice-based programs. It executes a block matching the value of a variable.

### Example: Simple calculator

```java
import java.util.*;

public class SWAPP {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.println("Enter two values:");
        int a = sc.nextInt();
        int b = sc.nextInt();

        System.out.println("1: Addition\n2: Multiplication");
        System.out.println("Enter your choice:");
        int choice = sc.nextInt();

        switch (choice) {
            case 1:
                System.out.printf("Addition is %d\n", a + b);
                break;
            case 2:
                System.out.printf("Multiplication is %d\n", a * b);
                break;
            default:
                System.out.println("Wrong choice");
        }
    }
}
```

### Example: Check vowel or consonant

```java
import java.util.*;

public class VCAPP {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.println("Enter a character:");
        char ch = sc.nextLine().charAt(0);

        if ((ch >= '0' && ch <= '9') || (!((ch >= 'a' && ch <= 'z') || (ch >= 'A' && ch <= 'Z')))) {
            System.out.println("Not a vowel or consonant, it is a digit or special symbol");
        } else {
            if (ch >= 'A' && ch <= 'Z') {
                ch = (char) (ch + 32); // Convert to lowercase
            }

            switch (ch) {
                case 'a':
                case 'e':
                case 'i':
                case 'o':
                case 'u':
                    System.out.println("Vowel");
                    break;
                default:
                    System.out.println("Consonant");
            }
        }
    }
}
```

---

## Quick Summary

- `if` → single condition
- `if-else` → two branches
- `else-if` → multiple conditions
- nested `if` → condition inside condition
- `switch` → fixed choices/menu-based logic

---

## Interview Questions

### Q1. What are Decision Making statements in Java?

Decision-making statements control the flow of execution by running specific code blocks based on whether a condition is `true` or `false` (`if`, `if-else`, `else-if` ladder, nested `if`, `switch`).

### Q2. What is the difference between `if-else` and `else-if` ladder?

- **`if-else`:** Used when there are only **two** choices (`true` or `false`).
- **`else-if` ladder:** Used when there are **multiple** conditions to check in sequence; the first `true` block runs and the rest are skipped.

### Q3. What is the difference between `if-else` and `switch`?

| `if-else` | `switch` |
| --- | --- |
| Checks boolean expressions (`>`, `<`, `&&`, `\|\|`) | Matches a single variable/expression against fixed `case` values |
| Supports ranges (`marks >= 80`) | Only supports exact equality matches |
| Works with any boolean condition | Works with `byte`, `short`, `char`, `int`, `String`, `enum` |

### Q4. What happens if `break` is missing inside a `switch` case?

**Fall-through** occurs: once a matching `case` executes, Java continues executing all following `case` blocks until it hits a `break` or the end of the `switch`.

### Q5. Which data types are allowed and NOT allowed in `switch`?

- **Allowed:** `byte`, `short`, `char`, `int` (and their wrapper classes), `String` (Java 7+), `enum`.
- **Not allowed:** `boolean`, `long`, `float`, `double`.

### Q6. Is `default` mandatory in `switch`, and where can it be written?

`default` is **optional**. It is usually placed at the end, though it can be placed anywhere inside `switch` (if placed in the middle without `break`, it will fall through to the next `case`).

### Q7. What is the difference between `if-else` and the Ternary Operator (`?:`)?

- **`?:` (Ternary):** Best for short, single-expression assignments (`String res = (n % 2 == 0) ? "Even" : "Odd";`).
- **`if-else`:** Best for multi-line statements or complex logic.

### Q8. What is the Dangling `else` problem?

When nested `if` statements are written without `{ }` braces, an `else` always pairs with the **nearest preceding unmatched `if`**. Always use `{ }` braces to keep logic clear.

### Q9. Why does `if (x = 5)` give a compile-time error in Java?

Because `=` is assignment (returns `5`, an `int`), whereas Java's `if` condition strictly requires a **`boolean`** (`true` or `false`). Use `if (x == 5)`.

### Q10. Output Question: What will this print?

```java
int n = 2;
switch (n) {
    case 1: System.out.print("One ");
    case 2: System.out.print("Two ");
    case 3: System.out.print("Three ");
    default: System.out.print("Done");
}
```

**Answer:** `Two Three Done` — because there is no `break` after `case 2`, execution falls through `case 3` and `default`.



