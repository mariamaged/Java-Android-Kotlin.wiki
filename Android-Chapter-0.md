# Android - Key Android Concepts
## Programming Language
 - The vast majority of Android applications are written in **Java**.
 - However, there are other options:
    - You can write parts of the app in **C/C++**, for `performance gains`, `porting over existing code bases`.
    - You can write the entire app in **C/C++**, mostly for games using **OpenGL** for **3D animations**.
    - You can write the guts of an app in **HTML/CSS/JavaScript**, using tools to package that material into an Android application that can be distributed through the play store and similar venues.
 - **Google** also supports **Kotlin** as a programming language for Android Apps.

### Components
> There are other patterns used elsewhere in Java.
- For example, you do not usually write a **main() method** when writing a **`Java Servlet`**.
  - Instead, you `extend` a `particular class` supplied by a `framework` (e.g., **HttpServlet**) to create a **component**.
  - Then, write some metadata that enumerates your components and tell the framework when and how to use them.
- You will not write a **public static void main()** method. Instead, you will create sub-classes of some Android-supplied base classes that define various application components.
  - In addition, you will create some metadata that tells Android about those sub-classes.
 - There are four types of components:
    - **Activities**.
    - **Services**.
    - **Content Providers**.
    - **Broadcast Receivers**.
 
 ## Activities
 - Analogous to:
   - **Window or dialogue** in desktop application.
   - **Page** in classic web application.
 - Normally, an activity will take up most of the screen, leaving space for some `“chrome” bits` like the clock, signal strength indicators, and so forth.
 - However, bear in mind that on some devices, the user will be able to work with more than one activity at a time, such as `split-screen mode` on a phone or tablet.
 - Activities are `short-lived` and can be shut down at any time, such as when the user presses the `BACK button`.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/1plTbzhHNGNkrGg9_QVg8WJdV0Pvsw2inaE08pYIZxyiPt9pdGB9tqmxqPk3g5-u6EWVWVt4WzxU)
 
 ## Sevices
- Services, on the other hand, are designed to keep running, if needed, independent of any activity, for a `moderate period of time`.
- You might use a service for `checking for updates to an RSS feed`, or to `play back music` even if the controlling activity is no longer operating.
- You will also use services for `scheduled tasks` (akin to Linux or OS X “cron jobs”) and for `exposing custom APIs to other applications` on the device.

## Content Providers
- Content providers provide a `level of abstraction` for any `data stored` on the device that is `accessible by multiple applications`.
- The Android development model encourages you to make your own data available to other applications , as well as your own - building a content provider lets you do that, while **`maintaining a degree of control over how your data gets accessed`**.
> So, for example, if you have a PDF file that you downloaded on behalf of the user, and you want to allow the user to view that PDF file, you might create a content provider to make that PDF file available to other apps. You can then start up an activity that will be able to view that PDF, where Android and the user will determine what PDF-viewing activity handles that request.

## Broadcast Receivers
- The system, or applications, will send out `broadcasts` from time to time.
- For everything from the `battery getting low`, to when the `screen turns off`, to when `connectivity changes from WiFi to mobile data.`
- A `broadcast receiver` can arrange to listen for these broadcasts and respond accordingly.

## Widgets/ Containers/ Resources
 - Most Android activities use what is known as `“the widget framework”` for `rendering their user interface`.
 - Though you are welcome to use the `2D (Canvas)` and `3D (OpenGL)` **APIs** as well for more `specialized GUIs`.
 - **Widget:** the "micro" unit of user interface.
   - Fields.
   - Buttons.
   - Labels.
   - Lists.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/lcHPzs5ltvm9GtM4S7p79v61xPM0T_E21Qf5phUONVHC6kccVuyANDksUoazqBuWz0CyLu1xI1Oe)
 - If you have more than one widget — which is fairly typical — you will need to tell Android how those widgets are *`organized`* on the screen using various `container classes` referred to as *`layout managers`*.
 

> To describe how the containers and widgets are connected, you will typically create a `layout resource file`. `Resources` in Android refer to things like images, strings, and other material that your application uses but is `not in the form of some programming language source code`. UI layouts are another type of resource. You will create these layouts either using a structured tool, such as an IDE’s drag-and-drop GUI builder, or by hand in XML form.

> Sometimes, your UI will work across all sorts of devices: phones, tablets, televisions,etc. Sometimes, your UI will need to be tailored for different environments. You will need to be able to put resources into *`resource sets`* that indicate under *`what circumstances`* those resources can be used.

## Apps and Packages
- Given a bucket of source code and a basket of resources, the **Android build tools** will give you an application as a result.
- The application comes in the form of an **APK file**.
 - Each Android application has a `package name`, also referred to as an `application ID`.
 - A package name must fulfill these requirements:
   1. It must be a `valid Java package name`, as some Java source code will be generated by the Android build tools in this package.
   2. No two applications can exist on a device at the same time with the same application ID.
   3. No two applications can be uploaded to the Play Store having the same application ID.
   4. Typically, you will pick a package name following the Java package name `“reverse domain name” convention` (e.g., com.commonsware.android.foo).
   5. That way, the domain name system (DNS) ensures that your package name prefix (com.commonsware) is `unique`, and it is up to you to ensure that the rest of the package name `distinguishes` one of your apps from any other.
   6.  By default, the package name will be made up of two pieces:
       - The domain name that you specify in the “Company Domain” field.
       - The application name, converted into all lowercase with no spaces or other punctuation.\
 &nbsp;
