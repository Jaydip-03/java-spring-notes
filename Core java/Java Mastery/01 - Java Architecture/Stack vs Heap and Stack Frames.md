# Stack vs Heap and Stack Frames

## Per-thread stack and shared heap

Each Java thread has its own JVM stack. A method invocation creates a **frame** on that thread's stack; returning from the method removes that frame. Objects and arrays are allocated from the shared heap in the standard JVM memory model. A local reference can be stored in a frame while the referenced object lives on the heap.

```mermaid
flowchart LR
  subgraph ThreadA[Thread A stack]
    A1[main frame: local ref -> object]
    A2[work frame: parameters and locals]
  end
  subgraph ThreadB[Thread B stack]
    B1[run frame: parameters and locals]
  end
  subgraph Heap[Shared heap]
    O1[Person object]
    O2[Array object]
  end
  A1 --> O1
  A2 --> O2
```

The diagram is conceptual: compilers and JVM implementations may optimize storage, and references need not be simple raw memory addresses.

## Stack frame parts

Each frame has a **local variable array** (parameters and local values), an **operand stack** (temporary instruction values), and **frame data** (runtime bookkeeping, including constant-pool references, return handling and exception dispatch). Slot layout follows JVM rules; `long` and `double` use two local-variable slots in the class-file model. Exact physical representation varies.

A call pushes a frame; normal or exceptional return pops it. Deep or unbounded recursion can exhaust a thread's stack and cause `StackOverflowError`.

## Complete example

Save as `FrameDemo.java`:

```java
class Box {
    int value;
    Box(int value) { this.value = value; }
}

public class FrameDemo {
    static int add(Box box, int amount) {
        int result = box.value + amount;
        return result;
    }

    public static void main(String[] args) {
        Box item = new Box(10);
        int total = add(item, 5);
        System.out.println("Total: " + total);
        System.out.println("Box value: " + item.value);
    }
}
```

Run `javac FrameDemo.java` and `java FrameDemo`.

Expected output:

```text
Total: 15
Box value: 10
```

`main` has a local reference `item`; `add` receives a copy of that reference in its own frame. Both references designate the same `Box`. Java passes arguments by value, including reference values.

| Property | Stack | Heap |
|---|---|---|
| Ownership | One per thread | Shared by application threads |
| Typical contents | Frames, parameters, locals and temporary state | Objects and arrays |
| Lifetime | A frame normally lasts until its method returns | An object remains while reachable, then may be collected |
| Common failure | `StackOverflowError` | `OutOfMemoryError: Java heap space` (among other OOM types) |

## Common misconceptions

- **“Primitive values are always on the stack.”** A primitive local may use a frame slot, but primitive fields belong to their containing object/class storage; optimizations can transform storage.
- **“Java passes objects by reference.”** Java passes the reference value by value. Reassigning a parameter does not reassign the caller's variable, though mutation through the shared reference is visible.
- **“Stack and heap are one shared pool.”** Thread stacks are distinct; heap is shared.

## Interview checks

**Q: Where does a reference live?** A local reference commonly lives in a frame's local-variable array; a field reference is stored with its containing object or class data. The referenced object is conceptually on the heap.

**Q: What happens when a method returns?** Its frame is removed from the current thread's stack and any return value is passed to the caller.

**Next:** [[JVM Runtime Data Areas]] · [[Method Area, Metaspace, PC Register and Native Stack]]
