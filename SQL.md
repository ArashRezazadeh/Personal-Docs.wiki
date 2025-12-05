# Basics

## what is the differences between primary key and unique key?

Primary Key:
* Only one per table
* Cannot contain NULL values
* Creates clustered index by default
* Defines row identity

Unique Key:
* Multiple allowed per table
* Can contain one NULL value
* Creates non-clustered index by default
* Ensures column uniqueness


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

## what is constraint in sql ? what are the types of constraints ?
Constraint = Rules enforced on table data for accuracy/consistency.


```sql 
-- 1. PRIMARY KEY (Unique + Not Null)
CREATE TABLE Users (
    Id INT PRIMARY KEY,
    Name VARCHAR(50)
);

-- 2. FOREIGN KEY (References another table)
CREATE TABLE Orders (
    OrderId INT PRIMARY KEY,
    UserId INT FOREIGN KEY REFERENCES Users(Id)
);

-- 3. UNIQUE (No duplicates, allows nulls)
CREATE TABLE Employees (
    Email VARCHAR(100) UNIQUE
);

-- 4. NOT NULL (Required field)
CREATE TABLE Products (
    Name VARCHAR(100) NOT NULL
);

-- 5. CHECK (Condition validation)
CREATE TABLE Students (
    Age INT CHECK (Age >= 18)
);

-- 6. DEFAULT (Auto-value if not provided)
CREATE TABLE Orders (
    OrderDate DATETIME DEFAULT GETDATE()
);
```