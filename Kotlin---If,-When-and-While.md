# Kotlin - If, When and While
- **if** is nearly ubiquitous in computer programming.
##### Java
```java
if(i > 10) {
	// Do something.
}
else {
	// Do something else.
}
```

##### JavaScript
```javascript
if(i > 10) {
	// Do something.
}
else {
	// Do something else.	
}
// Yes, it is the same as Java syntax.
```

##### Ruby
```ruby
if(i > 10) 
	# Do something.
else
	# Do something.
end	
```

##### Kotlin 
```kotlin
val i = 3
if(i > 10) {
	println("Something")
}
else {
	println("Something else")
}
```
1. `For single-line conditional work, you can skip the braces`.
```kotlin
val i = 3
if(i > 10) println("Something") else println("Something else")
```
2. It also supports **`else if`** in addition to a simple else:
```kotlin
val i = 3
if(i > 10) println("Something")
else if(i > 2) println("Something else")
else println("And now for something completely different")
```

## When
> **when** is distinctive.

> **when** is powerful.

> **when** is used a lot in Kotlin programming.

#### What We Do Elsewhere
- The closest analogy to **`when`** in **Java** is the **`switch`** statement.
- Here, depending on the value of ***`foo`*** , we evaluate one set of statement that follows the matching ***`case`*** (or the ***`default`*** statements, if there are no matches).
```java
switch(foo) {
case 1:
	  // Do something.
	  break;
case 2: 
	  // Do something else.
	  break;
default:
	  // Like, whatever.
}
```
- **Javascript** also has a switch, with same syntax as Java.
- **Ruby** uses **`case`**, and it is the closest of the three in terms of matching the power of **`when`**.

```ruby
case foo
	when 1 
		# Do something.
	when 2
		# Do something else.
    else
	    # Like, whatever.
end
```
#### The Basic Use of when
> The most commonly-seen of **when** looks like a Java/ JavaScript **switch** or Ruby **case**, when you supply a value for comparison and set up different branch conditions to test against that value:

```kotlin
val i = 3

when(i)  {
	1 -> println("Something")
	2 -> println("Something else")
	else -> println("And now for something completely different")
}
```
- Each branch has a **`value`**.
- That is compared to an **`input`**.\
&nbsp;
 - The **`first match`** has its statement or block `evaluated`, and everything else is `skipped`.
    - If there are no matches, the **`else`** statement or block is evaluated.
 - The **->** separates the branch comparison to the stuff that should be executed if that branch comparison is met.

> In this case, the output is:

`And now for something completely different.`

- Anything that can be compared using **equality (==)** can be used.

```kotlin
val things = "foo"

when (thingy) {
	"foo" -> println("Something")
	"bar" -> println("Something else")
	else -> println("And now for something completely different")
}
```
- However, you cannot mix types, unless **==* happens to work to compare them.
- This, for example, fails with a compiler error, pointing out that **`Int`** and **`String`** are **`incompatible types`**:

```kotlin
val things = "foo"

when(things) {
	"foo" -> println("Something.")
	2 -> println("Something else.")
	else -> println("And now for something completely different")
}
```

### Using when instead of else if
> The **when** syntax from the preceding section is fairly similar to **switch** and **case**.
> However, **`when`** has many more options.

1. One option is to skip the parameter to the when.
  - In that case, each branch has its own **`Boolean expression`**, and the `first` that evaluates to true is used.
  - This results in a more direct analogue to **`if else/ if else`**.

```kotlin
val i = 3

when {
	i > 10 -> println("Something")
	i > 2 -> println("Something else")
	else -> println("And now for something completely different")
}
```

### Consolidating Multiple Branches
- If you have a `few values` that all should route to the same branch, you can use a **`comma-delimited list`** instead of a **`single value`** for the branch comparison.
  - Kotlin will compare each of the comma-delimited values and if `any of them match`, that branch is used.
- For numbers, you can use **`..`** syntax and **`in`** to set up a "range" and test against it.
```kotlin
val thingy = "foo"

when(thingy) {
"foo", "goo" -> println("Something")
"bar", "baz", "frobozz" -> println("Something else")
else -> println("And now for something completely different")
}
```
```kotlin
val i = 3

when(i) {
in 3..10 -> println("Something")
in 1..2 -> println("Something else")
else -> println("And now for something completely different")
}
```

### Expressions As Branch Conditions
- The value for comparison does not need to be constant - any expression will work.
- Here, the second branch compares **`thingy`** to **`otherThingy.toLowerCase()`** - in this case, they are equal, and so that branch is used.
```kotlin
val thingy = "bar"
val otherThingy = "BAR"

when(thingy) {
	"foo", "goo" -> println("Something")
	otherThingy.toLowerCase() -> println("Something else")
	else -> println("And now for something completely different")
}
```

## While



