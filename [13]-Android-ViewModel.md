# Android - Integrating ViewModel
## 1. Configuration Changes
> The biggest thing that Android does on configuration change is destroy and recreate our activity.
- Android calls **onPause()**, **onStop()**, and **onDestroy()** on our original instance of the activity.
- Android creates a brand new instance of the activity class, using the **same Intent** that was used to create the original instance.
- Android calls **onCreate()**, **onStart()**, and **onResume()** of the new activity instance.
- The new activity appears on the screen.

## 2. What We Want...and What We Do Not Want
> We want to present a user interface that fits well with the current configuration.
> > For example, we want to take advantage of the screen space that is given to us.

> Conversely, we do not want to have a UI that fits poorly in the given space.
> > For example, in landscape mode, our layout might be too tall.
> - Even if we use a **ScrollView** to make it vertically scrollable, so the user can take steps to see the entire layout, that may or may not be user friendly.

## 3. Enter the ViewModel 
> So, a configuration change destroys and recreates our activity, by default.
- As a result, anything that is held onto uniquely by an activity instance-such as our random numbers-gets lost when we switch to the new activity instance, by default.
- What would be nice is if we could separate our activity data into groups:
    1. Part of our data, such as references to widgets, can be discarded on a configuration change, as we will need to get fresh data in the new activity.
    2. Part of our data, such as our random numbers, could be passed from the old activity instance to the new activity instance, so we can present that data again to the user.


## 4. Applying ViewModel
### 4.1 The Dependencies
- You will need to add a dependency on **androidx.lifecycle:lifecycle-extensions** to your project, in order to be able to create ViewModel instances in your activities.
- Kotlin developers will also want to add **androidx.lifecycle:lifecycle-viewmodel-ktx** as a dependency.
