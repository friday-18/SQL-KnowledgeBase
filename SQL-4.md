# Lecture 4 – SQL (Practical)

This practical covers several important SQL topics.

Topics covered:
1. DISTINCT
2. TOP
3. Date functions
4. Aggregate functions
5. CHAR vs VARCHAR
6. Constraints
7. DEFAULT values
8. Multiple-row INSERT
9. Copying tables
10. DELETE and UPDATE
11. Copying records between tables

## 1. DISTINCT – Removing duplicates

DISTINCT removes duplicate values from the query result.

Example:
```sql
SELECT DISTINCT job
FROM emp;
```

Suppose the job column contains:

| job |
|---|
| CLERK |
| MANAGER |
| CLERK |
| ANALYST |
| MANAGER |

Output:

| job |
|---|
| CLERK |
| MANAGER |
| ANALYST |

Each job appears only once.

### DISTINCT with multiple columns

```sql
SELECT DISTINCT deptno, job
FROM emp;
```

Here SQL checks the combination of both columns.

For example:

| deptno | job |
|---|---|
| 10 | CLERK |
| 10 | CLERK |
| 20 | CLERK |
| 20 | MANAGER |

Result:

| deptno | job |
|---|---|
| 10 | CLERK |
| 20 | CLERK |
| 20 | MANAGER |

Notice that CLERK appears twice because the department numbers are different.

### DISTINCT with expressions

```sql
SELECT DISTINCT sal * 12
FROM emp;
```

Calculates annual salary and removes duplicate annual salary values.

### DISTINCT with NULL

```sql
SELECT DISTINCT comm
FROM emp;
```

NULL is also treated as a distinct result value. Multiple NULL values appear as one NULL.

### DISTINCT with all columns

```sql
SELECT DISTINCT *
FROM emp;
```

Removes completely duplicated rows.

Senior-level insight: If empno is a primary key, then:
```sql
SELECT DISTINCT empno
FROM emp;
```

DISTINCT is unnecessary because primary key values are already unique.

### DISTINCT with ORDER BY

Correct:
```sql
SELECT DISTINCT sal
FROM emp
ORDER BY sal DESC;
```

Incorrect:
```sql
SELECT DISTINCT sal
FROM emp
ORDER BY empno;
```

SQL Server produces an error because, when using DISTINCT, ORDER BY expressions must appear in the SELECT list.

Without DISTINCT, this is allowed:
```sql
SELECT sal
FROM emp
ORDER BY empno;
```

## 2. TOP – Fetching limited records

TOP is used to retrieve a specified number or percentage of records.

### A. First 3 records

```sql
SELECT TOP 3 *
FROM emp;
```

Returns three records.

Important: Without ORDER BY, SQL Server does not guarantee which three records you get.

### B. First 50 percent

```sql
SELECT TOP 50 PERCENT *
FROM emp;
```

Returns approximately half the records, rounded up to a whole row.

### C. TOP with WHERE

```sql
SELECT TOP 2 *
FROM emp
WHERE job = 'SALESMAN';
```

Returns two salesman records.

### D. Highest 3 salaries

```sql
SELECT DISTINCT TOP 3 sal
FROM emp
ORDER BY sal DESC;
```

This is particularly important.

Suppose salaries are:

5000, 4000, 4000, 3000, 2000

Result:

5000, 4000, 3000

Why DISTINCT?

Because we want the top three unique salary values, not just three employee records.

Senior-level insight: Use TOP with ORDER BY whenever you need predictable top-N results.

## 3. Date Functions – T-SQL

SQL Server provides date functions to retrieve, calculate and manipulate dates.

### A. GETDATE()

Returns the current system date and time.
```sql
SELECT GETDATE();
```

Example output:

2026-12-24 19:30:00

Example format; actual output depends on execution time.

### B. DATENAME()

Returns a particular date part as text.

Syntax:
```sql
DATENAME(datepart, date)
```

