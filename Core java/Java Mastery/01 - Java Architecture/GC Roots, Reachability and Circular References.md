# Garbage Collection, GC Roots, Reachability and Circular References

## Garbage collection

Java's garbage collector automatically reclaims heap storage for objects that are no longer reachable from live references. Algorithms and collection timing vary by JVM and collector. `System.gc()` is only a request/hint; it does not guarantee immediate collection.

## GC roots and reachability

Typical root sources include references from active thread stacks, static fields of live classes, and certain JVM/runtime references (including JNI handles). The exact root set is runtime-dependent. Starting from roots, the collector traces references. Reachable objects are retained; unreachable objects are eligible for reclamation.

```mermaid
flowchart LR
  ROOT[GC roots: live stack / static / runtime refs] --> A[Object A]
  A --> B[Object B]
  ROOT --> C[Object C]
  X[Object X] --> Y[Object Y]
  Y --> X
  style X fill:#fdd,stroke:#b00
  style Y fill:#fdd,stroke:#b00
```

`A`, `B` and `C` are reachable from roots. `X` and `Y` refer to each other but have no path from a root, so the cycle is unreachable and can be collected.

## Circular references are not a problem

Tracing collectors do not rely on simple reference counts. A cycle alone does not keep objects alive. Conversely, one accidental long-lived reference from a static field or collection can keep a large object graph reachable.

## Small reachability example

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

The program does not prove when collection occurs. If no other root reaches the nodes, the cycle is eligible for collection.

## Memory pressure and leaks

Java can still have memory leaks: objects remain reachable even though the application no longer needs them. Examples include unbounded caches, listeners never removed, and static collections retaining request objects. Eventually allocation can fail with an `OutOfMemoryError`.

## Common misconceptions

- **“GC runs as soon as a reference is set to `null`.”** The object becomes eligible only if no other path reaches it; collection timing is nondeterministic.
- **“Circular references prevent collection.”** Unreachable cycles can be reclaimed by tracing garbage collectors.
- **“Java cannot leak memory.”** Unintended reachable objects can accumulate.
- **“`System.gc()` guarantees collection.”** It does not.

## Interview checks

**Q: What are GC roots?** Runtime references from which the collector begins reachability analysis, such as live thread and static/runtime references.

**Q: Can two objects that reference each other be collected?** Yes, if no live root can reach either object.

**Q: Define a Java memory leak.** Memory retained by objects that remain reachable although the application no longer needs them.

**Next:** [[JVM Runtime Data Areas]] · [[Java Execution Lifecycle]]
