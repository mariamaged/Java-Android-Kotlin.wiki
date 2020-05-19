# Android - Understanding Processes
## 1. When Processes are Created
- Frequently, the trigger for Android to ***fork a process for you*** is that the user tapped on your launcher icon and launched your activity.
- However, your process ***might already exist for other reasons***.
  - In that case, by default, Android will reuse your existing process, and have it display your activity.
- By default, your app will have at most one process.

## 2. What is in Your Process
- When Android needs a process for your app - such as to show the launcher activity - Android forks a **copy** of a process known as a **zygote**.
- As a result of the way your process is forked from the zygote, your process contains:
   - A copy of a virtual machine for running your app, shared among all such processes via `Linux copy-on-write memory sharing`.
   - A copy of the **`Android framework classes`**, like Activity and Button, also shared via copy-on-write memory.
   - A copy of **`shared native libraries`**, such as for **SSL encryption** and **local database access**, also shared via copy-on-write memory.
   - A copy of **`your own classes`**, loaded out of your APK.
   - A copy of classes from **`libraries in your app`**, loaded out of your APK.
   - Any **`native libraries`** (e.g., written in C/C++) that you linked into your app, loaded out of your APK.
   - Any **`objects`** created by you or the framework classes, such as the instance of your Activity subclass.

## 3. BACK, HOME, and Your Process
> Scenario:
> - From the home screen's launcher, the user taps on the icon associated with your app's activity.
> - Then, with your activity in the foreground, the user presses BACK.

> At this point:
> - The user is telling the OS that she is done with your activity.
> - Our activity is destroyed.
> - Control will return to whatever preceded that activity - in this case, the home screen's launcher.

> You might think that this would cause your process to be terminated.
> - After all, that is how most desktop operating systems work.
> - Once the user closes the last window of the application, the process hosting that application is terminated.

- However, that is not how Android works.
- Android will ***keep your process around***, for a while at least.
- The is done for (1) **speed** and (2) **power**: 
   - If the user happens to want to return to your app sooner rather than later, it is more efficient to simply bring up another copy of your activity again in the existing process than it is to go set up a completely new copy of the process.\
&nbsp;
- Now, instead of the use pressing BACK, let's say that the user pressed HOME instead.
- Visually, there is little difference: the home screen re-appears.
- The difference is what happens to your activity.

|Action| Impact  |
|--|--|
| BACK | Your foreground activity is destroyed. It will be called with **`onDestroy()`** among the other **teardown lifecycle methods**. And the activity itself - the instance of your subclass of Activity - will never be used again, and hopefully is garbage-collected. |
| HOME | Your foreground activity is not destroyed. It remain in memory. |

## 4. Termination
- How long your process will stick around depends on a variety of factors, including:
    - What else the device is doing, either in the foreground (user using apps) or in the background (e.g., automated checks for new email).
    - How much memory the device has.
    - What is still running inside your process.

> **NOTE:** Pressing HOME would keep the process around perhaps a but longer than would pressing BACK.
- When the user presses BACK, your one and only activity is destroyed.
- When the user presses HOME, your activity is not destroyed.
- Android will tend to keep processes around longer if they have **`active (i.e., not destroyed) components`** in them.\
&nbsp;
- There is an element of the Android OS called the **"out-of-memory-killer"**.
    - Its job is ensure that there is a reasonable amount of **`free system RAM`** available at all times, so Android can fork new processes for apps when needed.
    - When free system RAM drops below a certain level, the out-of-memory killer will tend to terminate empty processes more readily than it will terminate processes with 1+ running components.
    - However, the out-of-memory killer also takes into account things like:
        - **Process age**, where older processes will be somewhat more likely to be terminated.
        - **Memory usage**, where bigger processes will be somewhat more likely to be terminated.

### 4.1 Foreground 
- A foreground process - the most common of which is a process that has an activity in the foreground - is the least likely of all to be terminated.
- In fact, you can pretty much assume that if Android has to kill off the foreground process, that the phone is very sick and will crash in a matter of seconds.