Examples:
```sql
SELECT DATENAME(dd, GETDATE());
```

Returns the day number.
```sql
SELECT DATENAME(dw, GETDATE());
```

Returns the weekday name.

Example: Wednesday.
```sql
SELECT DATENAME(mm, GETDATE());
```

Returns the month name.

Example: December.

### Common date parts

| Date part | Meaning |
|---|---|
| yy / yyyy | Year |
| qq / q | Quarter |
| mm / m | Month |
| dd / d | Day |
| dy / y | Day of year |
| dw | Weekday |
| wk / ww | Week |
| hh | Hour |
| mi / n | Minute |
| ss | Second |
| ms | Millisecond |

Example: Find employees hired in December.
```sql
SELECT *
FROM emp
WHERE DATENAME(mm, hiredate) = 'December';
```

### C. DATEPART()

Returns a date part as an integer.
```sql
SELECT DATEPART(mm, GETDATE());
```

If the month is December, output is 12.

Difference:
- DATENAME → Returns text.
- DATEPART → Returns an integer.

### D. DATEDIFF()

Calculates the difference between two dates in a specified unit.

Syntax:
```sql
DATEDIFF(datepart, startdate, enddate)
```

Examples:
```sql
SELECT DATEDIFF(yy, '1984', '1997');
```

Output: 13
```sql
SELECT DATEDIFF(mm, '1984', '1986');
```

Output: 24
```sql
SELECT DATEDIFF(qq, '1984', '1986');
```

Output: 8
```sql
SELECT DATEDIFF(dd, '1984', '1986');
```

Output: 731

Real-world example: Employee experience
```sql
SELECT
    ename,
    hiredate,
    DATEDIFF(yy, hiredate, GETDATE()) AS [Years in Company]
FROM emp;
```

Calculates the number of year boundaries crossed since joining.

Important: DATEDIFF(yy) does not calculate exact completed years. For example, someone hired in December may get a year count that increases in January, even before their anniversary.

### E. DATEADD()

Adds or subtracts a specified date interval.

Syntax:
```sql
DATEADD(datepart, number, date)
```

Add three days:
```sql
SELECT DATEADD(day, 3, hiredate)
FROM emp;
```

Subtract three days:
```sql
SELECT DATEADD(day, -3, hiredate)
FROM emp;
```

Add three months:
```sql
SELECT DATEADD(month, 3, hiredate)
FROM emp;
```

Add three years:
```sql
SELECT DATEADD(year, 3, hiredate)
FROM emp;
```

Add two quarters:
```sql
SELECT DATEADD(quarter, 2, hiredate)
FROM emp;
```

Two quarters = Six months.

Real-world usage: Calculating contract expiry dates, subscription renewals and employee anniversaries.

### F. GETDATE() with addition and subtraction

Your practical includes:
```sql
SELECT GETDATE() + 3;
```

Adds three days to the current date.
```sql
SELECT GETDATE() - 3;
```

Subtracts three days.

For professional SQL development, prefer DATEADD() because it clearly specifies the date unit.

## 4. CONVERT() – Formatting dates

CONVERT() changes a value from one data type to another.

Syntax:
```sql
CONVERT(data_type(length), expression, style)
```

Example:
```sql
SELECT CONVERT(VARCHAR(30), GETDATE(), 105);
```

The third argument, 105, controls the date format.

### Important date formats

| Style | Format | Example |
|---|---|---|
| 101 | MM/DD/YY | 12/24/26 |
| 103 | DD/MM/YY | 24/12/26 |
| 104 | DD.MM.YY | 24.12.26 |
| 105 | DD-MM-YY | 24-12-26 |
| 106 | DD Mon YY | 24 Dec 26 |
| 108 | HH:MI:SS | 19:30:00 |
| 112 | YYYYMMDD | 20261224 |
| 120 | YYYY-MM-DD HH:MI:SS | 2026-12-24 19:30:00 |
| 121 | YYYY-MM-DD HH:MI:SS.mmm | Includes milliseconds |

