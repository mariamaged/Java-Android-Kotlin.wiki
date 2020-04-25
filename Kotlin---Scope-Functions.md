## Kotlin - Scope Functions
- Kotlin has `six global functions` that allow you to create a `lamda expression` to `declare a limited scope inside of a function`.

### let()
- The let() can be called from any object.
- It takes a lamda expression.
- And it passes whatever **`let`** was called on into the lamda expression as a parameter.
   - We can refer to that parameter as **`it`**.
   - Or explicitly name it.

```kotlin
one.let { value -> println(value.dec() }
```

##### Dealing with Nullable Types
```kotlin
// First Scenario
val one = 1
one.let { println(it.dec()) }

// Second Scenario
val mayBeZero: Int? = null
mayBeZero?.let { println(it.dec() }
```
- In the second scenario, we are using a **safe call ?.** 
   - let() is only called when `mayBeZero` is `not null`.
   - Otherwise, the let() call is skipped.
- As a result, `it` is an `Int`, not an `Int?`, because the **`Kotlin compiler`** knows by definition the parameter passed to the lamda expression cannot be **`null`**.
- This is great for cases where you have a bunch of work that you want to perform on a value if it is not null, and you are happy to skip over that work when it is null.
- The `let() function` returns whatever the last statement is inside the lamda expression, and `we can use that to populate a variable, as a parameter to a function, or whatever`.

```kotlin
val one = 1
println(one.let { it.dec() })

val mayBeZero: Int? = null
println(mayBeZero.let{ it.dec() })
```
```kotlin
0
null
```
- So, in the mayBeZero scenario, **?.** sees that mayBeZero is **null** and skips the **let() call**, returning **null**, and so we print **null** to the output.