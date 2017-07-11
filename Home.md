# Syntax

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
10 | **Copy Table** | *SELECT * INTO <destination_table> FROM <source_table> *| Copy table from source to destination
11 | **Alter Table** | 1. **Add column** <br/> *ALTER TABLE table_name ADD column_name column-definition;*<br/> 2. **Modify column** <br/> *ALTER TABLE table_name MODIFY column_name column_type;* <br/> 3. **Drop column** <br/> *ALTER TABLE table_name DROP COLUMN column_name;* <br/> 4. **Rename column** <br/> *ALTER TABLE table_name RENAME COLUMN old_name to new_name;* | Add, update, drop and rename column
12 | **Select Table** | *SELECT expressions FROM tables <br/>[WHERE Clause]<br/> [GROUP BY Clause]<br/> [HAVING Clause]<br/> [ORDER BY Clause] ;* | Select data from the table, *WHERE*, *GROUP BY*, *HAVING* and *ORDER BY* clauses are optional