Examples:
```sql
SELECT CONVERT(VARCHAR(30), GETDATE(), 105);

SELECT CONVERT(VARCHAR(30), GETDATE(), 104);

SELECT CONVERT(VARCHAR(30), GETDATE(), 103);
```

Practical example
```sql
SELECT
    ename,
    CONVERT(VARCHAR(30), hiredate, 103) AS HireDate
FROM emp;
```

Displays employee names and formatted joining dates.

Remember: CONVERT with a style is useful for displaying dates in reports. Avoid converting date columns to strings when filtering dates if you can use date ranges instead.

## 5. Ignoring the time portion of a date

This is a very important real-world SQL problem.

Suppose a table contains:
```sql
CREATE TABLE date_with_time
(
    Sr_No INT IDENTITY,
    Dev_ID INT,
    Last_Modified_Date DATETIME
);
```

Insert records:
```sql
INSERT INTO date_with_time
VALUES (101, '31-Mar-2013 12:31:06');

INSERT INTO date_with_time
VALUES (102, '31-Mar-2013 07:35:18');

INSERT INTO date_with_time
VALUES (103, '31-Mar-2013 11:45:03');

INSERT INTO date_with_time
VALUES (101, '01-Apr-2013 09:41:06');
```

Now:
```sql
SELECT *
FROM date_with_time
WHERE Last_Modified_Date = '31-Mar-2013';
```

Why might this return no records?

Because SQL Server interprets the date-only value as midnight:

31-Mar-2013 00:00:00

But the stored records have different times.

### Method shown in your lecture

```sql
SELECT *
FROM date_with_time
WHERE CONVERT(VARCHAR, Last_Modified_Date, 106)
      = '31 Mar 2013';
```

This converts dates into strings and ignores the time portion.

### Better professional approach

```sql
SELECT *
FROM date_with_time
WHERE Last_Modified_Date >= '20130331'
AND Last_Modified_Date < '20130401';
```

This retrieves every record on March 31, regardless of time.

### Senior-level best practice

Prefer date-range filtering over converting the column inside WHERE. It can allow SQL Server to use an index efficiently.

## 6. Multi-Row Functions – Aggregate Functions

Aggregate functions process multiple records and return a single result for the entire input set or each group.

Your lecture introduces five important functions:
1. SUM()
2. AVG()
3. MAX()
4. MIN()
5. COUNT()

### A. SUM() – Total

Calculates the sum of numeric values.
```sql
SELECT SUM(sal)
FROM emp;
```

Returns the total salary of all employees.

Other examples:
```sql
SELECT SUM(comm)
FROM emp;
```

Calculates total commission, ignoring NULL values.
```sql
SELECT SUM(DISTINCT sal)
FROM emp;
```

Adds only unique salary values.

You can also use expressions:
```sql
SELECT SUM(sal * 12)
FROM emp;
```

Calculates the combined annual salary.
```sql
SELECT SUM(LEN(ename))
FROM emp;
```

Adds the character lengths of all employee names.

Important: SUM works with numeric expressions, not string or date columns.

### B. AVG() – Average

Calculates the average of numeric values.
```sql
SELECT AVG(sal)
FROM emp;
```

Returns average employee salary.
```sql
SELECT AVG(comm)
FROM emp;
```

Returns average commission, ignoring NULL values.

### Filtering before aggregation

Requirement: Find the average salary of employees earning more than 2400.
```sql
SELECT AVG(sal)
FROM emp
WHERE sal > 2400;
```

SQL first filters employees and then calculates the average.

This is an important concept: WHERE filters rows before aggregation.

### C. MAX() – Maximum

Returns the highest value.
```sql
SELECT MAX(sal)
FROM emp;
```

Returns the highest salary.

