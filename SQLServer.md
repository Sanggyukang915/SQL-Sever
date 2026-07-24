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

  