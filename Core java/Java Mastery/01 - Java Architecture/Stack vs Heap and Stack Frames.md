---
topic: Java Architecture
module: 01 - Java Architecture
tags: [java, jvm, stack, heap, frames, memory]
---

# 📦 Stack vs Heap and Stack Frames

> [!IMPORTANT]
> **Mental Model:** Every Java thread gets its own **JVM Stack** (a LIFO pile of method **Frames**), while all threads share one **Heap** (where objects and arrays live). Local variables hold *references* in the frame; the actual objects live on the Heap.

## Per-Thread Stack and Shared Heap

```mermaid
flowchart LR
  subgraph ThreadA["Thread A Stack (Private)"]
    A1["main() frame: local ref → object"]
    A2["work() frame: params & locals"]
  end
  subgraph ThreadB["Thread B Stack (Private)"]
    B1["run() frame: params & locals"]
  end
  subgraph Heap["Shared Heap"]
    O1["Person Object"]
    O2["Array Object"]
  end
  A1 --> O1
  A2 --> O2
```

> [!NOTE]
> This diagram is conceptual: JIT compilers and JVM implementations may optimize storage (e.g., scalar replacement / escape analysis), and references need not be raw memory addresses.

## Stack Frame Anatomy

```mermaid
flowchart TB
  subgraph Frame["Stack Frame (Created per Method Call, Popped on Return)"]
    LVA["1. Local Variable Array<br/>(this, parameters, local variables)"]
    OS["2. Operand Stack<br/>(LIFO workspace for bytecode ops)"]
    FD["3. Frame Data<br/>(Constant pool ref, return address, exception table)"]
  end
```

- A method call **pushes** a frame; normal or exceptional return **pops** it.
- `long` and `double` occupy **two** local-variable slots in the class-file model.
- Deep or unbounded recursion exhausts the thread's stack and throws `StackOverflowError`.

## Stack vs Heap Comparison

| Property | Stack | Heap |
| :--- | :--- | :--- |
| **Ownership** | One per thread (private) | Shared across all application threads |
| **Contents** | Frames, parameters, locals, temporary state | Objects and arrays |
| **Lifetime** | Frame lasts until method returns | Object lives while reachable from GC roots |
| **Common Error** | `StackOverflowError` | `OutOfMemoryError: Java heap space` |

## Complete Example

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

Run `javac FrameDemo.java` and `java FrameDemo`:

```text
Total: 15
Box value: 10
```

> [!TIP]
> `main` has a local reference `item`; `add` receives a **copy of that reference** in its own frame. Both point to the same `Box` on the Heap. **Java always passes arguments by value** (including reference values).

## Common Misconceptions

> [!WARNING]
> - **“Primitives are always on the stack.”** Local primitives can use frame slots, but primitive *fields* live inside their containing object on the Heap.
> - **“Java passes objects by reference.”** Java passes the *reference value by value*. Reassigning a parameter never reassigns the caller's variable, though mutating the object's fields is visible.
> - **“Stack and heap are one shared pool.”** Thread stacks are isolated per thread; the Heap is shared.

## Interview Checks

> [!QUESTION]
> **Q: Where does a reference live?**
> A local reference lives in a frame's local-variable array; a field reference lives inside its containing object or class data. The referenced object itself lives on the Heap.
>
> **Q: What happens when a method returns?**
> Its frame is popped from the current thread's stack, and any return value is handed back to the caller's frame.

**Next:** [[JVM Runtime Data Areas]] · [[Method Area, Metaspace, PC Register and Native Stack]]
