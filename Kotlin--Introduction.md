# Kotlin - Introduction
### Kotlin/JVM
 - Kotlin's *compiler* would create **`Java bytecode`** from the **`Kotlin source code`**, such as Java's compiler creates Java bytecode from Java source code.
 - The resulting bytecode can be used **`java`** and similar tools, regardless of whether it was written in Java, Kotlin, or something else.\
 &nbsp;
 - While Android does not use the JVM, the same basic mechanism is applied:
     -  Kotlin's compiler generates Java bytecode, which the Android **`build process`** then converts into **`Dalvik bytecode`** for use in Android apps.

### Kotlin/JS
> In 2014, Kotlin/JS was introduced.
- This allows Kotlin's compiler to "compile" Kotlin source code into **`JavaScript source code`**, with an eye towards the code being used in an environment like NodeJS.
> The JavaScript that you get from the compilation process is not necessarily going to be easily readable by ordinary humans, but that's not the goal.

### Kotlin/Native
- More recently, the Kotlin team has added Kotlin/Native.
- This compiles Kotlin code to **native opcodes**, the same as you might find with a **C/C++ compiler**.
- In particular, Kotlin/Native is designed to generate code that can run on **`iOS`** and **`macOS`**, interoperating with **`Objective-C`**.

### Kotlin/Common
- Kotlin/Common is the term given to a `type of library` that limits itself to using *`Kotlin classes and functions`* that exist for *`all Kotlin runtime environment`*.

### Kotlin/Multiplatform
- It is a way of setting up a project such that some core app logic is written in  a Kotlin/Common library, while other **"modules"** are set for specific runtime environments.

#### Getting Kotlin, Normally
- For many developers, you will not need to download and install a Kotlin environment, as that will be handled by your IDE or other build tools.\
&nbsp;
- For example, `Android Studio` users get Kotlin "for free" as part of building Android-Studio based projects.
  - **`Kotlin's toolchain`** - compilers, etc. - are obtained in the form of a **`Gradle plugins`**, coupled with some Kotlin support "baked into" Android Studio itself.