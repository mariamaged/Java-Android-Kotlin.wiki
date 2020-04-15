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

![enter image description here](https://lh3.googleusercontent.com/VNlUNNteWF5fLqNAcqksUfwrH12-GiJFiHwfj-cMW8LbuTi30-bdMt72G-BT5Erh41Ewduq4a3O0)