It can also work with strings:
```sql
SELECT MAX(ename)
FROM emp;
```

Returns the highest name according to the database's collation-based ordering.

And dates:
```sql
SELECT MAX(hiredate)
FROM emp;
```

Returns the latest joining date.

### D. MIN() – Minimum

Returns the lowest value.
```sql
SELECT MIN(sal)
FROM emp;
```

Other examples:
```sql
SELECT MIN(ename)
FROM emp;

SELECT MIN(hiredate)
FROM emp;
```

These return the minimum name and earliest joining date, respectively, according to their data types and comparison rules.

### E. COUNT() – Counting records

COUNT calculates how many values or records are present.

Your lecture demonstrates several forms.

COUNT(column):
```sql
SELECT COUNT(comm)
FROM emp;
```

Counts only employees with non-NULL commission.

COUNT(primary key):
```sql
SELECT COUNT(empno)
FROM emp;
```

If EMPNO is a primary key, this counts all employees.

COUNT(\*):
```sql
SELECT COUNT(*)
FROM emp;
```

Counts all rows, including rows containing NULL values.

COUNT with a constant:
```sql
SELECT COUNT(1)
FROM emp;
```

Also counts all rows.
```sql
SELECT COUNT('Stark')
FROM emp;
```

Also counts all rows because the expression is non-NULL for every row.

### Important correction to your lecture

Your notes suggest:
- COUNT(1) is super fast.
- COUNT(\*) is slow.
- COUNT('Stark') is intermediate.

This is not a reliable performance rule.

In SQL Server, COUNT(\*), COUNT(1) and COUNT('Stark') generally have equivalent counting semantics, and the optimizer can produce equivalent execution plans.

Professional recommendation: Use COUNT(\*) when you want to count rows. It communicates your intention clearly.

### COUNT with WHERE

```sql
SELECT COUNT(1)
FROM emp
WHERE comm IS NULL;
```

Counts employees whose commission is missing.

### Aggregate functions and empty tables

Your lecture creates:
```sql
CREATE TABLE c1(a INT);
```

Then:
```sql
SELECT
    SUM(a) AS [Sum],
    AVG(a) AS [Avg],
    MAX(a) AS [Max],
    MIN(a) AS [Min],
    COUNT(a) AS [Count]
FROM c1;
```

If the table has no records:

| Sum | Avg | Max | Min | Count |
|---|---|---|---|---|
| NULL | NULL | NULL | NULL | 0 |

Remember: COUNT returns zero, while the other aggregate functions return NULL for an empty input.

## 7. CHAR vs VARCHAR

Both are used to store string/text data, but they behave differently.

### CHAR(n)

- Fixed-length storage.
- Reserves the declared length.
- Shorter values are padded with spaces.

### VARCHAR(n)

- Variable-length storage.
- Stores the actual value length plus storage overhead.
- Does not pad values to the declared maximum length.

Example:
```sql
CREATE TABLE k1
(
    a CHAR(10),
    b VARCHAR(10)
);

INSERT INTO k1
VALUES ('John', 'John');
```

Here:
- CHAR reserves 10 characters.
- VARCHAR stores the four-character value.

### LEN() vs DATALENGTH()

Your lecture demonstrates an important difference.
```sql
SELECT LEN(a), LEN(b)
FROM k1;
```

LEN() returns the character count, excluding trailing spaces.
```sql
SELECT
    DATALENGTH(a) AS [Char Length],
    DATALENGTH(b) AS [Varchar Length]
FROM k1;
```

DATALENGTH() returns the number of bytes used.

For this example:

| Function | CHAR(10) | VARCHAR(10) |
|---|---|---|
| LEN() | 4 | 4 |
| DATALENGTH() | 10 | 4 |

### What happens if we insert a long value?

```sql
INSERT INTO k1
VALUES (
    'John',
    'Johnjkghsuihfgsuirfhsdjfhsdjfhsdsdfsdf'
);
```