![enter image description here](https://lh3.googleusercontent.com/sibQ06WnvVA3qo-wCM-HxsgVLG5XPleGwxa1tkU4maVY-x19sLj2Q-UamNQVInNzbfe_I9iG7v76)
 
 ## Types/ Form Factors
 - There are two dominant “form factors”: 
   - The phone
   - The tablet
   - The notebook (mostly these run **Chrome OS**, which has some support for Android apps).\
 &nbsp;
 - Beyond that, there are several less-common "form factors":
   - The television (TV)
   - The wearable (smart watches, Google Glass, etc.)
   - The desktop (small Android-powered device designed to be plugged into a monitor, keyboard, and mouse)
 - Android distinguishes devices based on `capabilities` and `features`.
> In 2016, Google made Android apps available to many Chrome OS devices. These notebooks and desktops can not only run Chrome OS apps but can obtain apps from the Play Store. Hence, your apps might run on Chrome OS devices as well.

## The Emulator
- The emulator behaves like a piece of `Android hardware`, but it is a `program` you run on your `development machine`.
- You can use this emulator to emulate many `different devices`, with `different screen sizes` and `Android OS versions`, by creating one or more `Android virtual devices, or AVDs`.
- There are two types of emulator: `x86` and `ARM`.
- These are the two major types of CPUs used for Android devices.
- However, to use the x86 emulator, your development machine must have things set up properly first.
  1. `Linux` users need `KVM`.
  2. `Mac and Windows` users need the `“Intel Hardware Accelerated Execution Manager”` (a.k.a., HAXM).
 
 
|Development OS | CPU Requirements |
|:--:|--|
|Windows  | an Intel CPU with support for VT-x, EM64T, and “Execute Disable” (XD) |
| Mac | any |
| Linux | an Intel CPU with support for VT-x, EM64T, and “Execute Disable” (XD), or an AMD CPU with support for AMD-V |

- Also, if you are running Windows or Linux, you need to ensure that your `computer’s BIOS` is set up to support `Intel’s virtualization extensions.`

## OS versions and API levels
- **Forwards compatibility:** an app you write today should work unchanged on future versions of Android, albeit perhaps missing some features or working in some sort of **`"compatibility mode"`**.
- **Backwards compatibility:** apps that will work both on the latest and on previous versions of Android.\
&nbsp;
 - A new `API level` is defined when an `Android version` ships that contains `changes that affect developers`.
 - When you create an emulator AVD to test your app, you will indicate what API level that emulator should emulate.
 - When you distribute your app, you will indicate the `oldest API level` your app supports, so the app is not installed on older devices.
 - At the time of this writing, the API levels of significance to most Android developers are:\
 • API Level 19 (Android 4.4)\
 • API Level 22 (Android 5.1)\
 • API Level 23 (Android 6.0)\
 • API Level 24 (Android 7.0)\
 • API Level 25 (Android 7.1)\
 • API Level 26 (Android 8.0)
  - Note that `API level 20` was used for the version of `Android 4.4` running on the first-generation "Android wear" (now referred to as **"Wear OS"**).
  - Unless you are specifically developing apps for Wear, you will not be worrying much API level 20.
 ## Dalvic and ART
 - In terms of Android, `Dalvik` and `ART` are `virtual machines (VM)`s.
 - Virtual machines are used by many programming languages, such as `Java`, `Perl`, and `Smalltalk`.
 - Dalvik and ART are designed to work much like a Java VM, but optimized for `embedded Linux environments`.
 - Primarily, the difference between the two is that ART is used on Android 5.0 and higher, while Dalvik was used on older devices.

> So, what really goes on when somebody writes an Android application is: 
> 1. Developers write Java-syntax source code, leveraging class libraries published by the Android project and third parties.
> 2. Developers compile the source code into `Java VM bytecode`, using the `javac compiler` that comes with the `Java SDK`.
> 3. Developers translate the Java VM bytecode into Dalvik VM bytecode, which is packaged with other files into a ZIP archive with the .apk extension (the APK file).
> 4. An Android device or emulator runs the APK file, causing the bytecode to be executed by an instance of a Dalvik or ART VM.
## Processes and Threads
- When your application runs, it will do so in its own process.
- Part of Dalvik’s magic is making it possible for many processes to be running many Android applications at one time without consuming ridiculous amounts of RAM.

## Command-Line Builds Via Gradle
- Android Studio itself uses Gradle for its builds.
- A single build configuration (e.g., build.gradle files) can be used both:
  - From an `IDE`.
  - From a **build automation tool** like `continuous integration sever`.



   

 
