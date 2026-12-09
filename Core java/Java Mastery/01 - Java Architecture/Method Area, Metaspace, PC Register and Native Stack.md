---
topic: Java Architecture
module: 01 - Java Architecture
tags: [java, jvm, metaspace, method-area, pc-register]
---

# 🗂️ Method Area, Metaspace, PC Register and Native Stack

> [!IMPORTANT]
> **Mental Model:** Beyond the **Heap** and **Java Stack**, the JVM tracks **class metadata** in the **Method Area** (implemented as **Metaspace** in HotSpot since Java 8), each thread's **current bytecode instruction** in its **PC Register**, and C/JNI calls in the **Native Method Stack**.

```mermaid
flowchart TB
  subgraph JVMThread["Each JVM Thread (Private)"]
    PC["PC Register<br/>(Current bytecode address)"]
    ST["Java Stack<br/>(Method frames)"]
    NS["Native Method Stack<br/>(JNI / C calls, if used)"]
  end
  subgraph Shared["Shared Runtime Structures"]
    MA["Method Area (JVM Spec)<br/>(Class metadata & Runtime Constant Pool)"]
    H["Heap<br/>(Objects & Arrays)"]
  end
  META["HotSpot Metaspace<br/>(Native memory implementation)"] -. "implements" .-> MA
```

## Area Breakdown

| Area | Scope | What It Stores | Key Detail |
| :--- | :--- | :--- | :--- |
| **Method Area** | Shared *(JVM Spec)* | Per-class structures, runtime constant pool, method/field metadata | Logical concept—not one mandatory physical layout |
| **Metaspace** | Shared *(HotSpot)* | Class metadata in **native OS memory** | Replaced PermGen in Java 8; metadata can be reclaimed when ClassLoader dies |
| **PC Register** | Per Thread | Address of the current JVM bytecode instruction | Undefined while executing a `native` method |
| **Native Stack** | Per Thread *(impl-specific)* | Call frames for `native` (JNI / C) methods | May be combined with or separate from the Java stack |

> [!NOTE]
> Do not treat **Method Area** and **Metaspace** as exact synonyms: *Method Area* is the JVM specification concept, while *Metaspace* is HotSpot's concrete implementation. Ordinary objects and arrays still live on the **Heap**.

## Common Misconceptions

> [!WARNING]
> - **“Metaspace is inside the Heap.”** HotSpot Metaspace uses **native memory**, separate from the Java object Heap.
> - **“The method area must be one contiguous region.”** The JVM spec defines logical behavior, not physical layout.
> - **“The PC register stores the `.java` source line number.”** It tracks the current JVM bytecode instruction, not human source lines.
> - **“Every native call always uses a separate OS stack.”** Physical arrangements are JVM implementation-dependent.

## Interview Checks

> [!QUESTION]
> **Q: Is Metaspace specified by the JVM standard?**
> No. The JVM specification defines the **Method Area**; **Metaspace** is HotSpot's native-memory implementation (introduced in Java 8 to replace PermGen).
>
> **Q: What is the PC register for?**
> It tracks the current bytecode instruction being executed by a JVM thread (and is undefined during native method calls).

**Next:** [[JVM Runtime Data Areas]] · [[Stack vs Heap and Stack Frames]]
