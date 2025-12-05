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

## what is  non Clustered index ?
Non-Clustered Index = Separate structure pointing to data (like a book's index).
```SQL 
CREATE INDEX IX_Users_Email ON Users(Email); -- Non-clustered
```

* `Multiple allowed` - Up to 999 per table (SQL Server)
* `Separate structure` - Contains index columns + pointer to data
* `Faster lookups` - But extra step to fetch full row

```SQL 
-- Table (clustered on Id):
[Id:1, Name:Alice, Email:alice@email.com]
[Id:2, Name:Bob, Email:bob@email.com]  
[Id:3, Name:Charlie, Email:charlie@email.com]

-- Non-clustered index on Email:
alice@email.com → Row 1
bob@email.com → Row 2
charlie@email.com → Row 3

-- Query uses index:
SELECT Name FROM Users WHERE Email = 'bob@email.com';
-- 1. Look in Email index → finds Row 2 pointer
-- 2. Follow pointer to get Name from Row 2
```

## what is the difference between the Clusterd and Non-Clusterd index ?
<table><thead><tr><th><strong><span>Aspect</span></strong></th><th><strong><span>Clustered Index</span></strong></th><th><strong><span>Non-Clustered Index</span></strong></th></tr></thead><tbody><tr><td><strong><span>Number</span></strong></td><td><strong><span>One</span></strong><span> per table</span></td><td><strong><span>Multiple</span></strong><span> (999 in SQL Server)</span></td></tr><tr><td><strong><span>Storage</span></strong></td><td><strong><span>Data IS the index</span></strong><span> (leaf nodes = rows)</span></td><td><strong><span>Separate structure</span></strong><span> (points to data)</span></td></tr><tr><td><strong><span>Performance</span></strong></td><td><span>Faster for </span><strong><span>range queries</span></strong><span> (sequential reads)</span></td><td><span>Faster for </span><strong><span>lookup queries</span></strong></td></tr><tr><td><strong><span>Default</span></strong></td><td><span>Created on </span><strong><span>PRIMARY KEY</span></strong><span> (usually)</span></td><td><span>Created manually</span></td></tr><tr><td><strong><span>Extra Space</span></strong></td><td><strong><span>No</span></strong><span> extra (data is the index)</span></td><td><strong><span>Yes</span></strong><span> (separate index structure)</span></td></tr></tbody></table>

Visual Example:
```SQL 
-- TABLE: Users (Clustered on Id)
-- [Id:1, Name:Alice, Email:a@e.com] ← Physical rows sorted by Id
-- [Id:2, Name:Bob, Email:b@e.com]
-- [Id:3, Name:Charlie, Email:c@e.com]

-- NON-CLUSTERED INDEX on Email:
-- a@e.com → points to row 1
-- b@e.com → points to row 2  
-- c@e.com → points to row 3
```

Query Difference:
```SQL 
-- Clustered index scan (range - efficient)
SELECT * FROM Users WHERE Id BETWEEN 10 AND 20;

-- Non-clustered index seek + key lookup
SELECT Name FROM Users WHERE Email = 'test@email.com';
-- 1. Find email in non-clustered index
-- 2. Get Id (clustered key)  
-- 3. Use Id to get Name from clustered index
```

## We have a clustered index on OrderId (primary key). What additional indexes would you create and what type (clustered/non-clustered)? Explain your reasoning.

```SQL 
CREATE TABLE Orders (
    OrderId INT PRIMARY KEY,
    CustomerId INT,
    OrderDate DATETIME,
    TotalAmount DECIMAL(10,2),
    Status VARCHAR(20)
);

-- Most common queries:
-- 1. SELECT * FROM Orders WHERE OrderId = 1234; (single order lookup)
-- 2. SELECT * FROM Orders WHERE CustomerId = 456; (all customer orders)
-- 3. SELECT * FROM Orders WHERE OrderDate BETWEEN '2024-01-01' AND '2024-12-31';
-- 4. SELECT * FROM Orders WHERE Status = 'Shipped' ORDER BY OrderDate DESC;
```

Answer: 
- Keep clustered on OrderId (PK, sequential inserts, single lookups)
- Create non-clustered on CustomerId (customer order history lookups)
- Create non-clustered on OrderDate (date range queries)
- Possibly composite non-clustered on (Status, OrderDate) (filter + sort pattern)

## Currently there's no clustered index. Should we create one? If yes, on which column(s) and why?
```SQL 
CREATE TABLE Posts (
    PostId UNIQUEIDENTIFIER DEFAULT NEWID(), -- Random GUIDs
    UserId INT,
    CreatedDate DATETIME DEFAULT GETDATE(),
    Content NVARCHAR(MAX),
    LikeCount INT
);

-- Query patterns:
-- 1. INSERT new posts frequently (users posting)
-- 2. SELECT * FROM Posts WHERE PostId = @id; (view single post)
-- 3. SELECT * FROM Posts WHERE UserId = @userId ORDER BY CreatedDate DESC; (user's feed)
-- 4. SELECT TOP 100 * FROM Posts ORDER BY CreatedDate DESC; (global feed - newest first)
```

Answer: 
- Clustered on CreatedDate DESC - Optimizes "newest first" queries, sequential inserts at end
- NOT on PostId (GUIDs cause fragmentation, random inserts)
- Non-clustered on UserId for user-specific queries
- Non-clustered on PostId for single post lookups

"What if we need to change the clustered index later - what's involved?"

`Answer: Rebuild table - expensive operation`

"How would you verify if your index choice is working?"

`Answer: Execution plans, STATISTICS IO, DMVs like sys.dm_db_index_usage_stats`

"What's the impact of adding too many non-clustered indexes?"

`Answer: Write performance degradation, storage overhead`


## Currently we have a clustered index on TransactionId and a non-clustered index on AccountId. The first query is still performing key lookups. What index strategy would you implement and why?

```SQL 
-- Financial Transactions Table (100M rows)
CREATE TABLE Transactions (
    TransactionId BIGINT IDENTITY(1,1) PRIMARY KEY,
    AccountId INT NOT NULL,
    TransactionDate DATETIME NOT NULL,
    Amount DECIMAL(18,2),
    Type CHAR(1), -- 'C'redit, 'D'ebit
    Description NVARCHAR(200),
    BranchId SMALLINT,
    Status TINYINT
);

-- Most critical query (runs every 30 seconds on dashboard):
SELECT AccountId, TransactionDate, Amount, Type
FROM Transactions
WHERE AccountId = @AccountId
  AND TransactionDate >= DATEADD(DAY, -30, GETDATE())
ORDER BY TransactionDate DESC;

-- Also frequent:
SELECT AccountId, SUM(Amount) as Total
FROM Transactions 
WHERE TransactionDate BETWEEN @Start AND @End
  AND Type = 'D'
GROUP BY AccountId
HAVING SUM(Amount) > 10000;
```

Advanced considerations expected:
1-Covering index option:
`CREATE INDEX IX_Covering ON Transactions(AccountId, TransactionDate) INCLUDE (Amount, Type)`
* If most queries only need active transactions
* Smaller index size

2-Filtered index option:
`CREATE INDEX IX_Filtered ON Transactions(AccountId, TransactionDate DESC) WHERE Status = 1`
* If most queries only need active transactions
* Smaller index size

3-Partitioning consideration: By TransactionDate monthly
4-Columnstore index: If analytics queries dominate
5-PAGE compression on non-clustered indexes


## We're experiencing high latch contention and slow inserts during peak hours. The IX_Sensor_Time index is growing rapidly. Propose and justify an indexing strategy that balances insert performance with read requirements

```SQL 
-- IoT Sensor Data Table (1,000 inserts/sec, 24/7)
CREATE TABLE SensorReadings (
    ReadingId BIGINT IDENTITY(1,1),
    SensorId INT NOT NULL,
    ReadingTime DATETIME2(7) NOT NULL,
    Value DECIMAL(10,4),
    IsAnomaly BIT DEFAULT 0,
    ProcessedTime DATETIME2(7) NULL,
    
    -- Current indexes:
    CONSTRAINT PK_SensorReadings PRIMARY KEY CLUSTERED (ReadingId),
    INDEX IX_Sensor_Time NONCLUSTERED (SensorId, ReadingTime)
);

-- Write pattern: 1,000 INSERTs/sec continuously
INSERT INTO SensorReadings (SensorId, ReadingTime, Value) 
VALUES (@SensorId, GETDATE(), @Value);

-- Read patterns:
-- 1. Real-time dashboard (every 10 sec):
SELECT TOP 100 * FROM SensorReadings 
WHERE SensorId = @SensorId 
ORDER BY ReadingTime DESC;

-- 2. Hourly batch anomaly detection:
UPDATE SensorReadings 
SET IsAnomaly = 1, ProcessedTime = GETDATE()
WHERE Value > @Threshold 
  AND ProcessedTime IS NULL;

-- 3. Daily purge (archives 30+ day old data):
DELETE FROM SensorReadings 
WHERE ReadingTime < DATEADD(DAY, -30, GETDATE());
```

1-Change clustered index: From ReadingId (sequential hotspot) to (SensorId, ReadingTime)
* Reduces contention by distributing inserts
* Makes SensorId queries clustered seeks

2-Partitioning: By ReadingTime (daily/monthly) with sliding window
* Fast purging via partition switch
* Reduces index maintenance overhead

3 Filtered index for anomalies: 
`CREATE INDEX IX_Unprocessed ON SensorReadings(Value) WHERE ProcessedTime IS NULL`
*Small, targeted index for batch job

4-Index compression: Especially on historical partitions
5-In-memory OLTP option: For real-time inserts
6-Columnstore archive: For historical analytics

Follow-up:
"How would you implement this change in production with minimal downtime?"
(Expected: Partition switching, online index rebuilds, phased deployment)

# Stored Procedure, Functions & Others
## what is the difference between store procedure and function in Sql server?

1. Return Type
* `SP`: Can return 0, 1, or multiple values (via OUTPUT parameters)
* `Function`: Must return a single value (scalar) or table (table-valued)

2. Usage in Queries:
* SP: Cannot be used in `SELECT`/`WHERE` clauses
* Function: Can be used in `SELECT`, `WHERE`, `JOIN` like built-in functions

3. DML Operations: 
* `SP`: Can perform INSERT, UPDATE, DELETE, CREATE TABLE
* `Function`: Cannot modify database state (read-only)

`SP`: Supports TRY-CATCH, transactions
`Function`: Can be used in computed columns, indexed views

## How to  optimize a store procedure or SQL Query ?
1. Index Optimization
```SQL
-- Check missing indexes
SELECT * FROM sys.dm_db_missing_index_details;

-- Create covering indexes
-- Bad: SELECT Name, Email FROM Users WHERE Country = 'USA'
-- Good: CREATE INDEX IX_Users_Country ON Users(Country) INCLUDE (Name, Email)
```

2. Query Restructuring
```SQL
-- Bad: Functions on columns
SELECT * FROM Orders WHERE YEAR(OrderDate) = 2024;

-- Good: Sargable query
SELECT * FROM Orders 
WHERE OrderDate >= '2024-01-01' AND OrderDate < '2025-01-01';

-- Bad: SELECT * 
-- Good: SELECT only needed columns
```

3. Avoid Common Pitfalls
```SQL 
-- Use EXISTS instead of IN for subqueries
SELECT * FROM Products p 
WHERE EXISTS (SELECT 1 FROM OrderItems oi WHERE oi.ProductId = p.Id);

-- Avoid cursors - use set-based operations
-- Use UNION ALL instead of UNION if duplicates don't matter
```
4. Execution Plan Analysis
```SQL 
-- Look for:
-- • Table Scans (Bad) vs Index Seeks (Good)
-- • Key Lookups (add INCLUDE columns)
-- • Sort/Warning icons
-- • High cost operators
SET STATISTICS IO ON;
SET STATISTICS TIME ON;
```

5. SP Optimization Techniques
```SQL 
CREATE PROCEDURE OptimizedSP
    @Param INT
WITH RECOMPILE -- If parameters vary wildly
AS
BEGIN
    SET NOCOUNT ON; -- Reduces network traffic
    
    -- Use local variables for parameter sniffing issues
    DECLARE @LocalParam INT = @Param;
    
    -- Temp tables with stats for complex joins
    SELECT * INTO #Temp FROM LargeTable WHERE Condition = 1;
    CREATE INDEX IX_Temp ON #Temp(Id);
    
    -- Avoid dynamic SQL if possible
    -- Use sp_executesql if needed (parameterized)
END;
```

Quick Diagnostic Queries:
```SQL
-- Most expensive queries
SELECT TOP 10 * FROM sys.dm_exec_query_stats 
ORDER BY total_worker_time DESC;

-- Missing indexes
SELECT * FROM sys.dm_db_missing_index_group_stats;

-- Blocking queries
SELECT * FROM sys.dm_exec_requests WHERE blocking_session_id > 0;
```

## What is a Cursor Why to avoid them?
Cursor = Database object to iterate through rows one-by-one (like a foreach loop).

```SQL
DECLARE @Id INT, @Name VARCHAR(50);

DECLARE employee_cursor CURSOR FOR
SELECT Id, Name FROM Employees WHERE Department = 'Sales';

OPEN employee_cursor;
FETCH NEXT FROM employee_cursor INTO @Id, @Name;

WHILE @@FETCH_STATUS = 0
BEGIN
    -- Process each row individually
    PRINT 'Processing: ' + @Name;
    
    -- Update/insert logic here...
    
    FETCH NEXT FROM employee_cursor INTO @Id, @Name;
END;

CLOSE employee_cursor;
DEALLOCATE employee_cursor;
```
Problems:
* Row-by-row processing = Thousands of times slower

* Memory overhead = Holds locks longer

* Blocking = Locks resources during iteration

* Complexity = Error-prone, harder to maintain

```SQL 
-- CURSOR (SLOW - row-by-row)
DECLARE cursor CURSOR FOR SELECT Id FROM Products;
-- 1M rows = 1M individual operations

-- SET-BASED (FAST - batch operation)
UPDATE Products SET Price = Price * 1.1;
-- 1M rows = 1 operation
```

## what is the difference between scope_identiy and @@identity?
`SCOPE_IDENTITY()`: Returns last ID in current scope (same SP/batch).

`@@IDENTITY`: Returns last ID in any scope (current session),including triggers, store procedures or batch of T-SQL statements.

Example:
```SQL
CREATE TABLE Orders (Id INT IDENTITY(1,1), OrderDate DATETIME);
CREATE TABLE OrderLog (Id INT IDENTITY(100,1), OrderId INT); -- Different identity seed

CREATE TRIGGER trg_LogOrder
ON Orders AFTER INSERT
AS
BEGIN
    INSERT INTO OrderLog (OrderId) -- Creates IDENTITY in different table
    SELECT Id FROM inserted;
END;

-- Insert order
INSERT INTO Orders (OrderDate) VALUES (GETDATE());

SELECT 
    SCOPE_IDENTITY() as ScopeIdentity, -- Returns 1 (from Orders table)
    @@IDENTITY as GlobalIdentity;      -- Returns 100 (from OrderLog via trigger)
```

output: 
```txt
ScopeIdentity    GlobalIdentity
-------------    --------------
1                100
```

## What is CTE in SQL Server? 
CTE (Common Table Expression) = Temporary named result set for a single query.

1-Recursive queries (most powerful feature):
```SQL 
-- Get employee hierarchy
WITH OrgChart AS (
    -- Anchor: Top-level managers
    SELECT Id, Name, ManagerId, 1 as Level
    FROM Employees WHERE ManagerId IS NULL
    
    UNION ALL
    
    -- Recursive: Subordinates
    SELECT e.Id, e.Name, e.ManagerId, oc.Level + 1
    FROM Employees e
    INNER JOIN OrgChart oc ON e.ManagerId = oc.Id
)
SELECT * FROM OrgChart ORDER BY Level, Name;
```
Benefits: 
similar to temporary tables but you do not have to allocate and de allocate the memory for CTEs.


## what is the difference between Delete, Truncate and Drop commands?

```SQL 
-- DELETE: Row-by-row, logged, can be conditional
DELETE FROM Orders WHERE OrderDate < '2020-01-01';
-- • Can use WHERE clause
-- • Fires triggers
-- • Leaves empty table structure
-- • Slower (row logging)

-- TRUNCATE: All rows, minimal logging
TRUNCATE TABLE TempData;
-- • Removes ALL rows (no WHERE)
-- • Resets identity seed
-- • Faster (page deallocation only)
-- • Needs ALTER permission

-- DROP: Removes table completely
DROP TABLE OldTable;
-- • Table gone from database
-- • All data + structure removed
-- • Need to recreate to use again
```

* DELETE = Erase some pages from a book

* TRUNCATE = Rip out all pages, keep cover

* DROP = Throw entire book in trash

## What are ACID properties ?
ACID = Transaction reliability rules in databases.

`Atomicity`: "All or nothing" - No partial updates
```SQL
BEGIN TRANSACTION;
    UPDATE Account SET Balance = Balance - 100 WHERE Id = 1;
    UPDATE Account SET Balance = Balance + 100 WHERE Id = 2;
-- Both must succeed or BOTH rollback
COMMIT;
```

`Consistency` - All constraints (PK, FK, checks) remain satisfied
```SQL
-- If Account 1 has $50, this fails (consistency preserved)
UPDATE Account SET Balance = Balance - 100 WHERE Id = 1;
-- Constraint: Balance >= 0
```

`Isolation` 
```txt
-- Transaction A sees data as it was before Transaction B's changes
-- Until B commits, A sees old data
```

`Durability` - Committed changes survive permanently (even after crash)
```SQL 
COMMIT; -- Written to transaction log, survives power loss
```