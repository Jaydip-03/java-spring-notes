---
topic: Java Architecture
module: 01 - Java Architecture
type: revision
tags: [java, jvm, revision, interview-prep]
---

# ⚡ Java Architecture Quick Revision

> [!IMPORTANT]
> **End-to-End Flow:** `.java` Source → `javac` → `.class` Bytecode → JVM Launch → Load / Link / Initialize → `main()` → Interpret / JIT → GC → Exit.

## 1. One-Minute Revision Sheet

| Topic | Key Takeaway |
| :--- | :--- |
| **JDK** | Dev tools (`javac`, `java`, `javap`) + Runtime |
| **JRE** | Runtime libraries + JVM *(rarely packaged separately in modern JDKs)* |
| **JVM** | Loads, verifies, and executes `.class` bytecode *(host-specific)* |
| **Compilation** | `javac X.java` → `.class` bytecode; `javap -c X` disassembles it |
| **Class Lifecycle** | **Loading** → **Linking** *(Verify → Prepare → Resolve)* → **Initialization** |
| **Execution Engine** | **Interpreter** (fast startup) + **JIT Compiler** (compiles hot paths to native code) |
| **Runtime Areas** | **Per-thread:** Java Stack, PC Register, Native Stack • **Shared:** Heap, Method Area |
| **Stack Frames** | **Local Variable Array**, **Operand Stack**, **Frame Data** (pushed on call, popped on return) |
| **Heap vs Stack** | Objects/arrays live on **Heap**; thread-private method frames live on **Stack** |
| **Metaspace** | HotSpot's native-memory implementation for class metadata *(not the Method Area spec)* |
| **GC** | Tracing from **GC Roots**; unreachable objects & unreachable cycles are collected |

## 2. Commands to Remember

```bash
javac Hello.java          # compile source -> Hello.class
java Hello                # run on JVM
javap -c Hello            # inspect bytecode instructions
java -cp out Hello        # run with custom classpath
```

## 3. Interview Flash Questions

> [!QUESTION]
> 1. **Does Java compile to machine code?** `javac` emits JVM `.class` bytecode; the JVM interprets it and/or JIT-compiles hot paths to host machine code.
> 2. **What are the linking phases?** Verification, Preparation, and Resolution.
> 3. **Where are objects and references?** Objects/arrays live on the Heap; reference values live in local variables, fields, or arrays.
> 4. **Is Java pass-by-reference?** No—Java passes arguments **by value** (for objects, it passes the reference value).
> 5. **Can an unreachable cycle be collected?** Yes—reachability from GC Roots determines liveness, not reference counting.
> 6. **Does `System.gc()` force collection?** No, it is only a hint/request.
> 7. **Is Metaspace the method area?** No—Method Area is the JVM spec concept; Metaspace is HotSpot's native-memory implementation.
> 8. **What causes `StackOverflowError`?** Excessively deep or infinite recursion exhausting a thread's stack.
> 9. **When do static initializers run?** During Class Initialization on first active use *(except compile-time constant reads)*.
> 10. **What is platform independence?** Compatible JVMs on different OSes can execute the same `.class` bytecode format.

## 4. Self-Check

- [ ] Explain the complete lifecycle without notes.
- [ ] Compile, run, and disassemble a small Java class (`javac`, `java`, `javap -c`).
- [ ] Draw a stack frame and label its three parts.
- [ ] Explain why an unreachable object cycle can be collected.
- [ ] Distinguish Method Area, Heap, and HotSpot Metaspace.
- [ ] Practice the interview questions aloud.

## Topic Links

[[Java Architecture]] · [[JDK, JRE and JVM]] · [[Compilation and Bytecode]] · [[Class Loading, Linking and Initialization]] · [[Interpreter and JIT Compiler]] · [[JVM Runtime Data Areas]] · [[Stack vs Heap and Stack Frames]] · [[Method Area, Metaspace, PC Register and Native Stack]] · [[GC Roots, Reachability and Circular References]] · [[Java Execution Lifecycle]]
