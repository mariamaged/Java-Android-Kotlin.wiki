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

## 5.1 Computing the parity of a word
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
    - 16&\~(16-1) = 16 -->10000&\~(01111) = 10000&(10000) = 10000.
    - 11&\~(11-1) = 1 --> 1011&\~(1010) = 1011&(0101) = 0001.
    - 20&\~(20-1) = 4 --> 10100&\~(10011) = 10100&(01100) = 00100.\
&nbsp;
- A 64-bit integer can be viewed as an array of 64 bits, with the bit at index 0 corresponding to the least significant bit (LSB), and the bit at index 63 corresponding to the most significant bit (MSB).
    - Implement code that takes **`as input`** a 64-bit integer and swaps the bits at indices *i* and *j*.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/duQ5G1F26nrBeqtFpVXdoL_dSMq7rdghSDp7njF4fU4e1hNY1NS5N0BFn_MwaCn37YDvjZISQZVf)
- **Solution:**
   - A `brute-force approach` would be to use `bitmasks` to extract the *i*th and *j*th bits, *saving them to local variables*.
   - Consequently, (1) write the saved *j*th bit to index *i* and (2) write the saved *i*th bit to index *j*, using a combination of ***bitmasks*** and ***bitwise operations***.\
&nbsp;
- The brute-force works generally, e.g., if we were swapping **<u>objects</u>** stored in an array. 
- However, since a *`bit`* can *`only take two values`*, we can do a little better.
   1. Specifically, we first test if the bits to be swapped differ.
      - If they do not, the swap does not change the integer.
      - If the bits are different, swapping them is the same as *`flipping their individual values`*.

> Overall, the resulting code is slightly more succinct and efficient than the brute approach.
```java
public static long swapBits(long x, int i, int j) {
	// Extract the i-th and j-th bits, and see if they differ.
	if(((x >>> i) & 1) != ((x >>> j) & 1)) {
		// i-th and j-th bits differ. We will swap by flipping their values.
		// Select the bits to flip with bitMask. 
		// Since x^1=0 when x=1 and 1 when x=0.
		// We can perform the flip XOR.
		long bitMask = (1L << i) | (1L << j);
		x ^= bitMask;
	}
	return x;
}
```
- The time complexity is **O(1)**, <u>independent</u> of the <u>word size</u>.

## 5.3 Reverse Bits
- Write a program that takes a **64-bit word** and returns the 64-bit word consisting of the bits of the input word in `reverse order`.
- For example, if the input is alternating 1s and 0s, i.e., **(1010...10)**, the output should be alternating 0s and 1s, i.e., **(0101...01)**.\
&nbsp;
- **Solution:** 
   - If we need to perform this operation just once, there is a `simple brute force algorithm`.
   - Iterate through the **`32 least significant bits`** of the input.
   - And **`swap each with the corresponding most significant bit`**, using, for example, the approach in Solution 5.2 on the preceding page.\
&nbsp;
- To implement reverse when the operation is to be performed ***repeatedly***, we look more carefully at the <u>structure of the input</u>, with an eye towards using a <u>cache</u>.
- Let the input consist of the **`four 16-bit words`** <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;y_3,&space;y_2,&space;y_1,&space;y_0" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;y_3,&space;y_2,&space;y_1,&space;y_0" title="\large y_3, y_2, y_1, y_0" /></a>, with <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;y_3" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;y_3" title="\large y_3" /></a> holding the most significant bits.
   - Then the 16 least significant bits in the reverse comes from <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;y_3" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;y_3" title="\large y_3" /></a>.
   - To be precise, these bits appear in the ***reverse order*** in which they do in <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;y_3" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;y_3" title="\large y_3" /></a>.
   - For example, if <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;y_3" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;y_3" title="\large y_3" /></a> is **(1110000000000001)**, then the 16 LSBs of the result are **(1000000000000111)**.\
