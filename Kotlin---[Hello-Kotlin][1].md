# Kotlin - Hello Kotlin
> Kotlin is one of the few languages that can be used for:
>    - Server-side.
>    - Mobile/Android.
>    - Front-end development.

> Code, written appropriately, can:
>    - Compile down to **Java bytecode**.
>    - Transpiled (compiled from the source code of one language to the source code of another language) to **JavaScript**.
- **Koltin/Native** supports `targeting platforms`, including:
   - iOS.
   - macOS.
   - Linux.
   - Windows.
   - WebAssembly.
   to **compile your source code** to **native binaries**.
> That makes Koltin one of the few languages you can use for <u>full-stack development</u>.
***
	Number of features of Koltin
1. Though `syntactically different`, Kotlin is `semantically similar` to ***Java***, making it easy for Java developers to adapt.\
&nbsp;
2. Without inheriting from a class, you may add your own **`domain-specific convenience methods`** to classes.
   - These methods, called **`extension functions`**, may be used just like methods that are part of the original class, with **`full integrated development environment (IDE)`** support.
   - That is like **C#**'s extension methods, although Kotlin has much richer capabilities.\
&nbsp;
3. **Delegation** is often a better design tool than inheritance to `reuse code`.
   - Koltin, inspired by languages like **Groovy** and **Ruby**, is versatile in the way you can `delegate method calls` from `one object to another`, without compromising **type safety**.\
&nbsp;
4. You can use the concise and elegant **`argument-matching syntax`** in Kotlin, which is similar to **Erlang** and **Scala** syntax, instead of the more verbose series of **`nested if-else statements`**.\
&nbsp;
5. `Extending existing functions and methods` is easy in Kotlin.
   - Though it requires <u>recompilation</u> due to <u>binary incompatibility</u>.
   - Thanks to its `default parameters'capabilities`, similar to **JavaScript**, **Scala**, **Ruby**, and **Python**.\
&nbsp;
6. ` Named arguments`, like in **Groovy**, **Ruby**, **Scala**, make the code:
    - Highly expressive.
    - Easier to read.
    - Less error prone.\
&nbsp;
7. Where it makes sense, you may `overload operators` on <u>your own classes</u> or on <u>third-party classes</u>.
   - Much like in languages like **Groovy** and **C++** .\
&nbsp;
8. The elegance, fluency, and concise nature of Koltin comes together to support creating `internal DSLs`.
    - Similar to languages like **Groovy** and **Ruby**.
    - But with full support for <u>static type checking</u>.\
&nbsp;
9. You can write:
     -  **C**-style procedures.
     - **Scala**-style scripts.
     - **Java**-like OO code.
     - **Smalltalk/Erlang**-like functional-style code.\
 &nbsp;
10. Koltin is leading innovation in the area of `asynchronous programming` with `coroutines` and `continuations`.
    - This feature is critical for applications that make use of **cloud services** or are **deployed as microservices**.
    - It allows you to **`interact efficiently with other services`** to exchange data asynchronously.

## Reason to Love Kotlin
### 1. Multi-Paradigm Programming
> Kotlin offers choices and lets us pick the approach that is best suited for the problem at hand.
> - You are not required to write everything in classes.
> - Nor are you required to compile every piece of code.
> > The language is largely unopinionated and offers different programming paradigms for you to choose or even intermix.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eHdQyz8rI66mryeoI2DMvS4uGtKRNXsUuRVdOZsQqFHDtwK7oWYUrriK1FQIG05t5UjSIranEiCNuPFuzd2U-CVSunjkM_eGUM1ze06eM0zru8UpN7m6czQ5DF9kBA3cabjQFcLyJccGeFwNKFaL4x=w784-h281-no?authuser=0)
- You can write **procedural code**.
  - Like in ***JavaScript*** and ***C***.
   - `Code and functions` directly in a `file`.
   - You can run it as a `script`, without any `extra compilation steps`.
   - But with the exceptional `type safety` you expect from a `statically typed language`.\
   &nbsp;
   - <u>Advantage:</u> you can do **`rapid prototyping`** of your ideas or illustrate how a particular design pattern may be used.
   - But without being drowned in the ceremonies that other languages often impose.
   - That gives you the shortest time from idea to demo.\