This fails because the VARCHAR column has a maximum length of 10 characters.

### What happens without specifying length?

```sql
CREATE TABLE k2
(
    a CHAR,
    b VARCHAR
);
```

In SQL Server, the default length for these declarations is 1.

Therefore:
```sql
INSERT INTO k2 VALUES ('a', 'a');
```

Works.
```sql
INSERT INTO k2 VALUES ('ab', 'a');
```

Fails because ab exceeds the CHAR column's length.

### Important length limit

```sql
CREATE TABLE k3
(
    a CHAR(8000),
    b VARCHAR(9000)
);
```

This fails because the combined maximum declared row size exceeds SQL Server's in-row limit for these fixed/variable-length columns.

When to use what?

| CHAR | VARCHAR |
|---|---|
| Fixed-length codes | Names |
| Country codes | Email addresses |
| Fixed-size identifiers | Addresses |
| Fixed-format values | Descriptions |

Senior-level advice: Use VARCHAR for most variable-length text. Use CHAR when the data genuinely has a fixed length.

## 8. Constraints – Rules for maintaining data quality

Constraints are rules applied to table columns to prevent invalid data.

Imagine a customer table.

You don't want:
- Duplicate customer IDs.
- Missing customer names.
- Duplicate credit card numbers.
- Invalid transaction amounts.

Constraints solve these problems.

There are five important constraints in your lecture.

Five important constraints

| Constraint | Purpose |
|---|---|
| PRIMARY KEY | Uniquely identifies each row |
| NOT NULL | Prevents missing values |
| UNIQUE | Prevents duplicate values |
| CHECK | Enforces a condition |
| FOREIGN KEY | Maintains relationships between tables |

### A. Column-level constraints

A constraint declared alongside a column definition is called a column-level constraint.

Your example:
```sql
CREATE TABLE customer_master
(
    Custid INT PRIMARY KEY,
    CustName VARCHAR(30) NOT NULL,
    Credit_Card_Number VARCHAR(15) UNIQUE,
    Amount INT CHECK(Amount >= 500)
);
```

Let's understand each one.

1. PRIMARY KEY
```sql
Custid INT PRIMARY KEY
```

- Cannot contain NULL.
- Cannot contain duplicate values.
- Uniquely identifies each customer.

Example:

| Custid | CustName |
|---|---|
| 1 | John |
| 2 | Martin |

Inserting another customer with Custid 1 will fail.

2. NOT NULL
```sql
CustName VARCHAR(30) NOT NULL
```

Customer name is mandatory.

This fails:
```sql
INSERT INTO customer_master
VALUES (2, NULL, 'I90', 700);
```

3. UNIQUE
```sql
Credit_Card_Number VARCHAR(15) UNIQUE
```

Prevents duplicate credit card numbers.

SQL Server UNIQUE constraints generally allow one NULL in a single-column unique constraint.

4. CHECK
```sql
Amount INT CHECK(Amount >= 500)
```

Only amounts greater than or equal to 500 are accepted.

This fails:
```sql
INSERT INTO customer_master
VALUES (5, 'John', 'I91', 300);
```

Because 300 is less than 500.

### B. Foreign Key constraint

Your lecture creates a second table:
```sql
CREATE TABLE customer_transaction
(
    Custid INT REFERENCES customer_master,
    TrID INT
);
```

This establishes a relationship between:
- customer_master → Parent table.
- customer_transaction → Child table.

The Custid in the child table must match an existing customer ID in the parent table, unless it is NULL.

Example:
```sql
INSERT INTO customer_master
VALUES (1, 'John', 'I89', 800);
```

Now:
```sql
INSERT INTO customer_transaction
VALUES (78, 101);
```

Fails because customer 78 does not exist.

But:
```sql
INSERT INTO customer_transaction
VALUES (1, 101);
```

Works because customer 1 exists.

This also works:
```sql
INSERT INTO customer_transaction
VALUES (NULL, 103);
```

