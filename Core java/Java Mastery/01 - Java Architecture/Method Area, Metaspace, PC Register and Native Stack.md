# Method Area, Metaspace, PC Register and Native Stack

## Method area

The **method area** is a JVM specification runtime area shared among threads. It holds per-class structures such as run-time constant pools, field and method data, and method/constructor code. The specification defines behavior, not one mandatory physical layout or collection strategy.

## Metaspace

**Metaspace** is HotSpot's implementation approach for class metadata, introduced in Java 8 in place of the old permanent generation. It uses native memory rather than the Java heap and can grow subject to available memory and configured limits. Under suitable conditions, metadata for classes whose class loaders are no longer live can be reclaimed.

Do not treat “method area” and “Metaspace” as exact synonyms: one is a specification concept; the other is an implementation detail. Ordinary objects and arrays still use the heap model.

## PC register

Each JVM thread has a **program counter (PC) register** representing the address of the current JVM instruction for the executing method. Its value is undefined while executing a native method.

## Native method stack

JVM implementations may use native stacks for native methods (for example, code reached through JNI). Their arrangement is implementation-dependent; some implementations combine them with ordinary thread stacks. Native stack exhaustion can cause a stack-related error.

```mermaid
flowchart TB
  subgraph JVMThread[Each JVM thread]
    PC[PC register]
    ST[Java stack: method frames]
    NS[Native method stack, if used]
  end
  subgraph Shared[Shared runtime structures]
    MA[Method area concept: class metadata and runtime constant pools]
    H[Heap: objects and arrays]
  end
  META[HotSpot Metaspace: class metadata implementation] -. implements in part .-> MA
```

## Common misconceptions

- **“Metaspace is the heap.”** HotSpot Metaspace is native-memory class metadata storage, separate from the Java object heap.
- **“The method area must be one contiguous region.”** The specification defines logical behavior, not a single physical layout.
- **“The PC register stores the source line number.”** It tracks a JVM instruction position, not a human-readable source line.
- **“Every native call uses a separately visible native stack.”** Physical arrangements are implementation-dependent.

## Interview checks

**Q: Is Metaspace specified by the JVM standard?** No. The specification defines a method area; Metaspace is a HotSpot implementation detail.

**Q: What is the PC register for?** It tracks the current bytecode instruction for a JVM thread executing a Java method.

**Next:** [[JVM Runtime Data Areas]] · [[Stack vs Heap and Stack Frames]]
