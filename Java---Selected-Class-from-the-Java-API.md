# Java - Strings
## 4.1.1 Creating String Objects
> You can create objects of the class String by:
> - Using the **`new`** operator.
> - Using **String** literal values (values within double quotes).

1. Let' create two **String** objects with the value "Paul" using the operator "new":
```java
String st1 = new String("Paul");
String str2 = new String("Paul");
System.out.println(str1 == str2);
```
- Comparing the objects referred to by the variables str1 and str2 prints `false`.
- The operator == compares the `addresses` of the `objects` referred to by the variables `str1` and `str2`.
- Even thought these String objects store the same sequence of characters, they refer to separate objects stored at `separate locations`.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/deQVW28tsgzHbfGqBhhgUbKmmgCofKN9S16cXyPaPPC9F4gV-JDEO3olC2ftrV1H7t-xkSi26_AQ)

2. Let's initialize two **String** variables with the value "Harry" using the assignment operator (=):
```java
String str3 = "Harry";
String str4 = "Harry";
System.out.println(str3 == str4);
```
- In the case of the variables `str3` and `str4`, the objects are created and stored in a ***pool*** of **String objects**.
- Before creating a new object in the pool, Java searches for an object with `similar contents`.
- When the following line executes, no String object with the value of "Harry" is found in the pool of String objects:
```java
String str3 = "Harry";
```
- As a result, Java creates a String object with the value "Harry" in the pool of String objects referred to by the variable `str3`.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/BEE9ltJeaewZlZQtM-kFiJvqQOsqYRdDhPQMgB3r2zxWO0_cuRFL94U6W_LD_l2H_FL9M5A54q-B)
- When the following line of code executes, Java is able to find a String object with the value "Harry" in the pool of String objects:
```java
String str4 = "Harry";
```
- Java does not create a new String object in this case, and the variable `str4` refers to the existing String object "Harry".\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/-IkH3gODwwNSkxPHa1fkA1fUOqq_FnMHASritM-qaarjDaJmXY00-JIi0k_GNoo09IfWa8Q8um4U)
3. You can create a **String** object by enclosing a value within double quotes ("):
```java
System.out.println("Morning");
```
- These values are reused from the **String constant pool** if a `matching value` is found.
- If a matching value is not found, the JVM creates a String object with the specified value and places it in the **String constant pool**.
```java
String morning1 = "Morning";
System.out.println("Morning" == morning1); // Prints true.
```
![enter image description here](https://lh3.googleusercontent.com/EeTqWxv5ZoVkYSvHRPsLFd2RqlVCRFK13cz4ANZ1Xuw0awxZuNuLEFvS_wBkgLQusKJubxYZCYMC)

4. You can also `invoke` other **overloaded constructors** of the class `String` to create its objects by using the operator `new`:
```java
String girl = new String("Shreya"); // Constructor that takes a string.
char[] name = {'P', 'a', 'u', 'l');
String boy = new String(name); // Constructor that takes a char array.
```
5. You can also create objects of `String` using the classes **StringBuilder** and **StringBuffer**.
```java
StringBuilder sd1 = new StringBuilder("String Builder");
String str5 = new String(sdl);
StringBuffer sd2 = new StringBuffer("String Buffer");
String str6 = new String(sd2);
```

    Note: Because String is a class, you can assign null to it.
    The default value for String is null.

### 4.1.2 The class String is immutable
- Once created, the contents of an object of the class **String** `can never be modified`.
- The immutability of String objects helps the JVM reuse String objects,:
  - Reducing memory overhead.
  - Increasing performance.
- String objects can be shared across multiple reference variables without any `fear of changes in their values`.
- If the reference variables `str` and `str2` refer to the same String object value "Java", `str1` need not worry for its lifetime that the value "Java" might be changed through the variable `str2`.

##### Implementation of String Immutability
1. The class String stores its values in a **`private`** variable of the type char array **`char[] value`**.
     - Arrays are fixed in size and don't grow once initialized.
2. This value variable is marked as **`final`** in the class String.
    - Note that final is a **`nonaccess modifier`**, and a final variable can be initialized once.
3. Non of the methods defined in the class String manipulate the individual elements of the array value.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/_vdSnSwpYmqOg5pjnPpY56_gOh_3eXT_AlX128AMgegOSa_kulQNbFA8JE9jcadG-KoHlhy4Zu4B)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/6GLqz9SNBerDdjLpOIOVXa1o4bGt5aG7cdnFpncIAv1-CKYkh38uDcRrC7sxQzD7b5v_U3DkG0IL)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/8hd0U_zLrMyjfnmVYEZA3WkFqRIaeU3SNOp1hPOmlDoj1et4_GGjADKzjP5eXgrn3aWOakaLjL2q)\
&nbsp;
- The char array used by the class String is marked as private, which means that that is isn't accessible `outside the class for modification`.
- The class String itself doesn't modify the value of the variable either.
- All the methods defined in the class `String`, such as `substring`, `concat`,`toLowerCase`, `toUpperCase`,`trim`, and so on, which *seem* to modify the content of the String object on which they're called, **create and return a new String object rather than modify the existing value**.

