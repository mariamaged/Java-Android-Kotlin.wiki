# Kotlin - Type System
> Unlike ***Java***, ***Kotlin*** does not differentiate between:
>  - Primitive types.
>  - Wrapper reference types.
## 2.1 Primitive Types: Int, Boolean, and more
> As you know, ***Java*** makes a distinction between primitive types and reference type.
> - A `variable` of a *primitive type* (such as *int*) --> holds its value directly.
> - A `variable` of a *reference type* (such as *String*) --> holds a reference to the memory location containing the object.
- Values of primitive types can be stored and passed around more efficiently, but you:
   - **Problem 1:** Can not call methods on such values.
   - **Problem 2:** Can not store them in collections.
- **Temporary Solution to Problem 2:**
   - Java provides special wrapper classes (such as java.lang.Integer) that encapsulate primitive types in situations when an object is needed.
***
> Kotlin does not distinguish between primitive types and wrapper types.
> - You always have the same type (for example, Int).
```kotlin
val i: Int = 1
val list: List<Int>  = listOf(1, 2, 3)
```
> What is more is that you can call methods on values of a number type.
- For example, consider this snippet, which uses the **coerceIn** standard library function to restrict the value to the specified range.

```kotlin
fun showProgress(progress: Int) {
	val precent = progress.coerceIn(0, 100)
	println("We're ${percent}% done!")
}

>>> showProgress(146)
We're 100% done!
```
***
> If primitive and reference types are the same, does that mean Kotlin represents all numbers as object?
> > Wouldn't that be terribly inefficient?
> - Indeed, it would.
> - So Kotlin does not do it.
> > At runtime, the number types are represented in the most efficient way possible.
> - In most cases, for **variables**, **properties**, **parameters**, and **return types**- Kotlin's <u>Int</u> type is `compiled` to the Java primitive type <u>int</u>.
> - The only case in which this is not possible is **`generic classes`**, such as **collections**.
>    - A primitive type used as a type argument of a generic class is `compiled` to the `corresponding Java wrapper type`.
***
#### Numbers
> Kotlin supports the same basic numeric types as does Java.
- Byte (8-bit representation).
- Short (16-bit representation).
- Int (32-bit representation).
- Long (64-bit representation).
> And there are two-floating point types:
- Float (32-bit representation).
- Double (64-bit representation).

#### Characters
- In Kotlin, as in Java, a **Char** literal is represented by a single-quoted  character:
```kotlin
println('a')
```
- Also, similar to Java, `escape sequences` can be used for individual characters, much as they can be with strings.

#### Boolean
- Kotlin offers a **Boolean** type, with two values: **`true`** and **`false`**.
   - **&&** for a logical AND.
   - **||** for a logical OR.
   - **!** for a logical NOT.
***
- A Kotlin type such as <u>Int</u> can be easily compiled under the hood to the corresponding Java Primitive type <u>int</u>, because the values of both types ***can not store the null reference***.

> The other direction works in a similar way:
>   - When you use Java declarations from Kotlin, Java primitive types become non-null types (not platform types), because they can not hold null values.

## 2.2 Nullable primitive types: Int?, Boolean?, and more
> Nullable types in Kotlin can not be represented by Java primitive types, because **null** can only be stored in a `variable` of a `Java reference type`.
- That means that whenever you use a **nullable version** of a primitive type in Kotlin, it is compiled to the **corresponding wrapper type**.

> To see the nullable types, recall the Person class declared there.
> - The class represents 