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