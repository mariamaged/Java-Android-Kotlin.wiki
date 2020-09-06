# Elements of Programming Interviews - Primitive Types
> Variables come in **types**:
> - A type is a <u>classification of data</u> that spells out <u>possible values</u> for that type and the <u>operations</u> that can be performed on it.
> - A type can be:
>    - Provided by the language.
>    - Defined by the programmer.
> - Many languages provide types for:
>     - Boolean.
>     - Integer.
>     - Character.
>     - Floating point data.
> - Often, there are multiple integer and floating point types, depending on **`signedness`** and **`precision`**.
>    - The width of these types is the **`number of bits of storage`** a corresponding variable takes in **`memory`**.
>    - For example, most implementations of 	`C++` use 32 or 64 bits for an int.
>    - In `Java`, an int is always 32 bits.

#### *Primitive types boot camp*
- Writing a program to count the number of bits that are <u>set to 1</u> in an integer is a good way to get up to speed with primitive types.
- The following program tests bits one-bit-at-a-time starting with the <u>least-significant bit</u>.
- It illustrates:
    - **Shifting**.
    - **Masking**.
    - **How to avoid hard-coding the size of the integer word**.
```java
public static short countBits(int x) {
	short numBits = 0;
	while(x != 0) {
		numBits += (x & 1);
		x >>>= 1;
	}
	return numBits;
}
```
- Since we perform **O(1)** computation per bit, the complexity is **O(n)** where *n* is the <u>number of bits</u> in the integer word.
- **<u>Note:</u>**  by definition, the ***time complexity*** is for the ***worst case input***, which for example is the word --> `(111...11)2`.
   - In the ***best case scenario***, the time complexity is O(1), e.g., if the input is 0.

#### *Know your primitive types*
1. Be very familiar with the bit-wise operators such as:  
    - 6 & 4.
    - 1 | 2.
    - 8 >> 1.
    - -16 >>> 2.
    - 1 << 10.
    - ~0.
    - 15^x.
2. Know the **`constants`** denoting the `minimum` and `maximum` values for numeric types.
    - Integer.MIN_VALUE.
    - Float.MAX_VALUE.
    - Double.SIZE.
    - Boolean.TRUE.
3. Know the `box-types`, especially the <u>factories</u>, e.g.,
    - **Double.valueOf("1.23")**.
    - **Boolean.valueOf(true)**.
    - **Integer.parseInt("42")**.
    - **Float.toString(-1.23)**.
4. Prefer the `box-type` <u>static methods</u> for <u>comparing values</u>, e.g.,
   - **Double.compare(x, 1.23) == 0**.
   - Rather than x == 1.23.
   - These methods are more resilient to `floating point values like infinity, negative infinity, NaN`.
5. The key methods in **Math** are:
    - **abs(-34.5)**.
    - **ceil(2.17)**.
    - **floor(3.14)**.
    - **min(x, -4)**.
    - **max(3.14, y)**.
    - **pow(2.71, 3.14)**.
    - **sqrt(225)**.
6. Understand the limit of autoboxing.
     - Why **`Character[] c = new char[] {'a', 'b'}`**.
6. Know how to interconvert integers, characters and strings, e.g.,
    - **Character.getNumericValue(x)** to convert a digit character to an integer.
    - **String.valueOf(123)** to convert an integer to a string, etc.
7. The key method in **Random** are:
    - **nextInt(16)**.
    - **nextInt()**.
    - **nextBoolean()**.
    - **nextDouble()** which returns a value in [0,1]).

### 5.1 Computing the parity of a word
- That parity of a binary word is **`1`** if the <u>number of 1s</u> in the word is **`odd`**.
   - Otherwise, it is **`0`**.
> For example,
>  - The parity of `1011` is `1`.
>  - The parity of `10001000` is `0`.
- **Usage:** parity checks are used to detect single bit errors in ***data storage and communication***.

> **Question:** How would you compute the parity of a very large number of 64-bit words?

> **Solution:** The brute-force algorithm iteratively tests the value of each bit while tracking the number of 1s seen so far.
>   - Since we only care if the number of 1s is even or odd, we can store the number modulo 2.

> **Time complexity:** O(n), where n is the word size.
```java
public static short parity(long x) {
	short result = 0;
	while(x != 0) {
		result ^= (x & 1);
		x >>>= 1;
	}
	return result;
}
```
- In the following algorithm, we will erase the `lowest set bit in a word in a single operation`.
   - This can be used to improve the performance in the best and average cases.
- Let *k* be the number of bits set to 1 in a particular word.  
   - For example, for 10001010, *k = 3*.
   - Then time complexity of the algorithm above is *O(k)*.

```java
public static short parity(long x) {
	short result = 0 ;
	while(x != 0) {
		result ^= 1;
		x &= (x - 1);
	}
}
```

#### *Caching of parity*
> Clearly, we cannot cache the parity of every 64-bit integer- we would need 2^64 bits of storage, which is of the order of ten trillion exabytes.
- However, when computing the parity of a collection of bits, it does not matter how we group these bits.
   - The computation is **`associative`**.
- Therefore, we can compute the parity of a 64-bit integer by grouping its bits into four nonoverlapping 16 bits subwords, computing the **`parity of each subwords`**, and then computing the parity of these <u>four subresults</u>.
