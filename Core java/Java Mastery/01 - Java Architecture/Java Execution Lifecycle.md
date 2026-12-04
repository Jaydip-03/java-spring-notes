# Java Execution Lifecycle

## End-to-end overview

```mermaid
flowchart TD
  SRC[Write .java source] --> COMPILE[javac parses, checks and compiles]
  COMPILE --> CLASS[.class files: bytecode and metadata]
  CLASS --> LAUNCH[java launcher starts JVM and selects entry class]
  LAUNCH --> LOAD[Load required classes]
  LOAD --> LINK[Link: verify, prepare, resolve]
  LINK --> INIT[Initialize classes on active use]
  INIT --> MAIN[Invoke main(String[] args)]
  MAIN --> ENGINE[Execution engine interprets bytecode]
  ENGINE --> PROFILE[Collect runtime execution profile]
  PROFILE --> HOT{Frequently executed code?}
  HOT -->|yes| JIT[JIT compiles/optimizes hot code]
  HOT -->|no| ENGINE
  JIT --> ENGINE
  ENGINE --> GC[GC reclaims unreachable heap objects as needed]
  GC --> EXIT[Application completes / JVM exits]
```

This is a practical model, not a guarantee that every class goes through each step at the same time. Loading and linking can be lazy, execution strategies vary, and garbage collection may happen zero or many times during a short run.

## Walkthrough

1. **Write source:** create `.java` files with declarations and statements.
2. **Compile:** `javac` checks syntax and types, then creates `.class` files.
3. **Launch:** `java ClassName` (or a suitable JAR/module invocation) starts the runtime and locates the entry point.
4. **Load and link:** required classes are loaded; bytecode is verified, static storage prepared, and symbolic references resolved as needed.
5. **Initialize:** active use causes class initialization, including static field initializers and blocks.
6. **Enter `main`:** for a standard class launch, the launcher invokes the recognized `public static void main(String[] args)` entry point.
7. **Execute:** method calls create frames, bytecode is interpreted, and frequently executed code may be JIT-compiled.
8. **Manage memory:** objects live in the heap model; the collector can reclaim objects unreachable from GC roots.
9. **Finish:** when non-daemon application work is complete (or termination is requested), the JVM shuts down and releases process resources.

## Complete lifecycle example

Save as `LifecycleDemo.java`:

```java
class Greeting {
    static {
        System.out.println("1. Greeting initialized");
    }

    static String message() {
        return "3. Hello from bytecode execution";
    }
}

public class LifecycleDemo {
    public static void main(String[] args) {
        System.out.println("2. main started");
        String result = Greeting.message();
        System.out.println(result);
    }
}
```

Compile, inspect and run:

```text
javac LifecycleDemo.java
javap -c LifecycleDemo
java LifecycleDemo
```

Expected runtime output:

```text
2. main started
1. Greeting initialized
3. Hello from bytecode execution
```

Invoking `Greeting.message()` triggers `Greeting` initialization at that point. `javac` typically creates separate class files for `Greeting` and `LifecycleDemo`; inspect the former with `javap -c Greeting`.

## Common misconceptions

- **“The compiler runs the program.”** Compilation produces class files; the JVM executes them later.
- **“All classes are loaded and initialized before `main`.”** Many are loaded/initialized only as needed.
- **“GC is the final step after `main`.”** GC can happen during execution; shutdown does not require collecting every object first.
- **“JIT changes Java program results.”** Correct optimizations preserve specified program behavior.

## Interview checks

**Q: Describe Java execution from `.java` to output.** Compile source to class-file bytecode, launch a JVM, load/link/initialize needed classes, invoke the entry method, execute bytecode (possibly JIT compile hot paths), and allow GC to reclaim unreachable objects during runtime as needed.

**Q: When can static initialization occur?** During class initialization, commonly triggered by active use; it need not happen for every class before `main` begins.

**Next:** [[JDK, JRE and JVM]] · [[Compilation and Bytecode]] · [[Class Loading, Linking and Initialization]]
