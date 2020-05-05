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
- An Android Studio project usually has two build.gradle files, one at the `top/project level (in root directory)` and one at the `“module” level (e.g., in the app/)`.
 - In Groovy terms, a **closure** is a block of code wrapped in `braces ({})`.\
&nbsp;
1. Here is a typical top-level build.gradle file:\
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

2. Here's a module-level build.gradle file:

##### *Kotlin*
![enter image description here](https://lh3.googleusercontent.com/0yaA7iyud_tR4flj2LWZC-gJ6bLbQHRgkGSVPBKPxygI_K1DHpk09sQ4Dg3i3uJQYuvlFOJqHCwm)
![enter image description here](https://lh3.googleusercontent.com/jN-y5k0n9HZiVCsWu5Nr1DFNE8TeWgKxSKF9DqcjpbrWak6lGkkaFeRU1L9-ZnwzuGIkSH4eUpiO)

##### *Java*
![enter image description here](https://lh3.googleusercontent.com/gQSWHBn4-e2nhrq_wouA5MhJ3ngoBnWA4g3Eyr7CC2hE8TYfD0tXW7rRJ1LnuYaNAUsYuMEAvYI5)

- The **android closure** contains all of the Android-specific configuration infromation.
- The **Android plugin** will use this closure, where the plugin itself comes from the **apply plugin: 'com.android.application'**.
- The **dependencies closure** is for libraries used by your code in that module.

#### Requesting Plugins
- The lines that you added to the top-level build.gradle file specify *sources* of plugins, but those libraries can have many different plugins, and `you only need some of them`.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/gmZ65tl2RamaPB-lJhFhX9x4ChNKVSo6_Q6IJML8Vz9I9ibCytVJAKmbj2wQ9fbBk0Py6ZS6wEbe)

1. `apply plugin: 'com.android.application'` are in both the Java and Kotlin editions and they teach Gradle how to build Android apps.
   - `apply plugin: 'com.android.library'` teach Gradle how to build Android libraries.
2. `apply plugin: 'kotlin-android'` and `apply plugin: kotlin-android-extensions` teach Gradle how to compile Kotlin code, particularly in the context of building an Android application.
***

    android closure
##### *applicationId and package*
 - The biggest piece of information you need to supply on the \<manifest> element is the **package attribute**.
 - The package attribute will `always` need to be in the manifest, even for Android Studio projects.
 - The package attribute will control where some source code is generated for us, notably some **R** and **BuildConfig** classes.\
&nbsp;
 - By default, the application ID is the package value, but Android Studio users can override it in their Gradle build files.
 - Specifically, inside of the `android closure` can be a `defaultConfig closure`, and inside of there can be an `applicationId statement`:
 - A package/applicationId name must fulfill these requirements:
   1. It must be a `valid Java package name`, as some Java source code will be generated by the Android build tools in this package.
   2. No two applications can exist on a device at the same time with the same application ID.
   3. No two applications can be uploaded to the Play Store having the same application ID.
   4. Typically, you will pick a package name following the Java package name `“reverse domain name” convention` (e.g., com.commonsware.android.foo).
   5. That way, the domain name system (DNS) ensures that your package name prefix (com.commonsware) is `unique`, and it is up to you to ensure that the rest of the package name `distinguishes` one of your apps from any other.
   6.  By default, the package name will be made up of two pieces:
       - The domain name that you specify in the “Company Domain” field.
       - The application name, converted into all lowercase with no spaces or other punctuation.

##### *compileSdkVersion*, *minSdkVersion* and *targetSdkVersion*

    compileSdkVersion
- Indicates what version of Android do we want to compile against.
- Classes, methods, and other symbols that existed in Android at that time (or from before) will be available to us at **compile time**, but `newer things will not`.\
&nbsp;
> Usually, therefore, we set the compileSdkVersion to be a fairly modern API level, such as the latest production version of Android.
***

    minSdkVersion
- Indicates what is the oldest version of Android you are willing to support.
- So, if you are supporting your app on Android 5.0 and newer versions of Android, you would set your minSdkVersion to be 21.
- Older devices will be `incapable` of `installing` your app, and your app will not appear in the Play Store app for devices running an older version of Android.
***

    targetSdkVersion
  - Indicates what version of Android you are thinking of as you are writing your code.
  - If your application is run on a newer version of Android, Android may do some things to try to **improve compatibility** of your code with respect to **changes made** in the **newer Android**.

> However, from a practical standpoint, nowadays the targetSdkVersion usually is the same value as the compileSdkVersion - we update both of them at the same time to the same value.

##### *Version Code* and *Version Name*
- The `defaultConfig` closure has `versionCode` and `versionName` properties.
***
    versionName
- It is what the user will see for a version indicator in places like the **`Settings app`** and the **`Play Store`**.
- This can be whatever **`string`** you want, using whatever **`numbering system`** that you want.
***

    versionCode
    
- It must be an **`integer`**, and **`higher versions`** must have **`higher version codes`** than do **`lower versions`**.
- Android and the Play Store will compare the version code of a new APK to the version code of an installed application to determine if the new APK is indeed an **update**.
- The typical approach is to start the version code at 1 and increment it with each production release of your application, though you can choose another convention if you wish.

## 5. Libraries and Dependencies
- Roughly speaking, the code and assets that make up an app come from three sources:
   1. The source that you tend to focus on personally is the code that you and people that you know are waiting for this app.
   2. The source that comes from your compileSdkVersion, representing the `Android SDK` that you are `linking to`.
   3. Everything else, generally referred to as dependencies. These are libraries, written by Google, independent Android developers, major firms, and so on.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/O1k5OyllbpTrB5NxJh7FKmyHpDxU3kCle3s-PoWvT40V1rkVnUZFwHteWZeN3UGWCpUW_MvuVkIw)

- Here, there are three types of statements:
   - **implementation** says "here is a dependency that i want to use for my actual app".
   - **androidTestImplementation** says "here is a dependency that I want to use for testing".
   - **testImplementation** says "here is a dependency that I want to use for a slightly different type of testing".
- The first line - the fileTree(dir: 'libs', include ['*.jar']) one allows you to add plain JARs to your project, by putting them in a libs/ directory.
- The **constraintlayout** and **appcompat** dependencies are specifically part of `JetPack` and are foundations for modern Android UI development.
 
     