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