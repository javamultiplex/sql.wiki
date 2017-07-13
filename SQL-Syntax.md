# SQL Syntax and Description

S.No | Query | Syntax |Description
-----|------|---------|-----------
1 |  **Create Database**  | *CREATE DATABASE database_name;* |Creates database 
2 | **Drop Database** | *DROP DATABASE database_name;* |Drops database
3 |  **Rename Database** | *RENAME DATABASE old_db_name TO new_db_name;*|Rename database name 
4 | **Select Database** |  *USE DATABASE database_name;*|Select required database 
5 | **Create Table** | *CREATE TABLE "tablename" <Br/>("column1" "data type",<Br/> "column2" "data type",<Br/> "column3" "data type",<Br/> ...  <Br/>"columnN" "data type");* |Creates table
6 | **Drop Table** | *DROP TABLE table_name;*|Drops table
7 | **Delete Table** | *DELETE FROM table_name [WHERE condition]*|Delete all the rows of the table if *where* clause is absent otherwise deletes specified rows
8 | **Rename Table** | *ALTER TABLE table_name RENAME TO new_table_name;* | Renames table name 
9 | **Truncate Table** | *TRUNCATE TABLE table_name;* | Similar to Delete statement without Where clause but it also deletes allocated space for the table
10 | **Copy Table** | *SELECT * INTO <destination_table> FROM <source_table>*| Copy table from source to destination
11 | **Alter Table** | 1. **Add column** <br/> *ALTER TABLE table_name ADD column_name column-definition;*<br/> 2. **Modify column** <br/> *ALTER TABLE table_name MODIFY column_name column_type;* <br/> 3. **Drop column** <br/> *ALTER TABLE table_name DROP COLUMN column_name;* <br/> 4. **Rename column** <br/> *ALTER TABLE table_name RENAME COLUMN old_name to new_name;* | Add, update, drop and rename column
12 | **Select Table** | *SELECT expressions FROM tables <br/>[WHERE Clause]<br/> [GROUP BY Clause]<br/> [HAVING Clause]<br/> [ORDER BY Clause] ;* | Select data from the table, *WHERE*, *GROUP BY*, *HAVING* and *ORDER BY* clauses are optional
13 | **Select Unique** | *SELECT UNIQUE column_name FROM table_name;* <br/>or<br/> *SELECT DISTINCT column_name FROM table_name;* | Select distinct column names from the given table
14 | **Select Count** | *SELECT COUNT(expression) FROM tables WHERE conditions;*| 1. If expression value is * then in counting it includes **Null** fields also <br/> 2. If expression value is ***DISTINCT column_name*** then it counts only unique records <br/> 3. If expression value is ***column_name*** then in counting it not includes **Null** fields
15 | **Select Top** | *SELECT TOP n * FROM table_name;* | Selects top n records from the table
16 | **Select First** | *SELECT FIRST(column_name) FROM table_name;* | Select first record from given column and table<BR/> **Note: Only possible in MS Access DB**
17 | **Select Last** | **MS ACCESS**<br/>*SELECT LAST (column_name) FROM table_name*<br/>**Oracle**<br/>*SELECT column_name FROM table_name ORDER BY column_name DESC WHERE ROWNUM <=1;*<br/>**MySQL**<br/>*SELECT column_name FROM table_name ORDER BY column_name DESC LIMIT 1;* | Select last record from given column and table
18 | **Select Random** | **MySQL**<br/> *SELECT column_name FROM table_name ORDER BY RAND ( ) LIMIT 1;*<br/>**Oracle**<br/>*SELECT column_name FROM (SELECT column_name FROM table_name ORDER BY dbms_random.value) WHERE rownum =1;* | Select random column from the table
19 | **Order By** | *SELECT expressions FROM tables WHERE conditions ORDER BY expression [ASC \| DESC];*|Sort data in ascending to descending order based on one or more columns, be default it sorts in ascending order
20 | **Insert** | 1. **With Columns**<br/>*INSERT INTO TABLE_NAME [(col1, col2, col3,.... col N)] VALUES (value1, value2, value 3, .... Value N);*<br/>2. **Without Columns** <br/> *INSERT INTO TABLE_NAME VALUES (value1, value2, value 3, .... Value N);* <br/> 3. **Using Select**<br/>*INSERT INTO table_name [(column1, column2, .... column)] SELECT column1, column2, .... Column N FROM table_name [WHERE condition];* | Insert data into table using different approaches
21 | **Update** | *UPDATE table_name SET [column_name1= value1,... column_nameN = valueN] [WHERE condition]*|Update one or more columns
22 | **Create View** | *CREATE VIEW view_name AS SELECT columns FROM tables WHERE conditions;*| The SQL view is a table that doesn't physically exist. it is only a virtual table.
23 | **Drop View** | *DROP VIEW view_name;* | Permanently deleting view
24 | **Inner Join** | *SELECT table1.column1, table2.column2... FROM table1 INNER JOIN table2 ON table1.common_field = table2.common_field;* | Joining two tables based on common fields. This is also known as EQUIJOIN
25 | **Left Join** | *SELECT table1.column1, table2.column2.... FROM table1 LEFTJOIN table2 ON table1.common_field= table2.common_field;* | This join returns all the rows from left table combine with the matching rows of the right table. If you get no matching in the right table it returns NULL values.
26 | **Right Join** | *SELECT table1.column1, table2.column2..... FROM table1 RIGHT JOIN table2 ON table1.common_field= table2.common_field;* | This join returns all the rows from right table are combined with the matching rows of left table .If you get no column matching in the left table .it returns null value.
27 | **Full Join** | *SELECT table1.column1, table2.column2... FROM table1 FULL JOIN table2 ON table1.common_field = table2.common_field;* | The SQL FULL JOIN combines the results of both left and right outer joins.
28 | **Cross Join** | *SELECT * FROM [TABLE1] CROSS JOIN [TABLE2];* | When each row of first table is combined with each row from the second table, known as Cartesian join or cross join.