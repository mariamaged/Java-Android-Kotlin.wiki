# Android - Introducing Android [0]
## 1. What You Need
### 1.1 A Development Machine
- Windows computer.
- macOS computer.
- Linux computer.
- Tools (e.g., **`AIDE`**) that allow you to write android apps directly on your android device.

> Your development machine could be as powerful as you can manage:
> - A fast CPU (e.g., a quad-core i5/i7 with at least 2.0 GHz clock speed per core).
> - As much RAM as you can manage (8GB minimum).
> - As fast of a hard drive as you can find (an SSD is an excellent choice in general).
> - A screen with enough resolution to use the development tools (1280x800 minimum resolution).
### 1.2 Programming Language
 - The vast majority of Android applications are written in **Java**.
 - However, there are other options:
    - You can write parts of the app in **C/C++**, for `performance gains`, `porting over existing code bases`.
    - You can write the entire app in **C/C++**, mostly for games using **OpenGL** for **3D animations**.
    - You can write the guts of an app in **HTML/CSS/JavaScript**, using tools to package that material into an Android application that can be distributed through the play store and similar venues.
 - **Google** also supports **Kotlin** as a programming language for Android Apps.

### 1.3 An Android Test Environment
#### 1.3.1 Devices
- Typically, that Android device will be a **`phone`**, though you could test on something else, such as a **`tablet`**, if you wish.
- Android app development puts few requirements on the device itself; for example, you `do not necessarily` need to have a **`usable SIM`** installed in the phone.

#### 1.3.2 Emulator
- Inevitably, you run into cases where **`hardware`** is a problem:
   - You want to test your app on **`different version`** of **`Android`**, but you do not have a device for a particular Android version.
   - You want to test your app for **`different screen sizes`** and **`resolutions`**, but you do not have devices for all of the scenarios that you wish to test.
   - You want to test your app in **`unusual situations`**, such as running on a **Chromebook**, and you do not have a device that matches.\
&nbsp;\
&nbsp;
- The emulator behaves like a piece of `Android hardware`, but it is a **program** you run on your **development machine**.
- You can use this emulator to emulate many `different devices`, with `different screen sizes` and `Android OS versions`, by creating one or more `Android virtual devices, or AVDs`.\
&nbsp;
- There are two types of emulator: `x86` and `ARM`.
- These are the two major types of CPUs used for Android devices.
- Most Android devices have **ARM** CPUs, but it is likely that your development machine has an **x86** CPU.
- The emulator can emulate an ARM CPU when running on your x86 CPU, but it is **slow**.
- Fortunately, the emulator can also emulate an android device that has an x86 CPU, and this runs much **more quickly**.\
&nbsp;
- However, to use the x86 emulator, your development machine must have things set up properly first.
  1. `Linux` users need `KVM`.
  2. `Mac and Windows` users need the `“Intel Hardware Accelerated Execution Manager”` (a.k.a., HAXM).\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/g6hdFWaPXN5hyVaznm6NDVJe0fUU0yKrkJmkwmZTm0C2HljbIEDKNvNzos-TFyFy7_-yIdAVd-Be)

- Also, if you are running **Windows** or **Linux**, you need to ensure that your `computer’s BIOS` is set up to support `Intel’s virtualization extensions.`
   - **macOs** machines come with virtualization extensions `pre-enabled`.
   
#### 1.3.3 Set Up the AVD
- The **AVD manager** is where you create these AVDs.
> To open the AVD manager in Android Studio, choose Tools > AVD manager from the main menu.
- You should be taken to "welcome"-type screen:\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/pxZYikQEuB66-uYBo0VU1mko_dutATgHyxY55pUU2YCwhHH-AduUc8xSKYPsmplA-BD1uS0KLj0g)
- Click the **"Create Virtual Device"** button, which brings up a "Virtual Device Configuration" wizard:\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/h3Hkfkhh_-EDRWrdoFTEHF4NTyCKO6U_nk9hVxujXTwGolVRn7tOAeTEeuH2u9Fpz6aAuNfz6U8e)
- <u>**Option 1:**</u> The first page of the wizard allows you to choose a device profile to use as a starting point for your AVD.
- <u>**Option 2:**</u> The "New Hardware Profile" button allows you to define new profiles, if there is no existing profile that meets your needs.
- <u>**Option 3:**</u> If you want to create a new device profile based on an existing one - to change a few parameters but otherwise use what the original profile had - click the "Clone Device Button" once you have selected your starter profile.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/gK4epJjJ4hjlqOeu8hrZWysNRtGoQ8vBxN2ffoK8Gg2IRtPA4a6BYft8I8FOwwBikrAH1up4iteG)
- The emulator images are spread across three tabs:
   - "Recommended".
   - "x86 Images".
   - "Other Images".
