# Kotlin Coroutines - Introduction
> Kotlin is an ever-evolving language, with a steady stream of new releases.

- 2018 saw the release of **Kotlin 1.3**, and perhaps the pre-eminent feature in that release was the **coroutine system**.
- Google already is supporting coroutines in some of the **`Android Jetpack Kotlin extension libraries`** and will expand upon those in the upcoming years.

## The Problems
### Doing Work Asynchronously
> We often need to work `asynchronously`, and frequently that implies the use of threads.

> For example:
> - For the performance of a Web browser to be reasonable, we need to:
>   - Download assets (images, JavaScript files, etc.)
>   - In parallel across multiple threads.
>- The bottleneck tends to be the **`network`**, so we:
>   - Parallelize a bunch of requests.
>   - Queue up the remainder.
>   -  And get whatever other work done that we can while we wait for the network to give us our data. 


### Getting Results on a "Magic Thread"
- In many environments, one or more threads are special with respect to our background work:
   - In **`Android`**, **`JavaFx`**, and other **`GUI environments`**, `updates to the UI` are `single-threaded`, with a `specific thread` being responsible for those updates.
      - Typically, we *have* to do `substantial work` on `background threads`, so we do not tie up the UI thread and prevent it from updating the UI.
      - So, while the long-running work might need to be done on a background thread, the UI effects of that work need to be done on the UI thread.
   - In **`Web app development`**, traditional HTTP verbs (e.g., GET, PUT, POST) are **`synchronous requests`**.
      - The Web app `forks a thread` to respond to a request, and it is up to the code executing on that thread to `construct` and `return` the `response`.
      - Even if that thread `delegates work` to `some other thread` (e.g., a processing thread pool).
      - Or `process` (e.g., a microservice).
      - The Web request thread needs to **`block`** waiting for the **`results`** (or for some sort of **`timeout`**), so that thread can built the **`appropriate response`**.

### Callbacks
- Callbacks are simply **`objects`** representing `chunks of code` to be `invoked` when a `certain condition works`.
- In the case of **asynchronous operations**, the "certain condition" often is:
   - When the operation completes successfully.
   - When the operation completes with an error.
- In some languages, callbacks could be implemented as **`anonymous functions`** or **`lamda expressions`**, while in other languages they might need to be **`implementations of certain interfaces`**.

> Callback hell occurs when you have a lot of nested callbacks, such as this Java snippets:

- Here, **`doSomething()`**, **`doTheNextThing()`**, and **`doSomethingElse()`** might all arrange to do work on `background threads`, calling `methods` on the `callbacks` when that work completes.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/SbpJA5xgkc0nW-HxFMA0wVlR1voW447SnxDfYRwBf7YbwLF1kS52AdbSXLkbqKxIHXNJXaEZb0-F)\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/VNlUNNteWF5fLqNAcqksUfwrH12-GiJFiHwfj-cMW8LbuTi30-bdMt72G-BT5Erh41Ewduq4a3O0)


### What Would be Slick
> The ugliness comes from the challenges in following the execution flow through layers upon layers of callbacks.
- **Ideally**, the *syntax* for our code would *not* be *inextricably tied* to the *threading model* of our code.\
&nbsp;
 - If **`doSomething()`**, **`doTheNextThing()`**, and **`doSomethingELse()`** could all do their work on the current thread, we could have something more like this:

#### Java
```java
doSomething();

try {
	String result = doSomethingElse(doTheNextThing());

	// TODO
}
catch(Throwable t) {
	// TODO
}
```
#### Kotlin
```kotlin
doSomething()

try {
	val result = doSomethingElse(doTheNextThing())

	// TODO
}
catch(t: Throwable) {
	// TODO
}
```
- What we want is to be able to do something like this, while still allowing those functions to do their work on other threads.

### Actual Coroutine Syntax
> As it turns out, coroutines does just that.
- If **`doSomething()`**, **`doTheNextThing()`**, and **`doTheNextThing()`** all employ coroutines, our code invoking those functions could look something like this:

```kotlin
someCoroutineScope.launch {
	doSomething()

	try {
		val result = doSomethingElse(doTheNextThing())
	 
		// TODO
	}
	catch(t: Throwable) {
		// TODO
	}
}
```

### Key Pieces of Coroutines
> Let's look at the following use of coroutines:

```kotlin
import kotlinx.coroutines.*

fun main() {
	GlobalScope.launch(Dispatchers.Main) {
		println("This is executed bnefore the delay")
		stallFoTime()
		println("This is executed after the delay")
	}
	println("This is executed immediately")
}

suspend fun stallFortime() {
	WithContext(Dispatchers.Default) {
		delay(2000L)
	}
}
```
- If you run this, you will see:
   - "This is executed immediately".
   - "This is executed before the delay".
   - "This is executed after the delay." *after a two-second delay*.

### The Dependencies
> While one element of coroutines (the **suspend** keyword) ios part of the language, the rest comes from libraries.

- You will need to add these libraries to your project in order to be able to use coroutines.
- Exactly *how* you add these libraries will depend a lot on your project type and the build system that you are using:
    - This book will focus on projects built using **`Gradle`**.
       - Such as Android projects in Android Studio.
       - Kotlin/ Multiplatform projects in Intellij IDEA.
- This book focuses mostly on version `1.2.2` and `1.3- RC` of these dependencies.

#### Kotlin/JVM and Android
- For an **`Android project`**, you would want to add a dependency on **org.jetbrains.kotlinx:kotlinx-coroutines-android**.
- This has `transitive dependencies`:
    -  To pull in the core coroutine code.
    - Plus it has Android-specific elements.\
 &nbsp;
 - If you are using **Kotlin/JVM** for ordinary Java code, though, the Android code, though, the Android code is of no use to you.
 - Instead, add a depedency on **org.jetbrains.kotlinx:kotlinx-coroutines-core**.