Why?

Because a nullable foreign key can contain NULL.

Real-world usage: An order must belong to an existing customer. A transaction must reference an existing account.

### Important difference: PRIMARY KEY vs UNIQUE

| PRIMARY KEY | UNIQUE |
|---|---|
| Unique values | Unique values |
| Cannot contain NULL | Can allow NULL |
| One primary key constraint per table | Multiple unique constraints possible |
| Main row identifier | Additional uniqueness rule |

## 9. Table-level constraints

Constraints can also be declared separately after all column declarations.

Example:
```sql
CREATE TABLE employees_master
(
    empid INT,
    ename VARCHAR(20) NOT NULL,
    license_no INT,
    salary INT,

    PRIMARY KEY(empid),
    UNIQUE(license_no),
    CHECK(salary >= 50000)
);
```

This achieves the same basic purpose as column-level constraints.

### Creating a foreign key at table level

```sql
CREATE TABLE employees_details
(
    empid INT,
    project_id CHAR(5),
    manager_id INT,
    client_id CHAR(4),

    FOREIGN KEY(empid)
    REFERENCES employees_master(empid)
);
```

Now employees_details.empid references employees_master.empid.

### When is table-level declaration mandatory?

Your lecture covers two important scenarios.

Scenario 1: Comparing two columns

Requirement: Column d must always be greater than column c.

Incorrect:
```sql
CREATE TABLE k3
(
    a INT,
    b INT,
    c INT,
    d INT CHECK(d > c)
);
```

In SQL Server, a column-level CHECK can reference other columns in the same table, so this example is actually valid in SQL Server.

However, your lecture demonstrates the table-level approach:
```sql
CREATE TABLE k3
(
    a INT,
    b INT,
    c INT,
    d INT,
    CHECK(d > c)
);
```

Both enforce the same condition.

Scenario 2: Composite primary key

A composite primary key uses multiple columns together to uniquely identify a row.

Example:
```sql
CREATE TABLE first_attempt_marks
(
    rollno INT,
    s_subject VARCHAR(20),
    marks INT,

    PRIMARY KEY(rollno, s_subject)
);
```

Imagine:

| rollno | s_subject | marks |
|---|---|---|
| 1 | Maths | 90 |
| 1 | Science | 85 |
| 2 | Maths | 75 |

Roll number alone is not unique.

Subject alone is not unique.

But the combination of roll number and subject is unique.

This is a composite primary key.

## 10. Naming constraints

Your lecture recommends giving constraints meaningful names.

Why?

Suppose a user enters an invalid value and SQL Server returns an error.

A system-generated constraint name is difficult to understand.

Example:
```sql
CREATE TABLE t7
(
    a INT,
    b INT CONSTRAINT t7_b_above_10 CHECK(b > 10)
);
```

Now:
```sql
INSERT INTO t7 VALUES (1, 6);
```

Fails because b must be greater than 10.

But the error message identifies the meaningful constraint name:

t7_b_above_10

Senior-level best practice: Always use meaningful names for constraints in production database design.

Examples:
- PK_Employees
- FK_Orders_Customers
- UQ_Customers_Email
- CK_Employees_Salary

## 11. DEFAULT Constraint

A DEFAULT constraint automatically supplies a value when an INSERT statement does not provide a value for that column.

Example:
```sql
CREATE TABLE customers
(
    custid INT PRIMARY KEY,
    custname VARCHAR(40),
    custcity VARCHAR(50) DEFAULT 'Bangalore',
    amount INT
);
```

Here, Bangalore is the default city.

### A. Explicitly using DEFAULT

```sql
INSERT INTO customers
VALUES (1, 'Smith', DEFAULT, 3000);
```

Result:

| custid | custname | custcity | amount |
|---|---|---|---|
| 1 | Smith | Bangalore | 3000 |

### B. Omitting the column