- The key column is the **"Target"** column.
  - This will tell you what version of Android the emulator emulates, such as **"Android 8.1"** or **"Android 5.1"**.
- On some of these tabs, you should see some entries with a **"Download"** link, and you might see others without it.
   - The **"Download"** link will trigger a one-time download of the files necessary to create AVDs for that particular API level and CPU architecture combination.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/2KEyC5TKEo0Zr0XoXCn3BQjgFd30uQuNRV7nMaAXjVMSyqHKUwDGDay11_MWECWqHgY9o4kECDy1)


#### 1.3.4 Running the Project
- Android Studio has a **toolbar** just below the **`main menu`**.
   - In that toolbar, you will find two drop-down lists, followed by the run toolbar button.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/XpdO2TXcGdgtF9aFS069P0QtvjxSlfIw_4Ax-mpqjiIhPpxDR2AVPM-s0EvnrzsztqJDOsL79EjG)
- **First dropdown list:** "this is what i want to run".
- **Second dropdown list:** "this is where i want to run it".\
&nbsp;
- To run the app, choose your desired device or emulator in the second drop-down, then click the Run toolbar button.
   - If you choose an emulator, and the emulator is not already running, Android Studio will start it up.
   - Then, after a short wait, your app should appear on it.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/9s-OI8omclLtQu7jPA_PjzW0oKjIpKMYDnC6kugVC2yfeahc8_OY_9vqBsQauPkgkEzy0st9j0IN)
- <u>**Note 1:**</u> You may have to unlock your device or emulator to actually see the app running.
- <u>**Note 2:**</u> The first time you launch the emulator for a particular AVD, you may see this message.
    - The emulator behaves like a bit like an Android device.
    - Closing the emulator window is more like tapping the POWER button to turn off the screen.
    - The next time you start that particular AVD, it will wake up to the state in which you left it, rather than booting from scratch **("cold boot")**.
    - This speeds up starting the emulator.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/pWGpwwW_2ssPtMJB9Ova6LWKX6C4kozfBkB5eNOQz2QWEe2QdvtdVdCRO_7xkW04PTTDnhggrSN4)\
&nbsp;
- Occasionally, though, you will have the need to start the emulator as if the device was powering on.
   - To do that, in the AVD Manager, in the dropdown menu in the Actions column, choose "cold boot now".\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/qa3hhxEyM8PZBnBCChFKWquC-uQigFXKR2IOLfPtRLxEa6VFwcZvBOGs1M6dSiCy_Yp9t-v3M2YC)


