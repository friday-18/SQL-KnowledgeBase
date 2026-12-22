# Lecture 2: Introduction to SQL

## 1. What is SQL?

SQL (Structured Query Language) is used to communicate with relational databases.

We use SQL to:
- Create databases and tables.
- Insert, update and delete data.
- Retrieve data.
- Generate reports.
- Manage database permissions.

## 2. Features of SQL

1. English-based: Uses simple keywords like SELECT, INSERT, UPDATE.
2. Easy to learn: No prior programming knowledge is required for basic SQL.
3. Not case-sensitive: SELECT and select mean the same thing.
4. 4GL: SQL is considered a Fourth Generation Language.
5. Supports RDBMS concepts: We can implement relational database concepts using SQL.
6. Reporting: SQL is widely used to generate simple to advanced business reports.

Example: 
```sql
SELECT * FROM Employees;
```

This retrieves all records from the Employees table.

## 3. SQL Databases

Some popular relational database systems are:

| Database | Company |
|---|---|
| Oracle | Oracle |
| DB2 | IBM |
| PostgreSQL | Open source |
| SQL Server | Microsoft |
| MySQL | Oracle |
| Teradata | Teradata |
| Sybase | SAP |
| MS Access | Microsoft |

Important: SQL is a language, whereas SQL Server, Oracle and MySQL are database management systems that support SQL.

## 4. Types of SQL Scripts

There are two types:

### 1. ANSI SQL
- Standard SQL syntax.
- Common across different database systems.
- Makes SQL more portable.

Example:
```sql
SELECT * FROM Employees;
```

### 2. Proprietary SQL
- Database-specific SQL syntax.
- Different databases provide their own additional features.

Example:

SQL Server:
```sql
SELECT TOP 5 * FROM Employees;
```

Oracle:
```sql
SELECT * FROM Employees
FETCH FIRST 5 ROWS ONLY;
```

Senior-level insight: Learning ANSI SQL first is beneficial because it makes switching between database technologies easier.

## 5. Types of SQL Commands

SQL commands are divided into five categories.

### A. DDL – Data Definition Language

Used to define or change database structures.

| Command | Purpose |
|---|---|
| CREATE | Creates objects |
| ALTER | Changes object structure |
| DROP | Deletes objects |
| TRUNCATE | Removes all table records |
| MODIFY | Changes column definitions in databases that support this syntax |

Example:
```sql
CREATE TABLE Employees (
    EmpID INT,
    EmpName VARCHAR(50)
);
```

This creates an Employees table.

### B. DML – Data Manipulation Language

Used to manipulate table data.

| Command | Purpose |
|---|---|
| INSERT | Adds records |
| UPDATE | Modifies records |
| DELETE | Deletes records |
| MERGE | Performs insert/update operations based on matching conditions |

Example:
```sql
INSERT INTO Employees
VALUES (1, 'Rahul');
```

Adds a new employee.

### C. DQL – Data Query Language

Used to retrieve data.

Main command:

SELECT
```sql
SELECT * FROM Employees;
```

This displays employee records.

### D. TCL – Transaction Control Language

Used to manage transactions.

| Command | Purpose |
|---|---|
| COMMIT | Saves transaction changes |
| ROLLBACK | Undoes uncommitted changes |
| SAVEPOINT | Creates a rollback point |
| LOCK | Controls concurrent access (implementation varies by database) |

Example:
```sql
BEGIN TRANSACTION;

UPDATE Employees
SET EmpName = 'Amit'
WHERE EmpID = 1;

ROLLBACK;
```

The update is undone.

### E. DCL – Data Control Language

Used to manage database permissions.

| Command | Purpose |
|---|---|
| GRANT | Gives permissions |
| REVOKE | Removes permissions |

Example:
```sql
GRANT SELECT ON Employees TO User1;
```

Allows User1 to read the Employees table, subject to database permissions.

Remember:
- DDL → Structure
- DML → Data modification
- DQL → Data retrieval
- TCL → Transactions
- DCL → Permissions

## 6. Programming in SQL

Sometimes normal SQL commands are insufficient for complex business requirements.

Therefore, databases provide programming extensions.

Examples:
- Procedures
- Functions
- Cursors
- Triggers

In SQL Server, the programming extension is called T-SQL.

In Oracle, it is called PL/SQL.

Example of a SQL Server stored procedure:
```sql
CREATE PROCEDURE GetEmployees
AS
BEGIN
    SELECT * FROM Employees;
END;
```

Execute it:
```sql
EXEC GetEmployees;
```

Real-world use: Companies use stored procedures to implement business logic, automate database operations and reuse SQL code.

## 7. Introduction to a SQL Database Environment

To work with SQL Server, we generally need four things.

SQL Server environment

1. SQL Server Installation

   Stores physical database files and provides the Database Engine to execute queries.

2. SQL Editor (SSMS)

   SQL Server Management Studio is a tool used to write and execute SQL queries.

3. Authentication

   Verifies who is connecting to the database.

