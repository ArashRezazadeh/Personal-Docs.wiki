# Basics

## what is the difference between Having clause and where clause ?
WHERE = Filters rows before grouping.
```sql 
SELECT Department, AVG(Salary) as AvgSalary
FROM Employees
WHERE Salary > 30000        -- Filters individual rows first
GROUP BY Department;
```

HAVING = Filters groups after grouping.
```sql 
SELECT Department, AVG(Salary) as AvgSalary
FROM Employees
GROUP BY Department
HAVING AVG(Salary) > 50000  -- Filters grouped results
```

`WHERE` → Works on individual rows (cannot use aggregate functions)

`HAVING` → Works on grouped results (can use aggregate functions)

## what is a view ?
View = Virtual table based on a SQL query result.

Key Points:
* Stored query - No physical data, runs query when accessed
* Simplifies complexity - Hide complex joins/filters
* Security - Restrict column/row access
* Updatable (sometimes) - Can modify data through simple views
* Materialized views - Some DBs cache results for performance


## what are triggers and types of triggers ?
`Trigger` = Automatic code that runs when a table event occurs (INSERT, UPDATE, DELETE).

Types:

1. DML Triggers (Data Manipulation Language)

```sql
-- AFTER TRIGGER (runs after operation)
CREATE TRIGGER trg_AfterInsert
ON Orders 
AFTER INSERT
AS
BEGIN
    INSERT INTO OrderLog 
    SELECT OrderId, GETDATE() FROM inserted;
END;

-- INSTEAD OF TRIGGER (replaces operation)
CREATE TRIGGER trg_InsteadOfDelete
ON Employees
INSTEAD OF DELETE
AS
BEGIN
    UPDATE Employees SET IsActive = 0
    WHERE Id IN (SELECT Id FROM deleted);
END;
```

2. DDL Triggers (Data Definition Language)
```sql 
-- Runs on CREATE/ALTER/DROP
CREATE TRIGGER trg_PreventTableDrop
ON DATABASE
FOR DROP_TABLE
AS
BEGIN
    RAISERROR('Table drops not allowed!', 16, 1);
    ROLLBACK;
END;
```

3. LOGON Triggers
```SQL 
-- Runs on login attempt
CREATE TRIGGER trg_RestrictLogins
ON ALL SERVER
FOR LOGON
AS
BEGIN
    IF ORIGINAL_LOGIN() = 'Guest'
    BEGIN
        ROLLBACK;
    END
END;
```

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

Simple rule: PK = Main identifier, Unique = Prevent duplicate values in column.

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