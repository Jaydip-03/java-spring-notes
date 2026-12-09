---
topic: Java Architecture
module: 01 - Java Architecture
tags: [java, jvm, lifecycle, execution, javac]
---

# 🚀 Java Execution Lifecycle

> [!IMPORTANT]
> **Mental Model:** Running a Java app is a two-stage journey: **Compile Time** (`javac` turns `.java` into `.class` bytecode) and **Runtime** (`java` starts the JVM, loads/links/initializes classes on demand, executes `main`, JIT-optimizes hot paths, and runs GC).

## End-to-End Overview

```mermaid
flowchart TD
  SRC["1. Write .java source"] --> COMPILE["2. javac parses, checks & compiles"]
  COMPILE --> CLASS["3. .class files (bytecode + metadata)"]
  CLASS --> LAUNCH["4. java launcher starts JVM & entry class"]
  LAUNCH --> LOAD["5. Load required classes (ClassLoader)"]
  LOAD --> LINK["6. Link: Verify → Prepare → Resolve"]
  LINK --> INIT["7. Initialize classes on active use"]
  INIT --> MAIN["8. Invoke main(String[] args)"]
  MAIN --> ENGINE["9. Execution Engine interprets bytecode"]
  ENGINE --> PROFILE["Collect runtime execution profile"]
  PROFILE --> HOT{"Hot code?"}
  HOT -->|"Yes"| JIT["JIT compiles & optimizes"]
  HOT -->|"No"| ENGINE
  JIT --> ENGINE
  ENGINE --> GC["GC reclaims unreachable heap objects"]
  GC --> EXIT["App completes / JVM exits"]
```

> [!NOTE]
> This is a practical model—loading and linking can be lazy, execution strategies vary, and garbage collection may run zero or many times during execution.

## Step-by-Step Walkthrough

1. **Write Source:** Create `.java` files with classes, fields, and methods.
2. **Compile:** `javac` checks syntax and types, then emits `.class` files.
3. **Launch:** `java ClassName` (or a JAR/module) starts the JVM and locates the entry class.
4. **Load & Link:** Required classes are loaded; bytecode is verified, static storage prepared, and symbolic references resolved.
5. **Initialize:** Active use triggers static field initializers and `static { ... }` blocks.
6. **Enter `main`:** The launcher invokes `public static void main(String[] args)`.
7. **Execute:** Method calls push stack frames, bytecode is interpreted, and hot paths are JIT-compiled.
8. **Manage Memory:** Objects live on the Heap; GC reclaims objects unreachable from GC roots.
9. **Finish:** When all non-daemon threads complete, the JVM shuts down and releases OS resources.

## Complete Lifecycle Example

Save as `LifecycleDemo.java`:

```java
class Greeting {
    static {
        System.out.println("1. Greeting initialized");
    }

    static String message() {
        return "3. Hello from bytecode execution";
    }
}

public class LifecycleDemo {
    public static void main(String[] args) {
        System.out.println("2. main started");
        String result = Greeting.message();
        System.out.println(result);
    }
}
```

Compile, inspect, and run:

```bash
javac LifecycleDemo.java
javap -c LifecycleDemo
java LifecycleDemo
```

Expected runtime output:

```text
2. main started
1. Greeting initialized
3. Hello from bytecode execution
```

> [!TIP]
> Notice the order! `LifecycleDemo.main` starts *first* (`2. main started`), and `Greeting` is only initialized (`1. Greeting initialized`) when `Greeting.message()` is actively called.

## Common Misconceptions

> [!WARNING]
> - **“The compiler runs the program.”** Compilation produces `.class` files; the JVM executes them later.
> - **“All classes load and initialize before `main`.”** Classes are loaded and initialized lazily on active use.
> - **“GC is the final step after `main`.”** GC runs dynamically during execution whenever needed.
> - **“JIT changes program results.”** Valid JIT optimizations always preserve specified Java semantics.

## Interview Checks

> [!QUESTION]
> **Q: Describe Java execution from `.java` to output.**
> `javac` compiles source to `.class` bytecode → `java` launches the JVM → ClassLoader loads/links/initializes classes on demand → JVM invokes `main` → Execution Engine interprets & JIT-compiles hot code → GC manages heap memory until exit.
>
> **Q: When does static initialization occur?**
> During class initialization, triggered by first active use—not necessarily before `main` begins.

**Next:** [[JDK, JRE and JVM]] · [[Compilation and Bytecode]] · [[Class Loading, Linking and Initialization]]
