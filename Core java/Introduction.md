---
topic: Core Java
module: 01 - Foundations
status: published
tags: [java, jvm, bytecode, wora, interview-prep]
---

# ☕ Introduction to Java

> [!IMPORTANT]
> **Mental Model (WORA — Write Once, Run Anywhere):**
> Unlike C/C++ (which compile directly into OS-specific machine code), Java compiles your `.java` source code into **platform-neutral Bytecode (`.class`)**. Any OS with a **JVM** can then run that same bytecode.

| Aspect                | Summary                                                                                               |
| :-------------------- | :---------------------------------------------------------------------------------------------------- |
| **Creator & History** | James Gosling & the Green Team at **Sun Microsystems** (1991) → acquired by **Oracle**                |
| **Key Releases**      | **JDK 1.0** (1996) • **Java 8** (2014: Lambdas, Streams) • **Java 21/23+** (Virtual Threads, Records) |
| **Paradigm**          | High-level, **Object-Oriented**, **Statically Typed**, and Imperative                                 |
| **Portability**       | **Bytecode (`.class`)** runs on any OS that has a **JVM**                                             |
| **Memory**            | Automatic dynamic memory allocation + **Garbage Collector (GC)**                                      |

---

## 1. What is Java?

- **Java** is a high-level, object-oriented programming language designed from day one to be **platform-independent**.
- Created by **James Gosling** and his team (*The Green Team*) at **Sun Microsystems** in **1991** (originally called *Oak*), and now owned by **Oracle Corporation**.
- **Timeline Highlights:**
  - **JDK 1.0 (1996):** First public release.
  - **Java 8 / JDK 1.8 (2014):** Landmark release introducing **Lambda Expressions**, **Stream API**, `Optional`, and new Date/Time API.
  - **Modern Java (JDK 17 / 21 / 23+):** LTS & modern releases with **Records**, **Pattern Matching**, and **Virtual Threads** (Project Loom).
- **Statically Typed:** Every variable's type must be known at compile time (`int count = 10;`), catching type bugs *before* the code runs.

---

## 2. Why is Java Platform Independent?

```mermaid
flowchart LR
    A["HelloWorld.java<br/>(Source Code)"] -->|"javac (Compiler)"| B["HelloWorld.class<br/>(Bytecode)"]
    B -->|"JVM (Windows)"| C["Windows Machine Code"]
    B -->|"JVM (macOS)"| D["macOS Machine Code"]
    B -->|"JVM (Linux)"| E["Linux Machine Code"]
```

### How It Works Step-by-Step
1. You write human-readable code in `HelloWorld.java`.
2. The Java Compiler (`javac`) checks syntax/types and compiles it into **Bytecode** (`HelloWorld.class`)—an intermediate instruction set not tied to any CPU or OS.
3. The **JVM (Java Virtual Machine)** on your target OS reads that `.class` file and translates it into native machine code using the **Interpreter** and **JIT (Just-In-Time) Compiler**.

> [!WARNING]
> **Classic Interview Trap:**
> - **Java (Bytecode)** is **platform-independent** (*Write Once, Run Anywhere*).
> - **The JVM itself** is **platform-dependent**—you install a Windows JVM on Windows, a Linux JVM on Linux, and a macOS JVM on Mac!

---

## 3. JDK vs JRE vs JVM (Quick Architecture)

```mermaid
flowchart TD
    subgraph JDK["JDK (Java Development Kit) — For Developers"]
        direction TB
        DevTools["Dev Tools: javac, javadoc, jdb"]
        subgraph JRE["JRE (Java Runtime Environment) — To Run Apps"]
            direction TB
            Libs["Core Libraries (java.lang, java.util...)"]
            subgraph JVM["JVM (Java Virtual Machine) — Executes Bytecode"]
                Engine["ClassLoader + Execution Engine + GC"]
            end
        end
    end
```

| Component | What It Contains | Who Needs It? |
| :--- | :--- | :--- |
| **JVM** | ClassLoader, Runtime Data Areas, Execution Engine (JIT + GC) | Runs `.class` bytecode |
| **JRE** | **JVM** + Core Java Class Libraries (`rt.jar` / modules) | End users running Java apps |
| **JDK** | **JRE** + Developer Tools (`javac` compiler, debugger, `jar`) | **Java / Spring Boot Developers** |

---

## 4. Your First Java Program

```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, Java!");
    }
}
```

```bash
# 1. Compile source code -> generates HelloWorld.class (Bytecode)
javac HelloWorld.java

# 2. Run bytecode on the JVM
java HelloWorld
```

> [!TIP]
> **Why `public static void main`?**
> - `public`: Accessible by the JVM from outside the class.
> - `static`: JVM can invoke `main()` without creating an object of `HelloWorld` first.
> - `void`: Returns nothing to the OS when the program starts.

---

## 5. Key Features of Java

- **Object-Oriented (OOP):** Built around **Encapsulation**, **Inheritance**, **Polymorphism**, and **Abstraction** for modular, maintainable code.
- **Platform Independent:** Compiled `.class` bytecode runs anywhere a JVM exists.
- **Robust & Secure:** Strong compile-time type checking, no raw pointer arithmetic, automatic **Garbage Collection**, and structured **Exception Handling** (`try / catch / finally`) prevent sudden crashes.
- **Dynamic Memory Allocation:** Objects are allocated on the **Heap** at runtime, and unused objects are automatically reclaimed by the **Garbage Collector (GC)**.
- **Portable:** *Write Once, Run Anywhere (WORA)*—same `.jar` / `.class` runs across dev laptops, Docker containers, and cloud Linux servers.
- **Multithreaded:** Built-in support for concurrent execution (`Thread`, `ExecutorService`, and modern **Virtual Threads**).

---

## 6. Next Notes in Core Java
- [[JDK vs JRE vs JVM Deep Dive]]
- [[JVM Memory Model (Heap, Stack, Metaspace)]]
- [[Java Thread Scheduler]]
