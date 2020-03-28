# Gradle
 - Software for `building software`, otherwise known as `build automation software` or `build systems`.
 - Such as:
   - `make (C/C++)`,
   -  `rake (Ruby)`,
   - `Ant (Java)`,
   - `Maven (Java)`.
 - A build system does not `compile`, `link`, `package`, etc. applications directly, but instead directs separate compilers, linkers, and packagers to do that work.\
&nbsp;
 - Gradle uses a `domain-specific language (DSL)` built on top of `Groovy` to accomplish these tasks.
 - `Google` has published the `Android Plugin` for Gradle, which gives Gradle the ability to build Android projects.
 
## Groovy
 - There are many programming languages that are designed to run on top of the `Java VM`. Some of these, like `JRuby` and `Jython`, are implementations of other common programming languages (Ruby and Python, respectively).
 -  Other languages are unique, and `Groovy` is one of those.
 

> **Groovy scripts look a bit like a mashup of Java and Ruby**.\
> Groovy is an `interpreted language`, like Ruby and unlike Java.\
> Groovy scripts are run by executing a `groovy command`, passing it the script to run.\
> The Groovy runtime, though, is a `Java JAR` and requires a JVM in order to operate.\
> One of Groovy’s strengths is in creating a `domain-specific language` (or DSL).\
> The Groovy DSL is largely `declarative`, like an XML file.
> &nbsp;\
> As for Java, Groovy supports:\
> • Defining classes with the class keyword.\
> • Creating subclasses using extends.\
> • Importing classes from external JARs using import.\
> • Defining method bodies using braces ({ and }).\
> • Objects are created via the new operator.\
> &nbsp;\
> As for Ruby,  Groovy supports:\
> • Statements can be part of a class, or simply written in an imperative style, like a scripting language.\
> • Parameters and local variables are not typed.\
> • Values can be automatically patched into strings, though using slightly different syntax ("Hello, $name" for Groovy instead of "Hello, #{name}" for Ruby).

 ## The gradlew wrapper
  - If you are starting from a project that somebody else has published, you may find :
    - The shellscript (gradlew) in `project root directory`.
    - The batch file (gradlew.bat) in `project root directory`.
    - The JAR file (gradle-wrapper.jar) used by the batch file and shellscript in the `gradle/wrapper/`. 
    - The properties file (gradle-wrapper.properties) in the `gradle/wrapper/`.
  
