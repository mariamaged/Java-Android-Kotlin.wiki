# Kotlin - Data Class
> One of the reasons why Kotlin has taken off in popularity - particularly for Android app development - is that Java can be tedious to write.
- One way that developers have tried to reduce that tedium is through **`annotation processors`** that generate Java code for you.
- A class example of that is **Google's AutoValue**.
   - AutoValue is for **`immutable objects`**, ones whose fields have **`getters`** but **`no setters`**.
   - In particular, AutoValue can code-generate things like an **`equals()`** methods that takes all of the fields into account.


## How You Declare It
- All you do is add the **data** keyword to the class declaration.
- The class needs to have **1+ parameters** in its constructor.
   - Those parameters need to be declared as val or var.
   - And typically you will use val.
- That's pretty much it.
   - You are welcome to have whatever functions you need on the class, but nothing else is required.

```kotlin
data class Animal(val species: String, val ageInYeards: Float)
```

## What You Gain?
#### Standard Java Methods
- Kotlin will automatically supply implementation of:
   - **`equals()`**, which compares each of the properties to see if they are equal.
   - **`hashCode()`**, which generates an **Int** to be used in place like **HashSet** and **HashMap**.
   - **`toString()`**, mostly for debugging purposes, showing the values of each of the properties.
- For **Kotlin/JVM**, these methods are the standard Java Object methods that ideally get overriden on most classes...yet you do not, because we skip them if we think that we do not need them.\
&nbsp;
 - This is a subset of the Java equivalent of the `Animal` data class shown above:
```java
public final class Animal {
	@NotNull 
	private final String species;
	private final float ageInYears;

	@NotNull
	public final String getSpecies() {
		return this.species;
	}

	public final float getAgeInYears() {
		return this.ageInYears;
	}

	public Animal(@NotNull String species, float ageInYears) {
		this.species = species;
		this.ageInYears = ageInYears;
	}

	public String toString() {
		return "Animal(species=" + this.species + ", ageInYears=" + this.ageInyears +")";
	}

	public int hashCode() {
		return (this.species != null ? this.species.hashCode() : 0)* 31 + Float.floatToIntBits(this.ageInYears);
	}

	public boolean equals(Object var1) {
		if(this != var1) {
			if(var1 instanceof Animal) {
				Animal var2 = (Animal) var1;
				if(this.species.equals(var2.species) && Float.compare(this.ageInYears), var2.ageInYears) == 0) return true;
		}
		return false;
		}
		else return true;
	}
}
```

