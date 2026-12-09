---
topic: Java Architecture
module: 01 - Java Architecture
tags: [java, javac, javap, bytecode]
---

# ⚙️ Compilation and Bytecode

> [!IMPORTANT]
> **Mental Model:** `javac` does **not** compile `.java` directly into CPU machine code. It emits **`.class` bytecode**—a standardized, stack-based instruction set that any compatible **JVM** can run and `javap -c` can inspect.

## From Source to Class File

`javac` parses and type-checks Java source, then emits class files containing bytecode, metadata, and constant-pool entries. At runtime, the JVM loads the class files and executes their instructions.

```mermaid
flowchart LR
  SRC["Hello.java<br/>(Source)"] -->|"javac"| CLASS["Hello.class<br/>(Bytecode + Constant Pool)"]
  CLASS -->|"java (JVM)"| OUT["Program Output"]
  CLASS -->|"javap -c"| LIST["Readable Bytecode Listing"]
```

## Complete Example

Save as `Hello.java`:

```java
public class Hello {
    public static void main(String[] args) {
        int answer = 40 + 2;
        System.out.println("Answer: " + answer);
    }
}
```

Compile, run, and disassemble from the directory containing the file:

```bash
javac Hello.java
java Hello
javap -c Hello
```

Expected program output:

```text
Answer: 42
```

`javap -c Hello` prints a disassembly of the `main` method (exact offsets/instructions can vary by JDK version):

```text
public static void main(java.lang.String[]);
  Code:
     0: bipush        42
     2: istore_1
     3: getstatic     #... // Field java/lang/System.out:Ljava/io/PrintStream;
     6: iload_1
     7: invokedynamic #... // makeConcatWithConstants
    12: invokevirtual #... // Method java/io/PrintStream.println
    15: return
```

The constant-pool indexes, offsets, and concatenation instructions depend on the JDK. Bytecode is a defined instruction set—neither Java source nor native CPU instructions.

## Useful Commands

```bash
javac -d out src/Hello.java   # place generated class files in out/
java -cp out Hello            # launch using out/ as the classpath
javap -c -v Hello             # disassemble code and show detailed class metadata
```

> [!TIP]
> The launcher accepts a class name, module, or JAR. Classpath entries are separated by `;` on Windows and `:` on Unix-like systems.

## Error Types: Compile-Time vs Runtime vs Linkage

| Error Phase | When It Happens | Example |
| :--- | :--- | :--- |
| **Compile-time Error** | During `javac` | Unknown variable, missing semicolon, incompatible types |
| **Linkage / Verification Error** | During JVM loading/linking | Malformed `.class` file, `NoClassDefFoundError`, version mismatch |
| **Runtime Exception** | While instructions execute | Dividing an integer by zero (`ArithmeticException`), `NullPointerException` |

## Common Misconceptions

> [!WARNING]
> - **“Java is interpreted only.”** Modern JVMs interpret bytecode *and* JIT-compile hot code to native machine code.
> - **“The `.class` file is native machine code.”** It is JVM class-file format bytecode.
> - **“Every JVM produces identical performance.”** Semantics are specified, but implementations, GC, and JIT optimizations differ.

## Interview Checks

> [!QUESTION]
> **Q: What does `javac` produce?**
> One or more `.class` files containing JVM bytecode, metadata, and constant-pool entries.
>
> **Q: What does `javap -c` do?**
> It disassembles class-file bytecode into a readable instruction listing.

**Next:** [[Class Loading, Linking and Initialization]] · [[Interpreter and JIT Compiler]]