### 4.1.3 Methods of the class String
![enter image description here](https://lh3.googleusercontent.com/oyMeX24EUQ1EwTC7X7x2C74uJ67fiTfxK21HqvZR1eBc8B5NV58P5P8Ucp6kFwq2fMFOYhxz6BRa)

#### charAt()
> You can use the method charAt(int index) to retrieve a character at a specified index of a String:
```java
String name = new String("Paul");
System.out.println(name.charAt(0)); // Prints P.
System.out.println(name.charAt(2)); // Prints a.
```
![enter image description here](https://lh3.googleusercontent.com/c37VFDvngXbP-Py3ZsGSBx-Ui6385XiNCIgp-eIRnDEDfTsAqEvBrmdUGYu92o0HKwut7Vn6dn48)

- Because the last character is placed at index 3, the following code will `throw an exception` at `runtime`:
```java
System.out.println(name.charAt(4));
```
- **Runtime exception:** is a programming error determined by the Java Runtime Environment (JRE) during the execution of the code.

#### indexOf()
> You can search a String for the occurrence of a char or a String. If the specified char or String is found in the target String, this method returns the `first matching position`; otherwise, it returns `-1`.

> By default, the indexOf() methods starts its search from the `first char` of the target String.

> If you wish, you can also set the `starting position`.

```java
String letters = "ABCAB";
System.out.println(letters.indexOf('B')); // Prints 1.
System.out.println(letters.indexOf("S")); // Prints -1.
System.out.println(letters.indexOf("CA")); // Prints 2.
System.out.println(letters.indexOf("B", 2)); // Prints 4.
```
![enter image description here](https://lh3.googleusercontent.com/NZ7BJKeIWWGkwxj5F20HCqtzf-I1-WzGmyr6smyvEXEaJQyNSthYSqTB_WITBabrmJnlsipq3pCa)

#### substring()
1. The first returns a substring of a String from the `position you specify` to the `end` of the String, as in the following example:
```java
String exam = "Oracle";
String sub = exam.substring(2);
System.out.println(sub); // Prints acle.
```
![enter image description here](https://lh3.googleusercontent.com/23mx63adO2IaNmUHcrEN5_09y2-XoZ7PPAaW-MU4LCc_RfC8v6IQGR4PkyjBDrbyXmqKSWbLJG_P)

2.  You can also specify the end position with this method:
```java
String exam = "Oracle";
String result = exam.substring(2, 4);
System.out.println(result); // Prints acle.
```
![enter image description here](https://lh3.googleusercontent.com/nZvI57Nvhz5d6TOl5kSUKxyAJgF6N7mJQRyueu4E-ca5IxQ7TPXiT8O9KWZ2GXuYlJ2Yg1IYlroP)
- Here's a simple way to remember this rule:
   - Length of `String` returned by substring() = end - start.

#### trim()
> The trim() method returns a new String by removing all the leading and trailing *white space* in a String.

> White spaces are **`blanks`** (new lines, space, or tabs).

```java
String varWithSpaces = "  AB CB    ";
System.out.print(":");
System.out.print(varWithSpaces); /
System.out.println(":");
// :  AB CB   :
System.out.print(":");
System.out.print(varWithSpaces.trim());
System.out.print(":");
// :AB CB:
```

#### replace()
> This method will return a new String by replacing all occurrences of a char with another char. 

> Instead of a char to be replaced by another char, you can also specify a sequence of characters - a String to be replaced by another String.
```java
String letters = "ABCAB";
System.out.println(letters.replace('B', 'b')); // Prints AbCAb
System.out.println(letters.replace("CA", "12")); // Prints AB12AB
```
- Notice the type of the method parameters passed on this method: either `char` or `String`.
   - You can't miss these parameter types.

```java
String letters = "ABCAB";
System.out.println(letters.replace('B', "b")); // Won't compile.
System.out.println(letters.replace("B", 'b')); // Won't compile.
```

#### length()
> You can use the length() method to retrieve the length of a String.
```java
System.out.println("Shreya".length()); // Prints 6.
```

#### startsWith() and endsWith()
> The method startsWith() determines whether a String starts with a `specified prefix`, specified as a `String`.

> You can also specify whether you wish to search from the start of a String or from a particular position.

> This method returns **true** if a match is found or **false** otherwise.

```java
String letters = "ABCAB";
System.out.println(letters.startsWith("AB")); // Prints true.
System.out.println(letters.startsWith("a")); // Prints false.
System.out.println(letters.startsWith("A", 3)); // Prints true.
```
> The method endsWith() tests whether a String ends with a particular suffix.

> It returns **true** for a matching value and **false** otherwise.
```java
System.out.println(letters.endsWith("CAB")); // Prints true.
System.out.println(letters.endsWith("B")); // Prints true.
System.out.println(letters.endsWith("b")); // Prints false.
```

#### Method Chaining
> It is a common practice to use multiple String methods in a single line of code:
```java
String result = "Sunday ".replace(' ', 'Z').trim().concat("M n");
System.out.println(result); // Prints SundayZZM N
```
- These methods are evaluated from `left to right`.

### 4.1.4 String objects and Operators
- Concatenation operators (+ and +=) have a special meaning for `String`s.
- Behind the scenes, string concatenation is implemented by using the **StringBuilder** or **StringBuffer** classes.
- But remember that a string is immutable.

```java
String aString = "OCJA" + "Cert" + "Exam"; // String that contains OCJACertExam.

int num = 10;
int val = 12;
String aStr = "OCJA";
String anotherStr = num + val + aStr;
System.out.println(anotherStr); // Prints 22OCJA not 1012OCJA.
```
- The expression (num + val + aStr) is evaluated from left to right.
- Here's the sequence of steps executed by Java to execute the expression:
   - Add operands **num** and **val** to get 22.
   - Concatenate 22 with **OCJA** to get 220CJA.
- If you wish to treat the numbers stored in variables **num** and **val** as String values, modify the expression as follows:
```java
String anotherStr = "" + num + val + aStr; // Evaluates to 10120CJA.
```
![enter image description here](https://lh3.googleusercontent.com/Mv9K1x--ND5CspfQo7mkkzhNpjUy4_gwUR1MqAtPjKHVErrJqyuK8SwmfV29B8SrB4F0tAtlwYUG)

- When you use += to concatenate String values, ensure that the variable you are using has been initialized (and does not contain **null**).
```java
String lang = "Java";
lang += " is everywhere";
String initializedToNull = null;
initializedToNull += "Java";
System.out.println(initializedToNull); // Prints nullJava.
```

### 4.1.5 Determining Equality of Strings
- The correct way to compare two String values for equality is to use the **`equals()`** method defined in the String class.
- This method returns a **`true`** value if the object being compared to:
  - Is not null.
  - Is a String object.
  - Represents the same sequence of characters as the object to which it is being compared.

#### Equals Method
![enter image description here](https://lh3.googleusercontent.com/cMYZq6pfH0N5bP-_1UeXdJ9JVScpZ1hZLLxM5oA_acHhD3s673xY0KFsIhooAjz_5m_oSnxo7jLo)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/giJD6WFJlTSVih5lYMlyi9AxC9zwiGU8p1hOQnyQnNiQcwFNjEJ5oZhdc2rGL0_S64IqVbsoZPhw)

```java
public boolean equals(Object anObject) {
if(this == anObject) return true;
if(anObject instanceOf String) {
String anotherString = (String) anObject;
int n = count;
if(n == anotherString.count) {
char[] v1 = value;
char[] v2 = anotherString.value;
int i = offset;
int j = anotherString.offset;
while(n-- != 0) {
if(v1[i++] != v2[j++]) return false;
}
return true;
}
}
return false;
}
```
## 4.2 Mutable Strings: StringBuilder
> The class StringBuilder is defined in the package **`java.lang`**, and it has a **`mutable`** sequence of characters.

- You should use the class StringBuilder when:
  - You're dealing with larger strings.
  - You're modifying the contents of a string often.
- Doing so will improve the `performance of your code`.
- Unlike StringBuilder, the String class has an immutable sequence of characters.
   - Every time you modify a string that's represented by the String class, your code creates new String objects instead of modifying the existing one.

### 4.2.1 The StringBuilder class is mutable
- In contrast to the class `String`, the class `StringBuilder` uses a non-final char array to store its value.
- Following is a partial definition of the class **`AbstractStringBuilder`** (the superclass of the class **`StringBuilder`**).
- It includes the declaration of the variables:
  - `value` which is used to store the value of the string.
  - `count` which is used to store the length of the string.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/sW56Quc9baIqy2Nvq6MtDJtBpNk659kD5uOgOnfR0EWNjF9KHcV_Xak-VChUEJ2ErYacTXnwRs17)

### 4.2.2 Creating StringBuilder objects
- You can create objects of the class **StringBuilder** using multiple overloaded constructors, as follows:
```java
class CreateStringBuilderObjects {
public static void main(String[] args) {
StringBuilder sb1 = new StringBuilder();
StringBuilder sb2 = new StringBuilder(sb1);
StringBuilder sb3 = new StringBuilder(50); // Constructor that accepts an int value specifying initial capacity of StringBuilder object.
StringBuilder sb4 = new StringBuilder("Shreya Gupta"); // Constructor that accepts a String.
}
}
```
![enter image description here](https://lh3.googleusercontent.com/Z4cU12KXv6jqR7VWvttRV039wHCWghnqPP2pdn8E-x_q9FaDz5TYL9axvULQXPMbv3yhkRffa5y_)\
&nbsp;
1. When you create a StringBuilder object using its `default constructor`, the following code executes behind the scenes to initialize the array `value` defined in the StringBuilder itself.
```java
public StringBuilder() {
this.value = new char[16];
}
```
2. When you create a StringBuilder by passing it a String, the following code executes behind the scenes to initialize the array value:
```java
public StringBuilder(String str) {
this.value = new char[str.length() + 16];
this.append(str);
}
```
3. When you create a StringBuilder by passing it an integer:
```java
public StringBuilder(int x) {
this.value = new char[x];
}
```

### 4.2.3 Methods of class StringBuilder
![enter image description here](https://lh3.googleusercontent.com/CjMbFjz0-qsOqlwCwfxRMlOM9jbsjabbq25M4itugL9wTQUQ35RP520aMDMkoastjqRXF1CCOvJi)

#### append()
> The append method add the specified value at the `end` of the existing value of a StringBuilder object.
- Because you may want to add data from **`multiple data types`** to a StringBuilder object, this method has been overloaded so that it can accept data of any type.
1. This method accepts `all the primitives`, `String`, `char array`, and `Object`, as method parameters, as shown in the following example:
```java
class AppendStringBuilder {
public static void main(String[] args) {
	StringBuilder sb1 = new StringBuilder();
	sb1.append(true); // Appends boolean.
	sb1.append(10); // Appends int.
	sb1.append('a'); // Appends char.
	sb1.append(20.99); // Appends double.
	sb1.append("Hi"); // Appends String.
	System.out.println(sb1); // Prints true10a20.99Hi.
}
}
```
2. You can append a complete `char array`, `StringBuilder`, or `String` or its subset as follows:
```java
StringBuilder sb1 = new StringBuidler();
char[] name = {'J', 'a', 'v', 'a', '8'};
sb1.append(name, 1, 3); // Starting with position 1 append 3 characters, position 1 inclusive.
System.out.println(sb1); // Prints ava.
```
3. Because the method append also accepts a method parameter of type `Object`, you can pass it any object from the `Java API` or your `own user-defined object`:
```java
class AppendStringBuilder2 {
	public static void main(String[] args) {
		StringBuilder sb1 = new StringBuilder();
		sb1.append("Java");
		sb1.append(new Person("Oracle")); // Append object of class Person.
		System.out.println(sb1);
}
}
class Person {
	String name;
	Person(String str) {this.name = str;}
}
```
- The output of the previous code is:\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/cNfq4R1qGTDiY93tbm-R2RSK0b6mWxynIRfaTBQHHG4WtoLET7xNINrH1hACfu15cOoVClhTlwST)

- When you append an object's value to a StringBuilder, the method append calls the static String.valueOf() method.
- The version taking an **`Object`** parameter:
  - Returns the four-letter string "null" if the parameter is null.
  - Otherwise, it calls its **`toString()`** method.
  - If the **`toString()`** method has been overriden by the class, then the method append adds the String value returned by it to the target StringBuilder object.
  - In the absence of the overriden **`toString`** method, the **`toString()`** in the class Object executes.
    - For your information, the `default implementation` of the method toString() in the class Object:
      -  Returns the name of the class.
      - Followed by the `@char`.
      - And `unsigned hexadecimal representation` of the `hashcode` of the object (the value returned by the object's hashCode() method).

##### append implementation 
```java
public AbstractStringBuilder append(boolean b) {
	if(b) {
		int newCount = count + 4;
		if(newCount > value.length) expandCapacity(newCount);
		value[count++] = 't';
		value[count++] = 'r';
		value[count++] = 'u';
		value[count++] = 'e';
}
	else {
		int newCount = count + 4;
		if(newCount > value.length) expandCapacity(newCount);
		value[count++] = 'f';
		value[count++] = 'a';
		value[count++] = 'l';
		value[count++] = 's';
		value[count++] = 'e';
}
}
```
#### Insert
- The insert method is as powerful as the append method.
- It also exists in multiple flavors (read: overloaded method) that accept any data type.
- The main difference between the **`append`** and **`insert`** methods is that:
   - The **insert** method enables you to insert the requested data at a `particular position`.
   - The **append** method allows you add the requested data only at the `end` of the StringBuilder object.

```java
class InsertStringBuilder {
	public static void main(String[] args) {
		StringBuilder sb1 = new StringBuilder("Bon");
		sb1.insert(2, 'r');
		System.out.println(sb1); // Prints Born.
}
}
```
![enter image description here](https://lh3.googleusercontent.com/0f3OoTBS3Lu5x8fZRqJLEjM6x27LiHUQiwMXiFT5PQbMT-3tBO1r70FhXgR2NDX4S23kn-fuqsng)
1. You can also insert a complete `char array`, `StringBuffer`,or `String` or its subset, as follows:
```java
StringBuilder sb1 = new StringBuilder("123");
char[] name = {'J', 'a', 'v', 'a'};
sb1.insert(1, name, 1, 3);
System.out.println(sb1); // Prints 1ava23.
```
![enter image description here](https://lh3.googleusercontent.com/tK1cZPIOdaORJxZ71LB5iD18Bxw-nCI-jdK6abi71YtuuCkYlwd4GnCpEcsTPsLhWG13hklaw4qE)

#### delete() and deleteCharAt()
> The method delete removes the characters in a substring of the specified StringBuilder.

> The method deleteCharAt removes the char at the specified position.

```java
class DeleteStringBuilder {
public static void main(String[] args) {
	StringBuilder sb1 = new StringBuilder("0123456");
	sb1.delete(2, 4);
	System.out.println(sb1); // Prints 01456.
}
}
```
![enter image description here](https://lh3.googleusercontent.com/UOVxz88iBL9Hqclb2OGJmA5dnTMobRWTlPtnP8zvNA7AB3csxoz6A0f3Xq43n_fDeh-s1kOdKDal)

```java
class DeleteStringBuilder {
	public static void main(String[] args) {
		StringBuilder sb1 = new StringBuilder("0123456");
		sb1.deleteCharAt(2);
		System.out.println(sb1); // Prints 013456.
}
}
```

#### trim()
> Unlike the class String, the class StringBuilder doesn't define the method `trim()`.

> An attempt to use it with this class will `prevent` your code from `compiling`.

#### reverse()
> As the name suggests, the reverse method reverses the sequence of characters of a StringBuilder.
- You can't use the method `reverse` to reverse a `substring` of StringBuilder.

```java
class ReverseStringBuilder {
	public static void main(String[] args) {
		StringBuilder sb1 = new StringBuilder("0123456");
		sb1.reverse();
		System.out.println(sb1); // Prints 6543210.
}
}
```

#### replace() 
> Unlike the replace method defined in the class String, the replace method in the class StringBuilder replaces a `sequence of characters`, identified by their `positions`, with another `String`, as in the following example:

```java
class ReplaceStringBuilder {
	public static void main(String[] args) {
		StringBuilder sb1 = new StringBuilder("0123456");
		sb1.replace(2, 4, "ABCD");
		System.out.println(sb1); // Prints 01ABCD456.
}
}
```
![enter image description here](https://lh3.googleusercontent.com/BQTXsyxHHHfjIF85MMVsuABidkm0Nwva8yr9TAg4_7-YR5Yda23VLPM_jkV_ZMqLhme3tp1uVtbT)

#### subSequence()
> Apart from the method `substring`, you can also use the method subSequence to retrieve a sequence of a StringBuilder object.

- This method returns objects of type **`CharSequence`**.
- This method **`does not modify`** the existing value of a StringBuilder.
```java
class SubSequenceStringBuilder {
	public static void main(String[] args) {
		StringBuilder sb1 = new StringBuilder("0123456");
		System.out.println(sb1.subSequence(2, 4)); // Prints 23.
		System.out.println(sb1); // Prints 0123456.
}
}
```
### A quick note on StringBuffer
- The classes StringBuffer and StringBuilder offer the `same functionality`, with one difference:
  - The **`methods`** of the class StringBuffer are **`synchronized`** where necessary, whereas the methods of the class StringBuilder aren't.
- When you work with the class StringBuffer, `only one thread` out of multiple threads can execute your method.
- This arrangement prevents any `inconsistencies` in the value of the instance variables that are modified by these (synchronized) methods.
- But it introduces **`additional overhead`**, so working with synchronized methods and the StringBuffer `affects the performance` of your code.

## 4.3 Arrays
### 4.3.1 What is an Array?
> An array is an `object` that stores a `collection of values`.

> It stores references to the data it stores.
- Arrays can store two types of data:
   1. A collection of primitive data types.
   2. A collection of objects.
- An array of primitives stores a `collection of values` that constitute the primitive values themselves.
- An array of objects stores a `collection of values`, which are in fact `heap-memory addresses or pointers`.

```java
class CreateArray {
	public static void main(String[] args) {
		int intArray[] = new int[] {4, 8, 107};
		String objArray[] = new String[] {"Harry", "Shreya", "Paul", "Selven"};
}
}
```
![enter image description here](https://lh3.googleusercontent.com/FsAS21gJFoN_SlrGvdv-73xaSYZ6JLwI4keRVv2tii0qUwxCamcbt6uPmT4nHXnG6VE_njSOGFfP)
- In Java, you can define `one-dimensional` and `multidimensional` arrays.    
   - **One-dimensional array:** is an object that refers to a collection of `scalar values`.
   - **Two-dimensional array/ multidimensional array:** refers to a collection of objects in which each of the objects is a one-dimensional array, and so on.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/8tJ0hPtPf1k7c8Y3S2XnFbQL6KKUpNGXK40ux5HswPRaYuNNe045Py4F5xLk5Y1nfCuCoSNqr8Lq)\
&nbsp;
> Note that multidimensional arrays may or may not contain the `same number of elements` in each row or column.
- Creating an array involves three steps:
   - Declaring an array.
   - Allocating the array.
   - Initializing the array elements.\
 &nbsp;

![enter image description here](https://lh3.googleusercontent.com/W0fVvYQI19ycrgL-Jkx19Oi240GAC-5gxMyaaDAGVImgxyOMGj71z3wH5yq3XSX66H81EWnb3YUf)
### 4.3.2 Array Declaration
- To declare an array:
  - Specify its type.
  - Followed  by the name of the array variable.\
 &nbsp;

![enter image description here](https://lh3.googleusercontent.com/UdqeiAclcFaxADro10nBtypq9URYqFG9Zr8XIZwhvOfL0jbC4lK8XBxLI9lv1CnLwKaqmWCG6xs_)
- The number of bracket pairs indicates the `depth` of array nesting.
- Java doesn't impose any `theoretical limit` on the level of array nesting.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/K-8PDZPTsGZBGH5IyL9lmCSOjKQe3aLvD9xZIkKyPJnrYPwkQTb3HmAPmOXtjG_SUUBBwY12h8-_)
- The array declaration only creates a variable that refers to **`null`**.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/SF_uv-qCcKrzakvY9qpKJJ1dTTEE6rNRdt9FktWqCfL8KUlV2jaYNgFMnFn7r2GmBx_KlXxRL-YG)
- Because no elements of an array are created when it's declared, it's invalid to define the size of an array with its declaration.
  - The following code **won't compile**:\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/KWXZvWo0Jcj_js6hli9tqTix2lzWACuf7TNqODSVoG2J63Tc7_fqcVHQ0Y1gu2OruF_RPVOQBTrU)\
&nbsp;
- An array type can be any of the following:
  - Primitive data type.
  - Interface.
  - Abstract class.
  - Concrete class.

### 4.3.3 Array Allocation
> As the name suggests, array location will `allocate memory` for the elements of an array.
- When you allocate memory for an array, you should `specify its dimensions`, such as the number of elements the array should store.
- Note that the `size` of an array `can't expand` or `reduce` once it is allocated.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/7zisH8cx4YmXOUmkAPHoFBdfg0hpuyrMGOk3Uj5UAcl4BEmQrfO7In2rG2TfE4EVYG2nboQew14I)\
&nbsp;
 - Because an array is an object, it is allocated using the keyword **`new`**, followed by the type of value it stores, and then its size.
 - The code won't compile if you don't specify the size of an array or if you place the size of an array on the left of the = sign.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/V1FZgHAD6he6Qytegj6bMoThXx9qwMsWcuR1dUwkC6TrmUfss23I7XxFcg2CU_76HD8cjIxPmRX5)

- The `size` of an array must evaluate to an `int` value.
- You can't create an array with its size specified as a `floating-point number`.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/y9AXJAPnD8MM5YWGSM4XX6cSxzYHH-eFT8WSrAUQav-ybgHw7w5JVseIVc0MB2Dv2U8ItrES9yDy)

- Java accepts an expression to specify the size of an array, as long as it evaluates to an `int` value.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/BtB7_lLzl7q31gsDc_40EwgXlU68EPL5Zxgd-VcG76BY_jrUhXhvwKKD7HFgMi3hpuI31JlwyY1k)

- Let's allocate the multidimensional array multiArr, as follows:\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/gqeKscWUPFRJizaHCxKQ8siiw0OwLqQwjMimICoGpyqf37YTHrTxrVzHXzQvKXD-5Pg4eaEx75x3)

- You can also allocate the multidimensional array multiArr by defining size in only **the first square brackets**:\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/qSEfs4lR-N_pQCBcydJMIczquSW9HuTmU8glFP5OrIZbV3jJG_MRjdCZlezmuG-ajfhBJQ-OCn8P)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/DL4fQ0q5ieh3IaCXMDgXlok8FSWdmQZ-oRVheYC5a5oDjbngH714PsAzD_Z9bCDufiaXeC3ZT3XV)

- Once allocated, all the array elements store their default values.
- Elements in an array that store objects default to **`null`**.
- Elements of an array that store primitive types store **`0`** for integer type (byte, short, int, long); **`0.0`** for decimal types (float and double); **`false`** for boolean; or **`\u0000`** for char data.

### 4.3.4 Array Initialization
