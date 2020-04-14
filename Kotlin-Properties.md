# Kotlin - Properties
```kotlin
class Foo {
	var count = 0

	fun something() {
		count += 1
		println("something() was called $count times")
	}
}

val foo = Foo()

foo.something()
foo.something()
foo.something()
```
- You can have **var** and **val** `labelled properties` in your classes, just like you can outside of classes.
- Properties in classes are accessible by instances of those classes, just **`something()`** function in **`Foo`** class has access to the **`count`** property.

### Initialization
> Properties need to be initialized at some point.

#### When Declared
- Much of the time, you will initialize the properties when you declare with them.
- Primarily, such initialization will refer to:
   - Literals.
   - Constructor parameters.
   - Properties declared outside of classes.
   - And perhaps constants.
   - Other properties that themselves are initialized.\
 &nbsp;
 
Here, we initialize **`count`** based on **`sillyCount`** constructor parameter:

```kotlin
class Foo(val sillyCount: String) {
	var count = sillyCount.toInt()

	fun something() {
		count += 1
		println("something() was called $count times")
	}
}

val foo = Foo()

foo.something()
foo.something()
foo.something()
```

### In an Init Block
- You can also initialize properties in an **init** block.
- Here, we initialize count with 0, then replace it immediately with a value derived from **`sillyCount`**.
- As it turns out, the initialization is not required.

```kotlin
class Foo(val sillyCount: String) {
	var count = 0

	init {
		count = sillyCount.toInt()
	}
	fun something() {
		count += 1
		println("something() was called $count times")
	}
}

val foo = Foo()
foo.something()
foo.something()
foo.something()
```
- This is just as valid and gives the same result.
```kotlin
class Foo(val sillyCount: String) {
	var count: Int;

	init {
		count = sillyCount.toInt()
	}

	fun something() {
		count += 1
		println("something() was called $count times")
	}
}

val foo = Foo("7")

foo.something()
foo.something()
foo.something()
```

### Sometimes Later
> It may be that you do not know how to initialize the property now, but you will initialize it later.
- For example, in `Android app development`, there will be properties that you cannot initialize until some particular point in an object's lifecycle, such as in **`onCreate()`** of an **Activity** or **Fragment**.\
&nbsp;
- The most common way of handling this is via **lateinit**.
- **lateinit:** is a promise that you will not attempt to reference a property until you initialize it "late" (i.e., sometime after the object is initialized).\
&nbsp;
 - Here, we have both a **count** and a **label**, where we use both in the printed output.
 - For some reason, we do not have the value for label at the time we create an instance of Foo.
 - So, we define **late** as **lateinit**, so we can `skip the initialization`.\
&nbsp;
 - The implied requirement is that **`defineTag()`** must be called `before` **`something()`**.
 - We need to initialize **label** before we can refer to it safely.
- Failing to do this - such as by commenting out the foo.defineTag("Foo") line in the sample - results in a crash.\
&nbsp;
- **NOTE:** lateinit cannot be used for `types based on primitives`, so you cannot have a lateinit Int, Boolean, etc.

```kotlin
class Foo {
	var count = 0

	lateinit var label: String

	fun defineTag(tag: String) {
		label = tag
	}

	fun something() {
		count += 1
		println("$label: something() was called $count times")
	}
}

val foo = Foo()

foo.defineTag("Foo")
foo.something()
foo.something()
foo.something()
```

![enter image description here](https://lh3.googleusercontent.com/x4h0t41QLNH_XvE4PmBBEfP-1uVfL3IOvL8rTN2tPPVGdqTWuOY9SryYJJAhxclm1rSVDBYa4ybO)

