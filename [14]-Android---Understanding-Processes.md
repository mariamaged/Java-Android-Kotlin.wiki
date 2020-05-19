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
| HOME | Your foreground activity is not destroyed. It remains in memory. |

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

## 5. Tasks and Your App
- **Overview screen:**\
&nbsp;
##### *Android 9.0*
![enter image description here](https://lh3.googleusercontent.com/ayeMlDCx8-OQt9E_PU6UnOwlpcO7t9dYxW0c9wrG5VooKKrmC4_yVB4teGo138rDYSxtHik_PJLN)

##### *Android 5.0*
![enter image description here](https://lh3.googleusercontent.com/aKCMixZD0INjaj7VBCZ8Q1EhhNoOsbIarJskDhr8igG8COKo2q_-Ra5YKvZELKImPoIPLUd0BS_F)

### 5.1 What is a Task?
> Tasks are a bit like tabs in a Web browser.

- In a tabbed web browser, each tab operates fairly independently from other tabs.
- In particular, each tab has its own **"back stack"**: pressing the BACK button affects your current tab, not other tabs that happen to be open.\
&nbsp;
- A **task** in Android represents a **`stack of activities`**.
   - One activity can open other activities, in the same app or even in different apps.
   - By default, these activities will all belong to the same task.
   - Each time the user presses the BACK button, it destroys the current foreground activity and returns control to whatever activity preceded it.
   - If the user presses BACK from the first ("root") activity of the task, the task itself is destroyed and the user returns to the home screen.

### 5.2 Importance of Tasks
- The point of tasks is to allow users to rapidly move between apps that have been used recently.
- In principle, this the same as desktop operating system allowing the user to move between opened apps.\
&nbsp;
- Once an app's process is terminated, everything it held onto in memory is now gone.
  - It has to reload data from **disk** or from the **network**.
  - However, it loses "all" context by default: the app doesn't necessarily remember where the user has been in the app.
  - Instead, by default, if the user goes back to the app, the app will start from the scratch.
- To help deal with this, Android keeps track of some amount of state associated with your app. If:
   - The user navigates away from your app.
   - Android terminates your app's process.
   - The user attempts to return your app within 30 minutes of having left it.
- `Then, Android will try to restore your app and its task` to the `state it had been in when the user left it`.

## 6. Instance State
- A **Bundle** is a **key-value** store, using:
   - String for keys.
   - A limited set of data types for the values.
- Mostly, a Bundle is designed to hold simple bits of data: Boolean, Int, Long, String.

> **Note:** Normally, when an activity is created, the Bundle parameter to onCreate() is null.
> > That is why in Kotlin, it is typed as Bundle? instead of Bundle.

- If that Bundle is not null, it represents ***some state*** from some ***previous instance*** of our activity, where that previous instance either:
    - Had been destroyed as part of a configuration change.
    - Had been nuked from orbit as part of Android terminating the app's process, but the user happened to try returning to that app within 30 minutes having left it.\
&nbsp;
- Nowadays, for the configuration-change scenario, we usually use a **ViewModel** or something like that.
- However, a ViewModel also gets nuked from orbit when the process is terminated, so that does not help us for the "return in 30 minutes" scenario.

### 6.1 When Do We Fill In the Instance State Bundle?
- Your Activity can optionally override an **onSaveInstanceState()** function.
- This will be passed a **Bundle**, and you can fill data into that bundle.\
&nbsp;
- Typically, you `chain to the superclass`, as Activity will put things into the Bundle related to your current on-screen widgets, such as:
    - The `text` that the user has typed into an **EditText**.
    - The `checked states` of **CompoundButton** widgets like **`Switch`** or **`Checkbox`**.
    - The `position` of a **`SeekBar`**.

### 6.2 When Do We Get the Instance State Bundle?
- **onCreate()**.
- **onRestoreInstanceState()**.
    - It is only called if there is an instance state to restore, so its Bundle will never be null.
> You job is to look for this Bundle and apply any data from it that you put into the Bundle in **`onSaveInstanceState()`**.

### 6.3 What are the Limits on the Bundle?
- Bundle does not support `arbitrary data types`.
  - For your won custom classes, you can address this limitation via **`Parcelable`**.
- There is also a `size limitation`.
   - The details are rather complicated, but the general rule of thumb is "keep your Bundle *well* under 1MB".

> **<i>Note:</i>** The instance state Bundle is not designed to be a replacement for a local database or a server.
> > Use it for in-flight data that you cannot easily load again and that should fit the data type and size limitations.
> - Use your ViewModel for data that you have loaded from disk or the network that you would prefer not to load again after a configuration change.
>    - And live with the fact that you *will* need to load that data again after your process has been terminated.