&nbsp;
- You can write **object-oriented code**.
   - Like in ***Java***.
   - But without much boilerplate code.
   - This, it takes less code to achieve the same results as in Java.
   - Kotlin guides you along to create your hierarchy of classes `intentionally` rather than `accidentally`.\
   &nbsp;
   - Classes are **final** by **default**.
   - If you intend a class to serve as a **`base class`**, you must specify that **`explicitly`**.
   - Also, delegation has a `language-level syntax`, so we can select prudently between inheritance and delegation.\
&nbsp;
- You can write **functional code**.  
    - Though the mainstream world has predominantly used the imperative style of programming, code written using the functional style is `less complex`, `more expressive`, `concise`, `elegant` and `fluent`.

### 2. Statically Types with Type Inference
> Statically typed languages offer **compile-time** ***type safety***.
> > But Kotlin walks a few miles to prevent common errors that are likely in other statically typed languages.
> - For example, the Kotlin type system distinguishes `nullable` types from `non-nullable` types.

> It also has very strong type inference.
> > In the same vein of languages like **Scala**, **F#**, and **Haskell**.
> - You do not have to spend your time keying in type details that are obvious to everyone looking at the code.

### 3. One Language for Full-Stack Development
#### *Kotlin/JVM*
- Just like **javac** compiles Java source code to `bytecode` to run on the **Java Virtual Machine (JVM)**.
- **kotlinc-jvm** compiles the Kotlin source code to `bytecode` to run on **virtual machines**.\
&nbsp;
- You can write your (1) `server-side code` and (2) `Android applications` using Kotlin, and target the <u>specific version of the virtual machine</u> that you would like to use for deployment.
 - While Android does not use the JVM, the same basic mechanism is applied:
     -  Kotlin's compiler generates Java bytecode, which the Android **`build process`** then converts into **`Dalvik bytecode`** for use in Android apps.

#### *Kotlin/JS*
> In 2014, Kotlin/JS was introduced.
- This allows Kotlin's compiler to "compile/transpile" **`Kotlin source code`** into **`JavaScript source code`**.
   - That runs in **Node.js** on the server side.
   - Or runs in **browsers** on the web's front end. 
> The JavaScript that you get from the compilation process is not necessarily going to be easily readable by ordinary humans, but that's not the goal.

#### *Kotlin/Native*
> More recently, the Kotlin team has added Kotlin/Native.
- This compiles Kotlin code to **native opcodes**, the same as you might find with a **C/C++ compiler**.
- In particular, Kotlin/Native is designed to generate code that can run on **`iOS`** and **`macOS`**, interoperating with **`Objective-C`**.

#### *Kotlin/Common*
- Kotlin/Common is the term given to a `type of library` that limits itself to using *`Kotlin classes and functions`* that exist for *`all Kotlin runtime environment`*.

#### *Kotlin/Multiplatform*
- It is a way of **`setting up a project`** such that **`some core app logic`** is written in  a Kotlin/Common library, while other **"modules"** are set for **specific runtime environments**.

### 4. Fluent and Elegant
> Some languages impose high ceremony and force you to create boilerplate code.
- Some developers argue that IDEs remove the burden of having to write that code manually.   
   - True, but even if the IDEs were to vomit that boilerplate code, your team has to spend the time and effort maintaining that code each day.\
&nbsp;
- Languages like:
   - **Scala**.
   - **Groovy**.
   - **Ruby**.
   synthesize code that programmers will have to otherwise write.
- Likewise, Kotlin creates a few things for you like:
   - **Fields**.
   - **Getters**.
   - **Setters**.
   implicitly following the `JavaBean convention`.

> Kotlin makes a few things optional.
- For example, a **semicolon** is optional.
- Not having to place the **;** symbol leads to a more fluent syntax.
   - A must for for creating easy-to-read DSLs.


