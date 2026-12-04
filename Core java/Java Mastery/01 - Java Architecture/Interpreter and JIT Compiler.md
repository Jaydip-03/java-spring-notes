# Interpreter and JIT Compiler

## Interpreter

The execution engine can interpret bytecode instructions, executing them without first compiling an entire method to native code. This supports quick startup and execution of code that runs only briefly.

## Just-in-time compilation

A **JIT compiler** compiles frequently executed (“hot”) methods or code paths into native machine code while the application runs. The JVM gathers runtime profile information and can optimize based on observed behavior. If assumptions later become invalid, optimized code can be deoptimized and execution can return to less optimized paths.

```mermaid
flowchart LR
  BC[Bytecode] --> INT[Interpreter]
  INT -->|profiles execution| HOT{Hot code?}
  HOT -->|no| INT
  HOT -->|yes| JIT[JIT compiler]
  JIT --> NATIVE[Optimized native code]
  NATIVE --> RUN[Execution on host CPU]
```

The precise tiering strategy, thresholds and compiler names vary by JVM implementation and configuration.

## Why use both?

Interpretation lets a program start without waiting for every method to compile. JIT compilation spends extra work on code likely to run many times, potentially making long-running applications faster. Startup time, warm-up, memory use and throughput are trade-offs; “JIT always makes every program faster” is not guaranteed.

## Example mental model

Suppose `calculateTotal` is called once during a short script: it may remain interpreted. If a web service calls it millions of times, the JVM may identify it as hot and compile it. This is a simplified conceptual example, not a promise that a particular method is compiled at a specific call count.

## Common misconceptions

- **“JIT compilation happens before the program starts.”** It typically happens dynamically during execution.
- **“The JVM compiles every method.”** It may interpret cold code and compile selected hot code.
- **“Native code means the Java bytecode is no longer relevant.”** Class loading, runtime checks, deoptimization and GC still involve JVM runtime machinery.
- **“Warm-up is always required for correctness.”** Warm-up can affect performance measurements, not program semantics.

## Interview checks

**Q: What is the benefit of JIT compilation?**  
A: It can use runtime observations to compile frequently executed bytecode into optimized native code, improving performance for sustained workloads.

**Q: How do interpretation and JIT complement each other?**  
A: Interpretation can begin execution quickly; JIT compilation targets code that proves frequently used.

**Next:** [[JVM Runtime Data Areas]] · [[Java Execution Lifecycle]]
