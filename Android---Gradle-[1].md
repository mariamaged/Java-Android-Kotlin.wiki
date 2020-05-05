# Android - Gradle
## 1. What is Gradle?
 - Software for `building software`, otherwise known as `build automation software` or `build systems`.
 - Such as:
   - `make (C/C++)`,
   -  `rake (Ruby)`,
   - `Ant (Java)`,
   - `Maven (Java)`.
 - A build system does not `compile`, `link`, `package`, etc. applications directly, but instead directs separate `compilers`, `linkers`, and `packagers` to do that work.
 - These tools know - via intrinsic capabilities and rules that you teach them - how to determine what needs to be created (e.g., based on file changes) and how to create them.\
&nbsp;
 - Gradle uses a **`domain-specific language (DSL)`** built on top of **`Groovy`** to accomplish these tasks.
 - **`Google`** has published the **`Android Plugin`** for Gradle, which gives Gradle the ability to build Android projects.

## 2. What is Groovy?
 - There are many programming languages that are designed to run on top of the `Java VM`:
    -  Implementations of other common programming languages (Ruby and Python, respectively): like `JRuby` and `Jython`.
   -  Unique languages: like `Groovy` and `Kotlin`.

> As for Java, Groovy supports:\
> • Defining classes with the class keyword.\
> • Creating subclasses using extends.\
> • Importing classes from external JARs using import.\
> • Defining method bodies using braces ({ and }).\
> • Objects are created via the new operator.

> &nbsp;\
> As for Kotlin,  Groovy supports:\
> • Statements can be part of a class, or simply written in an imperative style, like a scripting language.\
> • You can skip types on variable declarations (e.g., def foo = 1; akin to var foo = 1 in Kotlin).\
> • Values can be automatically patched into strings (string interpolation), though using slightly different syntax ("Hello, $name" for Groovy instead of "Hello, #{name}" for Ruby).

## 3. Obtaining Gradle
### 3.1 Direct Installation
- The <u>Gradle Download Page</u> contains links to ZIP archives for Gradle itself; `binaries`, `source code`, or `both`.
- You can unzip this archive to your desired location on your development machine.
### 3.2 OS Packages
- You may obtain Gradle via a <u>package manager</u> for your particular operating system.

### 3.3 The gradlew Wrapper
- The **Gradle Wrapper** consists of three pieces:
    - The shellscript (gradlew) in `project root directory`.
    - The batch file (gradlew.bat) in `project root directory`.
    - The JAR file (gradle-wrapper.jar) used by the batch file and shellscript in the `gradle/wrapper/`. 
    - The properties file (gradle-wrapper.properties) in the `gradle/wrapper/`.
> Android Studio uses the gradle-wrapper.properties file to determine where to download Gradle from, for use in your project, from the **distributionUrl** property in that file.

![enter image description here](https://lh3.googleusercontent.com/JjkkE026io0N8sTphpVmfz0maEGNelBeFokJSy7jkYoV1xU8jKxDtvKQsV7EfywDf1_cUBs-yKqj)
- When you create or import a project, or if you change the version of Gradle referenced in the properties file, Android Studio will download the Gradle pointed to by the **distributionUrl** property and install it to **.gradle/ directory**. That version of Gradle will be what `Android Studio uses`.
- The **`batch file`**, **`shellscript`**, and **`JAR file`** are there to support command-line builds.
  - If you run the **gradlew** command, it will use a local copy of Gradle installed in the **.gradle/** installed in your project.
  - If there is no such copy of Gradle, **gradlew** will download Gradle from the **distributionUrl**, as does Android Studio.

## 4. Examining the Gradle Files
***build.gradle***
- An Android Studio project usually has two build.gradle files, one at the `top/project level (in root directory)` and one at the `“module” level (e.g., in the app/)`.\
&nbsp;
 - In Groovy terms, a **closure** is a block of code wrapped in `braces ({})`.
 - Here is a typical top-level build.gradle file:\
&nbsp;
##### *Java*
![enter image description here](https://lh3.googleusercontent.com/CuMFVSHgyXfshg8WONysD9eQGaQepoRwg_AdCOz0JqSQ40Os9otOC9wVh7I4m0s_DraY3nHpsbgD)
![enter image description here](https://lh3.googleusercontent.com/gVHHWnK_pYNlzhvi9rd6shJsi0MOh4CsAvUqfHOVLFSYYp4n0IfgTDKRUviCKpDocbXrpdrqWh26)

##### *Kotlin*
![enter image description here](https://lh3.googleusercontent.com/YNx3uLWF7o6LjduYGOAPQZrli49kst3LL8GCnsGWy26peOjgqIZ5cPC_fn3z0xiWgeb0j9Vep7Wv)

    buildscript closure                                             
 - Where you configure the **`JARs`** and such that Gradle itself will use for interpreting the rest of the file.
 - It is where you list sources of **`plugins`** that you want to use in the project.
 - Hence, here you are not configuring your project so much as you are configuring the build itself.
 ***

    repositories closure

 -  Indicates where `dependencies` can come from, typically in the form of `Maven-style repositories`.
     - Here, **jcenter()** is a `built-in method` that sets up the repository information for `JCenter`, a popular location for `obtaining open source dependencies`.
    - Similarly, **google()** is a `built-in method` that teaches gradle about a site where it can `download plugins` from `Google`.
***
    dependancies closure
- It indicates **libraries** that contain **Gradle plugins**.
- In the Kotlin edition of the build.gradle file, there are two such dependencies:
   - **com.android.tools.build:gradle**, which is where the Android plugin for Gradle comes from, which teaches Gradle how to build Android apps.
   - **org.jetbrains.kotlin:kotlin-gradle-plugin**, which teaches Gradle how to compile Kotlin source code.\
&nbsp;
- The identifiers for the libraries (e.g., com.android.tools.build:gradle) are followed by a `version number`, indicating what particular version of those libraries should be used.
***

    allprojects closure
- The allprojects closure says "apply these settings to all modules in this project.
- Here, we are setting up **`jcenter()`** and **`google()`** as places to find **libraries** used in any of the modules in our project.
***

    clean 
- Like many build systems, Gradle is based around **tasks**.
- (1) `Plugins` and (2) your own `Gradle files` teach Gradle about various `tasks` that it should be able to perform when requested.
     