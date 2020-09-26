# Elements of Programming Interviews - Strings
> Strings are ubiquitous in programming today:
>   - Scripting.
>   - Web development.
>    - Bioinformatics.
>    all make use extensive use of strings.

> Advanced string processing algorithms often use **hash tables** and **dynamic programming**.

### *String Bootcamp*
- A palindromic string is one which reads the same when it is reversed.
- `Rather than creating a new string for the reverse of the input string, it traverses the input string forwards and backwards, thereby saving space`.

> Note how it uniformly handles **even** and **odd** length strings.

```java
public static boolean isPlaindromic(String s) {
	for(int i = 0, j = s.length() - 1; i < j; ++i, --j) 
		if(s.charAt(i) != s.charAt(j)) 
			return false;
	return true;
```
- The <u>time complexity</u> is ***O(n)***.
- The <u>space complexity</u> is ***O(1)***.
***
	Important notes
![enter image description here](https://lh3.googleusercontent.com/v_YnZU1deJtZB4rGLpJXIPRsN_T1Cc3bLOB83dM399OfzQimwxzVjdy1ULnS9Oi8pDpR_x3Cuoec)
## 7.1 Interconvert Strings and Integers
> A string is a sequence of characters.
> - A string may encode an integer, e.g., "123" encodes 123.
> > In this program, you are to implement methods that take a string representing an integer and return the corresponding integer, and vice versa.
> - Your code should handle negative integers.
> - You cannot use library functions like **stoi** in ***C++*** and **parseInt** in ***Java***.

- **Solution:**
   1. <u>Let's consider the integer to string problem first</u>.\
   &nbsp;
   - If the number to convert is a single digit, i.e., it is between 0 and 9, the result is easy to compute: it is the string consisting of the **`single character encoding`**.\
   &nbsp;
   - If the number has more than one digit, it is natural to perform the conversion digit-by-digit.\
   &nbsp;
   - The key insight is that for any positive integer *x*, the **least significant digit** in the decimal representation of *x* is **x mod 10**.
   - The **remaining digits** are **x / 10**.
   - This approach computes the digits in **`reverse order`**, e.g., if we begin with 423,
       - We get 3 and are left with 42 to convert.
       - Then we get 2, and are left with 4 to convert.
       - Finally, we get 4 and there are no digits to convert.\
     &nbsp;
    - The natural algorithm would be to <u>prepend digits to the partial result</u>.
    - However, **adding a digit** to the **beginning of a string** is **expensive**, since all remaining digits have to be moved.
    - A more time efficient approach is to add each computed digit to the end, and then `reverse` the `computed sequence`.\
    &nbsp;
    - ***If x is negative***, we:
       - Record that.
       - Negate x.
       - Add a '-' before reversing.\
    &nbsp;
     - ***If x is 0***, our code breaks out of the iteration without writing any digits, in which case we need to explicitly set a 0.\
     &nbsp;
     2. <u>To convert from a string to an integer we recall the basic working of a positional number system</u>.\
     &nbsp;
    - A **base-10 number system d2d1d0** encodes the number 10^2 x d2 + 10^1 x d1 + 10^0 x d0.
    - A **`brute force algorithm`** then is to begin with the rightmost digit, and iteratively add 10^i x d_i to a **`cumulative sum`**.\
    &nbsp;
    - A more elegant solution is to begin from the leftmost digit and with each succeeding digit, multiply the partial result by 10 and add that digit.
    - For example, to convert **"314"** to an integer,
        - We initialize the partial result *r* to `0`.
        - In the first iteration, `r = 3`.
        - In the second iteration, `r = 3 x 10 + 1 = 31`.
        - In the third iteration, `r = 31 x 10 + 4 = 314`, which is the final result.
        - Negative number are handled by recording the sign and negating the result.

```java
public static String intToString(int x) {
	boolean isNegative = false;
	if(x < 0) isNegative  = true;

	StringBuilder s = new StringBuilder();
	do {
		s.append((char)('0' + Math.abs(x % 10)));
		x /= 10;
	} while(x != 0);

	if(isNegative) s.append('-');
	s.reverse();
	return s.toString();
}

public static int stringToInt(String s) {
	int result = 0;
	for(int i = s.charAt(0) == '-' ? 1 : 0; i < s.length(); ++i) {
		final int digit = s.charAt(i) - '0';
		result = result * 10 + digit;
	}
	return s.charAt(0) == '-' ? -result : result;
}
```

## 7.2 Base Conversion
- In the **`decimal number system`**, the `position of a digit` is used to `signify the power of 10` that digit is to be multiplied with.

> For example, "314" denotes the number `3x10^2 + 1x10^1 + 4x10^0`.
- The *base b* number system generalizes the decimal number system: the string <img src="https://render.githubusercontent.com/render/math?math=a_{k-1}a_{k-2}...a_1a_0">, where <img src="https://render.githubusercontent.com/render/math?math=0<=a_i<b">, denotes in base-*b* the integer <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;a_0&space;\times&space;b^0&space;&plus;&space;a_1&space;\times&space;b^1&space;&plus;&space;a_2&space;\times&space;b^2&space;&plus;&space;...&space;&plus;&space;a_{k-1}&space;\times&space;b^{k-1}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;a_0&space;\times&space;b^0&space;&plus;&space;a_1&space;\times&space;b^1&space;&plus;&space;a_2&space;\times&space;b^2&space;&plus;&space;...&space;&plus;&space;a_{k-1}&space;\times&space;b^{k-1}" title="\large a_0 \times b^0 + a_1 \times b^1 + a_2 \times b^2 + ... + a_{k-1} \times b^{k-1}" /></a>.\
***
- Write a program that performs **base conversion**.
- The `input` is a:
   - A string.
   - An integer <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;b_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;b_1" title="\large b_1" /></a>.
   - Another integer <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;b_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;b_2" title="\large b_2" /></a>
   - The string represents an integer in base <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;b_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;b_1" title="\large b_1" /></a>.
- The `output` should be the string representing the integer in base <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;b_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;b_2" title="\large b_2" /></a>.

> Assume <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;2&space;<=&space;b_1,&space;b_2&space;<=&space;16" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;2&space;<=&space;b_1,&space;b_2&space;<=&space;16" title="\large 2 <= b_1, b_2 <= 16" /></a>.
> - Use **"A"** --> to represent **"10"**.
> - Use **"B"** --> to represent **"11"**.
> - Use **"C"** --> to represent **"12"**.
> - Use **"D"** --> to represent **"13"**.
> - Use **"E"** --> to represent **"14"**.
> - Use **"F"** --> to represent "**15"**.

> For example, if the string is "615",
> > <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;b_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;b_1" title="\large b_1" /></a> is 7.
> 
> > <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;b_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;b_2" title="\large b_1" /></a> is 13.
> - Then the result should be **"1A7"**, since <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;6&space;\times&space;7^2&space;&plus;&space;1&space;\times&space;7^1&space;&plus;&space;5&space;\times&space;7^0" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;6&space;\times&space;7^2&space;&plus;&space;1&space;\times&space;7^1&space;&plus;&space;5&space;\times&space;7^0" title="\large 6 \times 7^2 + 1 \times 7^1 + 5 \times 7^0" /></a> = <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;1&space;\times&space;13^2&space;&plus;&space;10&space;\times&space;13^1&space;&plus;&space;7&space;\times&space;13^0" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;1&space;\times&space;13^2&space;&plus;&space;10&space;\times&space;13^1&space;&plus;&space;7&space;\times&space;13^0" title="\large 1 \times 13^2 + 10 \times 13^1 + 7 \times 13^0" /></a>.

- **Solution:**
   - A **`brute force approach`** might be to:
       1. Convert the input to a **`unary representation`**.
      2.  And then group the 1s as multiples of <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;b_2,&space;(b_2)^2,&space;(b_2)^3" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;b_2,&space;(b_2)^2,&space;(b_2)^3" title="\large b_2, (b_2)^2, (b_2)^3" /></a>, etc.
   - For example, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;(102)_3&space;=&space;(11111111111)_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;(102)_3&space;=&space;(11111111111)_1" title="\large (102)_3 = (11111111111)_1" /></a>.
   - To convert to base 4, there are: (1) `two groups of 4` and (2) `with three 1s remaining` --> so the result is <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;(23)_4" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;(23)_4" title="\large (23)_4" /></a>.
   - <u>Disadvantage 1</u>: this solution is hard to implement.
   - <u>Disadvantage 2</u>: this solution has terrible time and space complexity.\
&nbsp;
- **Correct solution**: 
  - The insight to a good algorithm is the fact that all languages have an integer type, which supports mathematical operations like `multiply`, `add`, `divide`, `modulus`, etc.
  - *These operations make the conversion much easier*.\
  &nbsp;
  - Specifically, we can convert a string in base <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;b_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;b_1" title="\large b_1" /></a> to **integer type** using a **`sequence of multiply and adds`**.
  - Then we can convert that **integer type** to a string in base <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;b_2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;b_2" title="\large b_2" /></a> using a **`sequence of modulus and division operations`**.\
  &nbsp;
  - For example, for the string **"615"**, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;b_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;b_1" title="\large b_1" /></a> = 7 and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;b_2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;b_2" title="\large b_2" /></a> = 13, then the integer value, expressed in decimal is **"306"**.
  - The least significant digit of the result `306 mod 13 = 7`.
  - And we continue with `306/13 = 23`.
  - The next digit is `23 mod 13 = 10`, which we denote by `'A'`.
  - We continue with `23/13 = 1`.
  - Since `1 mod 13 = 1` and `1/13 = 0`, the final digit is `1`, and the overall result is **"1A7"**.

> Since the conversion algorithm is naturally expressed in terms of smaller similar **`subproblems`**, it is natural to implement it using recursion.

```java
public static String convertBase(String numAsString, int b1, int b2) {
	boolean isNegative  = numAsString.startsWith("-");
	int numAsInt = 0;
	for(int i = (isNegative ? 1 : 0); i < numAsString.length(); ++i) {
		numAsInt *= b1;
		numAsInt += Character.isDigit(numAsString.charAt(i)) 
					? numAsString.charAt(i) - '0'
					: numAsString.charAt(i) - 'A' + 10;
	}
	return (isNegative ? "-" : "") 
		+ (numAsInt == 0 ? "0" : constructFromBase(numAsInt, b2));
}

private static String constructFromBase(int numAsInt, int base) {
	return numAsInt == 0
	? ""
	: constructFromBase(numAsInt / base, base) +
	 (char)(numAsInt % base >= 10 ? 'A' + numAsInt % base - 10 
								  : '0' + numAsInt % base);
}
```
- The time complexity is ***O(n(1 + log_b2(b1))),*** where *n* is the <u>length</u> of *s*.
1. First, we perform ***n*** multiply-and-adds to get ***x*** from ***s***.
2. Then we perform <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;log_{b2}(x)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;log_{b2}(x)" title="\large log_{b2}(x)" /></a> multiply and adds to get the result.
   - The value *x* is upper bounded by <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;b_1^n" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;b_1^n" title="\large b_1^n" /></a>.
   - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;log_{b2}(b_1^{n})&space;=&space;nlog_{b2}(b1)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;log_{b2}(b_1^{n})&space;=&space;nlog_{b2}(b1)" title="\large log_{b2}(b_1^{n}) = nlog_{b2}(b1)" /></a>.

## 7.3 Compute the Spreadsheet Column Encoding
- Spreadsheets often use an **`alphabetical encoding`** of the **`successive columns`**.
- Specifically, columns are identified by 
    - **"A"**, **"B"**, **"C"**, ..., **"X"**, **"Y"**, **"Z"**.
    - **"AA"**, **"AB"**, ..., **"ZZ"**.
    - **"AAA"**, **"AAB"**, .....\
&nbsp;
- Implement a function that converts a **`spreadsheet column id`** to a **`corresponding integer`**, with "A" corresponding to 1.
- For example,
    - You should return **4** for **"D"**.
    - You should return **27** for **"AA"**.
    - You should return **702** for **"ZZ"**.

> <u>Hint</u>: There are 26 letters in ["A", "Z"], and each can be mapped to an integer.
```java
public static int ssDecodeColID(final String col) {
	int result = 0;
	for(int i = 0; i < col.length(); ++i) {
		char c = col.charAt(i);
		result = result * 26 + c - 'A' + 1;
	}
	return result;
}
```
- The **`time complexity`** is ***O(n).***

## 7.4 Replace and Remove
> Consider the following two rules that are applied to an array of characters.
- Replace each 'a' by two 'd's.
- Delete each entry containing a 'b'.

> For example, applying these rules to the array **<a,c,d,b,b,c,a>** results in the array **<d,d,c,d,c,d,d>**.
- **<u>Note 1:</u>** Specifically, along with the array, you are provided an **integer-valued size**.
   - Size denotes the **`number of entries`** of the array that the operation is to be applied to.
   - You do not have to worry preserving about subsequent entries.
   - For example, if the array is **<a, b, a, c, []>** and the size is **4** --> then you can return **<d,d,d,d,c>**.
- **<u>Note 2:</u>** You can assume there is enough space in the array to hold the final result.

> *Hint:* Consider performing multiple passes on *s*.
- **Solution:** 
  - <u>Library array implementations</u> often have methods for:
      - Inserting into a specific location (all later entries are *`shifted to the right`*, and the *`array is resized`*).
      - Deleting from a specific location (all later entries are *`shifted left`*, and the *`size of the array is decremented`*).
   - If the input array had such methods, we could apply them-however, the ***time complexity*** would be ***O(n^2),*** where *n* is the ***array's length***.
   - The reason is that **`each insertion and deletion from the array`** would have ***O(n)*** time complexity.\
   &nbsp;\
   &nbsp;
   - This problem is trivial to solve in ***O(n)*** times if we write result to a new array --> 
      1. We skip 'b's.
      2. Replace 'a's by two 'd's.
      3. Copy over all other characters.
   - However, this entails ***O(n)*** additional space.\
   &nbsp;
   1. <u>If there are no 'a's</u>, we can implement the function `without allocating additional space` with `one forward iteration`.
      - This is done by skipping 'b's and copying over the other characters.\
      &nbsp;
   2. <u>If there are no 'b's</u>, we can implement the function `without allocating additional space` with `one backward iteration`..
      - First, we compute the final length of the resulting string, which is the (1) **`length of the array`** plus the (2) **`number of 'a's`**.
      - We can then write the result, character by character, starting from the `last character`, working our way *backwards*.
      - For example, suppose the array is **<a,c,a,a,[],[],[]>**, and the specified size is 4.
          - Our algorithm updates the array to **<a,c,a,a,[],d,d>**.
          - The next update is **<a,c,a,d,d,d,d>**.
          - Followed by **<a,c,c,d,d,d,d>**.
          - And finally **<d,d,c,d,d,d,d>**.\
      &nbsp;
      3. <u>If there is are more 'b's than 'a's</u>,  the number of valid entries will decrease.\
      &nbsp;
      4. <u>If there are more 'a's than 'b's</u>, the number will increase.

```java
public static int replaceAndRemove(int size, char[] s) {
	// Forward iteration: remove 'b's and count the number of 'a's.
	int writeIdx = 0, aCount = 0;
	for(int i = 0; i < size; ++i) {
		if(s[i] != 'b') s[writeIdx++] = s[i]
		if(s[i] == 'a') ++aCount;
	}

	// Backward Iteration: replace 'a's with 'dd's starting from the end.
	int curIdx = writeIdx - 1;
	writeIdx = writeIdx + aCount - 1;
	final int finalSize = writeIdx + 1

	while(curIdx >= 0) {
		if(s[curIdx] == 'a') {
			s[writeIdx--] = 'd';
			s[writeIdx--] = 'd';
		}
		else s[writeIdx--] = s[curIdx];
		--curIdx; 
	}
	return finalSize;
}
```

***
	Conclusion
1. The forward and backward iterations each take ***O(n)*** time, so the total time complexity is ***O(n).***
2. No additional space is allocated.

## 7.5 Test Palindromicity
> For the purpose of this problem, define a palindromic string to be a string which when all the **`nonalphanumeric are removed`** it reads the same front to back **`ignoring case`**.
- For example, 
   - **Palindromic:** "A man, a plan, a canal, Panama".
   - **Palindromic:** " Able was I, ere I saw I saw Elba!".
   - **NonPalindromic:** "Ray a Ray".\
&nbsp;
- The naive approach is to:
     - Create a **`reversed version of s`**.
     - Compare it with s.
     - Skipping nonalphanumeric characters.
- This requires additional space proportional to the length of s.
- We do not need to create the reverse - rather, we can get the effect of the reverse of *s* by traversing *s* from right to left.
     - Specifically, we use **<u>two indices</u>** to traverse the string --> one forwards and and the other backwards.
     - Skipping alphanumeric characters.
     - Performing case-insensitive comparison on the alphanumeric characters.
     - We return **<u>false</u>** as soon as there is a **<u>mismatch</u>**.
     - If the **`indices cross`**, we have verified **`palindromicity`**.

```java
public static boolean isPalindrome(String s) {
	// i moves forward, and j moves backward.
	int i = 0, j = s.length() -1;
	while(i < j) {
		// i and j both skip non-alphanumeric characters.
		while(!Character.isLetterOrDigit(s.charAt(i)) && i < j) ++i;
		while(!Character.isLetterOrDigit(s.charAt(i)) && i < j) --j;
		if(Character.toLowerCase(s.charAt(i++)) != Character.toLowerCase(s.charAt(j--))) return false;
	}
	return true;
}
```
- We spend ***O(1)*** per character, so the time complexity is ***O(n),*** where *n* is the length of *s*.

## 7.6 Reverse All The Words in a Sentence
> Given a string containing a set of words separated by whitespace, we would like to transform it to a string in which the words appear in the reverse order.
- For example,
   - **"Alice likes Bob"** --> **"Bob Likes Alice"**.
- ***Hint:*** It is difficult to solve this with one pass.
- ***Solution:*** The code for computing the position for each character in the final result in a single pass is intricate.
    - <u>For the special case</u> where each word is a <u>single character</u>, the desired result is simply the reverse of *s*.
    - <u>For the general case</u>, reversing *s* gets the **`words`** to their **`correct relative positions`**.
       - However, for words that are **`longer than one character`**, their **`letters`** appear in **`reverse order`**.
       - This situation can be corrected by reversing the individual words.

> For example, **"ram is costly"** reversed yields **"ylsoc si mar"**. 
> > We obtain the final result by reversing each word to obtain **"costly is ram"**.

```java
public static void reverseWords(char[] input) {
	// Reverses the whole string first.
	reverse(input, 0, input.length);
	int start = 0, end;
	while((end = find(input, ' ', start)) != -1) {
		reverse(input, start, end);
		start = end + 1;
	}
	// Reverse the last word.
	reverse(input, start, input.length);
}

public static void reverse(char[] array, int start, int stopIndex){
if(start >= stopIndex) return;

int last = stopIndex - 1;
for(int i = start; i <= start + (last - start) / 2; i++) {
	char tmp = array[i];
	array[i] = array[last - i + start];
	array[last - i + start] = tmp;
}
}

public static int find(char[] array, char c, int start) {
	for(int i = start; i < array.length; i++)
		if(array[i] == c) return i;
	return -1;
}
```
***
	Conclusion
- Since we spend ***O(1)*** per character, the <u>time complexity</u> is ***O(n),*** where ***n*** is the length of the string.
- If strings are **`mutable`**, we can perform the computation in place, i.e., the <u>additional space complexity</u> is ***O(1).*** 
- If strings **`cannot be changed`**, the <u>additional space complexity</u> is ***O(n),*** since we need to create a new string of length *n*.

## 7.7 Compute all Mnemonics for a Phone Number
![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cE3OSWAjIVF3KQaW1O5je3FGZ0j_tGr0Zt04J8pGmYtnNs9XxA2LEekH1X3_swm-dABbD38Bq4cLzjbclkgS2ohVbzHScYWlS9EBSXnQGv537EDzl-Y42Z1p7V5stkLu_PKRF2Y92vNx2312QQOzOb=w358-h414-no?authuser=0)

- Each **`digit`**, <u>apart from 0 and 1,</u> in a phone keypad corresponds to **`one of three or four letters of the alphabet`**.

> Since words are easier to remember than numbers, it is natural to ask if a 7 or 10-digit phone number can be represented by a word.
> - For example,
>    - **"2276696"** corresponds to both ***"ACRONYM"*** as well as ***"ABPOMZN".***

> Write a program which:
 >  1. Takes as input a phone number, specified as a <u>string of digits</u>.
 >  2. Returns ***all possible character sequences*** that correspond to the phone number.

> - The cell phone keypad is specified by a mapping that takes a digit and returns the corresponding set of characters.
> - The character sequences do not have to be legal words or phrases.

 -  **Solution**:  
    - For a **`7 digit phone number`**, the ***brute force***approach is to --> form **`7 ranges of characters`**, one for each digit.
    - For example, if the number is **"2276696"** then the ranges are **'A-C', 'A-C', 'P-S', 'M-O', 'M-O', 'W-Z', 'M-O'**.
    - We use 7 nested for loops where the iteration variables correspond to the 7 ranges to enumerate all possible mnemonics.

