# Android Architecture - Room
> Google describes Room as providing an `abstraction layer` over `SQLite` to allow `fluent database access` while harnessing the full power of SQLite.

- In other words, Room aims to make your use of SQLite easier.
   - Through a lightweight **`annotation-based implementation`** of **`object-relational mapping (ORM) engine`**.
- All material is based on `1.0.0` of Room.

## Wrenching Relations into Objects
> If you have worked with a relational database - like SQLite - from an `object-oriented language` like **Java** - undoubtedly you have encountered the **`object-relational impedence mismatch`**.

![enter image description here](https://lh3.googleusercontent.com/1XkAHwrCfJBfqS9aKpw0IEkBRXH5zz38WHmykmId2Rhid4FE-9uMBxbvQf4g5X73EGT4-vqqCFXr)\
&nbsp;
 - Traditional Android development uses **`SQLiteDatabase`** for interacting with **`SQLite`**.
 - That, in turn, uses:
    - **`Cursor`** objects to represent the results of queries and   
    - **`ContentValues`** objects to represent data to be inserted or updated.
 - While **`Cursor`** and **`ContentValues`** are objects, the are fairly `generic`, much in the way that a `HashMap` or `ArrayList` is `generic`.
 - In particular, neither **`Cursor`** and **`ContentValues`** has any of our business logic.

#### ORMs
- A typical ORM works off of Java code and either:
    - Generates a suitable database structure.
    - Works with you to identify how the Java classes should map to some existing table structure.\
&nbsp;
 - The quintessential Java ORM is **`Hibernate`**.
 - However, Hibernate was developed with `server-side Java` in mind and is not well-suited for slim platforms like `Android devices`.\
 &nbsp;
  - However, a vast roaster of Android ORMs have been created over the years to try to fill that gap:
     - **DBFlow**.
     - **greenDAO**.
     - **OrmLite**.
     - **Sugar ORM**.

### Room Requirements
> To use the Room, you need two dependencies in your module's `build.gradle`.
   1. The **`runtime library version`**, using the standard **`implementation`** directive.
   2. An annotation processor, using the **`annotationProcessor`