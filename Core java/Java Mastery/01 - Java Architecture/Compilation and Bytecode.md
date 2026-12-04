# Compilation and Bytecode

## From source to class file

`javac` parses and type-checks Java source, then emits class files containing bytecode, metadata and constant-pool entries. This is compilation, but it is not generally a direct compilation to the target CPU's native executable. At runtime, the JVM loads the class files and executes their instructions.

```mermaid
flowchart LR
  SRC[Hello.java] --> JAVAC[javac] --> CLASS[Hello.class<br/>class-file bytecode]
  CLASS --> JVM[Compatible JVM] --> OUT[Program output]
  CLASS --> JAVAP[javap -c] --> LIST[Readable bytecode listing]
```

## Complete example

Save as `Hello.java`:

```java
public class Hello {
    public static void main(String[] args) {
        int answer = 40 + 2;
        System.out.println("Answer: " + answer);
    }
}
```

Compile and run from the directory containing the file:

```text
javac Hello.java
java Hello
javap -c Hello
```

Expected program output:

```text
Answer: 42
```

`javap -c Hello` prints a disassembly of the `main` method. A typical excerpt (exact offsets/instructions can vary by compiler version) looks like:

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

The constant-pool indexes, offsets, and concatenation instructions depend on the JDK. Bytecode is a defined instruction set, not Java source and not the same as native CPU instructions.

## Useful commands

```text
javac -d out src/Hello.java   # place generated class files in out
java -cp out Hello            # launch using out as the class path
javap -c -v Hello             # disassemble code and show detailed class metadata
```

The launcher accepts a class name, module or JAR depending on the application. Class path entries are separated by `;` on Windows and `:` on Unix-like systems.

## Compilation errors and runtime errors

- A **compile-time error** (for example, an unknown variable or incompatible type) prevents the compiler from producing a usable class file for that source.
- A **runtime exception** happens after launch, while instructions execute, such as dividing an integer by zero.
- A **linkage or verification error** may happen during loading/linking if class files are malformed or incompatible with dependencies/JVM expectations.

## Common misconceptions

- **“Java is interpreted only.”** JVMs can interpret bytecode and compile hot code to native code.
- **“The `.class` file is native machine code.”** It is JVM class-file format bytecode.
- **“Every JVM produces identical output performance.”** Semantics are specified, but implementations, optimizations and performance can differ.

## Interview checks

**Q: What does `javac` produce?**  
A: One or more class files containing JVM bytecode and related metadata.

**Q: What does `javap -c` do?**  
A: It disassembles class-file bytecode into a readable instruction listing.

**Next:** [[Class Loading, Linking and Initialization]] · [[Interpreter and JIT Compiler]]
