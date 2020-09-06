# Data Structures and Algorithms - Linked Lists
## 7.1 What is a Linked List?
- A ***linked list*** is a **List** object in which the following `property` is satisfied:
> Each element is contained in an object, called an Entry object, which also includes a reference, called a ***link***, to the Entry object that contains the <u>next element</u> in the list.
- For the Entry object that holds the last element, there is ***no*** "next" element.\
&nbsp;
- Some linked lists also satisfy the following property:
> Each Entry object includes a link to the Entry object that contains the previous element in the list.
- A linked list that satisfies this property is called a ***doubly linked list***.
- Otherwise, it is called a ***singly linked list***.

![enter image description here](https://lh3.googleusercontent.com/rMUqsvcjfCnUi8BqC-rnGzR7r-Rfu827WbZOKrCIWW-LDxp1QidO7v1OBuV0Sf9pCh_Uv-hkFeHf)

## 7.2 The SinglyLinkedList Class - A Singly-Linked Toy Class
- The **SinglyLinkedList** class has very little functionality, and is not part of the **`Java Collections Framework`**.\
&nbsp;
- The elements in a **SinglyLinkedList** object are `not stored contiguously`, so with each element we must provide information on how to get to the next element in the collection.

#### Entry\<E> class
- First, we create a class to hold:
   - A <u>reference</u> to an element.
   - And a <u>"next" reference</u>.
- In this Entry class
    - There are no specified methods.
    - Of course, there is a default constructor.
    - Two fields.
    - With the E type parameter.
```java
protected class Entry<E> 
{
	protected E element;
	protected Entry<E> next;
} // class Entry
```
![enter image description here](https://lh3.googleusercontent.com/ulK1yeEE_y3Supnil5bNRbVXEhUrsWUa4zhb4fcVuh2Gju1Urm26W22xXoENNeyPL3oXvmzXzpCc)
> We use an **arrow** to indicate that the **next field** at the base of the arrow contains a reference to the Entry object pointed to by the `tip of the arrow`.
> - In the last Entry object, the next field has the value null, which indicates that there is no subsequent Entry object.

- The Entry class will be **embedded** in the SinglyLinkedList class.
   - A class that is embedded in another class is called a **nested class.**
   - This embedding allows the <u>SinglyLinkedList to access the two fields in an <u>Entry</u> object directly.
   - The Entry class has **protected** visibility for the sake of future subclasses of SinglyLinkedList.

#### SinglyLinkedList\<E> 
```java
public class SinglyLinkedList\<E> extends AbstractCollection<E> implements List<E>
```
- The SinglyLinkedList class will implement the **Collection** interface in the Java Collections Framework.
- As with the other **Collection** classes, the SinglyLinkedList class is parameterized, with **E** as the type parameter.

#### 5 Methods

    1. Default Constructor
```java
/**
* Initializes this SinglyLinkedList object to be empty, with elements to be of type E.
*
*/
public SinglyLinkedList();
```
> **Note:** Saying that a **SinglyLinkedList** object is empty means that the collection has not elements in it.
***
	 2. The isEmpty Method
```java
/**
* Determines if this SinglyLinkedList object has no elements.
*
* @return true - if this SinglyLinkedList object has no elements; otherwise, false.
*
*/
public boolean isEmpty();
```

#### Example
> If we start with 
```java
SinglyLinkedList<Double> myLinked = new SinglyLinkedList<Double>();
System.out.println(myLinked.isEmpty());
```
- The output will be **true** because the object referenced by myLinked has no elements.
***

    3. The addToFront method
```java
/** 
* Adds a specizialed element to the front of this SinglyLinkedList.
*
* @param element - the element to be inserted (at the front).
*
*/
public void addToFront(E element);
```

##### *Note 1*
- Elements are inserted only ***at the front*** of a `SinglyLinkedList` object.
    - *This allows for a simpler implementation*.
> For example, suppose the `SinglyLinkedList` object referenced by `myLinked` consists of "yes" --> "no" --> "maybe" in that order.
> - And the message is:
```java
myLinked.addToFront("simple");
```
> Then the `SinglyLinkedList` object referenced by `myLinked` will consist of "simple" --> "yes" --> "no" --> "maybe" in that order.

##### *Note 2*
- The method identifier **addToFront** is used instead of **add** because the **add(E element)** in the List interface specifies that **element** must be inserted at the `end of the list`, and that is somewhat more difficult than `inserting at the front`.
***
	4. The size method
```java
/**
* Determines the number of elements in this SinglyLinkedList object.
* The worstTime(n) is O(n).
*
* @return the number of elements.
*
*/
public int size();
```

##### *Example* 
> Suppose the `SinglyLinkedList` object referenced by `myLinked` consists of the elements "simple" --> "yes" --> "no" --> "maybe" in that order.
- If the message is 
```java
System.out.println(myLinked.size());
```
> Then the output will be **4**.
***

    5. The contains method
```java
/**
* Determines if this SinglyLinkedList object contains a specified element.
* The worstTime(n) is O(n).
*
* @param obj - the specified element being sought.
*
* @return true - if this SinglyLinkedList object contains obj; otherwise, false.
* 
*/
public boolean contains(Object obj);
```

##### *Note 1*
- The user is responsible for ensuring that the equals method is explicitly defined for the class that includes obj and the elements in the SinglyLinkedList.
   - Otherwise, the **Object's** class <u>version</u> of **equals** will be applied.
```java
public boolean equals(Object obj) {
	return(this == obj);
}
```
- This method tests whether the `reference` to the `calling object` contains the <u>same address</u> as the `reference obj`.
- Because equality-of-reference is tested instead of equality of elements, **false** will be returned if the calling-object reference and obj are references to distinct but identical objects!

### 7.2.1 Fields and Method Definitions in the SinglyLinkedList Class
- The missing thing is a reference to the ***first Entry object***.
- This missing "link" will be a `field` in the SinglyLinkedList class and in fatc the only field.
```java
protected Entry<E> head;
```

#### *Default Constructor*
> Suppose a SinglyLinkedList object is constructed as follows:
```java
SinglyLinkedList<Integer> scoreList = new SinglyLinkedList<Integer>();
```
- To make scoreList a reference to an empty `SinglyLinkedList` object, all the **default constructor** has to do is to `initialize` the `head field` to **null**.
- Since a reference field is *automatically* initialized to **null**, we need not define the default constructor, but we will do so for the sake of being explicit.

```java
public SinglyLinkedList() {
	head = null;
} // default constructor.
```

#### *boolean isEmpty()*
```java
public boolean isEmpty() {
	return head == null;
} // method is empty.
```
#### *void addToFront(E element)*
![enter image description here](https://lh3.googleusercontent.com/9CElhVSHDGcG5g-knMrYXQ3gNocXls0CbZPrroWxZsKCC1CWJuOHlknHsMIsQaobfoRXpHVpFI6P)
![enter image description here](https://lh3.googleusercontent.com/QRUfFdZif5cpeqmAL-OvfIVPMp61kKe5fzIl4pwWi2EPr0dOk9HhEDcqWVPiV9VsIWQXBo7H9fib)
1. **Step 1:** 
   - We start by constructing a **new Entry object**.
2. **Step 2:**
    - And assigning (a reference to) the new element to that Entry object's <u>element field</u>.
3. **Step 3:** 
    - The reference we assign to the <u>next</u> field should be a reference to what ***had been*** the ***first Entry*** before this call to addToFront.
    - In other words, we should assign head to reference the ***new Entry*** object.

```java
public void addToFront(E element) {
	Entry<E> newEntry = new Entry<E>();
	newEntry.element = element;
	newEntry.next = head;
	head = newEntry;
} // method addToFront
```
![enter image description here](https://lh3.googleusercontent.com/yzs4qG6H2ldk-IqUqbKg5a0ZNuLO5WiN-zbn0rc5gyf6RYzEbYEwzLCOHOwomedKQJDyEg8rt_Mn)
![enter image description here](https://lh3.googleusercontent.com/CMouUqE-Aq3YDODc-Mvm4uuwvEdxVUV22xZGSwRFYrdOpA4E_C3daLVJVHEDExOb_4ewK-B7hSyr)

#### *int size()*
1. **Step 1:**
   - We initialize a `local int variable`, **count** to **0**.
   - We initialize a `local Entry reference`, **current** to **head**.
2. **Step 2:**
    - We then loop until **`current`** is **null**.
    - And `increment` count and current during each loop iteration.
    - Incrementing current means changing current so that current will reference the next Entry after the one current is now referencing.
    - That is, we set:
```java
current = current.next;
```
> Here is the definition of the size method:
```java
public int size() {
	int count = 0;
	for(Entry<E> current = head; current != null; current = current.next) {
		count++;
	}
	return count;
} // method size
```

#### *Note 1:*
- The loop goes through the ***entire*** SinglyLinkedList object, so `worstTime(n)` is linear in n --> `O(n)`. 
  - As is `averageTime(n)`.

#### *Note 2:*
- Note that if we add a **size** field to the SinglyLinkedList class, the definition of the size() method becomes one-linear, namely:
```java
return size;
```
- BUT then the definition of the addToFront method would have to be modified to maintain the value of the **size** field.

#### *boolean contains(Object obj)*
> The loop structure is similar to the one in the definition of the **size** method, except that we need to compare **element** to **current.element**.
- For the sake of compatibility with the **LinkedList** class in the **Java Collections Framework**, we allow **`null elements`** in a `SinglyLinkedList` object.
   - So we need a `separate loop` for the case where element is **null**.
   - We needed a special case for `obj == null` because the message `obj.equals(current.element)` will <u>throw</u> a ***NullPointerException***.
```java
public boolean contains(Object obj) {
	if(obj == null) 
	{
		for(Entry<E> current = head; current != null; current = current.next) 
			if(obj == current.element) return true;		
	} // if obj == null
	else
	{
		for(Entry<E> current = head; current != null; current = current.next)
			if(obj.equals(current.element)) 
				return true;
	}
	return false; 
} // method contains
```
> One important point of the `SinglyLinkedList` class is that a linked structure for storing a collection of elements is different from an array or ArrayList objects in two key aspects:
1. The size of the collection need not be known in advance.
    - We simply add elements at will.
    - So we do not have to worry, as we would with an array, about allocating <u>too much space</u> or <u>too little space</u>.
    - But it should be noted that in each Entry object, the **next** field consumes **extra space**: it contains <u>program information</u> rather than <u>problem information</u>.
2. **`Random access`** is not available.
    -  To access some element, we would have to start by accessing the **head** element, and then accessing the **`next element`** after the **head** element, and so on.

### 7.2.2 Iterating through a SinglyLinkedList Object
> We have not yet established a way for a user to loop through the elements in a SinglyLinkedList object.
- The solution is to develop an **Iterator class** for `SinglyLinkedList` objects, that is, a class that implements the **Iterator interface**, and of which each instance will iterate over a `SinglyLinkedList` object.\
&nbsp;
- The `SinglyLinkedListIterator` class will be a **protected** class **embedded** within the `SinglyLinkedList` class.
   - We want our Iterator object to be positioned at an **Entry** so we can easily get the next element and determine `if there are any more elements` beyond where the `Iterator object is positioned`.
- For now, the `SinglyLinkedListIterator` class will have only one field.
```java
protected Entry<E> next;
```

> We will fully implement only three methods:
> - A default constructor.
> - next().
> - hasNext().
> - The remove() method will simply throw an exception.
```java
protected class SinglyLinkedListIterator implements Iterator<E> {
	protected Entry<E> next;

	/**
	* Initializes this SinglyLinkedListIterator object
	*
	*/
	protected SinglyLinkedList() {
		...
	}

	/**
	* Determines if this Iterator object is positioned at an element in this SinglyLinkedListIterator object.
	*
	* @return true - if this Iterator object is this positioned at an element; otherwise false.
	*
	*/ 
	public boolean hasNext() {
		...
	}

	/**
	* Returns the element this Iterator object was (before this call) positioned at, and advances this Iterator object.
	*
	* @return - the element this Iterator object positioned at.
	*
	* @throws NullPointerException - if this Iterator object was not positioned at an element before this call.
	*/
	public E next() {
		...
	}

	public void remove() {
		throw new UnsupportedOperationException();
	}
} // class SinglyLinkedListIterator
```
> Note that the SinglyLinkedList has E as its type parameter because SinglyLinkedListIterator implements Iterator\<E>.

#### *Default Constructor*
- An interface does not have any constructors because an interface cannot be instantiated, so the **Iterator** interface had no constructors.
   - But we will need a constructor for the `SinglyLinkedListIterator` class.
   - Otherwise, the compiler would generate a default constructor and the **Java Virtual Machine** would simply, but worthlessly initialize the next field to **`null`**.
   - Where do we want to start iterating? At the head of `SinglyLinkedList`.
```java
protected SinglyLinkedList() {
	next = head;
} // default constructor.
```
- The method can access the **head** because the `SinglyLinkedListIterator` class is embedded in the `SinglyLinkedList` class, where **head** is a field.

#### *The boolean hasNext()*
- The hasNext() method should return true as long as the **next** field (in the `SinglyLinkedListIterator` class, not in the `Entry` class) is referencing an **`Entry`** object.

```java
public boolean hasNext() {
	return next != null;
} // method hasNext
```
#### *The E next() method*
![enter image description here](https://lh3.googleusercontent.com/lJBNe_U9KbvjfcGUNTxFLBmqVww5i-xK_-dE0ohKg3GVteom1jNrJZPLY2pS5d1_QfnUTBEwYVxD)
> Suppose we have a `SinglyLinkedList` of **two String elements** and the default constructor for the `SinglyLinkedList` has just been called.
- *The first element to be returned* --> "Karen" --> next.element.
- *The next field* --> should be advanced to point to the next Entry object.   
   - That is, the `SinglyLinkedListIterator`'s next field should get the reference stored in the next field of the **Entry** object that the `SinglyLinkedListIterator`'s next field currently pointing to.

> We cannot anything after a return, so we save **next.element** before advancing **next**, and then we return (a reference to) the saved element.
```java
public E next() {
	E theElement = next.element;
	next = next.next;
	return theElement;
} // method next.
```
***

    Iterating through a SinglyLinkedList object.

> First, we have to associate a `SinglyLinkedListIterator` object with a `SinglyLinkedList` object.
- The **iterator** method creates the necessary connection.
```java
/**
* Returns a SinglyLinkedListIterator object to iterate over this SinglyLinkedList object.
*
*/
public Iterator<E> iterator() {
	return new SinglyLinkedList<E>();
} // method iterator
```

##### *Example*
```java
Iterator<Boolean> itr = myLinked.iterator();
```
- The variable **itr** is a polymorphic reference: it can be assigned a reference to an object in any class (for example, `SinglyLinkedListIterator`) that implements the `Iterator<Boolean> interface`.\
&nbsp;
>The actual iteration is straightforward.
- For example, to print out each element:
```java
while(itr.hasNext()) 
	System.out.println(itr.next());
```
- Or, even simpler, with the enhanced for statement:
```java
for(Boolean b: mylist) 
	System.out.println(b);
```
***

    Test Program
```java
import java.util.*;

public class SinglyLinkedExample {
	public static void main(String[] args) {
		new SinglyLinkedListExample().run();
	}

	public void run() {
		final double SENTINEL = - 1.0;

		final String INPUT_PROMT = "\nPlease enter a GPA (or " + SENTINEL + " to quit) ".
		final String AVERAGE_MESSAGE = "\n\nThe average GPA is ";
		final String NO_VALID_INPUT = "\n\nError: there were no valid grade-point-averages in the input."

		SinglyLinkedList<Double> gpaList = new SinglyLinkedList<Double>();
		
		Scanner sc = new Scanner(System.in);
		double oneGPA, sum = 0.0;
		while(true) {
			try 
			{
				System.out.print(INPUT_PROMPT);
				oneGPA = sc.nextDouble();
				if(oneGPA == SENTINEL) 
					break;
				gpaList.addToFront(oneGPA);
			}
			catch(Exception e) 
			{
				System.out.println(e);
				sc.nextLine();
			} // catch
		}
			for(Double gpa: gpaList)
				sum += gpa;
			if(gpaList.size() > 0) 
				System.out.println(AVERAGE_MESSAGE + (sum/gpaList.size()));
			else
				System.out.println(NO_VALID_INPUT);
		}
	}
}
```

## 7.3 Doubly-Linked Lists
![enter image description here](https://lh3.googleusercontent.com/9NoQzKs0FHa8I-bCeuYbpVxwQ9VTmQqbfin-1GumNSigtZ954KXtqNv0rGIgewvBh25FdS4gq3kk)

#### Inserion
> Suppose we want to insert "placid" in front of "serene" in the doubly-linked list.
- **First:** --> we need to get a reference to the **Entry object** that holds "serene".
   - That will take linear-in-*n* time, on average, where *n* is the size of the linked list.
- **After that** --> the insertion entails constructing a **new Entry object**, storing "placid" as its element, and adjusting four links.
    - The previous and next links for "placid".
    - The next link for the predecessor of serene.
    - The previous link for serene.
- In other words, once we have a reference to an **Entry object**, we can insert a new element in front of that **Entry object** in <u>constant time</u>,

#### Removal
> Suppose we want to remove "mellow" from the partially shown linked list in this figure.

