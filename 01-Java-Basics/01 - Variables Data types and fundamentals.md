# 📘 01 - Variables, Data Types & Fundamentals

> 📚 Source: *Java: The Complete Reference* — Ch. 2 (An Overview of Java) + Ch. 3 (Data Types, Variables & Arrays — up to Arrays)

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Status](https://img.shields.io/badge/status-in%20progress-yellow)
![Topic](https://img.shields.io/badge/topic-fundamentals-blue)

---

## 🧭 Chapter 2 Overview — *An Overview of Java* (quick recap)

Java is built on **3 OOP pillars**:

| Pillar | Meaning |        [Uploading 01-variables-datatypes-fundamentals.md…]()

|---|---|
| 🔒 **Encapsulation** | Binds data + code together, hides internals behind a public interface |
| 🧬 **Inheritance** | One class acquires properties/behavior of another (parent → child) |
| 🎭 **Polymorphism** | One interface, many implementations ("one interface, multiple methods") |

**First Java Program essentials:**
```java
class Example {
    public static void main(String args[]) {
        System.out.println("This is a simple Java program.");
    }
}
```
- File name **must match** the public class name (`Example.java` ↔ `class Example`) — Java is **case-sensitive**.
- `javac` → compiles to bytecode (`.class`). `java` → runs it on the JVM.
- `public` → accessible outside class. `static` → callable without creating an object. `void` → returns nothing.

**Lexical elements:** whitespace, identifiers, literals, comments, separators, keywords (50 keywords, `const` & `goto` reserved but unused).

**Comments:** `//` single-line, `/* */` multi-line, `/** */` documentation.

**Separators:** `()` `{}` `[]` `,` `;` `.` `:`

---

## 🧱 Chapter 3 — Data Types, Variables & Type Conversion

### Java is Strongly Typed
- Every variable, expression has a fixed type.
- No automatic coercion between incompatible types — compiler enforces this at compile time.

### Primitive Types (8 total)

| Category | Types |
|---|---|
| Integers | `byte`, `short`, `int`, `long` |
| Floating-point | `float`, `double` |
| Character | `char` |
| Boolean | `boolean` |

> 💡 Sizes are **fixed across all platforms** (unlike C/C++) — this is what gives Java portability.

#### Integer Types

| Type | Width | Range |
|---|---|---|
| `byte` | 8-bit | −128 to 127 |
| `short` | 16-bit | −32,768 to 32,767 |
| `int` | 32-bit | −2,147,483,648 to 2,147,483,647 |
| `long` | 64-bit | very large range |

- All integer types are **signed** — Java has no unsigned integers.
- `int` is the default & most-used choice, even when a smaller type would fit — because `byte`/`short` get **promoted to `int`** in expressions anyway.

#### Floating-Point Types

| Type | Width | Notes |
|---|---|---|
| `float` | 32-bit | single precision, needs `f`/`F` suffix (e.g. `5.67f`) |
| `double` | 64-bit | **default** for floating literals, higher precision |

- All transcendental math functions (`sin()`, `cos()`, `sqrt()`) return `double`.

#### char
- **16-bit unsigned** type (0 to 65,535) — stores **Unicode**, not ASCII like C/C++.
- Since it's unsigned & integral, you can do arithmetic on it: `ch++` moves to next Unicode char.
```java
char ch = 'X';
ch++;           // ch is now 'Y'
```

#### boolean
- Only `true` / `false` — **not** 0/1 like C.
- Required by `if`, `for` conditions and returned by relational operators (`<`, `>`, `==`, etc.)

---

### Literals

| Type | Examples | Notes |
|---|---|---|
| Integer | `123`, `0x1F` (hex), `045` (octal), `0b1010` (binary) | underscores allowed: `1_23_456` |
| Floating-point | `2.0`, `3.14159`, `6.022E23` | defaults to `double`; use `f`/`F` for float |
| Boolean | `true`, `false` | never equal to `1`/`0` |
| Character | `'a'`, `'\n'`, `'\uXXXX'` (unicode), `'\ddd'` (octal) | single quotes |
| String | `"Hello World"` | double quotes; **must** be on a single line (no line-continuation) |

> ⚠️ Underscores in literals **can't** be at the start/end, and can't touch a decimal point, `f`/`F`/`L` suffix, or the `0x`/`0b` prefix.

---

### Variables

**Declaration syntax:**
```java
type identifier [= value] [, identifier [= value] ...];
```
```java
int a, b, c;
int d = 3, e, f = 5;
double pi = 3.14159;
```

**Dynamic Initialization** — initializer can be any valid expression, not just a constant:
```java
double c = Math.sqrt(a * a + b * b);   // computed at runtime
```

### Scope & Lifetime
- A **block** (`{ }`) defines a scope.
- Inner scopes can see outer-scope variables — **not** the reverse.
- Variables are **created on entering** their scope and **destroyed on leaving** it → they don't retain values across calls.
- ❌ You **cannot** redeclare a variable with the same name in a nested inner scope (unlike C).

```java
int bar = 1;
{
    int bar = 2; // ❌ Compile-time error: bar already defined
}
```

---

### Type Conversion & Casting

**Automatic (widening) conversion** happens when:
1. The two types are compatible, **and**
2. Destination type is **larger** than source type

```java
int i = 100;
long l = i;     // ✅ automatic widening
```

**Casting (narrowing conversion)** — needed when converting to a *smaller* incompatible type:
```java
(target-type) value
```
```java
int i = 257;
byte b = (byte) i;     // b = 1 (257 % 256)

double d = 323.142;
int x = (int) d;       // x = 323 (fraction truncated)
byte y = (byte) d;     // y = 67  (truncate + mod 256)
```

### Automatic Type Promotion in Expressions
- `byte`, `short`, `char` are **always promoted to `int`** during expression evaluation.
- If one operand is `long` → whole expr becomes `long`.
- If one operand is `float` → whole expr becomes `float`.
- If any operand is `double` → result is `double`.

```java
byte b = 50;
b = b * 2;          // ❌ Error! int cannot be assigned to byte (auto-promoted)
b = (byte)(b * 2);  // ✅ explicit cast fixes it
```

---

## ⚠️ Common Mistakes

- ❌ Forgetting `byte`/`short` get promoted to `int` in expressions → causes "incompatible types" errors on reassignment (`b = b * 2` fails without a cast).
- ❌ Assuming `char` is 8-bit like in C/C++ — it's **16-bit Unicode** in Java.
- ❌ Treating `boolean` as numeric (`if (x == 1)` instead of `if (x)`), or writing redundant `if (b == true)`.
- ❌ Forgetting the `f`/`F` suffix on `float` literals — `float f = 5.67;` won't compile (5.67 defaults to `double`).
- ❌ Losing precision silently with narrowing casts — `(byte)`/`(int)` casts **truncate/wrap**, they don't round or warn.
- ❌ Redeclaring a variable name in a nested block — Java forbids shadowing within the same method (unlike some other languages).
- ❌ Using a variable before its declaration line, even within the same scope.
- ❌ Mismatched file name vs public class name → won't compile.

---

## 📝 Practice Problems (LeetCode)

| # | Problem | Topic |
|---|---|---|
| [7](https://leetcode.com/problems/reverse-integer/) | Reverse Integer | int overflow, type range |
| [9](https://leetcode.com/problems/palindrome-number/) | Palindrome Number | integer manipulation |
| [13](https://leetcode.com/problems/roman-to-integer/) | Roman to Integer | char ↔ int mapping, HashMap |
| [58](https://leetcode.com/problems/length-of-last-word/) | Length of Last Word | String basics |
| [66](https://leetcode.com/problems/plus-one/) | Plus One | array + int arithmetic |
| [168](https://leetcode.com/problems/excel-sheet-column-title/) | Excel Sheet Column Title | char arithmetic, base conversion |
| [171](https://leetcode.com/problems/excel-sheet-column-number/) | Excel Sheet Column Number | char → int conversion |
| [191](https://leetcode.com/problems/number-of-1-bits/) | Number of 1 Bits | bitwise ops, int representation |
| [258](https://leetcode.com/problems/add-digits/) | Add Digits | digit extraction, modulo |
| [412](https://leetcode.com/problems/fizz-buzz/) | Fizz Buzz | basic control flow + type casting |

---

*🔖 Next: `02 - Operators & Control Statements`*
