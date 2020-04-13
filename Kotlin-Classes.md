# Kotlin - Basic Classes
### Basic Classes
> Classes in Kotlin are very similar to Java and Ruby counterparts:
> - They primarily contain:
>     - Properties.
>     - Functions that operate on those properties.

- A class does not have to contain any of that.
- This is a valid Kotlin class definition.
```kotlin
class Foo {

}
```
- So is this.
```kotlin
class Foo
```
- Having a class with no body seems odd.
- However, in Kotlin, you will occasionally see that sort of thing, particularly with **`data classes`** and **`sealed classes`**.


## Creating Instances of Classes
- **Java** and **Ruby** both use **`new`** to create instances of classes, whether as a keyword:
##### Java
```java
Foo foo = new Foo();
```
##### Ruby
```
foo = Foo.new
```
- **JavaScript** has a few flavors of creating objects, including one using the **`new`** keyword, much as you would with Java.
- In **Kotlin**, though, you treat the class name as a function name, and just call it:

```kotlin
class Foo

val foo = Foo()
```

### Packages
- Kotlin makes use of packages the same way that Java does:  
    - As a namespace for classes.
- And, as with Java, `by default a class is not in a package`.
   - Most Kotlin files are in an actual project - as opposed to little REPL experiments - will be in a package.
- What differs, compared to Java, is just the lack of the semicolon that the equivalent Java **`package`** statement would require.

### Common Contents
#### Functions
- Declaring an ordinary function is a matter of having the **fun** be inside the body of a class:
```kotlin
class Foo {
	fun something() {
		println("Hello, world!")
}
}
```
- Calling an object's function works pretty much like Java, by using a **dot (.) notation**.
```kotlin
class Foo {
	fun something() {
		println("Hello, world!")
}
}

val foo = Foo()
foo.something()
```

#### Properties
- Just as classes can have functions, they can have properties:

```kotlin
class Foo {
	var count = 0;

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
- Here, we have a **`count`** property, initially set to 0, that we increment on each call to ***`something().`***
- That **`count`** is then used in the printed output, courtesy of a bit of string interpolation.
```kotlin
something() was called 1 times
something() was called 2 times
something() was called 3 times
```

### this
- As with Java, Kotlin uses as a **`pseudo property`** to refer to the instance of the object in whose function you happen to be running.
- You can use that as a prefix for:
   - Property references.
   - Or function calls.
   - Such as **`this.count`**.

```kotlin
class Foo {
	var count = 0

	fun something() {
	this.count += 1
	println("something() was called $count times") 
}
}

val foo = Foo()

foo.something() 
foo.something()
foo.something()
```

- Or you could use it on its own to refer to the current instance, such as for supplying that object as a parameter to a function:

```kotlin
class Foo {
	var count = 0

	fun printMe() {
		println(this)
}
}

val foo = Foo()
foo.printMe()
```

## Constructors
 -  As with **Java** and **Ruby**, a Kotlin class does not necessarily need an explicitly-declared constructor.
 - By default, you get a zero-parameter constructor, as Foo did in the preceding example.
 - Many of your Kotlin classes will not need any custom constructors...but a few will need one, and on occasion they might need more than one.

#### What You Normally See
- In **Java** and **Ruby**, declaring constructors is a matter of having a specific method (or thing that looks like a method) declared on a the class.
- In **Java**, that `pseudo-method` has the `name of the class`.

##### Java
```java
class Foo {
	final private int count;

	Foo(int count) {
		this.count = count;
}
}
```

##### Ruby
- We use the **`initialize`** method.

```ruby
class Foo
	def initialize(count)
		@count = count
	end
end	
```
##### JavaScript
- Similarly, JavaScript uses a function named after the class, at least in some approaches of implementing objects in JavaScript.

##### Kotlin
- The way you will normally see Kotlin classes have a constructor is by making the actual **`class name`** itself take the **`constructor parameters`**.
- Here, we have one constructor parameter, **count**.
- The **var** keyword in front of it means that we can use it like a **var property**, in this case changing the value via the increment (**+=**) operator.
```kotlin
class Foo(var count: Int) {

	fun something() {
		count += 1
		println("something() was called $count times")
}
}

val foo = Foo(0)

foo.something()
foo.something()
foo.something()
```

```kotlin
something was called 1 times
something was called 2 times
something was called 3 times
```

### The Formal Approach
- The constructor syntax shown above is really a shorthand for using the **constructor** keyword.
- For most classes, with zero or one constructors, `you will not see` the **constructor** keyword used.
- It becomes more important when you have **`multiple constructors`**, including **`private constructors`**.
```kotlin
class Foo constructor(var count: Int) {
	fun something() {
		count += 1
		println("something() was called $count times")
}
}

