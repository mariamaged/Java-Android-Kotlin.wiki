# Kotlin - Collections and Lamdas
> Kotlin/JVM also has access to other **standard Java collection types**, like **LinkedHashMap**.

> However, usually, you will use those only if there is no native Kotlin equivalent.

### Arrays
- Kotlin has an `Array` class that is analogues to Java arrays.
- In Java, arrays are a primitive (non-object) construct.
- If you use Kotlin arrays, and you are running on Kotlin/JVM, your Kotlin arrays will be mapped to Java arrays. 
- They maybe necessary if your code is going to **`interoperate with Java code`**.\
&nbsp;
 - To create an array, the simplest approach is to the **arrayOf()** utility function.

```kotlin
val things = arrayOf("foo, "bar", "goo");

println(things::class) // prints kotlin.Array
```

#### Typed Arrays
- Kotlin also has dedicated classes for arrays of Java primitive types:
   - **BooelanArray**.
   - **ByteArray**.
   - **CharArray**.
   - **DoubleArray**.
   - **FloatArray**.
   - **IntArray**.
   - **LongArray**.
   - **ShortArray**.
- They have corresponding utility functions to create instances, such as **`intArrayOf()`**.
```kotlin
val things = intArrayOf(1, 3, 3, 7);

println(things::class) // Prints kotlin.IntArray.
```
## Lists
> The basic one-dimensional collection type in Kotlin is the list.
- This is analogous to a Java **ArrayList**.
- You can create instances of a list via **`listOf()`**, much like you create arrays with **`arrayOf()`** and the other mentioned above.
- An unusual aspect of lists is that **`listOf()`** creates an **"immutable"** list, one where we cannot replace items in the list.

```kotlin
val things = listOf("foo", "bar", "goo");
```

## Sets
- Many programming languages offer a "set"  collection type.
    - Which is a one dimensional collection in which only **distinct objects** will be included.
- For example, if you try adding the four numbers 1, 3, 3, 7 to a list, you would have four entries.
   - But adding them to a set results in a three-element set holding 1, 3, 7.
   - The `duplicate` 3 value is ignored.

```kotlin
val things = setOf(1, 3, 3, 7)
println(things.size) // Prints 3.
```
- This code snippet prints out the **size** of the **things**, which is a property in both sets and lists.
- And, with lists, **`setOf()`** creates an **`immutable set`**.


## Maps
> Most "programming languages" have some support for a "map" or "dictionary" type, representing a key-value store.

> You can then place data into the collection as `key-value` pairs, to be able to eventually retrieve values given their keys.
- To create a hard-coded map - the way we have created hard-coded lists and sets - you can use the **`mapOf()`** utility function.
- This takes a `comma-delimited list` of `key-value pairs`, where the key and value are separated by the **to** keyword.

```kotlin
val things = mapOf("key" to "value", "other-key" to "other-value")

val things = mapOf("odd"" to listOf(1, 3, 5, 7, 9), "even" to listOf(2, 4, 6, 8)) 
```

## Basic Usage
#### [] Syntax
- To retrieve values from a collection (other than a Set), you can use **[]**.
  - For **arrays and lists**, the value passed into the **[]** operator is the `0-based index` into the collection.
  - For **maps**, the value passed into the **[]** operator is the `key` for which you wish to look up the corresponding value.

```kotlin
val thingsArray = arrayOf("foo", "bar", "goo")
println(thingsArray[0]) // Prints foo.

val thingsIntArray = intArrayOf(1, 3, 3, 7)
println(thingsIntArray[1]) // Prints 3.

val thingsList = listOf("foo", "bar", "goo")
println(thingsList[2]) // Prints goo.

val thingsMap = mapOf("key" to "value", "other-key" to "other-value")
println(thingsMap["other-key])) // Prints other-value.
```
***
- Things get a bit interesting if we start playing with that map of the lists of odd and even single-digit integers:
```kotlin
val oddEven = mapOf("odd" to listOf(1, 3, 5, 7, 9), "even" to listOf(2, 4, 6, 8))

println(oddEven["odd"][4])
```
- This will fail to run, with a compile error:

```kotlin
error: only safe (?.) or non-null asserted (!!.) calls are allowed on a nullable receiver of type List<Int>?
```
- A Map may return **`null`** for **`given key`**, as there may not be a value for that key.
- As it turns out, our Map has a value for the odd key, and so at runtime, this would succeed.
- And in most programming languages, we could actually compile and run this sort of operation.
- This fails in Kotlin, because of how Kotlin handles the possibility of **null** as a value.

### Typical Stuff
- **isEmpty()**, for a quick Boolean value based on whether the collection is empty.
- **contains()**, which will return true if the collection contains the requested item.
   - For maps, this check the `keys`.
   - Use `containsValue` to check the `values`.\
&nbsp;
- For lists ans arrays, you have things like:
   - **first()**, to get the first element.
   - **last()**, to get the last element.
   - **firstOrNull()**, to get the first element or **null** if the collection is empty.

### Conversion Functions
- **Array** offers **`toList()`** and **`toSet()`**.
- **List** offers **`toSet()`** and **`toTypedArray()`**.
- **Set** offers **`toList()`** and **`toTypedArray()`**.

### Immutability and Collections
- Array objects that we create with **arrayOf()** are **mutable**.
- Not only can we use **[]** syntax to `retrieve a value` based on its index, but we can use **[]=** syntax to `replace a value` on its index.

```kotlin
val thingsArray = arrayOf("foo", "bar", "goo")

thingsArray[1] = "something completely different"

println(thingArray[1]) // Prints "something completely different.
```

- However, this fails if you try it with a **List** created using **`listOf()`**.
```kotlin
val thingsList = listOf("foo", "bar", "goo")
thingsList[1] = "something completely different"
println(thingsList[1]) // You get a weird syntax erorr, complaining that Kotlin cannot find anything to support [ ] =.
```

- If you need a list where you can replace its members, you can use **`mutableListOf()`**:

```kotlin
val thingsList = mutableListOf("foo", "bar", "goo")
thingsList[1] = "something completely different"
println(thingsList[1]) // Prints something completely different.
```
- The same distinction holds true for Map.
  - A Map is immutable.
  - But a MutableMap created via **`mutableMapOf()`** can be modified.