```sql
INSERT INTO customers
    (custid, custname, amount)
VALUES
    (2, 'Martin', 2000);
```

Since custcity is omitted, SQL Server automatically uses Bangalore.

### C. Inserting NULL explicitly

```sql
INSERT INTO customers
VALUES (3, NULL, NULL, NULL);
```

Here, custcity becomes NULL.

Important: DEFAULT is applied when the column is omitted or DEFAULT is explicitly specified. It does not replace an explicitly supplied NULL.

### D. Inserting only selected columns

```sql
INSERT INTO customers(custid)
VALUES (4);
```

Other columns receive:
- custname → NULL
- custcity → Bangalore
- amount → NULL

```sql
INSERT INTO customers(custid, custcity)
VALUES (5, NULL);
```

Here custcity is NULL, not Bangalore.

Remember the difference:

| INSERT behaviour | Result |
|---|---|
| Column omitted | DEFAULT value |
| DEFAULT specified | DEFAULT value |
| NULL specified | NULL |
| No DEFAULT and column omitted | NULL if nullable; otherwise error |

Real-world usage: Default country, city, account status, registration date and record creation date.

## 12. Inserting Multiple Records

Normally, we insert one record at a time.

But SQL Server allows multiple records through one INSERT statement.

Example:
```sql
CREATE TABLE t100
(
    a INT,
    b INT CHECK(b > 5),
    c INT
);
```

Insert multiple records:
```sql
INSERT INTO t100
VALUES
    (1, 10, 2),
    (2, 11, 8),
    (3, 16, 5);
```

All three records are valid because every b value is greater than 5.

### What happens if one record is invalid?

```sql
INSERT INTO t100
VALUES
    (4, 10, 2),
    (5, 2, 8),
    (6, 16, 5);
```

The second record violates the CHECK constraint.

Result: The entire INSERT statement fails, and none of these three rows are inserted.

Senior-level insight: Constraints protect the entire table from invalid data, even when multiple records are inserted together.

## 13. Duplicating a Table – SELECT INTO

SQL Server provides SELECT INTO to create a new table using the results of another query.

Syntax:
```sql
SELECT *
INTO new_table
FROM existing_table;
```

Example:
```sql
SELECT *
INTO NewEmp1
FROM emp;
```

What happens?
1. SQL Server creates NewEmp1.
2. Copies the column structure.
3. Copies all records.

### Important: Destination table must not exist

This fails if NewEmp1 already exists:
```sql
SELECT *
INTO NewEmp1
FROM emp;
```

You can create another table:
```sql
SELECT *
INTO NewEmp2
FROM emp;
```

Copy only table structure, not records

Your lecture uses a clever trick:
```sql
SELECT *
INTO NewEmp6
FROM emp
WHERE 89 > 236;
```

Why does this work?
- 89 > 236 is FALSE.
- No records satisfy the condition.
- SQL Server creates the table structure.
- Zero records are copied.

### Important limitation of SELECT INTO

SELECT INTO does not automatically copy all the original table's constraints, indexes, triggers and relationships.

For production database duplication, these must be handled separately.

### Adding a primary key afterward

```sql
ALTER TABLE NewEmp1
ADD CONSTRAINT NewEmp1_empno_pk
PRIMARY KEY(empno);
```

Now NewEmp1 has a primary key on empno.

## 14. DELETE – Removing records

DELETE removes records from a table.

### A. Delete selected records

Requirement: Delete all clerks from NewEmp1.
```sql
DELETE FROM NewEmp1
WHERE job = 'Clerk';
```

Only matching records are deleted.

### B. Delete all records

```sql
DELETE FROM NewEmp1;
```

Removes every record.

But the table structure remains.

### Be careful

Never execute DELETE without WHERE unless you genuinely intend to delete every row.

### DELETE vs DROP vs TRUNCATE

| Command | What happens? |
|---|---|
| DELETE | Removes records |
| TRUNCATE | Removes all records efficiently |
| DROP | Removes the entire table |