#### 1.3.5 Additional Run Options
![enter image description here](https://lh3.googleusercontent.com/VaGONlRUDCGO_Duy11p-dZ76J3CxzxqKDPqtPEHW9tu5DUdwQtElaQ_elBMEx2510e6vigMPG32K)
1. **The back square with a green curved arrow:** will re-run your app on the device or emulator.
2. **The "A" with a green curved arrow, and the four lines with a tiny green curved arrow:** will try to take `changes` that you have made in the `IDE` and simply `"apply"` them to the `running copy` of your app.
   - However, it is somehow risky - the resulting patched app might not be exactly the same as what you would get by just running it normally.

#### 1.3.6 Debug
![enter image description here](https://lh3.googleusercontent.com/Ii7x9HY6l3HR6NJKIYh8qPncI8orHszR---slm3gPXODjawZCTDyV3MAOgdNyrhwDlaJKke8lzKy)
- Clicking this has the same effect as clicking the Run button, other than Debug happening **a bit more slowly**.
- However, this runs your app under the control of Android Studio **debugger**, where you can:
    1. Set breakpoints.
    2. Inspect objects.
    3. Otherwise see what is going on when the app is running.

#### 1.3.7 Open project/ Open Recent
- To open another project, you can:
   - Choose `File > Open...` from the main menu, to open an existing Android Studio project.
   - Choose `File > Open Recent` from the main menu, which will bring up a fly-out menu containing a list of projects that you have recently worked on, to be able to re-open these projects rapidly.
   - Choose `File > New > Import Project` from the main menu to import another project and set it up for use with Android Studio.
   - Choose `File > New > New Project` from the main menu to create a new project using a new-project wizard.

## 2. Android Studio and Release Channels
- When you install Android Studio for the first time, your installation will be set up to get **updates** on the "`stable`" release channel.
   - The stable release channel means that you are getting full `production ready updates`.
   - Android Studio will check for updates when `launched`.
   - Or you can manually check for updates via the main menu (e.g., Help > Check for Update...on Windows or Linux).
 - There are four channels to choose from:
   - **Stable**, which is appropriate for most developers.
   - **Beta**, which will get updates that are slightly ahead of stable.
   - **Dev**, which is even more ahead than the beta channel.
   - **Canary**, which is updated *very* early.
- To control which channel's worthy of updates you are getting, go to **`Settings`** dialog, and in there go to **`Appearance & Behavior > System Settings > Updates`**.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/Cjg9Pm-YI8MNWLVdpU2DoVfX71RICBa1Zm_khXjYjZpvREFfsRggQOFpolaR9WU5dL2nglh0N_gK)

##  3. Contents of Android Projects
### 3.1 The Top Level
![enter image description here](https://lh3.googleusercontent.com/NdgHqHQ5Gav0KicrtIpL6xICznpXuiuSL8mhg3JN84cTBzgiX3mOv6j0gr1qPm8_msp7vgMP2IJu)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/5VwWn09xMKbeR19OBHR_Km3WqN0Cc4Bm5VD9pDmlcx2vHkXOrFNjGFtNK6uoCa51WqHq6TIwh8O8)
### 3.2 The Modules
- A default Android Studio Project will have an **app/ directory** off of the **project root directory**.
- **Module:** represents something that you are trying to build:
   - An app for an Android device.
   - An app for some other specialty scenario, such as an app to be deployed to a Wear OS smartwatch.
   - A library to be used by multiple other modules.
- Your project can have `one` or `several` modules.
#### 3.2.1 The App Module Contents
![enter image description here](https://lh3.googleusercontent.com/CO9FjNg5pa6gvV1RSb2mmUMxTxS9_grZ_0pYM9Y8l1EAwNTm3nW6ofcL0RcX_d4JK8IZ3c6Nk2_G)\
&nbsp;

    Old

- The `build/ directory` here is similar to the `build/directory` that is under the `HelloWorld/` root directory.
   - It contains the output of building your app.
   - In this case, we will use this `build/` directory, as it contains the actual app itself that we can distribute through the Google Play Store or other app distribution channels.
- The `build.gradle` file, like its counterpart in the `HelloWorld/` root directory, contains Gradle instructions for how to build your app.
- The `app.iml` file, like the `HelloWorld.iml` file in the `HelloWorld/` root directory, is generated by Android Studio from the rest of your files.
- The `.gitignore` file, like its counterpart in the `HelloWorld/` root directory, identifies files and directories that can be skipped when putting this project into a **Git** repository.
***

    New

- The `libs/` directory is there to support some old ways of attaching libraries to your module, for code written by others that you wish to use.
- The `proguard-rules.pro` file is there in support of **ProGuard** and **related tools**.
  - These are used in Android Studio projects for two reasons:
    1. They help to `reduce the size of the apps`, by eliminating stuff from libraries that we are not really using.
    2. They "obfuscate" the code in the apps, to make it slightly more difficult for people to `"reverse engineer"` the apps and figure out how they work.
#### 3.2.2 The Source Sets
![enter image description here](https://lh3.googleusercontent.com/iXxBTJQ6wGuWM-NBcIa2903Q-ph7WaKl8ez8kmESeR8m32BvWqMrGgxSHt5tbWp2TP-uH7FTlGfF)
- They identify **different directories** for **source code**.
- These are the three source sets that will be created by default for an Android project:
   - main/
   - androidTest/
   - test/

#### 3.2.3 main/
![enter image description here](https://lh3.googleusercontent.com/s5j7v05GEAQ-WJEXQ0LOda6prNWpHl6OJgZDhe3uysAgWMeIaJGYmxFEzxwnlMKeeZwmKyUMzGVq)
- Your **java** and **kotlin** code will go in a `java/` directory.
- You will also find:
   - **`Resources`**, in the `res/` directory, which are files that are not source code but contribute to your app, such as your icons and other images.
   - `AndroidManifest.xml`, which is the "table of contents" of what is in your app.
   - Optionally other things (assests/, jni/, aidl/, etc.), though these will not be seen in every Android project.

#### 3.2.4 test/
![enter image description here](https://lh3.googleusercontent.com/-JDPE2j_k1mxlFR0hVak6HUWAW0OaU5sYXiEBfivwDkawixMdVz7LObZx7qFwNVpTeaxAJN8U6LP)
- The androidTest/ source set can have its own `Java/Kotlin source code`, `resources`, and `manifest file`.
  - Typically, it only has Java and Kotlin source code.
- This source set's files *will* not get into your app.
- Instead, they are for testing your app, to make sure that your app does what it is supposed to do.
#### 3.2.5 test/
![enter image description here](https://lh3.googleusercontent.com/f8fIPIFCIWHhguAHZMRBOi2Qmy8R4kPgPu0P6MeHkgr14kO6SdPCLmGpqsYfcxpbA_YWWQqO1DDx)
- As with androidTest/, test/ can contain its own Java and Kotlin code.
- And, as with androidTest/ source set, the test/ code is *not* part of your app, but instead is for testing your app.\
&nbsp;
- The difference between androidTest/ and test/ is in **where** your tests run:
    - **`androidTest tests:`** run inside of and Android device or emulator.
    - **`test tests`** run directly on your development machine, in a Java virtual machine. 
### 3.3 Other Files 
- `.gradle/` contains Gradle executable code.
- `gradle/`.
- `build.gradle`, which is part of the build instructions for your project.
- `gradle.properties` - another Gradle-related file.
- `local.properties` indicates where your Android SDK tools reside.
- `gradlew`.
- `gradlew.bat`.
- `settings.gradle` - another Gradle-related file.\
&nbsp;
- The `.idea/` directory and `.iml files`, along with `build/` directory, are generated from the rest of the files in your project.
   - **`.idea/ directory`** — this, along with the .iml file, represents data needed by IntelliJ IDEA, on which Android Studio is based.
    - **`.iml file`**, where Android Studio holds some additional metadata about your project.
    - **`build/ directory`** contains the (1)`compiled output of your app`, plus (2)`various reports` and (3)`other files` related to the `build process` and `app testing`.\
&nbsp;
- Android Studio works with a variety of version control systems, but it has the tightest integration with **Git**.
   - When you create a project with Android Studio, it will create a **`.gitignore file`** for you, set up to indicate which files do not need to go into **`version control`**.

## 4. Introducing the Activity
 - Analogous to:
   - **Window or dialogue** in desktop application.
   - **Page** in classic web application.
 - Normally, an activity will take up most of the screen, leaving space for things like a 
   1. `Status bar` (the strip across the top with some `“chrome” bits` like):
      - The clock.
      - Signal strength indicators.
      - Battery icon.
      - And so forth.
    2. `Navigation bar` ( the strip across the bottom with **`buttons`** for):
       -  Going back.
       - Going to the home screen.
 - However, bear in mind that on some devices, the user will be able to work with `more than one activity at a time`, such as `split-screen mode` on a phone or tablet or `multi-window mode` on a Chrome OS device.
 - Activities are `short-lived` and can be `shut down` at `any time`, such as when the user presses the `BACK button`.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/1plTbzhHNGNkrGg9_QVg8WJdV0Pvsw2inaE08pYIZxyiPt9pdGB9tqmxqPk3g5-u6EWVWVt4WzxU)

### 4.1 Java
```java
package com.commonsware.jetpack.hello;

import androidx.appcompat.app.AppCompatActivity;
import android.os.Bundle;

public class MainActivity extends AppCompatActivity {

	@Override
	protected void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
		setContentView(R.layout.activity_main);
	}
}
```
### 4.2 Kotlin
```kotlin
package com.commonsware.jetpack.hello

import androidx.appcompat.app.AppCompatActivity
import android.os.Bundle

class MainActivity : AppCompatActivity() {
	override fun onCreate(savedInstanceState: Bundle?) {
		super.onCreate(savedInstanceState)
		setContentView(R.layout.activity_main)
}
}
```

### 4.3 AppCompatActivity
- All activities inherit from **`android.app.Activity`** base class.
- In our case, MainActivity does not inherit directly from that class.
- Instead, it extends **`androidx.appcompat.app.AppCompatActivity`**.
- That, in turn, inherits from **`android.app.Activity`**, so MainActivity has Activity in its **inheritance hierarchy**.

> The theory is that AppCompatActivity makes it easier for you to develop apps that will behave consistently across many versions of Android, compared to inheriting from Activity or some other subclass of Activity.


#### onCreate()
> Our job in **`onCreate()`** is to set up the basic UI that is to be shown by this activity.
- The very first thing that we do in **`onCreate()`** is chain to the inherited implementation of **`onCreate()`**, via a call to **`super.onCreate()`**.
- This is a very typical pattern for onCreate() of an activity, as the activity is `not fully initialized` until after super.onCreate() has been called.

#### setContentView()
- We pass in a fully-looking value to setContentValue(): `R.layout.activity_main`.
- This serves as a `reference` to a `layout resource`, named `activity_main`.

## 5 Other Things in the Project Tree
### 5.1 External Libraries
![enter image description here](https://lh3.googleusercontent.com/v2BJ7_mlPtsfmplWGJa8-hX39CkKdXDMh6PDsRhuxKFUWBQjYzMT0t6bVoUkbXM4lZLfTCDhUkYE)
- This tiny app pulls in a very long list of libraries:
- Most of these libraries come from:
   - Google and are part of the Android SDK.
   - Some are from other developers, such as libraries from JetBrains in support of Kotlin.

### 5.2 Scratches and Consoles
- Among other things, via the `right-mouse context menu`, you can:
   - Create new "scratch files".
   - Useful for notes.
   - Or testing programming language syntax outside the scope of actual project code.

## 6. Exploring your Resources
![enter image description here](https://lh3.googleusercontent.com/PELYOquIsI0wenjuB01_Lp0qiwS_nUJKBi0gGe7hrO5rPGsReFJhzyyVMNz5n7ixdqkxJb0LZ9dz)

 - This holds `“resources”` — `static files` that are packaged along with your application, either in their `original form` or, occasionally, in a `preprocessed form`. 
 - Some of the subdirectories you will find or create under res/ include:
    1. res/drawable/ for images (PNG, JPEG, etc.)
    2. res/layout/ for XML-based UI layout specifications.
    3. res/menu/ for XML-based menu specifications.
    4. res/raw/ for general-purpose files (e.g., an audio clip, a CSV file of account information).
    5. res/values/ for strings, dimensions, and the like.
    6. res/xml/ for other general-purpose XML files you wish to ship.
  - Some of the directory names may have **suffixes**.
    - This indicates that the directory of resources should only be used in **certain circumstances (configurations)**.
- For example:
   - `drawable/` has resources that are good for any configuration, but `drawable-v24` has resources that are only going to be used on **`API level 24`** and **`higher devices`** (i.e., Android 7.0 and higher).
   - `mimap-anydpi-v26/` has resources that are good for **`any screen density`**, but they will only be used on **`API level  26`** and **`higher`** devices.
   - **`mimap-mdpi/`** has resources that are designed around "medium density" screens, where the density is around 160dpi (dpi = dots per inch).
### 6.1 OS Versions and API Levels
- **Forwards compatibility:** an app you write today should work unchanged on future versions of Android, albeit perhaps **`missing some features`** or working in some sort of **`"compatibility mode"`**.
- **Backwards compatibility:** apps that will work both on the latest and on previous versions of Android.\
&nbsp;
 - A new `API level` is defined when an `Android version` ships that contains `changes that affect developers`.
 - When you create an emulator AVD to test your app, you will indicate what API level that emulator should emulate.
 - When you distribute your app, you will indicate the `oldest API level` your app supports, so the app is not installed on older devices.\
&nbsp;
  - Note that `API level 20` was used for the version of `Android 4.4` running on the **first-generation "Android wear"** (now referred to as **"Wear OS"**).
  - Unless you are specifically developing apps for Wear, you will not be worrying much API level 20.
