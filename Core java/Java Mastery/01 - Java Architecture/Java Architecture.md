---
topic: Java Architecture
module: 01 - Overview
status: active
tags: [java, jvm, architecture, roadmap]
---

# ☕ Java Architecture

> [!IMPORTANT]
> **One-Sentence Mental Model:**
> `javac` translates `.java` source to platform-neutral class-file bytecode; a platform's **JVM** loads and verifies those classes, initializes them, and executes their instructions using runtime memory, interpretation, and **JIT compilation**, while the **Garbage Collector** reclaims unreachable heap objects.

> [!summary] In this module
> Follow a Java program from source code through class loading, verification, execution, runtime memory, and garbage collection. The examples use plain Java and the `javac`, `java`, and `javap` tools.

```mermaid
flowchart LR
    A["1. Source<br/>(.java)"] -->|"javac"| B["2. Bytecode<br/>(.class)"]
    B -->|"ClassLoader"| C["3. Linking &<br/>Initialization"]
    C -->|"Execution Engine"| D["4. Interpreter +<br/>JIT Compiler"]
    D -->|"Uses"| E["5. Runtime Memory<br/>& GC"]
```

## 🗺️ Learning Map

| Order | Note | Focus |
| :---: | :--- | :--- |
| 1 | [[JDK, JRE and JVM]] | The development kit, runtime, and virtual machine |
| 2 | [[Compilation and Bytecode]] | Source compilation and `javap` class-file inspection |
| 3 | [[Class Loading, Linking and Initialization]] | How classes become ready to run |
| 4 | [[Interpreter and JIT Compiler]] | How the execution engine runs and optimizes bytecode |
| 5 | [[JVM Runtime Data Areas]] | Memory regions used by a running JVM |
| 6 | [[Stack vs Heap and Stack Frames]] | Per-thread frames, objects, and method execution |
| 7 | [[Method Area, Metaspace, PC Register and Native Stack]] | Remaining runtime areas |
| 8 | [[GC Roots, Reachability and Circular References]] | Roots, reachability, and cycles |
| 9 | [[Java Execution Lifecycle]] | End-to-end walkthrough |
| 10 | [[Java Architecture Quick Revision]] | Concise review and interview practice |

Related vault notes: [[../../Introduction|Java Introduction]], [[../Java Mastery Roadmap]], [[../Learning Tracker]].

## 🧭 Suggested Study Order

1. Learn [[JDK, JRE and JVM]] and [[Compilation and Bytecode]].
2. Trace [[Class Loading, Linking and Initialization]], then [[Interpreter and JIT Compiler]].
3. Study [[JVM Runtime Data Areas]] and [[Stack vs Heap and Stack Frames]].
4. Review [[Method Area, Metaspace, PC Register and Native Stack]] and [[GC Roots, Reachability and Circular References]].
5. Explain the full flow using [[Java Execution Lifecycle]] and test yourself with [[Java Architecture Quick Revision]].
