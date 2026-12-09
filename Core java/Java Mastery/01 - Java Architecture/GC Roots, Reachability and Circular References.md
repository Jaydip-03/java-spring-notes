---
topic: Java Architecture
module: 01 - Java Architecture
tags: [java, jvm, gc, garbage-collection, memory-leaks]
---

# ♻️ GC Roots, Reachability and Circular References

> [!IMPORTANT]
> **Mental Model:** Java's Garbage Collector is a **tracing collector**, not a reference counter. It starts from **GC Roots** (live thread stacks, static fields, JNI handles) and keeps everything reachable. Any object graph with **no path from a GC Root**—even a circular reference—is eligible for collection.

```mermaid
flowchart LR
  ROOT["GC Roots<br/>(Live Stacks, Static Fields, JNI)"] --> A["Object A"]
  A --> B["Object B"]
  ROOT --> C["Object C"]
  X["Object X"] --> Y["Object Y"]
  Y --> X
  style X fill:#7f1d1d,stroke:#ef4444,color:#fef2f2
  style Y fill:#7f1d1d,stroke:#ef4444,color:#fef2f2
```

- **Reachable (`A`, `B`, `C`):** Connected to a GC Root → **Retained**.
- **Unreachable Cycle (`X ↔ Y`):** Refer to each other, but have **no path from any GC Root** → **Eligible for GC**.

## Garbage Collection & GC Roots

- **Typical GC Roots:** Local variables/parameters on active thread stacks, `static` fields of loaded classes, active threads, and JNI/runtime handles.
- **`System.gc()`** is only a *hint/request*—it never guarantees immediate garbage collection.
- **Why circular references don't leak:** Tracing collectors walk from roots rather than relying on simple reference counts, so isolated cycles are safely reclaimed.

## Small Reachability Example

```java
class Node {
    Node next;
}

public class ReachabilityDemo {
    public static void main(String[] args) {
        Node first = new Node();
        Node second = new Node();
        first.next = second;
        second.next = first;

        // Break the only paths from main's stack frame
        first = null;
        second = null;

        System.out.println("Cycle is now unreachable from these locals");
    }
}
```

Expected output:

```text
Cycle is now unreachable from these locals
```

> [!NOTE]
> Setting `first = null` and `second = null` makes the `first ↔ second` cycle *eligible* for collection—the exact timing of GC remains nondeterministic.

## Memory Pressure and Real Java Memory Leaks

> [!TIP]
> **Yes, Java can still leak memory!** A Java memory leak happens when objects are **no longer needed** by your business logic, yet **remain reachable** from a GC Root:
> - Unbounded `static` caches or `HashMap`s that never evict entries
> - Event listeners / callbacks registered and never removed
> - `ThreadLocal` variables not cleared in thread pools (e.g., Tomcat/Spring Boot worker threads)

## Common Misconceptions

> [!WARNING]
> - **“GC runs the instant a reference becomes `null`.”** It only makes the object *eligible* (if no other path reaches it); collection timing is nondeterministic.
> - **“Circular references prevent collection.”** Tracing GCs reclaim unreachable cycles easily.
> - **“Java cannot leak memory.”** Unintended reachable references accumulate until `OutOfMemoryError`.
> - **“`System.gc()` forces immediate collection.”** It is strictly a hint.

## Interview Checks

> [!QUESTION]
> **Q: What are GC roots?**
> Runtime references where reachability tracing begins—such as live thread stack variables, static fields of live classes, and JNI/runtime handles.
>
> **Q: Can two objects that reference each other be collected?**
> Yes—if no live GC root can reach either object, the entire cycle is collected.
>
> **Q: Define a Java memory leak.**
> Memory retained by objects that remain reachable from GC roots even though the application no longer needs them.

**Next:** [[JVM Runtime Data Areas]] · [[Java Execution Lifecycle]]
