## Android Studio and Release Channels
- When you install Android Studio for the first time, your installation will be set up to get **updates** on the "`stable`" release channel.
   - The stable release channel means that you are getting full `production ready updates`.
   - Android Studio will check for updates when `launched`.
   - Or you can manually check for updates via the main menu (e.g., Help > Check for Update...on Windows or Linux).
 - There are four channels to choose from:
   - **Stable**, which is appropriate for most developers.
   - **Beta**, which will get updates that are slightly ahead of stable.
   - **Dev**, which is even more ahead than the beta channel.
   - **Canary**, which is updated *very* early 
# Contents of Android Projects
## The Modules
- A default Android Studio Project will have an **app/** directory off of the project root directory.
- Most projects just have this one app/ directory, though you can have more than one module if needed.
## The Source Sets
 - Inside of app/ you will find **src/main/** directory.
 - This represents the main source set and it contains all of the "source" that your project is contributing to build the application.
 - Sourcesets are where the “source” of your project is organized. Here, “source” not only refers to `programming language source code` (e.g., Java), but other types of inputs to the build, such as `your resources`.\
 &nbsp;
![enter image description here](https://lh3.googleusercontent.com/N3zpDqRx3HeKs62cgu3h5h252lVKV8qGbd3kOC5AIeoKApMux95LbIs-xOUuyn3M2mmIqdBVzCxv)
## AndroidManifest.xml
-  An XML file describing the application being built and what **components**— activities, services, etc. — are being supplied by that application.
- You can think of it as being the “`table of contents`” of what your application is about.

## The Java
 - When you created the project, you supplied the fully-qualified class name of the “main” activity for the application (e.g., MainActivity).
 - Your project’s Java source tree already has the package’s directory tree in place, plus a stub Activity subclass representing your main activity (e.g.,app/src/main/java/com/commonsware/android/MainActivity.java).
 - You are welcome to modify this file and add Java classes as needed to implement your application.\
 &nbsp;
  - Elsewhere-in directories that you do not normally work with-the Android build tools will also be code-generating some source code for `each time you build your app`.
  - One of the code-generated Java classes **(R.java)** will be important for `controlling our user interfaces`.

## The Resources
 - This holds `“resources”` — `static files` that are packaged along with your application, either in their `original form` or, occasionally, in a `preprocessed form`. 
 - Some of the subdirectories you will find or create under res/ include:
    1. res/drawable/ for images (PNG, JPEG, etc.)
    2. res/layout/ for XML-based UI layout specifications.
    3. res/menu/ for XML-based menu specifications.
    4. res/raw/ for general-purpose files (e.g., an audio clip, a CSV file of account information).
    5. res/values/ for strings, dimensions, and the like.
    6. res/xml/ for other general-purpose XML files you wish to ship.
  - Some of the directory names may have **suffixes**, like `res/mimap-hdpi`.
  - This indicates that the directory of resources should only be used in **certain circumstances**- in this case, the mipmap resources are designed for devices with high-density screens.
    
 ## The Build Instructions
 - The IDE needs to know how to take all of this stuff and come up with an Android APK file.
 - In Android Studio, most of this knowledge is kept in one or more files named `build.gradle`.

 
> Beyond the app/ directory, the other noteworthy files in the root of your project include:
 - `build.gradle`, which is part of the build instructions for your project, as is described above.
 - Various other Gradle-related files (`settings.gradle`, `gradle.properties`, and so forth).
 - `local.properties`, which indicates where your Android SDK tools reside.
 - An `.iml file`, where Android Studio holds some `additional metadata about your project`.
 - A `.gitignore file`, representing standard rules for what should and what should not go into version control, particularly with respect to the Git version control system.
> 
> Eventually, you will have:
 - A `build/ directory`, containing the `compiled output of your app`, plus `various reports` and `other files` related to the `build process` and `app testing`.
- A `.gradle/ directory`, containing Gradle `executable code`.
- An `.idea/ directory` — this, along with the .iml file, represents data needed by `IntelliJ IDEA`, on which Android Studio is based.
## Inside app/
- A `/build directory`, which will contain the outputs of building your project, **including your APK file**.
- A `build.gradle file`, where most of your project-specific Gradle configuration will go, to teach Android Studio how to build your app.
- An `.iml file`, containing more Android Studio metadata.
- Another `.gitignore file`, for overrides to the Git version control rules form the `.gitignore file` in the project root.
- `proguard-rules.pro`, which are **rules** for a **tool** called **ProGuard**, which helps reduce the size of your app.
## The Contents of an Eclipse-style Project
 1. `AndroidManifest.xml`, as is described above .
 2. `bin/`, which holds the application once it is compiled (note: this directory will be created when you first build your application).
 3. `res/`, which holds your resources, as is described above .
 4. `src/`, which holds the Java source code for the application.
> In addition to these files and directories, you may find the following
> in Android projects:

1. `assets/`, which holds other `static files` you wish packaged with the application for deployment onto the device .
2. `gen/`, where Android’s build tools will place `source code` that they `generate`.
3. `libs/`, which holds any `third-party Java JARs` your application requires.
4. `*.properties`, containing `configuration data` for your `builds`.
5. `proguard.cfg` or `proguard-project.txt`, which are used for integration with ProGuard for obfuscating your Android code.
6. Hidden Eclipse project files (e.g., .classpath).

## Finally

> As part of running your app on a device or emulator, the IDE will generate an APK file.

 - In the build/outputs/apk directory of your Android Studio Project, if the project has no modules.
 - In the build/outputs/apk directory of your module's directory (e.g,. app/build/output/apk) for traditional Android Studio Project.
 - In the bin/ directory of your Eclipse-style project.

> The `APK` file is a `ZIP archive` containing your
> 1. `Compiled Java classes`,
> 2. `Compiled edition of your resources (resources.arsc)`,
> 3. `Un-compiled resources (such as what you put in res/raw/)`,
> 4. `The Android Manifest file`.

