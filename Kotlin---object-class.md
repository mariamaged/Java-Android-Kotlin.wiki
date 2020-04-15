# Kotlin - object Keyword
> Most likely, there have been developers over the years who have wondered why object-oriented programming languages do no have any sort of **`object`** keyword.

### Singletons
- One way to declare singletons in Kotlin is to use a **`top-level`** **val** declaration:
```kotlin
class Transmogrifier {
	fun transmogrify() {
		// TODO
	}
}

val QUASI_SINGLETON = Transmogifier()
```
- In truth, though, we can have as many instances of **Transmogrifier** as we want.
- **QUASI_SINGLETON** is merely a global instance of **Transmogrifier**.
- We `cannot prevent` others from making their own Transmogrifier instances, as then we could not create the quasi-singleton.\
&nbsp;
 - For example, we cannot make the **`constructor`** be **`private`**, like this:
```kotlin
class Transmogrifier private constructor() {
	fun transmogrify() {
	}
}

val QUASI_SIGNLETON = Transmogrifier()
QUASI_SINGLETON.transmogrify()
```
- This results in a **compiler error**.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/5cGtv3FdlDYwNybYpQteyG7UMiAkKTW6C0PlfnfJw_nSxcjWJPlT55HLfoW9AKuhOYnEEUoQngUF)

- To create a true singleton, all we need to do is:
   - Replace the class with object.
   - Call functions on that object based on its name, rather than creating some instance ourselves.

```kotlin
object Transmogrifier {
	fun transmogrify() {
		// TODO
	}
}

Transmogrifier.transmogrify()
```
- An object declared this way:
   - Can have properties.
   - Can have functions.
   - Cannot have a constructor, which makes sense, since there will only be one instance.
   - However, if it extends classes, it **`can and must`** call the superclass constructors.

```kotlin
class Base {
	// TODO stuff here
}

object Transmogrifier: Base() {
	fun transmogrify() {
            // TODO
	}
}
Transmogrifier.tranmogrify()
``` 
- As with singletons in any programming language, though, the ones that we declare via **`object`** will live for the life of our process.
   - So be careful that you are not creating a memory leak by having an **`object`** holding onto more and more stuff over time.