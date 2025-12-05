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

# Joins & Indexes
## what are the types of joins  in SQL Server ?
1. INNER JOIN (Only matching rows)

2. LEFT JOIN (All left + matching right)
` Returns all users, even without orders `
```SQL 
SELECT * FROM Users u
LEFT JOIN Orders o ON u.Id = o.UserId;
```

3. RIGHT JOIN (All right + matching left)
` Returns all orders, even without users `
```Sql 
SELECT * FROM Users u
RIGHT JOIN Orders o ON u.Id = o.UserId;
```

4. FULL OUTER JOIN (All from both)
` Returns all users AND all orders `
```SQL 
SELECT * FROM Users u
FULL OUTER JOIN Orders o ON u.Id = o.UserId;
```

5. CROSS JOIN (Cartesian product)
` All combinations: Red/Small, Red/Medium, Blue/Small... `
```SQL 
SELECT * FROM Colors CROSS JOIN Sizes;
```

6. SELF JOIN (Join table with itself)
```SQL 
SELECT e.Name Employee, m.Name Manager
FROM Employees e
LEFT JOIN Employees m ON e.ManagerId = m.Id;
```

## what are indexes in SQL Server ?
Index = Database structure that speeds up data retrieval (like a book index).

Example:
```SQL 
-- Without index: Full table scan
SELECT * FROM Users WHERE Email = 'john@email.com';
-- Scans all 1M rows

-- Create index
CREATE INDEX IX_Users_Email ON Users(Email);

-- With index: Fast lookup
SELECT * FROM Users WHERE Email = 'john@email.com';
-- Finds row directly via index
```

Types:
1. Clustered Index (Physical order)
```SQL 
CREATE CLUSTERED INDEX IX_Users_Id ON Users(Id);
-- Only one per table, stores actual data sorted
```

2. Non-Clustered Index (Separate structure)
```SQL 
CREATE INDEX IX_Users_Email ON Users(Email);
CREATE INDEX IX_Users_Name ON Users(LastName, FirstName); -- Composite
-- Multiple allowed, points to data
```

3. Unique Index (Prevents duplicates)
```SQL 
CREATE UNIQUE INDEX UQ_Users_Email ON Users(Email);
```

Trade-off:
✅ Faster reads (SELECT, WHERE, JOIN)
❌ Slower writes (INSERT, UPDATE, DELETE)
❌ Extra disk space

## what is  Clustered index ?
Clustered Index = Determines the physical storage order of table data.
```SQL 
-- Creates clustered index (table physically sorted by Id)
CREATE TABLE Users (
    Id INT PRIMARY KEY CLUSTERED,  -- PK = clustered by default
    Name VARCHAR(50)
);
```

* One per table - Table data can only be physically sorted one way
* Data IS the index - Leaf nodes contain actual row data
* Primary key default - Usually created automatically on primary key

```SQL 
-- Without clustered index: Data stored randomly
User Table (heap):
[Id:3, Name:Bob] ← Random disk location
[Id:1, Name:Alice] ← Another location  
[Id:2, Name:Charlie] ← Different location

-- With clustered index on Id: Data physically sorted
User Table (clustered):
[Id:1, Name:Alice] ← Physical location 1
[Id:2, Name:Charlie] ← Physical location 2  
[Id:3, Name:Bob] ← Physical location 3
```