# SQL 
## What is the difference between DBMS and RDBMS ?
DBMS = Manages any data (files, documents, etc.)

```txt
File System DBMS: Hierarchical/Network
Example: XML files, Windows Registry
```


RDBMS = Manages tabular data with relationships

```sql
SQL Example: 
CREATE TABLE Users (Id INT PRIMARY KEY, Name VARCHAR(50));
CREATE TABLE Orders (Id INT, UserId INT FOREIGN KEY REFERENCES Users(Id));
```

Key difference:

`DBMS`: 
* Any data format, no fixed structure
* No relation between data.
* Example: XML


`RDBMS`: 
* Tables with rows/columns, supports SQL, ACID, relationships
* Example: MySQL, PostgreSQL, SQL Server, Oracle