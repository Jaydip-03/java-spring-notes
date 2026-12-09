---
topic: Java Architecture
module: 01 - Java Architecture
tags: [java, classloader, linking, initialization, jvm]
---

# 🔄 Class Loading, Linking and Initialization

> [!IMPORTANT]
> **Mental Model:** The JVM loads classes **on demand** (lazily) when first actively used—not all at startup. Every loaded class passes through three distinct phases: **Loading → Linking → Initialization**.

```mermaid
flowchart LR
    L["1. Loading<br/>(ClassLoader reads .class)"] --> V["2a. Verification<br/>(Bytecode safety check)"]
    V --> P["2b. Preparation<br/>(Static fields = defaults)"]
    P --> R["2c. Resolution<br/>(Symbolic → Direct refs)"]
    R --> I["3. Initialization<br/>(Static blocks & values run)"]
```

## 1. Loading

A **ClassLoader** locates a class representation and creates the JVM's runtime `Class` description. The built-in loader hierarchy commonly delegates upward to a parent before attempting to load locally; custom class loaders can load classes from networks, databases, or encrypted archives.

```mermaid
flowchart BT
    APP["Application ClassLoader<br/>(Classpath / App classes)"] -->|"delegates to"| PLT["Platform ClassLoader<br/>(JDK modules)"]
    PLT -->|"delegates to"| BOOT["Bootstrap ClassLoader<br/>(java.lang.*, core JDK)"]
```

> [!NOTE]
> At runtime, a class is uniquely identified by **both** its binary name **and** its defining ClassLoader—the same class name loaded by two different loaders represents two distinct types.

## 2. Linking

| Sub-Step | What Happens | Key Detail |
| :--- | :--- | :--- |
| **1. Verification** | Checks that `.class` structure and bytecode obey JVM safety constraints | Protects runtime integrity |
| **2. Preparation** | Allocates memory for `static` fields and assigns **default values** (`0`, `false`, `null`) | Compile-time `static final` constants may be set here |
| **3. Resolution** | Turns symbolic references in the Constant Pool into direct memory references | May happen lazily when an instruction executes |

## 3. Initialization

Executes class initialization code: `static` field initializers and `static { ... }` blocks in **textual order**, along with superclass initialization first.

Triggered by **active uses**:
- Creating an instance (`new`)
- Invoking a declared `static` method
- Assigning or reading a non-constant `static` field *(compile-time constants do not necessarily trigger initialization)*

## Demonstration

Save as `StartupOrder.java`, then run `javac StartupOrder.java` and `java StartupOrder`:

```java
class Parent {
    static { System.out.println("Parent initialized"); }
}

public class StartupOrder extends Parent {
    static int count = printAndReturn();
    static { System.out.println("StartupOrder block"); }

    static int printAndReturn() {
        System.out.println("StartupOrder field initializer");
        return 7;
    }

    public static void main(String[] args) {
        System.out.println("main: " + count);
    }
}
```

Expected output:

```text
Parent initialized
StartupOrder field initializer
StartupOrder block
main: 7
```

Static initialization runs **once** per runtime class identity and is **synchronized** by the JVM so other threads never observe a partially initialized class.

## Common Misconceptions

> [!WARNING]
> - **“Every class loads before `main`.”** Classes are typically loaded on demand.
> - **“Loading, linking and initialization are one operation.”** They are distinct phases; parts of linking/resolution can be lazy.
> - **“Static fields get their explicit values immediately.”** Preparation first assigns defaults (`0`/`null`); Initialization runs explicit initializers.
> - **“A class name alone uniquely identifies a type.”** Its defining ClassLoader matters too.

## Interview Checks

> [!QUESTION]
> **Q: Name the linking stages.**
> Verification, Preparation, and Resolution.
>
> **Q: What is the difference between Preparation and Initialization?**
> Preparation allocates static storage and assigns default values; Initialization executes static initializers and static blocks.

**Next:** [[Compilation and Bytecode]] · [[Java Execution Lifecycle]]
