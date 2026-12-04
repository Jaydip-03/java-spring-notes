# JDK, JRE and JVM

## The three terms

- **JVM (Java Virtual Machine):** the abstract machine specification and a concrete implementation that loads class files, verifies bytecode, executes it, manages runtime areas and participates in garbage collection. A JVM implementation is platform-specific.
- **JRE (Java Runtime Environment):** the components needed to run Java applications: a JVM plus runtime libraries and supporting files. Historically it was commonly installed as a separate product. Modern JDK distributions often do not ship a separately packaged JRE, though a runtime image can be created.
- **JDK (Java Development Kit):** the runtime plus development tools such as `javac`, `java`, `javap`, `jar` and debugging utilities. It is what developers install to build and run Java programs.

```mermaid
flowchart TB
  JDK[ JDK: development tools + runtime ]
  JRE[ Runtime libraries and supporting files ]
  JVM[ JVM implementation ]
  JDK --> JRE --> JVM
  SRC[.java source] --> JAVAC[javac compiler] --> BYTECODE[.class bytecode]
  BYTECODE --> JVM
  JVM --> HOST[Host operating system and hardware]
```

The nesting is a useful conceptual model; modern distributions may package or arrange these components differently.

## Platform independence

Java source is compiled to class-file bytecode rather than directly to one processor's machine instructions. The same compatible class files can run on different operating systems when each has a suitable JVM and required libraries. The JVM implementation translates or executes the bytecode for its host. Native libraries, operating-system assumptions, unavailable APIs and incompatible class-file versions can still limit portability.

## Inspect your installation

Run these in a terminal with a JDK installed:

```text
java -version
javac -version
```

Example output (exact versions and vendor text vary):

```text
java version "21.0.2" 2024-01-16 LTS
javac 21.0.2
```

`java` launches a class or JAR. `javac` compiles source. If `java` works but `javac` is not found, only a runtime or an incorrectly configured path may be available.

## Common misconceptions

- **“JVM is Java.”** The JVM is a runtime machine; Java is a language and platform ecosystem.
- **“The JVM is platform independent.”** Bytecode is portable; each JVM implementation is adapted to a platform.
- **“JRE always comes as a separate download.”** This was common historically; packaging has changed. A JDK includes what is needed to run applications.
- **“JDK is only a compiler.”** It includes runtime components and a suite of development tools.

## Interview checks

**Q: What is the relationship among JDK, JRE and JVM?**  
A: Conceptually, the JDK provides development tools and a runtime; the runtime includes a JVM and libraries; the JVM executes class files.

**Q: Why can Java run on multiple operating systems?**  
A: The compiler emits a defined class-file format. A compatible JVM on each operating system interprets or compiles that format for its host.

**Next:** [[Compilation and Bytecode]] · [[Java Execution Lifecycle]]