## Getting Kotlin
### 1. Normally
- For many developers, you will not need to download and install a Kotlin environment, as that will be handled by your IDE or other build tools.
- For example, `Android Studio` and `Intellij` users get Kotlin "for free".
  - **`Kotlin's toolchain`** - **`compilers`**, etc. - are obtained in the form of  **`Gradle plugins`**, coupled with some **`Kotlin support`** "baked into" Android Studio itself.\
&nbsp;
- The Kotlin site documents how to **`download and install their command-line compiler`**.
- You’ll also need **JDK 1.6** or later on your system.

|Windows| Linux and macOS|
|--|--|
|Your only option is to download a ZIP file from Kotlin's GitHub release area and unZIP it, with the bin/ directory in the output being a directory that you would want to add to your PATH environment variable.  | Can use the ZIP approach too, but they also have a variety of other options (SDKMAN!, Homebrew, MacPorts, Ubuntu snaps).  |

### 2. Verify the Installation
```
$ kotlinc-jvm -version
```
- The output from that command, if Kotlin has been installed properly, will show the **version number**, like so:
```
info: kotlinc-jvm 1.3.41 (JRE 12.0.2+10)
```
> Don't worry about the specific JRE version in the output.
> - The output you'll see on your system will reflect the **version of Java** you have already installed.

### 3. Compile to ByteCode and Run
- Using your favorite text editor create a file named `Hello.kt`.
```kotlin
fun main() = println("Hello world")
```
- You may specify the parameter for the main() function if you like.
   - But starting with **Kotlin 1.3**, it is <u>optional</u>.
   - If you are using a **version prior to 1.3**, then you will need to add the parameter, like so `fun main(args: Array<String>)`.

### 4. Running on the Command Line
```
$ kotlinc-jvm Hello.kt -d Hello.jar
```
- This code will compile the code in the file `Hello.kt` into Java bytecode and place that into the `Hello.jar file`.
***
	1. java tool - classpath option for running on virtual machine

> Once the jar file is created, run the program using the **java** tool, like so:
```
$ java -classpath Hello.jar HelloKt
```
- Since the Hello.kt contains the `main function` and `not a class`, the Kotlin compiler, **kotlinc-jvm** automatically creates a ***class named after the file name***, but without the .kt extension, but ***adds Kt suffix***.\
&nbsp;
- <u>Problem:</u> In the previous example, we did not use anything from the ***Kotlin Standard Library***.
  - However, any nontrivial program will make use of (1) `classes` and (2) `functions` from the Kotlin standard library.
  - In that case, the above execution using the java tool will fail with ***java.lang.NoClassDefFoundError*** exception.
- <u>Solution:</u> include the ***kotlin-stdlib.jar*** file to the classpath.

```
$ kotlinc-jvm -d Hello.kt Hello.jar
$ java -classpath Hello.jar;%KOTLIN_PATH%/lib/kotlin-stdlib.jar HelloKt
```
- **In Unix-like systems**,
   - The environment variable `$KOTLIN_PATH` refers to the directory where Kotlin is installed.
   - Use `:` to separate the paths in the classpath.
- **In Windows systems**,
   - The environment variable `%KOTLIN_PATH%` refers to the directory where Kotlin is installed.
   - Use `;` to separate the paths in the classpath.
***
	java tool - jar option for running on virtual machine
```
$ java -jar Hello.jar
```
- That's because, upon finding the **main() function**, the Kotlin compiler decided to add the **`Main-Class manifest attribute`** to the jar file.
***
	kotlin tool for running on virtual machine
- In this case, you do not have to refer to the ***kotlin-stdlib.jar*** library.
```
kotlin -classpath Hello.jar HelloKt
```


### 4. Experiment with REPL
- Several languages provide a **read-evaluate-print loop (REPL)** *command-line shell* to run <u>small snippets of code</u> -->
   - Small prototyping tools.
- **Advantage 1:**
   - When you are in the middle of coding or making your current automated test pass, instead of wondering what a particular function does, you can quickly take it for a ride in the REPL.
- **Advantage 2:**
   - Show a colleague how a small piece of code works, without having to create a project in an IDE.
#### *IDE REPL*
> 1. For many Android Studio projects, you can go to `Tools > Kotlin > Kotlin REPL` to bring up a dedicated REPL in its own pane.

