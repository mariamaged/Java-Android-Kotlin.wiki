# Java - Effective Chapter 9
## Item 57: Minimize the Scope of Local Variables
> The most powerful technique for minimizing the scope of a local variable is to declare it where it is `first used`.

- If a variable is declared before it is used, it is just clutter - one more thing to distract the reader who is trying to figure out what the program does.
  - By the time the variable is used, the reader might not remember the variable's type or initial value.
- Declaring a local variable prematurely can cause its scope not only to begin too early but also to end too late.
  - The scope of a local variable extends from the point where it is declared to the end of the enclosing block.
  - If a variable is declared outside of the block in which it is used, it remains visible after the `program exists that block`.
- **Nearly every local variable declaration should contain an initializer**.
  - If you don't have enough information to initialize a variable sensibly, you should postpone the declaration until you do.
  - One exception to this rule concerns **`try catch statements`**.
  - If a variable is initialized to an `expression` whose evaluation throws a `checked exception`, the variable must be initialized inside a try block.
  - If the value must be used outside of the try block, then it must be declared before the try block, where it cannot yet be "sensibly" initialized.
- **Keep methods small and focused**.

## Item 58: Prefer for-each loops to Traditional for Loops
![enter image description here](https://lh3.googleusercontent.com/bRK9v1zRsqVWLXdJHJHaf0ZLUUmed7yF3EmHq3wZ0ypaUj8TxUGMjtV5_mBXd6IkffFvse2TjIkG)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/LDRfK9_LYAJM68xzqZhaK4mADqA8ycIfeO2bWI3zPahGaJqstl9xYQyuOKqggJx-mBHujICNzqRg)
- These idioms are better than while loops, but they aren't perfect.
- The iterator and index variables are both a **clutter**-all you need are the elements.
- Furthermore, they represent opportunities for **error**.\
&nbsp;
 - The for-each loop solves all of these problems.
 - It gets rids of the clutter and the opportunity for error by `hiding the iterator or index variable`.
 - The resulting idiom applies equally to `collections` and `arrays`, easing the process of switching the implementation type of a container from one to the other:\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/FfiSaTkpsxzVQ56Y7Hw86T-Kcu13vZPE8RHFTMmukCPrhe5Z4vpDncoyPcJkWzXZDbJbIXZpEUis)

- The advantages of the for-each loop over the traditional for loops are even greater when it comes to `nested iteration`.
- Here is a common mistake that people make when doing nested iteration:
```java
enum Suit {CLUB, DIAMOND, HEART, SPADE}  
enum Rank {ACE, DEUCE, THREE, FOUR, FIVE, SIX, SEVEN, EIGHT, NINE, TEN, JACK, QUEEN, KING}  
  
public class Effective {  
    static Collection<Suit> suits = Arrays.asList(Suit.values());  
    static Collection<Rank> ranks = Arrays.asList(Rank.values());  
    public static void main(String[] args) {  
        List<Card> deck = new ArrayList<>();  
        for(Iterator<Suit> i = suits.iterator(); i.hasNext();)  
            for(Iterator<Rank> j = ranks.iterator(); j.hasNext();)  
                deck.add(new Card(i.next(), j.next()));  
    }  
}
```
```java
// Solution - NOT THE BEST
for(Iterator<Suit> i = suits.iterator(); i.hasNext();) {
	Suit suit = i.next();
	for(Iterator<Rank> j = ranks.iterator(); j.hasNext();) 
		deck.add(new Card(suit, j.next());
}		
```
```java
// Solution - BEST USING FOREACH LOOP
```java
for(Suit suit : suits)
	for(Rank rank: ranks)
		deck.add(new Card(suit, rank);
```
- Consider this ill-conceived attempt to print all the possible rolls of a pair of dice:
```java
enum Face {ONE, TWO, THREE, FOUR, FIVE, SIX}  
public class Effective1 {  
    public static void main(String[] args) {  
        Collection<Face> faces = EnumSet.allOf(Face.class);  
        for(Iterator<Face> i = faces.iterator(); i.hasNext();)  
            for(Iterator<Face> j = faces.iterator(); j.hasNext();)  
                System.out.println(i.next() + " "+ j.next());  
    }    
}
```
- Unfortunately, there are three common situations where you can't use for-each:
  - **Destructive filtering-** If you need to traverse a collection removing selected elements, then you need to use an **`explicit iterator`** so that you can call its **`remove`** method.
    - You can often avoid explicit traversal by using Collection's **removeIf**, added in **Java 8**.
  - **Transforming**- If you want to traverse a list or array and replace some or all of the values of its elements, then you need the list iterator or array index in order to replace the value of an element.
  - **Parallel iteration**- If you need to traverse multiple collections in parallel, then you need explicit control over the iterator or index variable so that iterators or index variables can be advanced in lockstep.\
  &nbsp;
- Not only does the for-each loop let you iterate over **collections** and **arrays**, it lets you iterate over any object that implements the **Iterable** interface, which consists of a single method.
```java
public interface Iterable<E> {
	// Returns an iterator over the elements in this iterable 
	Iterator<E> iterator;
}
```