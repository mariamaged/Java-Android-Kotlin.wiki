# Kotlin - Variables
## Declaring Variables

    Short comparison
 - `Java` developers are used to variables requiring only a name and a type:
```java
int count;
```
- Languages like `JavaScript` are weakly typed.
- Where variables do not need a type declaration.
- However, they might need a keyword to identify that the statement declares a variable, as they do in JavaScript.
```javascript
var count;
```
- `Ruby` does not require any keyword, but it does require an initializer to supply an initial value:
```ruby
count = 4;
```
- In Kotlin, the required items are:
   - A keyword (var or val).
   - The name.
   - In most cases, an initializer.
   - The type may or may not be required, depending on the initializer.

#### Typeless Declarations
- If you are `initializing` the variable as part of `declaring` it , Kotlin will `infer the type` of the variable.
- Here, Kotlin sees that our variable initialization code evaluates to an **`Int`**, and so it declares the variable count as being of type Int.
- For example,
```kotlin
var count = 5;
println(count::class) // Prints class kotlin.Int
```

#### Typed Declaration
- It is also possible to declare a variable with a type.
- In this case, the type is unnecessary, as Kotlin can determine that we want an Int from the constant we are using to initialize the variable.
- But, as we go deeper into Kotlin programming, there will be places where we need to specify the type.
```kotlin
var count: Int  = 5

println(count::class) // Prints class kotlin.Int
```

## Declaring Read-Only Variables
- A closely-related keyword to **var** is **val**.
- It too can declare a variable.
- Except that `val variables` are `read only`.
- After you initialize them, they `cannot be changed`.

```kotlin
val count = 5;
println(count::class) // Prints kotlin.Int

val count: Int = 5;
println(count::class) // Prints kotlin.Int

val count = 5;
println(count) // Prints 5


// However
// This work.
var count = 5;
count = 7;
println(count)

// This does not.
val count = 5;
count = 7;
println(count);
```
- You should get a syntax error, akin to:
```kotlin
error: val cannot be reassigned 
count = 7 
^
```

#### Prefer val over var
- You will find that the vast majority of Kotlin code uses **val**.
- If anything, **var** tends to be considered as a "workaround", for cases where **val** cannot be used for one reason or another.

