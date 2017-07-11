# Syntax

S.No | Query | Syntax |Description| Oracle | MySQL | Comments
-----|------|---------|-----------|--------|--------|--------
1 |  **Create Database**  | *CREATE DATABASE database_name;* |Creates database |:heavy_multiplication_x:|:heavy_check_mark:| Not applicable for Oracle
2 | **Drop Database** | *DROP DATABASE database_name;* |Drops database | :heavy_multiplication_x:|:heavy_check_mark:| Not applicable for Oracle
3 |  **Rename Database** | *RENAME DATABASE old_db_name TO new_db_name;*|Rename database name |:heavy_multiplication_x:|:heavy_check_mark:| Not applicable for Oracle
4 | **Select Database** |  *USE DATABASE database_name;*|Select required database |:heavy_multiplication_x:|:heavy_check_mark:| Not applicable for Oracle
5 | **Create Table** | *CREATE TABLE "tablename" <Br/>("column1" "data type",<Br/> "column2" "data type",<Br/> "column3" "data type",<Br/> ...  <Br/>"columnN" "data type");* |Creates table|:heavy_check_mark:| :heavy_check_mark:| Same for Oracle and MySQL except data types that varied
6 | **Drop Table** | *DROP TABLE table_name;*|Drops table |:heavy_check_mark:| :heavy_check_mark:|Same for Oracle and MySQL 
7 | **Delete Table** | *DELETE FROM table_name [WHERE condition]*|Delete all the rows of the table if *where* clause is absent | :heavy_check_mark:|:heavy_check_mark:| Same for Oracle and MySQL    
      
      