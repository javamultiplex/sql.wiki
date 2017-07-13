# Topics

1. #### Primary key
2. #### Foreign Key
3. #### Difference between Primary Key and Foreign Key?
4. #### Composite Key
5. #### Unique Key
6. #### Alternate Key
***

1. ### Primary Key:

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

2. ### Foreign Key:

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

3. ### Difference between Foreign Key and Primary Key?

S.No | Primary Key | Foreign Key
-----|------------| -----------
1| It can't be Null | It can be Null
2| It is always unique | It can be duplicated
3| it Uniquely identify records | It is field in a table that is primary key in another table
4| There is only one Primary key in a table | There can be more than one Foreign keys in a table
5| By default Primary key creates a clustered index | It not creates any index(clustered or non-clustered)