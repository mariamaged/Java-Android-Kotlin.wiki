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
  - We choose 16 since **`2^16 = 65536`** is relatively easy, which makes it feasible to **`cache the parity`** of all 16-bit words using an array.
  - Furthermore, since 16 evenly divides 64, the code is simpler than if we were to 10 bit subwords.

#### Illustrating the approach
> By using a lookup table for 2-bit words.
> >The cache is **\<0,1,1,0>**- these are the parities of **(00), (01), (10), (11) respectively**.
> - To compute the parity of (11001010) we would compute the parities of (11), (00), (10), (10).
> - By table lookup we see these are 0, 0, 1, 1 respectively, so the final result is the parity of 0,0,1,1 which is 0.

	The methodology
- To loop up the parity of the first two bits in **(11101010)**, we right shift by 6, to get **(00000011)** and use this as an <u>index into the cache</u>.
- To look up the parity of next two bits, i.e., **(10)**, we right shift by 4, to get **(10)** in the two-least significant bit places.
  - `The right shift does not remove the leading (11)-it results in (00001110)`.
  - We cannot index the cache with this, it leads to an ***out-of-bounds access***.
  - To get the last two bits after the right shift by 4, we <u>bitwise-AND (00001110) with (00000010)</u>.
  - The is the mask used to extract the last 2 bits.
  - The result is **(00000010)**.

```java
public static short parity(long x) {
	final int WORD_SIZE = 16;
	final int BIT_MASK = 0xFFFF;
	return (short) (
		precomputedParity[(int)((x >>> (3 * WORD_SIZE)) & BIT_MASK)] ^
		precomputedParity[(int)((x >>> (2 * WORD_SIZE)) & BIT_MASK)] ^
		precomputedParity[(int)((x >>> WORD_SIZE) & BIT_MASK)] ^
		precomputedParity[(int)(x & BIT_MASK)]);
}
```
- The time complexity is a function of the size of the keys used to index the lookup table.
- Let:  
    - **L** be the width of the words for which we cache the results.
    - **n** the word size.
- Since there are ***n/L terms***, the time complexity is ***O(n/L),*** assuming:
   1. Word-level operations, such as shifting, take O(1) time.
   2. This does not include the time for initialization of the lookup table.

#### *XOR*
- The XOR of two bits is:
   1. `0` if both bits are `0` or both bits are `1`.
   2. `1` otherwise.
- XOR has the property of being ***associative***, as well as ***commutative*** --> <u> the order in which we perform the XORs does not change the result.
- The XOR of a group of bits is its parity.
  - We can exploit this fact to use the CPU's word-level XOR instruction to process multiple bits at a time.\
&nbsp;
- For example, the parity of **<b63, b62, ..., b3, b2, b1>** equals the parity of the XOR of **<b63, b62, ...b32>** and **<b31, b30, ..., b0>**.
- The XOR of these two 32-bit values can be computed with a single shift and a single 32-bit XOR bit instruction.\
&nbsp;
> We illustrate the approach with an 8-bit word.
- The parity of **(11010111)** is the same as as the parity of **(1101)** XORed with **(0111)**, i.e., **(1010)**.
- This, in turn, is the same as the parity of **(10)** XORed with **(10)**, i.e., of **(00)**.
- The final result is the XOR of **(0)** and **(0)**, i.e., **(0)**.
- **Note:** 
    1. The first XOR yields **(11011010)** [only the last 4 bits are relevant going forward].
    2. The second XOR yields **(11101100)** [only the last 2 bits are relevant].
    3. The third XOR yields **(10011010)** [the last bit is the result, and to extract it we have to bitwise-AND with (00000001)].

```java
public static short priority(long x) {
	x ^= x >>> 32;
	x ^= x >>> 16;
	x ^= x >>> 8;
	x ^= x >>> 4;
	x ^= x >>> 2;
	x ^= x >>> 1;
	return (short)(x & 0x1);
}
```
- The time complexity is ***O(log n),*** where *n* is the word size.
- Note that we could have combined caching with word-level operations, e.g., by doing a lookup once we get to 16 bits.\
&nbsp;
- The actual runtimes depend on the input data  --> 
   - The refinement of the brute-force algorithm is **`very fast`** on <u>sparse inputs</u>.
  - However, for <u>random inputs</u>, the refinement of the brute force is **`roughly 20% faster`** than the brute-force algorithm.

## 5.2 Swap Bits
> There are a number of ways in which bit manipulations can be accelerated.
- For example,
    1. **x & (x - 1)** clears the lower set bit in x.
    2. **x & ~(x - 1)** extracts the lowest set bit of x.
- Here are a few examples, 
    - 16&(16-1) = 0 --> 10000&(01111) = 00000.
    - 11 & (11-1) = 10 --> 1011&(1010) = 1010.
    - 20&(20-1) = 16 --> 10100&(10011) = 10000.\
    &nbsp;
    - 16&~(16-1) = 16 -->10000&~(01111) = 10000&(10000) = 10000.
    - 11&~(11-1) = 1 --> 1011&~(1010) = 1011&(0101) = 0001.
    - 20&~(20-1) = 4 --> 10100&~(10011) = 10100&(01100) = 00100.\
&nbsp;
- A 64-bit integer can be viewed as an array of 64 bits, with the bit at index 0 corresponding to the least significant bit (LSB) 