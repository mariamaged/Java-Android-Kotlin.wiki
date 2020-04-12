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

