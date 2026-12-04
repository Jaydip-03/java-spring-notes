# Java Architecture

> [!summary] In this module
> Follow a Java program from source code through class loading, verification, execution, runtime memory and garbage collection. The examples use plain Java and the `javac`, `java` and `javap` tools.

## Learning map

- [[JDK, JRE and JVM]] — the development kit, runtime and virtual machine.
- [[Compilation and Bytecode]] — source compilation and class-file inspection.
- [[Class Loading, Linking and Initialization]] — how classes become ready to run.
- [[Interpreter and JIT Compiler]] — how the execution engine runs and optimizes bytecode.
- [[JVM Runtime Data Areas]] — memory regions used by a running JVM.
- [[Stack vs Heap and Stack Frames]] — per-thread frames, objects and method execution.
- [[Method Area, Metaspace, PC Register and Native Stack]] — remaining runtime areas.
- [[GC Roots, Reachability and Circular References]] — roots, reachability and cycles.
- [[Java Execution Lifecycle]] — an end-to-end walkthrough.
- [[Java Architecture Quick Revision]] — concise review and interview practice.

Related vault notes: [[../../Introduction|Java Introduction]], [[../Java Mastery Roadmap]], [[../Learning Tracker]].

## Suggested study order

1. Learn [[JDK, JRE and JVM]] and [[Compilation and Bytecode]].
2. Trace [[Class Loading, Linking and Initialization]], then [[Interpreter and JIT Compiler]].
3. Study [[JVM Runtime Data Areas]] and [[Stack vs Heap and Stack Frames]].
4. Review [[Method Area, Metaspace, PC Register and Native Stack]] and [[GC Roots, Reachability and Circular References]].
5. Explain the full flow using [[Java Execution Lifecycle]] and test yourself with [[Java Architecture Quick Revision]].

## One-sentence model

`javac` translates `.java` source to platform-neutral class-file bytecode; a platform's JVM loads and verifies those classes, initializes them, and executes their instructions using runtime memory, interpretation and/or JIT compilation, while the garbage collector reclaims unreachable heap objects.

