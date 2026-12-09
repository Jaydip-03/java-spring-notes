---
topic: Java Architecture
module: 01 - Java Architecture
tags: [java, jvm, memory, heap, stack, metaspace]
---

# 🧠 JVM Runtime Data Areas

> [!IMPORTANT]
> **Mental Model:** JVM memory is split into **Shared Areas** (visible to all threads: **Heap** and **Method Area**) and **Per-Thread Areas** (isolated per thread: **Java Stack**, **PC Register**, and **Native Method Stack**).

```mermaid
flowchart TB
  subgraph Shared["Shared Across All JVM Threads"]
    HEAP["Heap<br/>(Objects & Arrays)"]
    METHOD["Method Area / Metaspace<br/>(Class metadata & Runtime Constant Pool)"]
  end
  subgraph T1["Thread 1 (Private)"]
    PC1["PC Register"]
    ST1["Java Stack<br/>(Frame → Frame → Frame)"]
    NS1["Native Method Stack"]
  end
  subgraph T2["Thread 2 (Private)"]
    PC2["PC Register"]
    ST2["Java Stack<br/>(Frame → Frame)"]
    NS2["Native Method Stack"]
  end
  ST1 --> HEAP
  ST2 --> HEAP
  METHOD -. "class metadata" .-> ST1
  METHOD -. "class metadata" .-> ST2
```

## Area Overview

| Area | Sharing | Typical Contents / Purpose | Typical Failure |
| :--- | :--- | :--- | :--- |
| **Heap** | **Shared** | Objects and arrays | `OutOfMemoryError` (Java heap space) |
| **Method Area** | **Shared** *(spec concept)* | Per-class structures, method code, runtime constant pools | `OutOfMemoryError` (Metaspace) |
| **Java Stack** | **Per Thread** | Stack frames for active Java method invocations | `StackOverflowError` or `OutOfMemoryError` |
| **PC Register** | **Per Thread** | Current bytecode instruction address for that thread | No direct app-level capacity error |
| **Native Stack** | **Per Thread** *(impl-specific)* | Supports native (`JNI` / C) method execution | Stack-related errors |

> [!NOTE]
> The JVM specification defines these logical areas and error conditions; concrete JVMs (like HotSpot) choose how to implement and size them. Dive deeper: [[Stack vs Heap and Stack Frames]] and [[Method Area, Metaspace, PC Register and Native Stack]].

## Reference Paths Through the Areas

A thread's stack frame holds a local variable containing a **reference** (pointer) to an object on the **Heap**. That heap object can reference other objects, and `static` fields in class metadata can hold long-lived references too. Object lifetime is determined by **reachability** from GC Roots—not lexical scope alone. See [[GC Roots, Reachability and Circular References]].

## Common Misconceptions

> [!WARNING]
> - **“There is one stack for the whole JVM.”** Every Java thread gets its own private Java stack.
> - **“The heap belongs to one thread.”** The heap is shared—which is why shared mutable state requires synchronization.
> - **“Every JVM has the exact same memory layout.”** The spec defines logical areas; implementations differ.
> - **“All `OutOfMemoryError` errors mean Heap is full.”** Metaspace, thread stacks, or direct native buffers can also exhaust memory independently.

## Interview Checks

> [!QUESTION]
> **Q: Which runtime areas are per-thread?**
> Each thread has its own **PC Register** and **Java Stack** (and typically its own Native Method Stack).
>
> **Q: Which areas are shared?**
> The **Heap** and **Method Area** are shared across all threads.

**Next:** [[Stack vs Heap and Stack Frames]] · [[Method Area, Metaspace, PC Register and Native Stack]]
