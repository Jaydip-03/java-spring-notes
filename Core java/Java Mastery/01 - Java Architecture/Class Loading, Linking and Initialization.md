# Class Loading, Linking and Initialization

The JVM does not need to load every class at process startup. Classes are typically loaded when first actively used, though the exact timing can vary where the specification permits.

## 1. Loading

A **class loader** locates a class representation and creates the JVM's runtime class description. The built-in loader hierarchy commonly delegates from the platform/application loaders to a parent; custom class loaders can load classes from other sources. A class is identified at runtime by its binary name and defining class loader, so the same name from different defining loaders can represent distinct types.

## 2. Linking

Linking has three conceptual steps:

1. **Verification:** checks that class-file structure and bytecode obey JVM constraints, protecting runtime integrity.
2. **Preparation:** allocates static fields and assigns default values (for example, numeric zero and `null`). Constant-valued static fields may receive their values during preparation as permitted by the specification.
3. **Resolution:** turns symbolic references in the constant pool into direct references. Resolution may be lazy.

## 3. Initialization

Initialization executes class initialization code: static field initializers and static initializer blocks in textual order, along with superclass initialization where required. It is triggered by active uses such as creating an instance, invoking a declared static method, assigning a declared static field, or reading a non-constant static field. Compile-time constant reads do not necessarily trigger initialization.

## Demonstration

```java
class Parent {
    static { System.out.println("Parent initialized"); }
}

public class StartupOrder extends Parent {
    static int count = printAndReturn();
    static { System.out.println("StartupOrder block"); }

    static int printAndReturn() {
        System.out.println("StartupOrder field initializer");
        return 7;
    }

    public static void main(String[] args) {
        System.out.println("main: " + count);
    }
}
```

Save as `StartupOrder.java`, then `javac StartupOrder.java` and `java StartupOrder`.

Expected output:

```text
Parent initialized
StartupOrder field initializer
StartupOrder block
main: 7
```

The static initialization is performed once per class (more precisely, per runtime class identity/defining loader) and is synchronized so other threads do not observe a partially initialized class.

## Common misconceptions

- **“Every class loads before `main`.”** Classes can be loaded as needed.
- **“Loading, linking and initialization are one operation.”** They are distinct phases; parts of linking and resolution can happen lazily.
- **“Static fields start with their explicit initializer immediately.”** Preparation first provides default values; initialization runs the explicit initialization code.
- **“A class name alone uniquely identifies a type.”** Its defining class loader matters too.

## Interview checks

**Q: Name the linking stages.**  
A: Verification, preparation and resolution.

**Q: What is the difference between preparation and initialization?**  
A: Preparation establishes static storage and default values; initialization runs class initialization code and explicit static initializers.

**Next:** [[Compilation and Bytecode]] · [[Java Execution Lifecycle]]
