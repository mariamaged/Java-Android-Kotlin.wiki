# Android - Introducing Android [0]
## What You Need
### A Development Machine
- Windows computer.
- macOS computer.
- Linux computer.
- Tools (e.g., **`AIDE`**) that allow you to write android apps directly on your android device.

> Your development machine could be as powerful as you can manage:
> - A fast CPU (e.g., a quad-core i5/i7 with at least 2.0 GHz clock speed per core).
> - As much RAM as you can manage (8GB minimum).
> - As fast of a hard drive as you can find (an SSD is an excellent choice in general).
> - A screen with enough resolution to use the development tools (1280x800 minimum resolution).
### Programming Language
 - The vast majority of Android applications are written in **Java**.
 - However, there are other options:
    - You can write parts of the app in **C/C++**, for `performance gains`, `porting over existing code bases`.
    - You can write the entire app in **C/C++**, mostly for games using **OpenGL** for **3D animations**.
    - You can write the guts of an app in **HTML/CSS/JavaScript**, using tools to package that material into an Android application that can be distributed through the play store and similar venues.
 - **Google** also supports **Kotlin** as a programming language for Android Apps.

### An Android Test Environment
#### Devices
- Typically, that Android device will be a **`phone`**, though you could test on something else, such as a **`tablet`**, if you wish.
- Android app development puts few requirements on the device itself; for example, you `do not necessarily` need to have a **`usable SIM`** installed in the phone.

#### Emulator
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
   
#### Set Up the AVD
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


#### Running the Project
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


#### Additional Run Options
![enter image description here](https://lh3.googleusercontent.com/VaGONlRUDCGO_Duy11p-dZ76J3CxzxqKDPqtPEHW9tu5DUdwQtElaQ_elBMEx2510e6vigMPG32K)
1. **The back square with a green curved arrow:** will re-run your app on the device or emulator.
2. **The "A" with a green curved arrow, and the four lines with a tiny green curved arrow:** will try to take `changes` that you have made in the `IDE` and simply `"apply"` them to the `running copy` of your app.
   - However, it is somehow risky - the resulting patched app might not be exactly the same as what you would get by just running it normally.

#### Debug