> You can type in Kotlin code and click the `green Run toolbar button` in the tool to execute that code:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eUzAKn0hXHw-xJSpX6kbEYHePGGT_MGbH5wkILIHBco30n2SFzcl-SqJ1sMUWYbRkTkUxACYUwqmKJ--9Z4fkOzHCblfGlSbM1HDomkC7NsSXi0PsJ_btBIWuSzeO421mRbcyjVrtN6jZQExXZ9YN3=w512-h136-no?authuser=0)

#### *kotlinc-jvm REPL*
	Keying in Code
```
$ kotlinc-jvm
Welcome to Kotlin ... 
Type :help for help, :quit for quit 
>>> 7 + 5 
res0: kotlin.Int = 12 
>>>> val list = listOf(1, 2, 3) 
>>>> list.map { it * 2 } 
res2: kotlin.collections.List<kotlin.Int> = [2, 4, 6]
>>>
$
```
- As soon as you key in a snippet of code and hit the **enter** key, the REPL will:
    1. Evaluate that piece of code.
    2. Display the response.
    3. Prompt you for the next snippet.
- `When you are done`, hit (1) **ctrl+d (ctrl+c on Windows)** or key in (2) **:quit** to terminate the REPL session.
***
	Loading in Code
```
$ kotlinc-jvm 
Welcome to Kotlin ... 
Type :help for help, :quit for quit 
>>> :load Hello.kt 
>>> main()
Hello World 
>>> 
$
```
- You may also specify the classpath to your <u>own jar files</u>, or <u>third-party jar files</u>, when firing up the REPL.
  - Then, you can interactively use *`instances of your classes`* or *`third party classes`* from the REPL as well.
***
	Run a Script
> -  You saw earlier how to:
>    - Compile Kotlin code into bytecode.
>    - Create a jar file.
>    - Then run the code using either the **java** or the **kotlin** methods.
> - This two step process is useful when you have `multiple files` in a `large application`.
> - But not everything we write is large or enterprise scale.
>    - **`Shell scripts`**.
>    - **`Batch files`**.\
>    have their places.
- **Usages of shell scripts**:
   1. Perform some back-end tasks.
   2. Parse some files.
   3. Copy files around based on some configuration.
- The benefit in doing so is that you do not have to remember the shell commands between **`sh`**, **`zsh`**, **`bash`**, **`Windows CMD`**, **`PowerShell`**.
- Once you implement the desired tasks in Kotlin, you may run it as a script, in a single step, instead of ***`explicitly compiling the code to create bytecode.`***
- If the code has a <u>syntax error</u>, then the `execution` of the script `will fail` without actually running any part of the script; so it is pretty much as safe to run as script as it is to compile and execute.

#### *The Script*
- The content of the file is not any different from a regular Kotlin file you would write.
- The only difference is in the **file name**.
   - The **kts** extension instead of **.kt** to signify the intent to run as a script.
```kotlin
java.io.File(".")
	.walk()
	.filter { file -> file.extension == "kts" }
	.forEach { println(it) }
```

#### *Purpose of Script*
- The code uses the **File** class from the **JDK java.io package**.
   - It also uses the **`extension functions`** that Kotlin has added to that class.
- It:
    1. Walks through all the `files` in the `current (.) directory`.
    2. Filters or picks only files that end with the kts extension.
    3. Prints the file object - that is, the full path and name of each file picked.

#### *Running the Script*
```
kotlinc-jvm -script listktsfiles.kts
```
- Here is the output from this code:
   - **./listktsfiles.kts**.
- **On Unix-like systems**, if you like to run the script without prefixing with **`kotlinc-jvm -script`**, then you may use the **shebang facility**, like this:
```
#!/usr/bin/env kotlinc-jvm -script
println("hi")
```
- Make sure to run **chmod +x greet.kts** to give execution permission for the file.
- Then, run the file directly directly from the command line, like so:
```
$ ./greet.kts
```
> One some system you have to provide the full path to the location of kotlinc-jvm instead of /usr/bin/env for the shebang facility to work properly.