# Android Architecture - Room 
## DAOs and Queries
#### Adding Parameters
- As we saw with **`findById()`** on **TripStore**, you can map `method arguments` to `query parameters` by using **:** syntax.
```java
@Query("SELECT * FROM thingy WHERE id = :id AND version_code = :versionCode")
VersionedThingy findById(String id, int versionCode);
```

#### WHERE Clause
> Note that Room has special support for IN in a WHERE clause.

#### *Option 1*
```java
@Query("SELECT * FROM Customer WHERE postalCode IN (:postalCodes)"
List<Customer> findByPostalCodes(String postalCodes);
```

#### *Option 2*
```java
@Query("SELECT * FROM Customer WHERE postalCode IN (:postalCodes)")
List<Customer> findByPostalCodes(List<String> postalCodes);
```

#### *Option 3*
```java
@Query("SELECT * FROM Customer WHERE postalCode IN (:postalCodes)")
List<Customer> findByPostCodes(String... postalCodes);
```
- Room will convert the collation argument into a comma-delimited list for use with the SQL query.

#### OTHER Clauses
> If SQLite allows **?** placeholders, Room should allow method arguments to be used instead.
- Because Java needs the varargs to be the last parameter, we need to have **max** first.

```java
@Query("SELECT * FROM Customer WHERE postalCode IN (:postalCodes) LIMIT :max")
List<Customer> findByPostalCodes(int max, String... postalCodes);
```

#### What You Can Return
##### 1. Specific Return Types
- In addition to returning `single objects` or `collections of objects`, a Room **@Query** can return a good, old-fashioned **Cursor**.
- This is particularly useful if you are migrating legacy code that uses **`Cursor Adapter`** or other **`Cursor-specific classes`**.\
&nbsp;
 - Similarly, if you are looking for to expose part of a Room-defined database via a **ContentProvider**, it may be more convenient for you to get your results in the form of a **Cursor**, so that you can just return that from the provider's query() method.

##### 2. Breadth of Results
> For small entities, like Trip, usually we will retrieve all columns in the query.
- However, the real rule is:
    - The core return object of the **@Query** method must be something that Room knows how to fill in from the columns that you request. 
- You have two ways to do that:
    1. Have your **@Entity** support only a subset of columns, allowing the rest to be **null** or otherwise tracking the fact that we only retrieved a subset of columns from the table.
    2. Return something other than entity that you have associated with this table.

#### Example
> Suppose that Customer not only tracks an **`id`** and a **`postalCode`**, but also has *many* other fields, including a **displayName**.

```java
@Entity(indices = {@Index(value = "postalCode", unique = true)})  
class Customer {  
    @PrimaryKey  
 @NonNull  public final String id;  
  
    public final String postalCode;  
    public final String displayName;  
  
    @Ignore  
  Customer(String postalCode, String displayName) {  
        this(UUID.randomUUID().toString(), postalCode, displayName);  
    }  
  
    Customer(String id, String postalCode, String displayName) {  
        this.id = id;  
        this.postalCode = postalCode;  
        this.displayName = displayName;  
    }  
      
}
```
- Perhaps to show a list of customers, we need:
    - The **`displayName`** (to show in the list) .
    - The **`id`** (to know which specific customer this is).
- but we do not need the **`postalCode`** or the rest of the fields in the **Customer** class.
- We can still return a Customer.
- The code that Room generates will simply fill in **null** for the **`postalCode`**, since that was not one of the returned columns.
- However, then it is not obvious whether a given instance of Customer is:
    - Completely filled in from data in the data.
    - Or whether this is a `partially-populated Customer object`.

```java
@Query("SELECT id, displayName FROM Customer WHERE postalCode IN (:postalCodes) LIMIT :max")
List<Customer> findByPostalCodes(List<String> postalCodes, int max);
```
***
- However, we could also define a dedicated **CustomerDisplayTuple** class:
```java
package com.mariamaged.android.room.room1;  
  
public class CustomerDisplayTuple {  
    public final String id;  
    public final String displayName;  
  
    public CustomerDisplayTuple(String id, String displayName) {  
        this.id = id;  
        this.displayName = displayName;  
    }  
}
```
- Then, we can return a **List** of **CustomerDisplayTuple** from our DAO.
- This way, we get our subset of data, and we `know by class` whether we have the **`full Customer`** or just the **`subset`** for our display purposes.
> Note that @ColumnInfo annotations can be used on any class, not just entities.

> In particular, if you use @ColumnInfo on a field in an entity, you will need the same @ColumnInfo on any "tuple"-style classes that represent subsets of data that include the same field.
```java
@Query("SELECT id, displayName FROM Customer WHERE postalCode IN (:postalCodes) LIMIT :max")
List<CustomerDisplayTuple> loadDisplayTuplesByPostalCodes(int max, String... postalCodes);
```