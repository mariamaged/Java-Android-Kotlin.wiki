# Android - Inspecting the Compiled App
## 1. APK
> An APK is the Android executable format.

> An APK is a ZIP archive.
- The APK will contain:
   - Your compiled code.
   - Your resources, usually in their own "compiled" format.
   - Your manifest, also in a "compiled" format.
   - Other miscellaneous files.

### 1.1 App Bundles
> The APK not only is what an Android device runs, but usually it is what Android app developers publish.
- App bundles are designed for large, complex apps, where only part of what goes in an APK will be relevant for any given device.
> For example, a major brand APK may have strings translated to many languages, but the user typically uses only one or two languages.
> - Having translations in other languages just takes up **disk space** and adds no value to the individual user.
### 1.2 Where APKs Go
- The APK will wind up inside of the module's **build/** directory --> `build/outputs/debug/app-debug.apk`.
   - By default, the filename will be based on your Gradle module name, so an app/ module winds up with an APK with app in the name.
   - And, by default, you are creating a **debug build** - the sort of build that you as a developer will use - and so the APK winds up in a debug/ directory and has debug in its name.
- **build/** contains all sorts of outputs of the build process, the APK being chief among them.
\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/hiKHC3HV90bRDE_OkxJYSQjmq1KNwtYKtZmPRNA3XjmAcPTjMgTuaZYTGpJxCyTn71RmRHnbXALX)

### 1.3 Building the APK 
- You can manually build the APK at any time through the **Build menu** in Android Studio.
> For example, you might want to do that before trying to <u> analyze the APK</u>.
- Choose `Build > Build Bundle(s) / APK(s) > Build APK(s)` from the Android Studio main menu.
- After a few moments, a "toast-style popup window should appear announcing the results:\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/inj2n0Dsg3-9z15RICDydtkbZ27jhBFHPN68rUK72kqmiX-kZbnGBwnxn-OQjORBvqRyBL3tQXG3)

- Android Studio offers an APK analyzer tool.
  - Mostly, it exists to help developers see exactly what is in the APK, blended from all of the possible sources (your code, library code, etc.).
  - For developers looking to reduce the size of an APK, the APK analyzer is great for seeing where the space goes.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/P5RclUw2vnBBs93LtClPOjpeaFW9tJtkGcG_2m86kl5UEkwcWYtG9v7DEaAAPS5rd77xAPocG6zB)

- The starter's project's APK is a 2.3 MB file. This may seem rather large for an app that does not really do much. That is because:
   1. Google's starter projects include a lot of <u><b>libraries</b></u>.
   2. A normal debug build does not eliminate unused stuff from those libraries.
- The table shows the breakdown of where the space goes:
   - The **.dex files** -and, where relevant, the **kotlin/** directory - represent your compiled code, both what you wrote, what was code-generated for you by Android Studio, and what you get from libraries.
   - The **res/** directory and the **resources.arsc** file represent your resources.
   - The **AndroidManifest.xml** file is your manifest.

