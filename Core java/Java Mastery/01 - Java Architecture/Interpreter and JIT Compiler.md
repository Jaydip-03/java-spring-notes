---
topic: Java Architecture
module: 01 - Java Architecture
tags: [java, jvm, interpreter, jit, performance]
---

# ⚡ Interpreter and JIT Compiler

> [!IMPORTANT]
> **Mental Model:** The JVM Execution Engine uses a **hybrid strategy**: the **Interpreter** gives fast startup by executing bytecode immediately, while the **JIT (Just-In-Time) Compiler** watches for frequently executed ("hot") code and compiles it into optimized native machine code.

```mermaid
flowchart LR
  BC["Bytecode (.class)"] --> INT["Interpreter<br/>(Fast Startup)"]
  INT -->|"Profiles execution"| HOT{"Hot Code?"}
  HOT -->|"No (Cold)"| INT
  HOT -->|"Yes (Hotspot)"| JIT["JIT Compiler"]
  JIT --> NATIVE["Optimized Native Code"]
  NATIVE --> RUN["Host CPU Execution"]
```

## Interpreter vs JIT Compiler

| Feature | Interpreter | JIT Compiler |
| :--- | :--- | :--- |
| **How it works** | Reads & executes bytecode instruction-by-instruction | Compiles entire hot methods/loops to native CPU code |
| **Startup speed** | **Fast** (no compile delay) | **Slower** (needs warm-up & profiling) |
| **Peak throughput** | Lower | **High** (inlining, dead-code elimination, loop unrolling) |
| **Deoptimization** | N/A | Can fall back to interpreter if runtime assumptions change |

> [!NOTE]
> The precise tiering strategy, thresholds, and compiler names (e.g., HotSpot C1/C2) vary by JVM implementation and configuration.

## Why Use Both?

- Interpretation lets a program start immediately without waiting for every method to compile.
- JIT compilation invests extra CPU work on code likely to run thousands or millions of times, dramatically improving long-running backend throughput (e.g., Spring Boot REST endpoints).
- Startup time, warm-up, memory use, and throughput are trade-offs—*"JIT always makes every program faster"* is not guaranteed for short-lived scripts.

> [!TIP]
> **Mental Model Example:**
> Suppose `calculateTotal()` is called once in a short CLI script: it stays **interpreted**. If a Spring Boot service calls it millions of times, the JVM flags it as **hot** and JIT-compiles it to native machine code.

## Common Misconceptions

> [!WARNING]
> - **“JIT compilation happens before the program starts.”** It happens dynamically at runtime during execution.
> - **“The JVM compiles every method.”** It interprets cold code and compiles selected hot code.
> - **“Native code means Java bytecode is no longer relevant.”** Class loading, runtime checks, deoptimization, and GC still rely on JVM machinery.
> - **“Warm-up is required for correctness.”** Warm-up affects *performance benchmarks*, not program semantics.

## Interview Checks

> [!QUESTION]
> **Q: What is the benefit of JIT compilation?**
> It uses runtime profiling to compile frequently executed bytecode into optimized native code, boosting throughput for sustained workloads.
>
> **Q: How do interpretation and JIT complement each other?**
> Interpretation provides fast startup; JIT compilation optimizes the hot paths that matter most over time.

**Next:** [[JVM Runtime Data Areas]] · [[Java Execution Lifecycle]]
