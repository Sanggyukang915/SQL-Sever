# SQL server syntax notes

## Contents
1. [`CREATE`](#1-create)
2. [`INSERT`](#2-insert)
3. [`SELECT`](#3-select)
4. [`UPDATE`](#4-update)
5. [`DELETE`](#5-delete)
6. [`ALTER`](#6-alter)
7. [`SET`](#7-set)
    1. [`Configuartion Setting`](#71-configuartion-setting)
    2. [`Local Variable Assignment`](#72-local-variable-assignment)
8. [`IF...ELSE`](#8-ifelse)
9. [`CASE`](#9-case)
10. [`IIF`](#10-iif-shorthand-inline-if)
11. [`BEGIN TRAN`](#11-begin-tran-begin-transaction)
12. [`SUBSTRING`](#12-substring)
13. [`ISNULL`](#13-isnull)
14. [`CAST`](#14-cast)
15. [`OBJECT_ID`](#15-object_id)
16. [`TWO-PERIODS`](#16-two-periods)
17. [`RTRIM`](#17-rtrim)
18. [`LEFT-JOIN`](#18-left-join)
19. [`RIGHT-JOIN`](#19-right-join)
20. [`DISTINCT`](#20-distinct)
21. [`@`](#21-at-sign)
22. [`#`](#22-prefix)
23. [`SCROLL`](#23-scroll)
24. [`WHILE(@@FETCH_STATUS=0)`](#24-whilefetch_status0)
25. [`UNION ALL`](#25-union-all)
26. [`EXEC`](#26-exec)
27. [`PIVOT`](#27-pivot)
28. [`OVER`](#28-over)
29. [`WINDOW FUNCTION`](#29-window-function)
30. [`ROW_NUMBER`](#30-row_number)
31. [`PARTITION BY`](#31-partition-by)
----------------

## 1. Create
### Create a Database
`CREATE DATABASE A`
A - Database name
### notes
- Best Practice
: Run an existence check first to prevent execution failures
```
IF NOT EXISTS (SELECT name FROM sys.databases WHERE name = 'Test')
BEGIN
    CREATE DATABASE Test;
END
```
### Create a table 
`CREATE TABLE A (B C D)`
- A - Table name
- B - Column name
- C - Data type
- D - <div id="Contraints">Contraints, Attributes, or Default</div>
    - `NOT NULL` : Prevents empty (NULL) entries
    - `PRIMARY KEY` : Uniquely identifies each row (cannot be duplicate or NULL)
    - `UNIQUE` : Guarantees all values in the column are distinct
    - `CHECK`(Condition) : Ensures data matches a specific rule (e.g., Age >= 18) 
    ------
    - `IDENTITY(1,1)` : Auto-increments the number automatically for every new row
    - `SPARSE`: Optimizes storage for columns that will have a lot of NULL values
    -----
    - `DEFAULT 'Pending' or DEFAULT GETDATE()`
### Create an User table
```
CREATE TABLE User (
 ID VARCHAR(100) UNIQUE PRIMARY KEY,
 Name VARCHAR(100) NOT NULL,
);
```

----------------

## 2. INSERT
`INSERT INTO A (B) VALUES (C);`
- A - Target table name
- B - Column name
- C - Value
### Insert multiple rows
```
INSERT INTO User (ID, Name)
VALUES 
    ('Bob123', 'Bob'),
    ('Caro123', 'Carol'),
```

--------------

## 3. SELECT
`SELECT A FROM B (Condition) WHERE C | GROUP BY D | HAVING E | ORDER BY F`
- A - Column name
- B - Target table name
- C - Condition
- D - Column name
- E - Group condition
- F - Colum name
### Select US cities with more than 100,000 addresses, sorted from lowest to highest count.
```
SELECT City, COUNT(*) as total
FROM Address
WHERE CountryCode = 'US'
GROUP BY City
HAVING total > 100000
ORDER BY total;
```

-------------

## 4. Update
`UPDATE A SET B = C WHERE D`
- A - Target table
- B - Column name
- C - value
- D - Condition
### Notes
- Always include a WHERE clause. If you omit it, every single row in your table will be updated
### Update user name
```
UPDATE User
SET Name = 'Yamal'
WHERE ID = 'Bob123';
```

---------

## 5. Delete
`DELETE FROM A (Condition) WHERE B`
- A - Target table
- B - Condition
### Notes
- If you omit the WHERE clause, SQL Server will delete every row inside the table
### Delete un User table
`DELETE FROM User;`

---------

## 6. Alter
-  is used to modify the structure of an existing database object without deleting and recreating it
### Add a Column
```
ALTER TABLE A 
ADD B C D;
```
- A - Target table
- B - New column
- C - Data type
- D - [`Contraints, Attributes, or Default`](#Contraints)
### Drop a Column
```
ALTER TABLE A 
DROP COLUMN B;
```
- A - Target table
- B - Target Column
### Modify a column's data type or size
```
ALTER TABLE A 
ALTER COLUMN B C D;
```
- A - Target table
- B - Target column
- C - Data type
- D - [`Contraints, Attributes, or Default`](#Contraints)
### Alter a stored procedure
```
CREATE OR ALTER PROCEDURE GetUserData
    @Name 'Yamal'
AS
BEGIN
    SELECT *
    FROM User 
    WHERE Name = @Name;
END;
```
### Alter a View
```
CREATE OR ALTER VIEW ActiveUser AS
SELECT ID, Name
FROM User
WHERE Status = 'Active';
```
### Notes 
- `CREATE OR ALTER` approach updates the object if it exists, or creates it if it does not, all while preserving existing database permissions

------------

## 7. Set
- `SET`
:  serves multiple distinct functions depending on the context of your query. It is primarily used to modify configuration settings, assign values to local variables, or update column values within a table
### 7.1 Configuartion Setting
- `SET ANSI_NULLS ON`
: standard comparison operators like equals (=) or not equal to (<>) against a NULL value. Any such comparison will evaluate to UNKNOWN and return zero rows.
```
-- This will NOT work when ANSI_NULLS is ON:
SELECT * FROM Employees WHERE ManagerID = NULL;

-- This is the CORRECT way to write it:
SELECT * FROM Employees WHERE ManagerID IS NULL;
```
- `SET QUOTED_IDENTIFIER ON`
: double quotes can only be used to surround identifiers (such as table names, column names, or database objects), while single quotes must be used to enclose literal strings
```
-- This works (Double quotes used for a column name with a space)
SELECT "First Name" FROM Employees WHERE LastName = 'Smith';

-- This FAILS (Double quotes used for a literal string)
SELECT * FROM Employees WHERE LastName = "Smith"; 
-- Error: Invalid column name 'Smith'.
```
- `SET XACT_ABORT ON`
: instructs the database engine to immediately terminate the execution batch and roll back the entire transaction if any T-SQL statement raises a run-time error

| Feature | `SET XACT_ABORT OFF`(Default) | `SET XACT_ABORT ON` |
| :--- | :---: | ---: |
| On Runtime Error | Rolls back only the failed line; batch continues. | Stops batch immediately and rolls back everything. |
| Data Integrity Risk | High (risk of partially committed transactions). | Low (transaction remains entirely atomic). |
| Client Timeout Clean-up | Can leave transactions open and table locks active. | Cleans up and releases locks immediately. |

### 7,2 Local Variable Assignment
-`SET` can only assign one variable at a time.
```
DECLARE @Name NVARCHAR(50);
SET @Name = 'Alice';
```
#### Notes
- If you need to assign multiple variables simultaneously from a single row dataset, you should use a SELECT statement instead of SET
```
SELECT @ID = ID, 
       @Name = Name 
FROM User 
WHERE Status = 'Active';
```

------------

## 8. IF...ELSE
- Use this construct to control the execution flow of your Transact-SQL (T-SQL) batches, procedures, and scripts. If you want to execute multiple lines of code inside a block, you must wrap them with BEGIN and END.
```
DECLARE @StockCount INT = 5;

IF @StockCount > 10
BEGIN
    PRINT 'Stock level is sufficient.';
    -- Add more SQL statements here
END
ELSE IF @StockCount > 0
BEGIN
    PRINT 'Stock level is low. Reorder soon.';
END
ELSE
BEGIN
    PRINT 'Out of stock!';
END
```
### Notes
-  If you omit `BEGIN` and `END`, only the single, immediately following statement will be treated as part of the `IF` or `ELSE` block.

------------

## 9. Case
- `CASE` 
: You cannot use a standard procedural `IF` statement directly inside a `SELECT`, `WHERE`, or `UPDATE` clause. Instead, use the ANSI-standard `CASE` (Transact-SQL) expression to evaluate conditions row-by-row.
```
SELECT 
    ProductName,
    Price,
    CASE 
        WHEN Price < 50 THEN 'Budget'
        WHEN Price BETWEEN 50 AND 100 THEN 'Mid-range'
        ELSE 'Premium'
    END AS PriceCategory
FROM Products;
```

------------

## 10. IIF (Shorthand Inline If)
- `IIF()`
: For simple, single-condition checks inside a query, you can use the `IIF` (Transact-SQL) function. It is a cleaner shorthand that acts behind the scenes exactly like a `CASE` expression.
- Syntax: IIF(condition, value_if_true, value_if_false)
```
SELECT 
    EmployeeID, 
    Salary,
    IIF(Salary >= 80000, 'Tier 1', 'Tier 2') AS SalaryTier
FROM Employees;
```

------------

## 11. BEGIN TRAN (BEGIN TRANSACTION)
- marks the starting point of an explicit, local transaction
### Basic Control Commands
- BEGIN TRANSACTION
: Starts the transaction block and puts the database engine on notice to hold locks.
- COMMIT TRANSACTION (or COMMIT)
: Permanently saves all database modifications made during the transaction.
- ROLLBACK TRANSACTION (or ROLLBACK)
: Reverts all changes back to the exact state before the transaction began.

```
BEGIN
    BEGIN TRANSACTION;

    UPDATE Inventory 
    SET StockCount = StockCount - 5 
    WHERE ProductID = 101;

    INSERT INTO OrderLog (ProductID, Quantity, OrderDate)
    VALUES (101, 5, GETDATE());

    COMMIT TRANSACTION;
END
BEGIN 
    IF @@TRANCOUNT > 0
    BEGIN
        ROLLBACK TRANSACTION;
    END;

    THROW;
END;
```

### Notes
- Check @@TRANCOUNT Before Rollback
: Always verify that @@TRANCOUNT > 0 before calling a rollback. Rolling back when no transaction is active will cause a secondary runtime error
- Keep Transactions Short
: SQL Server holds locks on modified rows/tables until a transaction terminates. Long-running transactions will block other users and cause severe performance degradation or deadlocks

---------------

## 12. Substring
- `SUBSTRING()` 
: function extracts a specific portion of a string based on a starting position and a defined length.
- `SUBSTRING(expression, start, length)`
    - expression : he target string, variable, or table column (e.g., varchar, nvarchar, char).
    - start : An integer indicating where the extraction begins. SQL Server is 1-indexed, meaning the first character of the string is position 1 (not 0). 
    - length : A positive integer specifying how many characters to extract.
```
SELECT SUBSTRING('Hello World', 7, 5) AS Result;
-- Output: 'World'
```

--------------

## 13. IsNull
- `ISNULL()`
:  function replaces NULL values with a specified alternative value. It evaluates the first argument; if it is NULL, the function returns the second argument. If it is not NULL, it returns the original value unchanged.
- `ISNULL(check_expression, replacement_value)`
    - check_expression : The column or expression to check for NULL.
    - replacement_value : The value returned if the expression is NULL. It must implicitly convert to the data type of the check_expression.
```
SELECT ID, Name, ISNULL(Nickname, 'No Nickname') AS Nickname
FROM User;
```

---------------

## 14. Cast
- `CAST()`
:  function explicitly converts an expression from one data type to another. It complies with the ANSI SQL standard, making your code highly portable across different database systems like MySQL and PostgreSQL.
- `CAST ( expression AS target_data_type [ ( length ) ] )`
    - expression : The literal value, column, or calculation you want to change.
    - target_data_type : The destination data type (e.g., INT, VARCHAR, DECIMAL, DATE).
    - length : An optional parameter specifying the size for types like VARCHAR or DECIMAL (defaults to 30 if left blank).
```
SELECT CAST(25.65 AS INT); 
-- Result: 25
```

---------------

## 15. Object_id
- `OBJECT_ID()`
: is a built-in metadata function that returns the unique database identification number of a schema-scoped object. If the object does not exist or you lack permissions to view it, the function returns NULL.
- `OBJECT_ID ( 'object_name' [ , 'object_type' ] )`
    - object_name : The string representing the object. It can be a 1-part (Table), 2-part (Schema.Table), or 3-part name (Database.Schema.Table).
    - object_type (Optional) : Filters the check by a specific schema-scoped object type. Common types include:
        - `U` : User-defined table
        - `V` : View
        - `P` : Stored procedure
        - `T` : Trigger
        - `FN` : Scalar function
```
IF OBJECT_ID('dbo.User', 'U') IS NOT NULL
BEGIN
    DROP TABLE dbo.User;
END
```
### Notes
 - It is most commonly used to check for the existence of database objects (like tables, views, or stored procedures) before performing operations like DROP or CREATE.

-----------------

## 16. ..(Two periods)
- `..`
  :   skip the explicit database and schema qualification, meaning `tempdb..#tmpAlarm` points to the same object scope as `#tmpAlarm` created within the current user session.

----------------

## 17. rtrim 
- `RTRIM()`
 : function removes all trailing spaces (whitespaces on the right side) from a character string.
- `RTRIM ( character_expression )`
```
SELECT RTRIM('SQL Server   ') + 'Is Great' AS CleanedString;
-- Output: "SQL ServerIs Great"
```

-----------------------

## 18. Left join
`LEFT JOIN`
: retruns all rows from the left table and matching rows from the right table.
```
SELECT 
    t1.column1, 
    t2.column2
FROM TableA t1
LEFT JOIN TableB t2 
    ON t1.common_id = t2.common_id;
```

------------------------

## 19. Right join
`RIGHT JOIN`
: retrun all rows from right table and the matching rows from the left table.
```
SELECT columns
FROM LeftTable
RIGHT JOIN RightTable 
    ON LeftTable.JoinColumn = RightTable.JoinColumn;
```

----------------------------

## 20. Distinct
`DISTINCT`
: keyword is used inside a `SELECT` statement tot eliminate duplicate rows from your query results.
```
-- Counts how many unique products have been ordered
SELECT COUNT(DISTINCT ProductID) AS UniqueProductsOrdered
FROM OrderDetails;
```

---------------------------

## 21. @(At sign)
`@`
: used for variables or table variables stored primarily in memory for short-term use
```
DECLARE @exec1 nvarchar(600) = N'Hello World';

-- Table variable
DECLARE @my_table TABLE (ID int, Name nvarchar(50));
INSERT INTO @my_table VALUES (1, N'Alice');

SELECT * FROM @my_table;
```

-----------------------------

## 22. #(Prefix)
`#`
: used for temporary tables physically created in the tempdb dtabse for larger data manipulation.
```
CREATE TABLE #my_table (ID int, Name nvarchar(50));
INSERT INTO #my_table VALUES (1, N'Bob');

SELECT * FROM #my_table;
```

--------------------------------

## 23. Scroll
`Scroll`
: allows you to navigate through a result  set in any direction(forward, backward, or jumping to specific posisitons) rather than just processing records sequentially from top to bottom.
```
-- 1. Declare variables to hold data
DECLARE @BusinessEntityID INT, @JobTitle NVARCHAR(50);

-- 2. Declare the SCROLL cursor
DECLARE Employee_ScrollCursor CURSOR SCROLL FOR 
SELECT BusinessEntityID, JobTitle 
FROM HumanResources.Employee;

-- 3. Open the cursor
OPEN Employee_ScrollCursor;

-- 4. Navigate using different SCROLL options
-- Jump straight to the last record
FETCH LAST FROM Employee_ScrollCursor INTO @BusinessEntityID, @JobTitle;
PRINT 'Last Row: ' + CAST(@BusinessEntityID AS VARCHAR) + ' - ' + @JobTitle;

-- Move backwards to the previous record
FETCH PRIOR FROM Employee_ScrollCursor INTO @BusinessEntityID, @JobTitle;
PRINT 'Prior Row: ' + CAST(@BusinessEntityID AS VARCHAR) + ' - ' + @JobTitle;

-- Jump directly to the 5th row in the result set
FETCH ABSOLUTE 5 FROM Employee_ScrollCursor INTO @BusinessEntityID, @JobTitle;
PRINT '5th Row: ' + CAST(@BusinessEntityID AS VARCHAR) + ' - ' + @JobTitle;

-- Move 2 rows forward relative to the current position (7th row)
FETCH RELATIVE 2 FROM Employee_ScrollCursor INTO @BusinessEntityID, @JobTitle;
PRINT 'Relative +2 Row: ' + CAST(@BusinessEntityID AS VARCHAR) + ' - ' + @JobTitle;

-- Jump back to the very first record
FETCH FIRST FROM Employee_ScrollCursor INTO @BusinessEntityID, @JobTitle;
PRINT 'First Row: ' + CAST(@BusinessEntityID AS VARCHAR) + ' - ' + @JobTitle;

-- 5. Clean up resources
CLOSE Employee_ScrollCursor;
DEALLOCATE Employee_ScrollCursor;
```

---------------------------------------

## 24. While(@@FETCH_STATUS=0)
`WHILE @@FETCH_STATUS = 0` 
: loop requires careful handing. it only tells you if the very last fetch attempt succeeded or failed.
```
OPEN Employee_ScrollCursor;

-- Initial fetch to seed the status
FETCH FIRST FROM Employee_ScrollCursor INTO @BusinessEntityID, @JobTitle;

WHILE @@FETCH_STATUS = 0
BEGIN
    -- Process your data here
    PRINT CAST(@BusinessEntityID AS VARCHAR) + ' - ' + @JobTitle;

    -- Fetch the next record to keep the loop moving forward
    FETCH NEXT FROM Employee_ScrollCursor INTO @BusinessEntityID, @JobTitle;
END;

CLOSE Employee_ScrollCursor;
```

---------------------------------

## 25. Union all
`UNION ALL`
: operator combines the result sets of two or more `SELECT` statements into a single output and retains all duplicate rows. `UNION ALL` simply stacks the datasets vertically, making it significantly faster because the database engine does not need to perform a costly deduplication step.
```
SELECT column1, column2 FROM tableA
UNION ALL
SELECT column1, column2 FROM tableB;
```

---------------------------------

## 26. Exec
`EXEC`
: a fundamental transact-sql statement used primarily to run stored procedures or execute dynamic sql
```
EXEC dbo.GetAllEmployees;

--- Executing Dynamic SQL (Strings)
DECLARE @SQLQuery NVARCHAR(MAX);
SET @SQLQuery = 'SELECT * FROM dbo.Employees WHERE Status = ''Active''';

-- Parentheses are required for dynamic SQL strings
EXEC(@SQLQuery);
```

-----------------------

## 27. Pivot
`PIVOT`
: operator transfomrs rows into columns by affregating a specififed value column and rotating unique values from another column into distinct headers.
```
SELECT <non-pivoted columns>, [pivoted_column_1], [pivoted_column_2], ...
FROM (
    SELECT <value_column>, <spreading_column>, <non-pivoted_columns>
    FROM <source_table>
) AS SourceTable
PIVOT (
    <aggregate_function>(<value_column>)
    FOR <spreading_column> IN ([pivoted_column_1], [pivoted_column_2], ...)
) AS PivotTable;
```
- `aggregate_function`: The math operation (like `SUM`, `COUNT`, `MAX`, `AVG`).
- `value_column`: The data that will be calculated inside the new columns.
- `spreading_column`: The row values that you want to turn into column headers.

-------------------------------------------------------

## 28. Over()
`OVER()`
: clause is the defining compoent of a window function.
```
WINDOW_FUNCTION() OVER (
    [PARTITION BY column_name]  -- 1. Divides the data into groups
    [ORDER BY column_name]      -- 2. Sorts the data inside each group
    [ROWS|RANGE frame_clause]   -- 3. Sets a moving boundary (e.g., last 3 days)
)
```

-----------------------------------------------------

## 29. Window Function
`Window Function`
:  are divided into four main categories based on what they do
1. Aggregate Window Functions
    - Functions: `SUM()`, `AVG()`, `COUNT()`, `MAX()`, `MIN()`
2. Ranking Window Functions
    - Functions: `ROW_NUMBER()`, `RANK()`, `DENSE_RANK()`, `NTILE(N)`
        - `ROW_NUMBER()` :  Assigns a unique, sequential integer (1, 2, 3, 4...).
        - `RANK()` – Assigns a rank, but skips numbers if there is a tie (1, 2, 2, 4...).
        - `DENSE_RANK()` – Assigns a rank, but does NOT skip numbers if there is a tie (1, 2, 2, 3...).
        - `NTILE(N)` – Divides the rows into \(N\) roughly equal groups (e.g., quartiles, percentiles).
3. Value (Analytics) Window Functions
    - Functions: `LAG()`, `LEAD()`, `FIRST_VALUE()`, `LAST_VALUE()`
        - `LAG()` – Grabs a value from a previous row.
        - `LEAD()` – Grabs a value from a subsequent (next) row.
        - `FIRST_VALUE()` – Grabs the first value in the window frame.
        - `LAST_VALUE()` – Grabs the last value in the window frame.
4. Statistical Window Functions
    - Functions: `CUME_DIST()`, `PERCENT_RANK()`
        
--------------------------------------------------------

## 30. Row_number()
`ROW_NUMBER()`
: window function to assign a unique, sequential integer to each row in a result set.
```
SELECT 
    ROW_NUMBER() OVER (ORDER BY column_name DESC) AS RowNum,
    column1, 
    column2
FROM your_table;
```

---------------------------------------------

## 31. Partition by
`PARTITION BY`
: a clause used within window functions(inside the over() cluase) to divide a query's result set into smaller groups or 'partitions'
- Unlike `GROUP BY`, which collapses your data into a single row per group
```
SELECT 
    column1, 
    column2,
    window_function() OVER (PARTITION BY column_to_group_by ORDER BY column_to_sort_by) AS alias_name
FROM table_name;
```

-------------------------------------------------

