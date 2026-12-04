# Java Architecture Quick Revision

## One-minute revision sheet

- **JDK:** development tools plus runtime components; includes `javac`, `java` and `javap`.
- **JRE:** conceptual runtime libraries/support plus JVM; separate packaging is less common in modern JDK distributions.
- **JVM:** loads, verifies and executes class files; implementations are host-specific.
- **Compilation:** `javac X.java` creates `.class` bytecode; `javap -c X` disassembles it; `java X` launches it.
- **Class lifecycle:** loading → linking (verification, preparation, resolution) → initialization.
- **Execution:** interpreter can start code; JIT may compile hot paths to native code and optimize using runtime data.
- **Runtime areas:** per-thread Java stacks and PC registers; shared heap and method-area concept; native method stacks may be used.
- **Frames:** local-variable array, operand stack and frame data; a call pushes a frame and return pops it.
- **Heap vs stack:** objects/arrays are conceptually heap allocated; each thread has its own stack of frames.
- **Metaspace:** HotSpot's native-memory implementation for class metadata; not identical to the JVM method-area concept.
- **GC:** tracing begins at GC roots; unreachable objects are eligible for reclamation; unreachable cycles can be collected.
- **Lifecycle:** source → bytecode → JVM launch → load/link/init → `main` → interpret/JIT → GC as needed → exit.

## Commands to remember

```text
javac Hello.java
java Hello
javap -c Hello
java -cp out Hello
```

## Interview flash questions

1. **Does Java compile to machine code?** `javac` emits JVM class-file bytecode; a JVM may interpret it and/or JIT-compile code to host machine code.
2. **What are the linking phases?** Verification, preparation and resolution.
3. **Where are objects and references?** Objects/arrays are conceptually on the heap; reference values can be in locals, fields or arrays.
4. **Is Java pass-by-reference?** No. It passes values; an object argument's value is a reference.
5. **Can an unreachable cycle be collected?** Yes. Liveness is determined by reachability from roots, not reference counting alone.
6. **Does `System.gc()` force collection?** No, it is only a request/hint.
7. **Is Metaspace the method area?** No. Method area is a specification concept; Metaspace is a HotSpot implementation.
8. **What causes `StackOverflowError`?** Commonly excessively deep recursion or otherwise exhausted thread stack.
9. **When do static initializers run?** During class initialization, triggered by active use, with specification-defined exceptions such as compile-time constant reads.
10. **What is platform independence?** Compatible JVMs on different hosts can execute the same class-file format, subject to API and environment compatibility.

## Self-check

- [ ] Explain the complete lifecycle without notes.
- [ ] Compile, run and disassemble a small Java class.
- [ ] Draw a stack frame and label its three parts.
- [ ] Explain why an unreachable object cycle can be collected.
- [ ] Distinguish method area, heap and HotSpot Metaspace.
- [ ] Practice the interview questions aloud; continue practical revision and interview practice.

## Topic links

[[Java Architecture]] · [[JDK, JRE and JVM]] · [[Compilation and Bytecode]] · [[Class Loading, Linking and Initialization]] · [[Interpreter and JIT Compiler]] · [[JVM Runtime Data Areas]] · [[Stack vs Heap and Stack Frames]] · [[Method Area, Metaspace, PC Register and Native Stack]] · [[GC Roots, Reachability and Circular References]] · [[Java Execution Lifecycle]]
