# Topics

1. #### Primary key
2. #### Foreign Key
3. #### Composite Key
4. #### Unique Key
5. #### Alternate Key


### Primary Key:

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
 

### Foreign Key:

Foreign key is a field or a column that is used to establish a link between two tables. In simple words we can say that, a foreign key in one table used to point primary key in another table.