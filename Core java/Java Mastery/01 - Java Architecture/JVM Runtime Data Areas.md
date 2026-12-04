# JVM Runtime Data Areas

The JVM specification distinguishes runtime data areas by their behavior and sharing. Some are per-thread and some are shared. Implementations can arrange them differently from a diagram.

```mermaid
flowchart TB
  subgraph Shared[Shared across JVM threads]
    HEAP[Heap<br/>objects and arrays]
    METHOD[Method area concept<br/>class structures and runtime constant pools]
  end
  subgraph T1[Thread 1]
    PC1[PC register]
    ST1[Java stack<br/>frame → frame → frame]
    NS1[Native method stack, if used]
  end
  subgraph T2[Thread 2]
    PC2[PC register]
    ST2[Java stack<br/>frame → frame]
    NS2[Native method stack, if used]
  end
  ST1 --> HEAP
  ST2 --> HEAP
  METHOD -. class metadata informs execution .-> ST1
  METHOD -. class metadata informs execution .-> ST2
```

## Area overview

| Area | Sharing | Typical contents / purpose | Typical failure |
|---|---|---|---|
| Heap | Shared | Objects and arrays | `OutOfMemoryError` if allocation cannot be satisfied |
| Method area | Shared (specification concept) | Per-class structures, method data/code and runtime constant pools | `OutOfMemoryError` if implementation cannot meet allocation |
| Java stack | One per thread | Frames for Java method invocations | `StackOverflowError` or `OutOfMemoryError` in certain conditions |
| PC register | One per thread | Current JVM instruction position for a Java method | No direct application-level capacity error |
| Native method stack | Per thread or implementation-specific | Support for native method execution | Stack-related errors can occur |

The JVM specification defines the runtime areas and possible errors; specific JVMs choose how to implement and size them. Details: [[Stack vs Heap and Stack Frames]] and [[Method Area, Metaspace, PC Register and Native Stack]].

## Reference paths through the areas

A thread's frame can hold a reference in its local-variable array. That reference can reach a heap object, which in turn refers to other objects. Static/class data can form other long-lived paths to objects. Reachability is why object lifetime cannot be inferred only from lexical scope. See [[GC Roots, Reachability and Circular References]].

## Common misconceptions

- **“There is one stack for the whole JVM.”** Each Java thread has its own Java stack.
- **“The heap belongs to one thread.”** The heap is shared, although applications must still manage thread safety for shared mutable objects.
- **“Every JVM has the same memory layout.”** The specification defines logical areas; implementation details differ.
- **“All memory exhaustion means heap OOM.”** Metaspace/native memory, thread stacks, direct buffers and other resources can fail separately.

## Interview checks

**Q: Which runtime areas are per-thread?**  
A: Each thread has its own PC register and Java stack; native method stack arrangements depend on implementation.

**Q: Which areas are shared?**  
A: The heap and method area are shared among threads.

**Next:** [[Stack vs Heap and Stack Frames]] · [[Method Area, Metaspace, PC Register and Native Stack]]
