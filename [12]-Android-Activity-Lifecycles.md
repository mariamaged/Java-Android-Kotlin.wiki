# Android - Activity Lifecycles
> 1. The user taps a launcher icon to start our activity.
> 2. Then, the user rotates the screen, causing a configuration change.
> 3. Later, the user presses BACK to return to the launcher.

> While those things were going on, Android was calling lifecycle methods on our activity, to let us know what is going on.
- An activity, generally speaking, is in one of four states at any point in time:
   - **Active**: the activity was *`started by the user`*, is *`running`*, and is *`in the foreground`*. This is what you are used to thinking of in terms of your activity's operation.
   - **Paused**: the activity was *`started by the user`*, *`is running`*, and *`is visible`*, but another activity is *`overlaying part of the screen`*. During this time, the user can see parts of your activity but may not be able to interact with it.
   - **Stopped**: the activity was *`started by the user`*, *`is running`*, but *`is completely hidden`* by other activities that have been launched or switched to.
   - **Destroyed**: the activity was destroyed, perhaps due to the user pressing the BACK button.