# Topics

1. #### [Primary Key](#p-k)
2. #### [Foreign Key](#f-k)
3. #### [Difference between Primary Key and Foreign Key?](#diff-p-f)
4. #### [Unique Key](#u-k)
5. #### [Difference between Primary Key and Unique Key?](#diff-p-u)
6. #### [Candidate Key](#c-k)
7. #### [Alternate Key](#a-k)
8. #### [Super Key](#s-k)
***

1. ### <a name="p-k"></a>Primary Key:

A column or columns is called primary key (PK) that uniquely identifies each row in the table. When multiple columns are used as a primary key, it is known as composite primary key. In designing the composite primary key, you should use as few columns as possible. It is good for storage and performance both, the more columns you use for primary key the more storage space you require.

#### Points to remember:

 * Primary key enforces the entity integrity of the table.
 * Primary key always has unique data.
 * A primary key cannot have null value.
 * There can be no duplicate value for a primary key.
 * A table can contain only one primary key constraint.

#### Queries:

* CREATE

  * Primary Key:

    Oracle | MySQL
    ------ |------
    *CREATE TABLE students  <br/>(  <br/>S_Id int NOT NULL PRIMARY KEY,  <br/>LastName varchar (255) NOT NULL,  <br/>FirstName varchar (255),  <br/>Address varchar (255),  <br/>City varchar (255),  <br/>)*|*CREATE TABLE students<br/>  (  <br/>S_Id int NOT NULL,  <br/>LastName varchar (255) NOT NULL,  <br/>FirstName varchar (255),  <br/>Address varchar (255),  <br/>City varchar (255),  <br/>PRIMARY KEY (S_Id)  <br/>)*

  * Composite Primary Key:

      ``` sql

     CREATE TABLE students  
     (  
      S_Id int NOT NULL,  
      LastName varchar (255) NOT NULL,  
      FirstName varchar (255),  
      Address varchar (255),  
      City varchar (255),  
      CONSTRAINT pk_StudentID PRIMARY KEY (S_Id, LastName)  
     )  

      ```

* ALTER

  * ADD

  Primary Key | Composite Primary Key
  ------------|----------------------
  *ALTER TABLE students<br/>  ADD PRIMARY KEY (S_Id)*| *ALTER TABLE students  <br/>ADD CONSTRAINT pk_StudentID PRIMARY KEY (S_Id,LastName)*
  
  * DROP

  Oracle | MySQL
  ------|-------
  *ALTER TABLE students  <br/> DROP CONSTRAINT pk_StudentID*|*ALTER TABLE students <br/>DROP PRIMARY KEY*

*** 

2. ### <a name="f-k"></a>Foreign Key:

Foreign key is a field or a column that is used to establish a link between two tables. In simple words we can say that, a foreign key in one table used to point primary key in another table.

#### Queries:

* CREATE

  ORACLE | MySQL
  -------|-----
  *CREATE TABLE Orders <BR/>(  <BR/>O_Id int NOT NULL PRIMAY KEY,  <BR/>Order_No int NOT NULL,  <BR/>S_Id int FOREIGN KEY REFERENCES persons (S_Id)  <BR/>)*|*CREATE TABLE orders  <BR/>(  <BR/>O_Id int NOT NULL,  <BR/>Order_No  int NOT NULL,  <BR/>S_Id int,  <BR/>PRIMAY KEY (O_Id),  <BR/>FOREIGN KEY (S_Id) REFERENCES Persons (S_Id)  <BR/>)*

* ALTER

  * ADD

      ``` sql
      ALTER TABLE Orders  
      ADD CONSTRAINT fk_PerOrders  
      FOREIGN KEY(S_Id)  
      REFERENCES Students (S_Id)  
      ```

  * DROP

    Oracle | MySQL
    ------|------
    *ALTER TABLE Orders<BR/> DROP CONSTRAINT fk_PerOrders*|*ALTER TABLE Orders <BR/>DROP FOREIGN KEY fk_PerOrders*


***

3. ### <a name="diff-p-f"></a>Difference between Foreign Key and Primary Key?


S.No | Primary Key | Foreign Key
-----|------------| -----------
1| It can't be Null | It can be Null
2| It is always unique | It can be duplicated
3| it Uniquely identify records | It is field in a table that is primary key in another table
4| There is only one Primary key in a table | There can be more than one Foreign keys in a table

4. ### <a name="u-k"></a>Unique Key:


A unique key is a set of one or more than one fields/columns of a table that uniquely identify a record in a database table. There is an automatically defined unique key constraint within a primary key constraint.

#### Queries:

* CREATE

  * One Column:
    
    Oracle | MySQL
    -------|------
    *CREATE TABLE students  <BR/>(  <BR/>S_Id int NOT NULL UNIQUE,  <BR/>LastName varchar (255) NOT NULL,  <BR/>FirstName varchar (255),  <BR/>City varchar (255)  <BR/>)*|*CREATE TABLE students  <BR/>(  <BR/>S_Id int NOT NULL,  <BR/>LastName varchar (255) NOT NULL,  <BR/>FirstName varchar (255),  <BR/>City varchar (255),  <BR/>UNIQUE (S_Id)  <BR/>)*

  * Multiple columns:

    ``` sql
    CREATE TABLE students  
    (  
    S_Id int NOT NULL,  
    LastName varchar (255) NOT NULL,  
    FirstName varchar (255),  
    City varchar (255),  
    CONSTRAINT uc_studentId UNIQUE (S_Id, LastName)  
    )  
    ```

* ALTER

  * ADD

   One column | Multiple columns
   -----------|----------------
   *ALTER TABLE students  <br/>ADD UNIQUE (S_Id)*|*ALTER TABLE students  <br/>ADD CONSTRAINT uc_StudentId UNIQUE  (S_Id, LastName)*  


  * DROP

  Oracle | MySQL
  ------ | -----
  *ALTER TABLE students  <BR/>DROP CONSTRAINT uc_studentID*|*ALTER TABLE students <BR/>DROP INDEX uc_studentID*
***

5. ### <a name="diff-p-u"></a>Difference between Primary key and Unique key?


S.No | Primary Key | Unique Key
------| ------------|----------
1 | It not accept any Null value | It accepts one Null value
2 | There is only one Primary key in a table | There are multiple Unique keys in a table 

***

6. ### <a name="c-k"></a>Candidate Key


A candidate key is a column, or set of columns, in a table that can uniquely identify any database record without referring to any other data. Each table may have one or more candidate keys, but one candidate key is unique, and it is called the primary key. This is usually the best among the candidate keys to use for identification.

When a key is composed of more than one column, it is known as a composite key.

***

7. ### <a name="a-k"></a>Alternate Key


An alternate key is just a candidate key that has not been selected as the primary key.

***

8. ### <a name="s-k"></a>Super Key


The set of attributes which can uniquely identify a record is known as Super Key.

1. Adding zero or more attributes to candidate key generates super key.
2. A candidate key is a super key but vice versa is not true.