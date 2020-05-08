# Android - Debugging Your App
> Sometimes, your app will crash when testing it.

![enter image description here](https://lh3.googleusercontent.com/F_gAoDo8cVzIuuhEQrq2GxtjThL_TudAsiW5P6wkny1YWsvnHVvsm7jbFe3AnXNdf3bDfa8-PLKJ)
![enter image description here](https://lh3.googleusercontent.com/8T2kEcvjk1hHIj_hwp2d9Dcq7U7ClDdAdSfx5BznxcXIybq4yMjBP9dDotPjbtepx-7W0-e9kE8c)
## 1. Setting Breakpoints
1. ![enter image description here](https://lh3.googleusercontent.com/aZqzOaZMPf-lS-UYSxB6S2gzQ2NyD7JZAyYwluzg-IhkRkvcBdhtOYLiAu-OACAX3RCVve7sNMJI)
2. ![enter image description here](https://lh3.googleusercontent.com/DtwNfbC5fJk8jBRi7580gM7HajG7QLYlZ-IoFI8kgmvw-c4sX-5nFDbKwxD-2W2-1X4fuvb5aVSJ)
3. For lines containing lamda expressions, you will get a drop-down menu of options for what the breakpoint should effect:
   - Set the breakpoint for the initial code on the line ("Line").
   - Set the breakpoint to trigger when the lamda expression is executed ("{ updateButton() }").
   - Both("All").

## 2. Launching the Debugger
- This behaves a lot like when you normally run the app.
   - However, the app will run more slowly, and when the breakpoint is reached, your IDE window will open a Debug tool that shows you what is going on.\
 &nbsp;
 
![enter image description here](https://lh3.googleusercontent.com/g30DZQdnNqQok9uKZIRyLxzuVo7t8GrJZQu5asdt62BHqdTRl3N18VB0fJUn3qJi4Y_W2gTi3FMN)

### 3. Examining Objects
- The middle of the Debug tool shows a "Variables" list.
   - This will contain **local variables, field/properties** of the current object, and other values that your code might be referencing.
- **`Simple types`**, like the **Long startTimeMs**, just show their value.
- **`More complex types`**, like **AppCompatButton** will show their type and can be explored in turn using the gray triangle to expand the object tree.\
 &nbsp;

![enter image description here](https://lh3.googleusercontent.com/aa8SmhuXzzGQ7hlMJCal85txeIGjm0hjpMRWMuNGEhkrKdDGEU1tQ3GWruU-VwM7n4qmWhMollG7)

## 4. Stepping Through the Code

#### *On the Top*
![enter image description here](https://lh3.googleusercontent.com/voAnz9tz_StC0pmrMe8khcLiAt508qgB_B_cFun_O7pSqsgBegSoVVzcG5tovUiDB2KnuvHAxJbf)
- From left to right, these are:
   - Execute this statement and move into the next one.
   - Step into the function being called in this statement, if it is not an Android SDK function.
   - Step into the function being called in this statement, even if it is an Android SDK function.
   - Execute far enough to exit the function that we are in and then stop.

#### *On the Left*
![enter image description here](https://lh3.googleusercontent.com/vbhA1pmun23qUr5gGauJFF7T3Pk98dIXDHENlskees7xlRDAI8KYuJVw-xkehpXBo3_3cKjuSww3)
- Of particular note:
   - The top-most button (green triangle) will start executing code until the next `breakpoint` or `crash`.
   - The red square terminates your process.
   - The fourth button (two-overlapping red dots) brings up a dialog box showing all of your breakpoints.

## 5. Where Did it Go Wrong?
#### *Kotlin*
![enter image description here](https://lh3.googleusercontent.com/nVhz3UjxuT7EbII5nCXZfGM5dLBqAJzcra7JbmPAuwcFPjXLm6RDxs5EPx1uvRE2rQ_EpocFv5Ww)

#### *Java*
![enter image description here](https://lh3.googleusercontent.com/Cv1TU1MmRXbYfiivMWhqGskfQpdF1FESugCvpn6Az3LgWdGiMhGY9h5aFXKA8YVoH5y7Xv-E8RlE)
- This code compiles, because setText() on a Button has a variant that accepts an Int as a parameter.
   - `We are passing an Int that represents the number of seconds.`\
 &nbsp;

![enter image description here](https://lh3.googleusercontent.com/pK-3twQ3qRhbTcZk1F7tCBLx2eHrYeIZsjiiP7Jgf3Mvkr-2rI9pMbxe9QO5AaSAEjLrFOZNGs2S)
- As it turns out, setText(Int) does not show that **Int** value as **text** in the **Button**.
   - Instead, Android is expecting that to be a **`reference`** to a **`string resource`**, such as **R.string.elapsed**.
> Those R values are all Integers, and so many functions in the Android SDK that accept an Int are expecting a resource ID, not some arbitrary value as we are providing.
> > In particular, if you get crash with an **android.content.res.Resouces$NotFoundException**, there is a good chance you are passing in a value to a function that is not a valid resource ID.

#### Solution
- Convert the numeric value to a String.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/qQ5a7vd90EFhwojd5kNhJbXN8asEWOCIWUYX98Q-XTmb6ByC2xr7vBt2MetBzKx26rGi-_zu0BEE)