> Android Studio uses the gradle-wrapper.properties file to determine where to download Gradle from, for use in your project, from the distributionUrl property in that file.
> 
![enter image description here](https://lh3.googleusercontent.com/JjkkE026io0N8sTphpVmfz0maEGNelBeFokJSy7jkYoV1xU8jKxDtvKQsV7EfywDf1_cUBs-yKqj)
- When you create or import a project, or if you change the version of Gradle referenced in the properties file, Android Studio will download the Gradle pointed to by the **distributionUrl** property and install it to **.gradle/ directory**. That version of Gradle will be what `Android Studio uses`.
- The **`batch file`**, **`shellscript`**, and **`JAR file`** are there to support command-line builds.
  - If you run the **gradlew** command, it will use a local copy of Gradle installed in the **.gradle/** installed in your project.
  - If there is no such copy of Gradle, **gradlew** will download Gradle from the **distributionUrl**, as does Android Studio.
## Gradle Environment Variables
- Gradle uses the directory **.gradle/** in our home directory as the `default Gradle user home directory`.
- If you installed Gradle yourself, you will want to:
  1. Define a **GRADLE_HOME** environment variable, pointing to where you installed Gradle.
  2. Add the **bin/** directory inside of Gradle to your **PATH environment variable**.
 - You may also consider setting up a **GRADLE_USER_HOME** environment variable, pointing to a directory in which Gradle can create a **.gradle/ subdirectory**, for per-user caches and related materials.
## The Gradle files
***build.gradle***
An Android Studio project usually has two build.gradle files, one at the `top/project level (in root directory)` and one at the `“module” level (e.g., in the app/)`.

Here is a typical top-level build.gradle file:
![enter image description here](https://lh3.googleusercontent.com/tuJi94IHSPORaEnzlYOw_DYFiUdSb0Y2d9YuIyNqGO5HUt2lQfhJt4SIxeywLJvS43vxiZYWbGkZ)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/u-v5hIV3XZlUzx_A5adHkor-7XNgjgFsz8JbYqUj4M5WvjnIeZK4fYddf3Nde3VMy-0Zdza3v2fA)\
&nbsp;

    buildscript closure                                             
 - In Groovy terms, a **closure** is a block of code wrapped in `braces ({})`.
 - Where you configure the **`JARs`** and such that Gradle itself will use for interpreting the rest of the file.
 - Hence, here you are not configuring your project so much as you are configuring the build itself.
 ***

     repositories closure

 -  Indicates where `dependencies` can come from, typically in the form of `Maven-style repositories`.
- Here, `jcenter()` is a `built-in method` that sets up the repository information for `JCenter`, a popular location for `obtaining open source dependencies`.
- Similarly, `google()` is a `built-in method` that teaches gradle about a site where it can `download plugins` from `Google`.
***
       dependancies closure
         
- Indicates what is required to be able to run the rest of the build script.
- com.android.tools.build:gradle:3.0.0' portion means: 
    -  Find the com.android.tools.build group of artifacts/plugins in a repository.
    -  Find the gradle artifact/plugin within that group.
    -  Ensure that we have version 3.0.0 of the plugin.
     
     

> The first time you run your build, with the buildscript closure as shown above, Gradle will notice that you do not have this dependency. It will then download that artifact from the google() repository, as Google serves up its own site nowadays.\
> Sometimes, the last segment of the version is replaced with a + sign (e.g., 3.0.+). This tells Gradle to download the latest version, thereby automatically upgrading you to the latest patch-level (e.g., 3.0.1 at some point).
 ***
 

    allprojects closure
 - The allprojects closure says “apply these settings to all modules in this project”   .
 ***
  Here is a typical module-level buils.gradle file:\
  &nbsp;
![enter image description here](https://lh3.googleusercontent.com/weFGyA3UCTjsTwXD6V41uDKMBLzP1uQd6Wqms7XF6eltTLDSDWiu4FEjsAo66yew6poVZ9LsE4NY)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/mbFoeF3pulF3UQhII6co9lDAavbSblAvdbeJcKrgpE-C-1s6FVdmPFo6PsOieO1gooCWeVQuQblg)
    
    dependacies closure
   - Whereas the dependencies closure in the buildscript closure in the top-level build.gradle file is for libraries used by the build process, the dependencies closure in the module’s build.gradle file is for **libraries** used by your code in **that module**.
***
    android closure
   - This closure is what the Android plugin enables, where the plugin itself comes from:
     - The **apply plugin:  'com.android.application'**.
     - The project-level build.gradle line **classpath com.android.tools.build:gradle:3.0.0**.
   
## AndroidManifest.xml vs build.gradle
 - Some items can be defined in both the **`manifest`** and in a **`build.gradle`** file.
 - You will probably use the build.gradle file and not have these common elements be defined in the manifest.
 - Items defined in the manifest are `overriden` in the build.gradle file.\
&nbsp;
 - The root of all manifest files is, not surprisingly, a manifest element.
 - The `android namespace` will be used on many of the **`attributes`**, not the **`elements`** (e.g., \<manifest> not \<android:manifest>).\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/sUxk0ppaQGbMwzvVceJOaqJ0X2nxfIUWDZWELGkgGFs9Z6ny13eVdfjj2U27-GEzO0qhinZATxIL)
 
#### *package name and application ID*
 - The biggest piece of information you need to supply on the \<manifest> element is the **package attribute**.
 - The package attribute will `always` need to be in the manifest, even for Android Studio projects.
 - The package attribute will control where some source code is generated for us, notably some **R** and **BuildConfig** classes.\
&nbsp;
 - By default, the application ID is the package value, but Android Studio users can override it in their Gradle build files.
 - Specifically, inside of the `android closure` can be a `defaultConfig closure`, and inside of there can be an `applicationId statement`:\
 &nbsp;
![enter image description here](https://lh3.googleusercontent.com/YtKtbFD95UJb9LPWEoZxZxPooV57L73pKm7IcuZB4hzFXFPy3WDTTSDueD7CmJ0ykDtK4a2Id36M)

#### *minSdkVersion and targetSdkVersion*
Eclipse-style projects: \
&nbsp;\
Manifest may also contain a `<uses-sdk>` element as a child of the element, to specify what versions of Android you are supporting.\
It can contain, among other things, `android:minSdkVersion` and `android:targetSdkVersion` attributes.\
&nbsp;\
![enter image description here](https://lh3.googleusercontent.com/9II8rzkrRAq5zLZBS5dbWQzqtVhSv1sgziJN3UBPNSeGO_gYQ186nwtHEJaK_fp60T4Mqv1Zttl0)\
&nbsp;\
Android Studio Projects:\
&nbsp;\
Android Studio projects may not have this element, because the values are defined as `minSdkVersion` and `targetSdkVersion` properties in the defaultConfig closure in a module’s build.gradle file, where applicationId can be defined.\
&nbsp;\
![enter image description here](https://lh3.googleusercontent.com/6JBZSzSbXba1Y-hJMob21-_Hfzlz4q1UG4GYeUfFXgtFunOVd0PJKwkFJhGy9azd8-7NkM2nxOul)\
&nbsp;

    minSdkVersion
  - This indicates what is the oldest version of Android you are *`testing`* with your application.
  - The value of the attribute is an *`integer`* representing the Android API level.
***

    targetSdkVersion
  - This indicates what version of Android you are thinking of as you are writing your code.
  - If your application is run on a *`newer version`* of Android, Android may do some things to try to improve compatibility of your code with respect to changes made in the newer Android.

***versionName and versionCode***
 1. versionName--> 
 - String that appears to the user as version indicator for the applications details screen for your app in their settings application.
 - Also, the version name is used by the Play Store listing, if you are distributing your application that way.
 2. versionCode-->
  - Integer, and newer versions must have higher version codes than do older versions.
  - Android and the Play Store will compare the version code of a new APK to the version code of an installed application to determine if the new APK is indeed an update.

>   Your manifest can also specify android:versionName and
> android:versionCode attributes, up on the root manifest element.

***compileSdkVersion and buildToolsVersion***\
&nbsp;\
![enter image description here](https://lh3.googleusercontent.com/Kw9VPhi1HvbiHncc08XsayRHbrNe8XRB8JOj_F7uazjGi_-84ofCthhO2h1QaPrsxOvjyYJnt2gO)

    compileSdkVersion

 - compileSdkVersion specifies the API level to be *`compiled against`*, usually as a simple API level integer (e.g., 19).
 - This indicates what Java classes, methods, and so on are *`available to you`* when you write your app.
 - Typically, you set this value to be the *`latest production release`* of Android.
***

    buildToolsVersion

  - Indicates the version of the *`Android SDK build tools`* that you wish to use with this project, usually as a simple *`String`*.
 - The Android Gradle Plugin really is a *`thin wrapper`* around a *`series`* of *`"build tools"`* that handle most of the work of creating an APK out of your project.
 - If your *`android closure`* does not have buildToolsVersion, the Android plugin will use its own *`default version`* of the build tools, and for many projects this will suffice.
## Rest of Manifest
> Not everything in the manifest can be overridden in the Gradle build files.


![enter image description here](https://lh3.googleusercontent.com/1gOe0ji8JlQE4s33QfIrPQwNhdPUlQ5sx-EbcAXUxwP1KorRVXDWlj1wZh3KdE7aB8PPOHTmPiUb)
![enter image description here](https://lh3.googleusercontent.com/l3AmkNFTIpnfcqJqA72WYXu1jGvhgE1D6nByUbTMNUHfk9HN5a06qhC5ed0kMKhKte1bEO4RtvU4)\
&nbsp;
 - The primary child of the manifest element is the application element (\<application>).
 - The activity element (\<activity>) supplies **`android:name`** for the class implementing the activity, **`android:label`** for the display name of the activity, and sometimes an intent filter element child (\<intent-filter>) describing under **which conditions** this activity will be displayed.
 - Sometimes, you will see a android:name with:
    1. **Fully-qualified class name** (e.g, com.commonsware.myapplication.MainActivity).
    2. **Bare Java class name** (e.g., MainActivity).
    3. **Java class name with a for prefix** (e.g., .MainActivity).
 - Both option 1 and option 2 refers to a Java class that will be in your project's package - the one you declared in the **`package`** attribute in the manifest element.


## Screen Size
 - Android divides these into four buckets, based on physical size and the distance at which they are usually viewed:
  1. Small (under 3”)
  2. Normal (3” to around 4.5”)
  3. Large (4.5” to around 10”)
  4. Extra-large (over 10”)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/C0TCRPKk0TtB3fvK19gwx0IArEiwSNUlVDG-tC-4yoOHIpuu5wHzYL1fYvtwEncZFMvxP660JvM5)