&nbsp;
- Similar to computing parity, a very fast way to reverse bits for 16-bit words when we are performing many reverses is to **`build an array based lookup-table A`** such that for every 16-bit number *y*, *A[y]* holds the `bit-traversal` of *y*.
   - We can then form the reverse of *x* with the reverse of <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;y_0" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;y_0" title="\large y_0" /></a> in the most significant bit positions -->
      - Followed by the reverse of <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;y_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;y_1" title="\large y_1" /></a>.
      - Followed by the reverse of <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;y_2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;y_2" title="\large y_2" /></a>.
      - Followed by the reverse of <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;y_3" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;y_3" title="\large y_3" /></a>.

***

    Illustrating the approach
  - **8-bit words**.
  - **2-bit lookup table keys**.
  - The table is rev = <(00), (10), (01), (11)>.
  - If the input is **(10010011)**.
  - Its reverse is -->
     1. rev(11).
     2. rev(00).
     3. rev(01).
     4. rev(10).
- Th result is **(11001001)**.
```java
public static long reverseBits(long x) {
	final int WORD_SIZE = 16;
	final int BIT_MASK = 0xFFFF;
	return precomputedReverse[(int)(x & BIT_MASK)] << (3 * WORD_SIZE) |
	precomputedReverse[(int)((x >>> WORD_SIZE) & BIT_MASK)] << (2 * WORD_SIZE) |
	precomputedReverse[(int)((x >>> (WORD_SIZE * 2)) & BIT_MASK)] << WORD_SIZE |
	precomputedReverse[(int)((x >>> (WORD_SIZE * 3)) & BIT_MASK)];
}
```
- The time complexity is identical to that of Solution 5.1 -->
    - **O(n/L)** for `n-bit integers` and `L-bit cache keys`.

## 5.4 Find a Closest Integer with the Weight
- Define the *weight* of a **`nonnegative integer x`** to be the **`number of bits that are set to 1`** in its binary representation.
   - For example, since **92** in base-2 equals <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;(1011100)_2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;(1011100)_2" title="\large (1011100)_2" /></a>, the weight of 92 is **4**.\
&nbsp;
- Write a program which takes as input a nonegative integer *x* and returns a number *y* which is:
     1. Not equal to *x*.
     2. Has the same weight as *x*.
     3. Their differences **|y-x|** is as small as possible.
     4. You can assume *x* is not *0*, all *1*s.\
&nbsp;
- **Solution:**  
    - A **`brute force`** solution might be to try all integers *x-1*, *x+1*, *x-2*, x+2*,..., stopping as soon as we encounter one with the same weight as *x*.
    - `This performs very poorly on some inputs`.

