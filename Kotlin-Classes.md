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
 - Many of your Kotlin classes will not need any custom constructors...but a few will need one, an on occasion they might need more than one.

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
```kotlin
class Foo {

	fun something() {
		count += 1
		println("something() 
}
}
```