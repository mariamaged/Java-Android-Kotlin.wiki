# Kotlin - Visibility and Scope
1. **Visibility:** What is allowed to see these classes, functions, and properties?
2. **Scope:** Where so these classes, functions, and properties actually exist?

## Visibility
> Many programming languages have **`visibility options`**, to control `what objects` can `reference functions and properties` from `other objects`.
- In both **Java** and **Ruby**, for example, you can have:
   - public.
   - private.
   - protected.
   methods
- Kotlin has those too, though Kotlin adheres a bit closer to Java's definition of those terms than Ruby's.
- Kotlin also has an **internal** visibility option that is a little strange.

#### Default = public
- In some languages, everything is public by default.
- Any object can reference public things.
  - In **Java**, though, everything is **`"package-private"`** by **`default`**: meaning that it is public to things in the same Java package, but private to things in other packages.
- **Kotlin** takes the **`public`** by **`default`** route.
- You will not see a **`public`** keyword used in typical Kotlin.
- This is why code like this works.
- Both `Foo` and `something` are public, and so code that lives outside of Foo can:
    - Reference Foo (for creating instances).
    - something() (for calling that function on instances of Foo).

```kotlin
class Foo {
	fun something() {
		println("Hello, world")
	}
}

val foo = Foo()
foo.something()
foo.something()
foo.something()
```

### Private
- **`private`** by contrast, limits access to instances of its class, and nothing else.
```kotlin
class Foo {
	private fun something() {
		println("Hello, world!")
	}
}

val foo = Foo()
foo.somrthing()
```
- This is the same as the previous snippet, except that **`something()`** is marked as private.
- The `will not compile`, as something() is not visible to code outside of Foo:\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/2ariVpDRzSKGh0ELcmz49uo78zyv5aXx6mcGqPLAJBK6FoCc4LxsmmPsNRFM30QGzbylvY8DGGBK)

- Private `properties and functions` can be referenced by other properties and functions `within the same class`.

```kotlin
class Foo {
	private fun something() {
		println("Hello, world!")
	}	
	fun somethingElse() {
		something()
	}
}

val foo = Foo()
foo.somethingElse()
```
- This works, because we are calling **`somethingElse()`**, which is **`public`** (by default).
- While code outside of Foo cannot call **`something()`**, **`somethingElse()`** can call **`something()`**, as both of them as part of Foo.
