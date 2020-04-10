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

#### The REPL Tool

> For many Android Studio projects, you can go to `Tools > Kotlin > Kotlin REPL` to bring up a dedicated REPL in its own pane.

> You can type in Kotlin code and click the green Run toolbar button in the tool to execute that code:

![enter image description here](https://lh3.googleusercontent.com/aWqtsw_lB_2Vq-i6eJ-M0us892hsqK777nP5rRtu8Sd1uMcDHelBYFk_sSG06zLhftvcJJbuIUs5)

#### Scratch Files as REPL
> Your project can contain "Scratches", or scratch files.

> These are found in a `"Scratches and Consoles"` section of the project tree.
- You can create Kotlin script files (.kts) there and bring them up in an editor.
- With the "use REPL" checkbox checked, you can click the green Run button in the editor's toolbar to run your script and show the output side by side with it.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/GMXDfZ7kxIeBox5iENpQPNXPXdVkc5s6VvtJKiGmSdFzTgGono81hhB4ma6DpmKGrzlzrMaYxffC)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/s7TTyXsK61viFmDmhqAfGNJ8gOHrzisUZC_AIwDK17ZAge0S28qHAzZqGqn9a0m2sh4dt9qO2tyr)

#### Installing Kotlin and its REPL
> Another option is to actually download and install Kotlin, which includes a REPL.
- The Kotlin site documents how to **`download and install their command-line compiler`**.

|Windows| Linux and macOS|
|--|--|
|Your only option is to download a ZIP file from Kotlin's GitHub release area and unZIP it, with the bin/ directory in the output being a directory that you would want to add to your PATH environment variable.  | Can use the ZIP approach too, but they also have a variety of other options (SDKMAN!, Homebrew, MacPorts, Ubuntu snaps).  |

- Running the **kotlinc-jvm** command by itself will bring up the REPL, where you can type an expression and gets the results:\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/m1wg3G15PPbhsvsIk_qhw1Cq3O_qirklRLh5wiG5Tx2Q843voGYJIgye9Tq31SBbkJGnSfY1wUoV)\
&nbsp;
- Alternatively, you can put your Kotlin into a `plain text file` ending in **`.kts`**.
- Then, use **`kotlinc -script`** to compile and run your Kotlin, without having to mess with an IDE and project.
- For example,

```kotlin
kotlinc -script hello.kts
```

## A few "Hello, World!" Examples
##### Basic
```kotlin
println("Hello, world!")
```
#####  Wrapped in a Function
```kotlin
fun main(args: Array<String>) {
	println("Hello, world")
}
```
- The **`main()`** function works similarly to the static **`main()`** method in a Java program.

##### Wrapped in a Class
```kotlin
class HelloWorld {
	fun speak() {
		println("hello, world)
}
}
HelloWorld().speak()
```
- In **try.kotlinlang.org**, while the class is fine, you need to wrap the **`HelloWorld().speak()`** in a **`main() function`**.
```kotlin
class HelloWorld {
	fun speak() {
		println("Hello, world")
}
}

fun main(args: Array<String>) {
	HelloWorld().speak()
}
```

#### Breaking it Down
- **"Hello, world!"**: looks much like strings in Java, Ruby, JavaScript and many other programming languages.
   - Kotlin strings are a but more powerful than those in Java, as Kotlin adopted some of the string features offered in other programming languages.