> One way to see this is to consider the case where x = 2^3 = 8.
> > The only numbers with a weight of 1 are powers of 2.
> - Thus, the algorithms will try the following sequence: 7, 9, 6, 10, 5, 11, 4.
> - And then stopping 4 (since its weight is the same as 8's weight).
>  - The algorithms tries 2^(3-1) numbers smaller than 8, namely 7, 6, 5, 4.
>   - And 2^(3-1) - 1, namely, 9, 10, 11.

> Suppose x = 2^30.
> - The power of 2 nearest to 2^30 is 2^29.
> - Therefore, this computation will evaluate the weight of all integers:
>   - Between 2^30 and 2^29.
>   - Between 2^30 and 2^30 + 2^29 -1.

- Heuristically, it is natural to focus on the the **LSB** of the input, specifically, to *`swap the LSB with the rightmost bit that differs from it`*.
   - This yields the correct result for some inputs, e.g., for <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;(10)_2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;(10)_2" title="\large (10)_2" /></a>, it returns <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;(01)_2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;(01)_2" title="\large (01)_2" /></a>, which is the closest possible.
   - <u>However, more experimentation shows this heuristic does not work generally</u>.
   - For example, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;(111)_2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;(111)_2" title="\large (111)_2" /></a> (7 in decimal) returns <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;(1110)_2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;(1110)_2" title="\large (1110)_2" /></a> which is 14 in decimal.
   - However, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;(1011)_2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;(1011)_2" title="\large (1011)_2" /></a> (11 in decimal) has the same weight and is closer to 7).\
&nbsp;
- A little math leads to the correct approach.
   - Suppose we `flip` the bit at index ***k1*** and `flip` the bit at index ***k2***, ***k1>k2***.
   - Then the ***absolute value*** of the ***difference*** between the original integer and the new integer is <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;2^{k1}&space;-&space;2^{k2}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;2^{k1}&space;-&space;2^{k2}" title="\large 2^{k1} - 2^{k2}" /></a>.
   - To <u>minimize this</u>, we should:
       - Make *k1* as small as possible.
       - And *k2* as close to *k1*.
    - Since we must preserve the weight, the bit at index *k1* has to be different from the bit in *k2* ( <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;k1&space;\neq&space;k2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;k1&space;\neq&space;k2" title="\large k1 \neq k2" /></a>), otherwise the flips lead to an integer with different weight.
      - This means the ***smallest*** k1 can be is the ***rightmost bit*** that's different from the LSB.
      - And *k2* must be the ***very next bit***.
      - `In summary, the correct approach is to swap the two rightmost consecutive bits that differ`.

```java
static final int NUM_UNSIGN_BITS = 63;

public static long closestIntSameBitCount(long x) {
	// x is assumed to be non-negative so we know the leading bit is 0.
	// We restrict to our attention to 63 LSBs.
	for(int i = 0; i < NUM_UNSIGN_BITS -1 ; ++i) {
		if(((x >>> i) & 1) != ((x >>> (i + 1)) & 1))) {
			x ^= (1L << i) | (1L << (i + 1)); // Swaps bit-i and bit-(i+1).
			return x;
		}
	}
	// Throw error if all bits of x are 0 or 1.
	throw new IllegalArgumentException("All bits are 0 or 1");
}
```
- The time complexity is ***O(n),*** where *n* is the integer width.

## 5.5 Compute x x y without Arithmetical Operators
> **Short ancedote:**
>   - Sometimes the processors used in *ultra low-power devices* such <u>hearing aids</u> do not have dedicated hardware for performing multiplication.
>      - A perform that needs to perform multiplication must do explicitly using ***`lower-level primitives.`***

- Write a program that multiples two non-negative integers.
- The only operators you are allowed to use are:
    - Assignment.
    - The bitwise operators **>>, <<, |, &, ~, ^**.
    - Equality checks and boolean combinations thereof.
- You may use loops and functions that you write yourself.
   - These constraints imply, for example, that you cannot use increment or decrement, or test if x < y.\
&nbsp;
- **Solution:**
   - A **`brute-force approach`** would be to perform **<u>repeated addition</u>**, i.e., initialize the result to 0 and then add *x* to it *y* times.
   - For example, to form 5 x 3, we would start with 0 and repeatedly add 5, i.e., form 0 + 5, 5 + 5, 10 + 5.
   - <u> Problem 1:</u> The time complexity is very high- as much as ***O(2^n),*** where *n* is the number bits in the input.
   - <u> Problem 2:</u> It still leaves open the problem of adding numbers without the presence of an add instruction.\
&nbsp;
- **Correct solution:** 
   - The algorithm taught in grade school for decimal multiplication `does not use repeated addition`.
   - It uses (1) `shift` and (2) `add` to <u>achieve a much better time complexity.
   - We can do the same with binary numbers- to multiply *x* and *y* we:
       - Initialize the result to 0.\
       &nbsp;
       - Iterate through the bits of *x*, adding <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;2^xy" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;2^xy" title="\large 2^xy" /></a> to the result if the *k*th bit of *x* is 1.
       - The value <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;2^xy" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;2^xy" title="\large 2^xy" /></a> can be computed by ***left-shifting*** *y* by *k*.\
       &nbsp;
       - Since we cannot use add directly, we must implement it.
       - We apply the grad-school algorithm for addition to the binary case, i.e., <u>compute the sum bit by bit</u>, and "rippling" the carry along.


> As an example, we show how to multiply 13 = (1101) and 9 = (1001) using the algorithm described above.
> 1. In the first iteration, since the LSB of 13 is 1, we set the result to (1001).
> 2. The second bit of (1101) is 0, so we move on to the third bit.
> 3. This bit is 1, so we shift (1001) to the left by 2 to obtain (100100).
> 4. Which we add to (1001) to get (101101).
> 5. The fourth and final bit of (1101) is 1, so we shift (1001) to the left by 3 to get (1001000).
> 6. Which we add to (101101) to get (1110101) = 117.

```java
public static long multiply(long x, long y) {
	long sum = 0;
	while(x != 0) {
		// Examines each bit of x.
		if((x & 1) != 0) 
			sum = add(sum, y);
	    x >>>= 1;
	    y <<= 1;
	}
	return sum;
}

private static long add(long a, long b) {
	long sum = 0, carryin = 0, k = 1, tempA = a, tempB = b;
	while(tempA != 0 || tempB != 0) {
		long ak = a & k, bk = b & k;
		long carryout = (ak & bk) | (ak & carryin) | (bk & carryin);
		sum |= (ak ^ bk ^ carryin);
		carryin = carryout << 1;
		k <<= 1;
		tempA >>>= 1;
		tempB >>>= 1;
	}
	return sum | carryin;
}
```

## 5.6 Compute x/y
> Given two positive positive integers, compute their quotient, using only the addition, subtraction, and shifting operators.
- **Solution:** A **`brute force`** is to **`iteratively subtract`** *y* from *x* until what remains is less than *y*.
   - The `number of such subtractions` is exactly the ***quotient***, *x/y*.
   - The ***remainder*** is the `term that's less than y`.\
   &nbsp;
   - The <u>time complexity</u> of the brute-force approach is <u>very high</u>, e.g., when y = 1 and x = 2^31 - 1, it will take 2^31 -1 in iterations.


> A better approach is to try and get more work done in each iteration.
- For example, we can compute the `largest k` such that:
    - <img src="https://render.githubusercontent.com/render/math?math=2^ky<=x">.
    - Subtract <img src="https://render.githubusercontent.com/render/math?math=2^ky"> from *x*, and add <img src="https://render.githubusercontent.com/render/math?math=2^k"> to the quotient.
- For example, if **x=(1011)(11)** and **y=(10)(2)**, then **`k=2`**, since <img src="https://render.githubusercontent.com/render/math?math=2^2 x 2 <= 11"> and <img src="https://render.githubusercontent.com/render/math?math=2^3x2 > 11">.
   - We subtract **(1000)(8)** from **(1011)(11)** to get **(11)(3)**.
   - Add <img src="https://render.githubusercontent.com/render/math?math=2^k = 2^2 = (100)"> to the quotient.
   - And continuing by updating *x* to **(11)(3)**.\
&nbsp;
- The **advantage** of using <img src="https://render.githubusercontent.com/render/math?math=2^ky"> is that it can be computed ***`efficiently`*** using ***`shifting,`*** and *x* is at least ***`halved in each iteration.`***
- <u>Time complexity</u>: if it takes *n* bits to represent *x/y*, there are <u>O(n) operations</u>.\
&nbsp;
> A better way to find the largest k in each iteration is to recognize that it keeps decreasing.
> - Therefore, instead of testing in each iteration whether 2^0y, 2^1y, 2^2y is less than or equal to x, after we `initially find the largest k` such that 2^ky <= x, in `subsequent iterations` we test 2^(k-1)y, 2^(k-2)y, 2^(k-3)y, with x. 

    Decomposing the previous question
- After setting the quotient to (100)(4), we continue with *x* = (11)(3).
- Now the largest *k* such that <img src="https://render.githubusercontent.com/render/math?math=2^ky <= (11)(3)">  is 0.
- So if we add <img src="https://render.githubusercontent.com/render/math?math=2^0 = 1"> to the quotient, which is now (101).
- We continue with (11)(3) - (10)(2) = (1)(1).
- Since (1) < y(2), we are done- the `quotient` is **(101)**, and `remainder` is **(1)**.
```java
public static long divide(long x, long y) {
	long result = 0;
	int power = 32;
	long yPower = y << power;
	while(x >= y) {
		while(yPower > x) {
		yPower >>>= 1;
		--power;
	}
	result += 1L << power;
	x -= yPower;
}
return result;
```

- In essence, the program applies the **`grade-school division algorithm`** to **`binary numbers`**.

## 5.7 Compute x^y
- Write a program that takes a double x and an integer y and returns x^y.
- You can ignore **underflow** and **overflow**.\
&nbsp;
- **Solution:**
   - First, assume *y* is *nonnegative*.
   - The **`brute force algorithm`** is to form <img src="https://render.githubusercontent.com/render/math?math=x^2 = x x x ">, then <img src="https://render.githubusercontent.com/render/math?math=x^3 = x^2 x x ">, and so on.
   - This approach takes **y-1 multiplications**, which is <img src="https://render.githubusercontent.com/render/math?math=O(2^n)">, where *n* is the **number of bits in the integer type**.\
&nbsp;
> The key to efficiency is to try and get more work done with each multiplication, thereby using fewer multiplications to accomplish the same result.
- For example, to compute <img src="https://render.githubusercontent.com/render/math?math=1.1^21">, instead of starting with 1.1 and multiplying by 1.1 20 times, we could multiply 1.1 by <img src="https://render.githubusercontent.com/render/math?math=1.1^2 = 1.21"> 10 times for a total of **`11 multiplications`**:
   1. One to compute <img src="https://render.githubusercontent.com/render/math?math=1.1^2">.
   2. 10 additional multiplications by 1.21.
> We can still do better by computing <img src="https://render.githubusercontent.com/render/math?math=1.1^3">, <img src="https://render.githubusercontent.com/render/math?math=1.1^4">, etc.
- When **y** is a power of **2**, the approach that uses fewest multiplications is **iterated squaring** --> <img src="https://render.githubusercontent.com/render/math?math=(x^2)^2 = x^4 = (x^4)^2 = x^8">.
- To develop an algorithm that works for <u>general</u> *y*, it is instructive to look at:
    - The binary representation of *y*.
    - As well as properties of exponentiation, specifically x^{y_0 + y_1}<img src="https://render.githubusercontent.com/render/math?math== x^{y_0}.x^{y_1} ">.\
&nbsp;
#### *Example*
- We begin with some small concrete instances, first assuming that **<u>y is nonnegative</u>**.
- For example, x^(1010) = x^{101 + 101} = x^(101) . x^(101) .
- Similarly, x^(101) = x^{100 + 1} = x^(100). x^(1).
- x^(100) = x^{10 + 10} = x^(10) .x^(10).\
&nbsp;
- ***Generalizing*** -->
   - If the least significant bit of y is `0`, the result is <img src="https://render.githubusercontent.com/render/math?math=(x^{y/2})^2">.
   - Otherwise, it is <img src="https://render.githubusercontent.com/render/math?math=x.(x^{y/2})^2">.
- `This gives the recursive algorithm for computing x^y when y is nonnegative`.
- The only change when *y* is negative is:
    1. Replacing *x* by *1/x*.
    2. Replacing *y* by *-y*.\
&nbsp;
- In the implementation below we replace the recursion with a ***while loop*** to avoid the ***overhead of function calls***.

```java
public static double power(double x, int y) {
	double result = 1.0;
	long power = y;
	if(y < 0) {
		power = -power;
		x = 1.0 / x;
	}
	while(power != 0) {
		if((power & 1) != 0) 
			result *= x;
		 x *= x;
		 power >>>=1;
	}
}
```
- The number of multiplications is ***at most twice the index of y's MSB***, implying an ***O(n)*** time complexity.

## 5.8 Reverse Digits
- Write a program which takes an integer and returns an integer corresponding to the digits of the input <u>written in reverse order</u>.
> For example,
> - The reverse of -314 is -413.
> - The reverse of 42 is 24.
- **Solution:** 
    - The **`brute-force approach`** is to convert the input to a **`string`**.
    - Then compute the reverse from the string by **`traversing it`** from **`back to front`**. 

> Closer analysis shows that we can avoid having to form a string.
#### *Example*
- Consider the input 1132.
   - The first digit of the result is 2, which we can obtain by taking the `input modulo 10`.
   - The remaining digits of the result are the reverse of 1132/10 = 113.\
&nbsp;
- ***Generalizing***, 
   - Let the input be `k`.
   - If `k >= 0`, then `k mod 10` is the `most significant digit` of the `result`.
   - And the `subsequent digits` are the `reverse` of `k/10`.
   - For general *k*, we:
       - **Record its sign**.
       - **Solve the problem for |k|**.
       - Apply the sign to the result.

```java
public static long reverse(int x) {
	long result = 0;
	long xRemaining  = Math.abs(x);
	while(xRemaining != 0) {
		result = result * 10 + xRemaining % 10;
		xRemaining /= 10;
	}
	return x < 0 ? - result : result;
}
```
- The <u>time complexity</u> is ***O(n)***, where *n* is the number of digits in *k*.

## 5.9 Check If a Decimal Integer is a Plaindrome
- A **`palindromic string`** is one which `reads` the `same` <u>forwards and backwards</u>.
- In this problem, you are to write a program which determines if the `decimal representation` of an `integer` is a `palindromic string`.\
&nbsp;
- For example, your program should return true for the inputs:
    - 0.
    - 1.
    - 7.
    - 11.
    - 121.
    - 333.
    - 2147447412.\
&nbsp;
> Write a program that takes an integer and determines if that integer's representation as a decimal string is a palindrome.
- **Solution:** 
   - First note that if the input is ***negative***, then its representation as a `decimal string` ***cannot be palindromic***, since it begins with a `-`.\
   &nbsp;
   - A **`brute force approach`** would be to:
       - Convert the input to a string.
       - And then iterate through the string, pairwise comparing digits starting from the least significant digit and the most significant digit.
       - Working inwards.
       - Stopping if there is a mismatch.
       - The `time and space complexity` are ***O(n),*** where *n* is the `number of digits in the input`.\
 &nbsp;
    - We can avoid the ***O(n)*** space complexity used by the string representation by directly extracting the digits from the input.
    - The `number of digits (n), where x is the integer` --> <img src="https://render.githubusercontent.com/render/math?math=\lfloor{log_10(x)}\rfloor"> + 1 .
    - Therefore,
        - **The least significant digit** --> x mod 10.
        - **The most significant digit** --> <img src="https://render.githubusercontent.com/render/math?math=x/10^{n-1}">.

> In the program below, we iteratively compare the most significant digit and the least significant digit, and then remove them from the input.
> - For example, if the input is **151751** -->
>     1. We would compare the leading and trailing digits, 1 and 1.
>     2. Since these are equal, we update the value to 5175.
>     3. The leading and trailing digits are equal, so we update to 17.
>     4. Now the leading and and trailing are `unequal`, so we return `false`.
> - If instead the number was **157751**, the final compare would be of 7 with 7, so we would return true.

```java
public static boolean isPalindromeNumber(int x) {
	if(x < 0) 
		return false;
	
	final int numDigits = (int)(Math.floor(Math.log10(x))) + 1;
	int msdMask = (int)Math.pow(10, numDigits - 1);
	for(int i = 0; i < (numDigits / 2); ++i) {
		if(x / msdMask != x % 10)
			return false;
		x %= msdMask; // Remove the most significant digit of x.
		x /= 10; // Remove the least significant digit of x.
		msdMask /= 100;		
	}
	return true;
}
```
- The <u>time complexity</u> is ***O(n).***
- The <u>space complexity</u> is ***O(1)***.
- Alternatively, we can use could use Solution 5.8 to reverse the digits in the number and see if it is unchanged.

## 5.10 Generate Uniform Random Numbers
> The problem is motivated by the following scenario.
>    - **Six friends** have to select a `designated driver` using a `single unbiased coin`.
>    - The process should be fair to everyone.

> How would you implement a **`random number generator`** that --> generates a **`random integer i`** between `a` and `b`, `inclusive`, given a random number generator that produces <u>zero or one</u> with <u>equal probability</u>?
>    - All values in [a, b] should be <u>equally likely</u>.

- **Solution:**
   - It is easy to produce a random integer between 0 and <img src="https://render.githubusercontent.com/render/math?math=2^i -1"> inclusive.
   - Concatenate *i* bits produced by the random number generator.\
   &nbsp;
   - For example, two calls to the random number generator will produce one of (00), (01), (10), (11).
   - These four possible outcomes encode the four integers 0,1,2,3, and all of them are equally likely.\
   &nbsp;
    - For the ***<u>general case</u>,*** first note that it is equivalent to produce a random integer between ***0*** and ***b-a***, inclusive, since we can simply add ***a*** to the ***result***.
    - If *b-a* is equal to <img src="https://render.githubusercontent.com/render/math?math=2^i -1">, for some *i*, then we can use the approach described before.\
    &nbsp;
    - If *b-1* is not in the form <img src="https://render.githubusercontent.com/render/math?math=2^i -1">, we find the ***smallest number*** of the form <img src="https://render.githubusercontent.com/render/math?math=2^i -1"> that is ***greater*** than *b-a*.
    - We generate an *i*-bit number as before.
    - This *i*-bit number may or may not lie between 0 and *b-a*, inclusive.
    1. If it is within this range, we return it - all such numbers are equally likely.
    2. If it is not within the range, we try again with *i* new random bits. We keep trying until we get a number within the range.

> For example, to generate a random number corresponding to a dice roll, i.e., `a number between 1 and 6`.
> 1. We begin by making three calls to the random number generator.
>    - Since 2^2 - 1 < (6 -1 ) <= 2^3 - 1.
> 2. If this yields one of (000), (001), (010), (011), (100), (101), we return 1 plus the corresponding value.
> 3. If the three calls yields one of (110), (111), we make three more calls.
> - Note that the the probability of having to try again is **2/8**, which is `less than half`.
> - Since successive calls are independent, the probability that we require  many attempts diminishes very rapidly.
>   - The probability of not getting a result in **10 attempts** is **(2/8)^10** which is less than one-in-a-million.

```java
public static int uniformRandom(int lowerBound, int upperBound) {
	int numberOfOutcomes  = upperBound - lowerBound + 1, result;
	do {
		result = 0;
		for(int i = 0; (1 << i) < numberOfOutcomes; ++i) 
			// zeroOneRandom() is the provided random number generator.
			result = (result << 1) | zeroOneRandom();
	}
	while(result >= numberOfOutcomes);
	return result + lowerBound;
}
```
- To analyze the <u>time complexity</u>, let **t = b - a + 1**.
- The `probability` that we `succeed on the first try` is **t/2^i**.
- Since 2^i is the smallest power of 2 greater than or equal to *t*, it ***must be less*** than *2t*.\
&nbsp;
- This implies that (t/2^i) > t/2t  = (1/2).
- Hence the probability that we do not succeed on the first try is 1-(t/2^i) < 1/2.