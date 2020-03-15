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