Remember:
- DELETE keeps the table.
- TRUNCATE keeps the table.
- DROP removes the table itself.

In SQL Server, DELETE can be rolled back when performed inside an appropriate transaction. TRUNCATE can also be rolled back inside a transaction.

## 15. UPDATE – Modifying existing records

UPDATE changes existing data.

### A. Update salary of employees in department 20

Requirement: Increase salary by 500.
```sql
UPDATE NewEmp2
SET Sal = Sal + 500
WHERE Deptno = 20;
```

Example:

| Employee | Old Salary | New Salary |
|---|---|---|
| Smith | 800 | 1300 |
| Jones | 2975 | 3475 |

Only department 20 employees are affected.

### B. Update multiple columns

```sql
UPDATE NewEmp2
SET
    Sal = Sal + 700,
    job = 'Manager2'
WHERE job = 'MANAGER';
```

This performs two updates in one statement:
- Increases salary by 700.
- Changes job to Manager2.

### C. Update all commissions to NULL

```sql
UPDATE NewEmp2
SET Comm = NULL;
```

Because there is no WHERE clause, every record is updated.

Important: UPDATE without WHERE modifies every row.

### Senior-level best practice

Before executing an UPDATE or DELETE, first execute a SELECT with the same WHERE condition.

For example:
```sql
SELECT *
FROM NewEmp2
WHERE Deptno = 20;
```

Check the affected records.

Then execute:
```sql
UPDATE NewEmp2
SET Sal = Sal + 500
WHERE Deptno = 20;
```

This simple habit prevents many production mistakes.

## 16. Copying Records from One Table to Another

Your lecture demonstrates another important technique.

First, create a destination table without records.
```sql
SELECT *
INTO NewEmp7
FROM emp
WHERE 1 = 2;
```

Because 1 = 2 is FALSE:
- NewEmp7 is created.
- No records are copied.

Now insert records:
```sql
INSERT INTO NewEmp7
SELECT *
FROM emp;
```

All records from emp are copied into NewEmp7.

### Difference between SELECT INTO and INSERT INTO SELECT

| SELECT INTO | INSERT INTO SELECT |
|---|---|
| Creates a new table | Uses an existing table |
| Copies structure and query results | Copies records |
| Destination must not exist | Destination must exist |
| SQL Server-specific syntax | Supported by ANSI SQL |

### Real-world example

Imagine a company wants to create a backup copy of employee records for reporting.
```sql
SELECT *
INTO Employee_Backup
FROM emp;
```

For an existing reporting table:
```sql
INSERT INTO Employee_Reporting
SELECT *
FROM emp;
```

The destination columns must be compatible in number, order and data types.

Professional recommendation: Explicitly list the destination and source columns instead of relying on SELECT \*, especially in production code.

# Lecture 4 – Final Revision

Here are the most important concepts to remember.

| Topic | Remember |
|---|---|
| DISTINCT | Removes duplicate results |
| TOP | Limits returned records |
| GETDATE | Current date and time |
| DATENAME | Returns date part as text |
| DATEPART | Returns date part as integer |
| DATEDIFF | Calculates date difference |
| DATEADD | Adds/subtracts date intervals |
| CONVERT | Converts data types and formats dates |
| SUM | Calculates total |
| AVG | Calculates average |
| MAX | Finds maximum |
| MIN | Finds minimum |
| COUNT | Counts records or non-NULL values |
| CHAR | Fixed-length string |
| VARCHAR | Variable-length string |
| PRIMARY KEY | Unique row identification |
| FOREIGN KEY | Connects related tables |
| CHECK | Validates conditions |
| DEFAULT | Supplies default values |
| SELECT INTO | Creates and populates a new table |
| DELETE | Removes records |
| UPDATE | Modifies records |
| INSERT INTO SELECT | Copies records into an existing table |
