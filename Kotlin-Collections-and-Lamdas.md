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