4. Permissions

   Determines what the connected user can do.

Important difference:
- SQL Server = Database software.
- SSMS = Tool used to interact with SQL Server.

Think of SQL Server as the engine and SSMS as the control panel.

## 8. Features of SQL Server

Lecture mentions these important features:

1. Expanding language support: T-SQL, CLR integration and external language support such as Python and R.
2. Azure integration: Connects with Microsoft's cloud services.
3. Cross-platform: Supports Windows and Linux, including container-based deployments.
4. AI-powered optimization: Modern SQL Server capabilities help optimize query execution and database performance.

## 9. Editions of SQL Server

| Edition | Usage |
|---|---|
| Enterprise | Large organizations, advanced requirements |
| Standard | Medium-sized business applications |
| Developer | Development and testing; not production |
| Express | Free, lightweight applications |

Practical advice: SQL Server Developer Edition is useful for learning because it provides Enterprise-level features without requiring a production license.

## 10. Components of SQL Server

These components support different database-related activities.

| Component | Purpose |
|---|---|
| Database Engine | Stores, processes and retrieves data |
| SSIS | Data integration and ETL |
| SSRS | Reports and dashboards |
| SSAS | Analytics and OLAP |
| SQL Server Agent | Job scheduling and automation |

Let's understand the real-world usage:
- Database Engine: Stores customer and employee records.
- SSIS: Extracts data from multiple sources and loads it into a database.
- SSRS: Generates monthly sales reports.
- SSAS: Helps analyze sales across regions and time periods.
- SQL Agent: Automatically runs database maintenance and scheduled jobs.

# Lecture 2 – SQL Practical (T-SQL)

Let's understand each concept with simple explanations and practical examples.

## 1. SELECT – Retrieving records

SELECT is used to retrieve data from a table.

Display all columns and records:
```sql
SELECT * FROM emp;
```

- \* means all columns.
- No WHERE clause means all records are returned.

Display selected columns:
```sql
SELECT ename, sal FROM emp;
```

This displays only employee names and salaries.

Senior-level terminology:
- Projection = Selecting columns.
- Selection = Filtering rows.

Remember this difference. It is important in SQL.

## 2. WHERE – Filtering records

WHERE filters records based on a condition.

Example:
```sql
SELECT *
FROM emp
WHERE sal < 2000;
```

Displays employees earning less than 2000.
```sql
SELECT *
FROM emp
WHERE sal >= 3000;
```

Displays employees earning 3000 or more.

Important operators:

| Operator | Meaning |
|----------|---|
| ' = '    | Equal |
| ' > '    | Greater than |
| ' < '    | Less than |
| ' >= '   | Greater than or equal |
| ' <= '   | Less than or equal |
| ' <> '   | Not equal |

Note: Your lecture says above 3000, which means exclusive of 3000. The correct condition is:
```sql
WHERE sal > 3000;
```

## 3. Filtering string values

To retrieve a particular employee:
```sql
SELECT *
FROM emp
WHERE ename = 'smith';
```

String values must be enclosed in single quotes.

Case sensitivity:

Your lecture explains that:
- SQL Server is generally case-insensitive by default.
- Oracle string comparisons are generally case-sensitive.

Important senior-level clarification: SQL Server case sensitivity depends on the database or column collation. It is not guaranteed to be case-insensitive in every installation.

## 4. Comparing string values – Lexicographical comparison

Example:
```sql
SELECT *
FROM emp
WHERE ename > 'SMITH';
```

Here SQL compares strings character by character according to the database's collation rules.

Your lecture uses ASCII values:

| Character | ASCII |
|---|---|
| A | 65 |
| a | 97 |

For example, in an ASCII-based comparison, Z comes before a.

Important: Actual SQL Server string comparison depends on collation, so don't assume every comparison follows raw ASCII values.

Real-world usage: String comparisons can be used to filter names, codes and alphabetical ranges.

## 5. Comparing numbers directly

```sql
SELECT *
FROM emp
WHERE 99 > 1;
```

Returns all records because the condition is always TRUE.
```sql
SELECT *
FROM emp
WHERE 99 < 1;
```

Returns zero records because the condition is always FALSE.

Senior insight: Always check whether your WHERE condition depends on table data or is a constant condition.

## 6. Filtering date values

Example:
```sql
SELECT *
FROM emp
WHERE hiredate = '17-dec-1980';
```

This searches for employees hired on that date.

However, SQL Server date interpretation can depend on language and date format settings.

Better practice in SQL Server:
```sql
SELECT *
FROM emp
WHERE hiredate = '19801217';
```

This uses the unambiguous YYYYMMDD format.

What about this?
```sql
SELECT *
FROM emp
WHERE hiredate = '';
```

This is not the correct way to check missing dates.

Use:
```sql
SELECT *
FROM emp
WHERE hiredate IS NULL;
```

NULL means missing or unknown data.

## 7. AND and OR operators

These operators combine multiple conditions.

### AND operator