val foo = Foo(0)
foo.something()
foo.something()
foo.something()
```

### Init Blocks
> Compared with Java and Ruby constructors, though, our Kotlin constructors are missing something: a body.

> All we are doing is declaring a list of parameters that can be supplied to the instance of the class.

- Kotlin instead uses an **init block**.
- Syntax-wise, an **init block** resembles a Java **`static block`**: a set of braces-wrapped statements preceded by a keyword.\
&nbsp;
- In `Java`, the **`static block`** is executed once for the class and is used to initialize complex static fields.
- In `Kotlin`, an **init block** is executed once for each *instance* and serves as a baseline constructor body.\
&nbsp;
- Here, inexplicably, we are passing in a String representation of an initial value to use for the count, rather than passing in the **`var count`** as we did before.
- The **init block** is used to initialize count from sillyCount as part of setting up our instance of instance of Foo.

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

val foo = Foo("7")

foo.something()
foo.something()
foo.something()
```

### Parameters Sans var Or val
> Sometimes, you will see constructor parameters that do not have the **`var`** or **`val`** keyword.

- They just have the parameter name and type.
- They are still constructor parameters, but they are more limited in scope.
  - You cannot refer to them from the functions of your class.
  - You can refer to them from **init blocks**, though.

```kotlin
class Foo(sillyCount: String) {
	var count = 0

	init {
		count = sillyCount.toInt()
	}

	fun something() {
		count += 1
		println("something was called $count times")
	}
}

val foo = Foo("7")
foo.something()
foo.something()
foo.something()
```

### Having Multiple Constructors
> Some Kotlin classes have no constructor, using only the default zero-parameters constructor.

> Some Kotlin have one constructor.

> And a handful of classes will have more than one constructor.

- The **`primary constructor`** appears in the `class declaration` itself, as we have seen.
- Other constructors, if they exist, are called **`"secondary constructors"`**, and they somewhat resemble `ordinary functions`.

```kotlin
class Foo(var count: Int) {
	constructor(sillyCount: String): this(sillyCount.toInt()) {
		// could have code here if needed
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
- A **`primary constructor`** has `no function body` - any such code goes to **init block**.
- **`Secondary constructors`**, though, `can have bodies`, the way that functions do, but only if needed.\
&nbsp;
- **`Secondary constructors`** MUST arrange to call the primary constructor.
- This is handled by having a **this() call** after the constructor parameter list, separated from the list via a colon.
   - The **this() call** needs to match the parameter list of the primary constructor.
   - In the example shown above, the secondary constructor needs to provide an **`Int`** to the primary constructor.

### Default Parameter Values
> Having multiple constructors is comparatively common in a language like **Java**, as through **Java 8**, there was no support for `default parameter values`.

- Hence, if you wanted to allow for both simple and complex object instantiation:
   - You needed to declare all of the necessary constructors.
   - Perhaps chaining from one other.
- For example,
   - Android Developers who have created `custom` **`View`** classes might be familiar with the `four` **`View`** constructors.
   - Here, each of the constructors simply adds on another possible parameter to be supplied.
   - And the constructors chain to other constructors to `eliminate duplication of initialization logic`.

```java
public View(Context context) {
	// A ton of code.
}

public View(Context context, @Nullable AttributeSet attrs) {
	this(context, attrs, 0);
}

public View(Context context, @Nullable AttributeSet attrs, int defStyleAttr) {
	this(context, attrs, defStyleAttr, 0)
}

public View(Context context, @Nullable AttributeSet attra, int defStyleAttr, int defStyleRes) {
	this(context);

	// Another ton of code.
}
```

- Kotlin, like Ruby, dispenses with this, by allowing you to define **`default values`** for your constructor parameters...just as you can on ordinary functions.

```kotlin
class View (
	context: Context,
	attrs: AttributeSet? = null,
	defStyleAttr: Int = 0,
	defStyleRes: Int = 0
) {

init {
	// Tons of code.
}
}
```
- Here, the latter three parameters all have default values defined, giving us the ability to call the constructor:
   - With one parameter.
   - All four parameters.
   - Combinations in between.\
&nbsp;
- The above code snippet contains newlines in between the parameters .
- This is merely a matter of `code formatting`.
- Typical Kotlin will split long parameter lists up this way, `with one parameter per line`.

