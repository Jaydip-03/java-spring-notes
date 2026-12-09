---
topic: Java Architecture
module: 01 - Java Architecture
tags: [java, jdk, jre, jvm, wora]
---

# 🧩 JDK, JRE and JVM

> [!IMPORTANT]
> **Mental Model:** **JDK** = Tools + Runtime • **JRE** = Runtime + Libraries • **JVM** = Bytecode Execution Engine. Bytecode is **platform-independent**; the **JVM** is **platform-specific**.

## The Three Terms

| Component | Role | Contains |
| :--- | :--- | :--- |
| **JVM** *(Java Virtual Machine)* | Abstract machine spec & concrete runtime implementation | ClassLoader, Bytecode Verifier, Execution Engine (Interpreter + JIT), GC interface |
| **JRE** *(Java Runtime Environment)* | Components needed to *run* Java applications | **JVM** + Core Runtime Libraries + Supporting files |
| **JDK** *(Java Development Kit)* | Full toolkit for *building & running* Java apps | **JRE** + Dev Tools (`javac`, `java`, `javap`, `jar`, debuggers) |

```mermaid
flowchart TB
  subgraph JDK["JDK (Development Tools + Runtime)"]
    direction TB
    TOOLS["Dev Tools: javac, java, javap, jar"]
    subgraph JRE["JRE (Runtime Libraries + Supporting Files)"]
      direction TB
      LIBS["Standard Libraries"]
      subgraph JVM["JVM Implementation (Platform-Specific)"]
        EXEC["Loads, Verifies & Executes Bytecode"]
      end
    end
  end
  SRC[".java Source"] -->|"javac"| BYTE[".class Bytecode"] --> JVM --> HOST["Host OS & Hardware"]
```

> [!NOTE]
> The nesting is a useful conceptual model; modern JDK distributions often do not ship a separately packaged JRE, though custom runtime images can be created with `jlink`.

## Platform Independence

Java source is compiled to class-file bytecode rather than directly to one processor's machine instructions. The same compatible class files can run on different operating systems when each has a suitable JVM and required libraries. The JVM implementation translates or executes the bytecode for its host.

> [!TIP]
> Native libraries (JNI), OS-specific file/path assumptions, unavailable APIs, and incompatible class-file versions can still limit portability in real-world projects.

## Inspect Your Installation

Run these in a terminal with a JDK installed:

```bash
java -version
javac -version
```

Example output (exact versions and vendor text vary):

```text
java version "21.0.2" 2024-01-16 LTS
javac 21.0.2
```

`java` launches a class or JAR. `javac` compiles source. If `java` works but `javac` is not found, only a runtime or an incorrectly configured `PATH` may be available.

## Common Misconceptions

> [!WARNING]
> - **“JVM is Java.”** The JVM is a runtime machine; Java is a language and platform ecosystem.
> - **“The JVM is platform independent.”** Bytecode is portable; each JVM implementation is adapted to a specific OS/CPU.
> - **“JRE always comes as a separate download.”** This was common historically; modern JDKs include everything needed to run apps.
> - **“JDK is only a compiler.”** It includes runtime components and a full suite of development tools.

## Interview Checks

> [!QUESTION]
> **Q: What is the relationship among JDK, JRE and JVM?**
> Conceptually, the JDK provides development tools and a runtime; the runtime includes a JVM and libraries; the JVM executes class files.
>
> **Q: Why can Java run on multiple operating systems?**
> The compiler emits a defined class-file format. A compatible JVM on each operating system interprets or compiles that format for its host.

**Next:** [[Compilation and Bytecode]] · [[Java Execution Lifecycle]]