Both conditions must be TRUE.
```sql
SELECT *
FROM emp
WHERE job = 'clerk'
AND sal < 1000;
```

Meaning: Display employees who are clerks AND earn less than 1000.

### OR operator

At least one condition must be TRUE.
```sql
SELECT *
FROM emp
WHERE job = 'manager'
OR sal < 1000;
```

Meaning: Display managers OR employees earning less than 1000.

### Important: AND has higher precedence than OR

Consider:
```sql
SELECT *
FROM emp
WHERE job = 'manager'
OR job = 'clerk'
AND sal > 1000;
```

SQL evaluates AND first.

Therefore, the actual interpretation is:
```sql
WHERE job = 'manager'
OR (job = 'clerk' AND sal > 1000);
```

This means:
- Display all managers, regardless of salary.
- Display clerks earning above 1000.

The next query:
```sql
WHERE job = 'clerk'
OR job = 'manager'
AND sal > 1000;
```

Means:
```sql
WHERE job = 'clerk'
OR (job = 'manager' AND sal > 1000);
```

Here, all clerks are displayed, regardless of salary.

Best practice: Use parentheses whenever combining AND and OR.

Example:
```sql
SELECT *
FROM emp
WHERE (job = 'manager' OR job = 'clerk')
AND sal < 1000;
```

This displays managers and clerks earning less than 1000.

## 8. Multiple sets of conditions

Real-world business requirements often contain multiple groups of conditions.

Requirement:
- Clerks earning above 1100.
- Managers earning above 2900.

Correct SQL:
```sql
SELECT *
FROM emp
WHERE (job = 'clerk' AND sal > 1100)
OR
(job = 'manager' AND sal > 2900);
```

Think like a SQL engineer:

First, divide the business requirement into condition groups. Then connect those groups using AND or OR.

## 9. Column Aliases

Aliases give temporary alternative names to columns in query results.

Example:
```sql
SELECT ename, sal AS salary, deptno
FROM emp;
```

Here, sal appears as salary in the output.

You can also omit AS:
```sql
SELECT ename, sal salary, deptno
FROM emp;
```

Both are valid.

### Aliases containing spaces

Incorrect:
```sql
SELECT ename NAME OF EMPLOYEE
FROM emp;
```

Correct:
```sql
SELECT ename AS "NAME OF EMPLOYEE"
FROM emp;
```

SQL Server also supports square brackets:
```sql
SELECT ename AS [NAME OF EMPLOYEE]
FROM emp;
```

Best practice: Use meaningful aliases without spaces in professional SQL queries.

Example:
```sql
SELECT
    ename AS EmployeeName,
    sal AS Salary
FROM emp;
```

## 10. BETWEEN Operator

BETWEEN checks whether a value falls within a specified range.

Without BETWEEN:
```sql
SELECT *
FROM emp
WHERE sal >= 1100
AND sal <= 3000;
```

Using BETWEEN:
```sql
SELECT *
FROM emp
WHERE sal BETWEEN 1100 AND 3000;
```

Both queries are equivalent.

Important :
 BETWEEN "includes" both boundary values.

That means 1100 and 3000 are also included.

### NOT BETWEEN

```sql
SELECT *
FROM emp
WHERE sal NOT BETWEEN 1250 AND 3000;
```

Displays salaries below 1250 or above 3000.

The boundary values 1250 and 3000 are "excluded" from the result.

## 11. IN Operator

IN checks whether a value matches any value in a given list.

Without IN:
```sql
SELECT *
FROM emp
WHERE job = 'clerk'
OR job = 'manager';
```

Using IN:
```sql
SELECT *
FROM emp
WHERE job IN ('clerk', 'manager');
```

Both produce equivalent results.

Think of IN as multiple OR conditions.

### IN with numbers

```sql
SELECT *
FROM emp
WHERE sal IN (1250, 3000);
```

Displays employees earning exactly 1250 or 3000.

### NOT IN

```sql
SELECT *
FROM emp
WHERE job NOT IN ('clerk', 'manager');
```

Displays employees whose job is neither clerk nor manager.
```sql
SELECT *
FROM emp
WHERE sal NOT IN (1250, 3000);
```

Displays employees whose salary is neither 1250 nor 3000.

Senior-level insight: Be careful when using NOT IN with NULL values in its list. SQL's three-valued logic can cause unexpected results. Handle NULL explicitly when necessary.
(-- maybe 'exists' or 'not exists' keywords ??)

## Quick revision sheet

| Concept | Purpose |
|---|---|
| SELECT * | All columns |
| SELECT ename, sal | Selected columns |
| WHERE | Filter records |
| AND | Both conditions TRUE |
| OR | At least one condition TRUE |
| Parentheses | Control condition grouping |
| AS | Column alias |
| BETWEEN | Range filtering, inclusive |
| NOT BETWEEN | Outside a range |
| IN | Match any listed value |
| NOT IN | Exclude listed values |
| IS NULL | Find missing values |
