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

### Companion Objects
> Another use of the **`object`** keyword is for a **`companion`** of a class.

- A companion is a singleton, associated with a class, whose functions somewhat fill the role that static methods do in Java.
  - In fact, if you set up those functions the right way, they `can be called from Java as statics methods`.

#### Declaring and Using a Companion Object
- A **`companion object`** is simply:
   - An **object**.
   - Nested inside of a **class**.\
 &nbsp;
- Then, other parties can call the companion object's functions as if they were **"static" functions** on the enclosing class.

```kotlin
class Thingy {
	companion object {
		fun something() {
		// Do something
	}
  }
}

Thingy.something()
```

### Um, Why Bother?
- After all, we can have top-level functions in Kotlin:
```kotlin
fun doSomething() {
	// TODO
}
something()
```
- However, companion objects have one key advantage:
  - They have access to **`private functions`** and **`properties`** of their enclosing class.
  - Even though count is private, **`doSomething()`** can still reference it, since **`doSomething()`** is part of the **Thingy** implementation.

```kotlin
class Thingy {
	private val count = 1 

	companion object {
		fun doSomething(thing: Thingy) {
			println(thing.count)
	}
	}
}

Thingy.doSomething(Thingy())
```
- By contrast, a top-level function cannot reference private functions and properties so this fails with compile error:

```kotlin
class Thingy {
	private val count = 1
}

fun doSomething(thing: Thingy) {
	printl (thyingy.count)
}
```

### Naming a Companion Object
> Sometimes, you will see a companion object have a name, though probably not one named after after a companion.
- This has limited impact on your **Kotlin** code - you still call functions on the class as before.
- It does have an impact if you are going to try using the companion object functions from **Java**.

```kotlin
class Thingy {
	private val count = 1

	companion object AmyPond {
		fun doSomething(thing: Thingy) {
			println(thingy.count)
	  } 
   }
}

Thingy.doSomething(Thingy())
```
