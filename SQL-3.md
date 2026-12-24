# Lecture 3 – SQL Practical (T-SQL)

We'll keep it simple and practical, following your lecture in the same order. I'll explain what each query does, why we use it, and important mistakes to avoid.

## 1. IS NULL and IS NOT NULL

First, understand NULL.

NULL means a value is missing or unknown. It is not the same as:
- Zero (0)
- Empty string ('')
- Space (' ')
- A normal value

### IS NULL

Find employees whose commission is missing.
```sql
SELECT *
FROM emp
WHERE comm IS NULL;
```

### IS NOT NULL

Find employees whose commission is available.
```sql
SELECT *
FROM emp
WHERE comm IS NOT NULL;
```

Remember:

| Condition | Meaning |
|---|---|
| IS NULL | Missing value |
| IS NOT NULL | Available value |

### Important: Never use = NULL

```sql
SELECT *
FROM emp
WHERE comm = NULL;
```

This does not correctly find NULL values.

Why? Because NULL represents an unknown value. SQL cannot determine whether an unknown value equals another value.

Always use IS NULL or IS NOT NULL.

## 2. NULL inside IN and NOT IN

Your lecture demonstrates an important SQL behaviour.

### IN with NULL

```sql
SELECT *
FROM emp
WHERE comm IN (300, 500, NULL);
```

Think of IN as:
```sql
comm = 300
OR comm = 500
OR comm = NULL
```

The first two conditions can match actual values. The NULL comparison produces UNKNOWN.

Therefore, employees with commission 300 or 500 are returned, but NULL commissions are not.

### NOT IN with NULL

```sql
SELECT *
FROM emp
WHERE comm NOT IN (300, 500, NULL);
```

Think of NOT IN as:
```sql
comm <> 300
AND comm <> 500
AND comm <> NULL
```

The last condition is UNKNOWN.

Therefore, no rows satisfy the complete condition.

### Important interview concept

Avoid putting NULL inside a NOT IN list.

If you want employees whose commission is neither 300 nor 500, including employees with missing commission, write:
```sql
SELECT *
FROM emp
WHERE comm NOT IN (300, 500)
   OR comm IS NULL;
```

## 3. Pattern Matching – LIKE and NOT LIKE

Sometimes we don't know the complete value.

For example:
- Find employees whose names start with S.
- Find names ending with R.
- Find names containing I.

We use LIKE for this.

SQL Server supports two main wildcards:

| Wildcard | Meaning |
|---|---|
| % | Zero or more characters |
| _ | Exactly one character |

### A. Names starting with S

```sql
SELECT *
FROM emp
WHERE ename LIKE 'S%';
```

Examples: SMITH, SCOTT, STEVEN.

### B. Names ending with R

```sql
SELECT *
FROM emp
WHERE ename LIKE '%R';
```

### C. Names containing I

```sql
SELECT *
FROM emp
WHERE ename LIKE '%I%';
```

### D. Names NOT starting with S

```sql
SELECT *
FROM emp
WHERE ename NOT LIKE 'S%';
```

This excludes names beginning with S.

## 4. Understanding underscore (_)

_ replaces exactly one character.

Suppose your code is:
```sql
SELECT *
FROM pcodes
WHERE code LIKE '%01';
```

This finds codes ending in 01, regardless of how many characters come before 01.

But your requirement is:

After the first two characters, there should be 01.

Correct:
```sql
SELECT *
FROM pcodes
WHERE code LIKE '__01';
```

Here:
- First _ = First character.
- Second _ = Second character.
- 01 = Exact ending.

For example, AB01 matches, but ABC01 does not.

## 5. Escape character in LIKE

What if the actual data contains %?

For example:

A%5ty6C01

Normally, % is a wildcard. To search for an actual percentage symbol, we need an escape character.
```sql
SELECT *
FROM pcodes
WHERE code LIKE 'A\%%C01' ESCAPE '\';
```

Explanation:
- A = Starts with A.
- \\% = Actual percentage symbol.
- % = Any number of characters.
- C01 = Ends with C01.
- ESCAPE '\\' = Treat backslash as the escape character.

Another example:
```sql
SELECT *
FROM pcodes
WHERE code LIKE 'A\%%' ESCAPE '\';
```

Finds codes starting with the literal characters A%.

Remember: = checks exact values, whereas LIKE supports pattern matching.
```sql
WHERE ename = 'S%'
```

Looks for the exact text S%.
```sql
WHERE ename LIKE 'S%'
```

Looks for names starting with S.

## 6. Expression Columns and SQL Functions

An expression column is a calculated value created directly inside a SELECT statement.

You don't need to create a new column in the actual table.

### A. Performing calculations

```sql
SELECT 6 + 7
FROM emp;
```

This displays 13 for every employee record.

Why?

Because 6 + 7 is a constant expression. SQL Server evaluates it for every returned row.

You can also execute:
```sql
SELECT 6 + 7;
```

Output: 13

Other examples:
```sql
SELECT 40 / 10;
```

Output: 4

### B. Calculating annual salary

Suppose the employee's monthly salary is stored in sal.

Requirement: Display employee name, monthly salary and annual salary.
```sql
SELECT
    ename,
    sal,
    sal * 12 AS [Annual Salary]
FROM emp;
```

Here:
- sal = Monthly salary.
- sal * 12 = Annual salary.
- AS = Gives a temporary column name.

Real-world usage: Calculating annual salaries, taxes, discounts, commissions and totals.

## 7. Concatenation

Concatenation means joining multiple values to form one string.

In SQL Server, + can be used for string concatenation.

### A. Joining two strings

```sql
SELECT ename + job
FROM emp;
```

If:
- ename = SMITH
- job = CLERK

Output:

SMITHCLERK

To add a space:
```sql
SELECT ename + ' ' + job
FROM emp;
```

Output:

SMITH CLERK

### B. Difference between numbers and strings

Understand these examples:
```sql
SELECT 2 + 3;
```

Output: 5
```sql
SELECT '2' + '3';
```

Output: 23

Why?
- Numbers are added mathematically.
- Strings are joined together.

### C. Mixing numbers and strings

```sql
SELECT '2' + 3;
```

SQL Server implicitly converts the string '2' into a number.

Output: 5

Similarly:
```sql
SELECT 2 + '3';
```

Output: 5

But:
```sql
SELECT 3 + 'Dentsu';
```

Produces a conversion error because Dentsu cannot be converted into a number.

### D. Concatenating a string and numeric column

```sql
SELECT ename + sal
FROM emp;
```

This produces an error because SQL Server cannot directly concatenate a VARCHAR value and a numeric value using +.

Solution: Convert the number into a string.
```sql
SELECT ename + CAST(sal AS VARCHAR(20))
FROM emp;
```

### E. Creating business sentences

```sql
SELECT
    'Mr. ' + ename +
    ' works in the department ' +
    CAST(deptno AS VARCHAR(10)) AS Details
FROM emp;
```

Example output:

Mr. SMITH works in the department 20

Here:
- 'Mr. ' is a literal.
- ' works in the department ' is another literal.
- ename and deptno are table columns.

Real-world usage: Generating customer messages, employee descriptions and formatted reports.

### Important: NULL and concatenation

```sql
SELECT 'abc' + NULL;
```

Result: NULL under the usual SQL Server concatenation settings.

For employee records:
```sql
SELECT
    ename,
    comm,
    ename + CAST(comm AS VARCHAR(20))
FROM emp;
```

If comm is NULL, the concatenated result is also NULL.

We'll solve this using NULL-handling functions.

## 8. ORDER BY – Sorting records

ORDER BY is used to arrange query results.

Two sorting directions:
- ASC = Ascending.
- DESC = Descending.

### A. Sort employee names

```sql
SELECT *
FROM emp
ORDER BY ename ASC;
```

Names are arranged in ascending order.

ASC is the default, so you can write:
```sql
SELECT *
FROM emp
ORDER BY ename;
```

### B. Highest salary first

```sql
SELECT *
FROM emp
ORDER BY sal DESC;
```

This displays employees with the highest salaries first.

### C. Sorting by commission

```sql
SELECT *
FROM emp
ORDER BY comm;
```

```sql
SELECT *
FROM emp
ORDER BY comm DESC;
```

These sort commission values in different directions.

Note: NULL placement depends on the database's sorting rules.

### D. Sorting using column aliases

```sql
SELECT
    ename,
    sal,
    sal * 12 AS Annual,
    deptno,
    job
FROM emp
ORDER BY Annual;
```

You can use the alias Annual inside ORDER BY.

### E. Sorting using column position

```sql
SELECT
    ename,
    sal,
    sal * 12 AS Annual,
    deptno,
    job
FROM emp
ORDER BY 4;
```

Here, 4 refers to the fourth expression in SELECT, which is deptno.

This works, but senior-level best practice: Avoid positional sorting because changing the SELECT column order can silently change the sorting logic.

### F. Multiple-column sorting

Requirement:
1. Sort employees by department number.
2. Within each department, sort salaries from highest to lowest.

```sql
SELECT ename, deptno, sal
FROM emp
ORDER BY deptno, sal DESC;
```

This is called multi-column sorting.

Understand the difference:
```sql
ORDER BY deptno, sal DESC;
```

First department, then salary within each department.
```sql
ORDER BY sal DESC, deptno;
```

First salary, then department.

The order of columns in ORDER BY matters.

## 9. SQL Functions

Functions are predefined operations used to process data.

Your lecture classifies ANSI SQL functions into three categories:
1. Single-row or Scalar functions.
2. Multi-row functions.
3. Window functions.

### A. Single-row / Scalar functions

A scalar function returns one result for each input row.

Example:
```sql
SELECT CONCAT(ename, job)
FROM emp;
```

Each employee gets an individual concatenated result.

Your lecture divides scalar functions into six categories:

| Type | Purpose |
|---|---|
| String functions | Work with text |
| Numeric functions | Perform mathematical operations |
| Date functions | Work with dates |
| Conditional functions | Apply conditions |
| NULL-handling functions | Handle missing values |
| Type-casting functions | Convert data types |

We'll cover the functions provided in your lecture.

## 10. String Functions

String functions help manipulate text values.

### A. UPPER()

Converts text into uppercase.
```sql
SELECT
    ename,
    UPPER(ename)
FROM emp;
```

### B. LOWER()

Converts text into lowercase.
```sql
SELECT
    ename,
    LOWER(ename)
FROM emp;
```

### C. LEN()

Returns the number of characters in a string, excluding trailing spaces.
```sql
SELECT
    ename,
    LEN(ename)
FROM emp;
```

Find employees whose names have exactly four characters:
```sql
SELECT *
FROM emp
WHERE LEN(ename) = 4;
```

Alternative using LIKE:
```sql
SELECT *
FROM emp
WHERE ename LIKE '____';
```

Each underscore represents exactly one character.

### D. SUBSTRING()

Extracts a portion of a string.

Syntax:
```sql
SUBSTRING(expression, start, length)
```

Example:
```sql
SELECT SUBSTRING('ABCDEFGHIJK', 3, 4);
```

Output:

CDEF

Explanation:
- Start at position 3.
- Extract 4 characters.

SQL Server starts string positions from 1, not 0.

Important: Your lecture's two-argument example is incorrect for SQL Server.
```sql
SELECT SUBSTRING('ABCDEFGHIJK', 3);
```

It produces an error because SQL Server requires three arguments.

### E. LTRIM()

Removes leading spaces.
```sql
SELECT LTRIM('       abcd');
```

Output:

abcd

SQL Server 2022 and later also support an optional characters argument:
```sql
SELECT LTRIM('0000000abcd', '0');
```

Output:

abcd

### F. RTRIM()

Removes trailing spaces.
```sql
SELECT RTRIM('abcd       ');
```

Output:

abcd

Real-world usage: Cleaning customer names, removing unwanted spaces and formatting imported data.

## 11. NULL Handling Functions

This is one of the most important topics in SQL.

Suppose an employee has:
- Salary = 3000
- Commission = NULL

You want to calculate total earnings.
```sql
SELECT
    ename,
    sal,
    comm,
    sal + comm AS Total
FROM emp;
```

Problem: If commission is NULL, total becomes NULL.

Why?

Because mathematical operations involving NULL generally produce UNKNOWN/NULL.

Examples:
```sql
SELECT 5 + NULL;
SELECT 5 - NULL;
SELECT 5 * NULL;
SELECT 5 / NULL;
```

All return NULL.

### A. ISNULL()

SQL Server provides ISNULL() to replace NULL with another value.

Syntax:
```sql
ISNULL(expression, replacement_value)
```

Example:
```sql
SELECT
    ename,
    sal,
    comm,
    sal + ISNULL(comm, 0) AS Total
FROM emp;
```

Now:
- If commission is 500, it adds 500.
- If commission is NULL, it adds 0.

Example:

Understanding ISNULL()

| Salary | Commission | Total |
|---|---|---|
| 3000 | 500 | 3500 |
| 3000 | NULL | 3000 |

### B. NULLIF()

NULLIF() compares two expressions.

Syntax:
```sql
NULLIF(expression1, expression2)
```

Rules:
- If both values are equal, returns NULL.
- If they are different, returns the first expression.

Example:
```sql
SELECT NULLIF('a', 'a');
```

Output: NULL
```sql
SELECT NULLIF('a', 'z');
```

Output: a

Real-world usage: Preventing division-by-zero errors.
```sql
SELECT
    total_sales / NULLIF(total_orders, 0)
FROM sales_summary;
```

If total_orders is zero, NULLIF returns NULL instead of zero, avoiding division by zero.

## 12. Understanding SQL Errors

Your lecture provides common errors. These are useful because experienced SQL engineers learn to identify problems quickly.

| Incorrect query | Problem |
|---|---|
| SELECT * FROM empZ | Invalid table name |
| SELECT salary FROM emp | Invalid column name |
| SELECT nulif('a','a') | Misspelled function |
| SELECT * form emp | Syntax error |
| WHERE ename = SMITH | String missing quotes |
| WHERE ename lke 'S%' | Misspelled LIKE |
| "WHERE ename = ""SMITH""" | Double quotes may be interpreted as identifiers |
| SUBSTRING('ABC',3) | Missing third argument |

### How a senior SQL engineer debugs

When you encounter an error:
1. Check the spelling of table and column names.
2. Check SQL keywords.
3. Check string quotation marks.
4. Check function arguments.
5. Check data types.
6. Check whether the database supports that syntax.

Don't randomly change queries. Understand the actual error first.

## 13. COALESCE() – ANSI NULL Handling Function

COALESCE() returns the first non-NULL value from a list of expressions.

Syntax:
```sql
COALESCE(value1, value2, value3, ...)
```

Example:
```sql
SELECT COALESCE(
    NULL, NULL, NULL, 37, NULL, 67, 56
);
```

Output: 37

Why? Because 37 is the first non-NULL value.

### Real-world example: Finding customer identification

Suppose a customer can have different identification documents:
- Passport
- Driving licence
- PAN
- Credit card
- Bank account

Requirement: Display the first available identification number.
```sql
SELECT
    empid,
    ename,
    COALESCE(
        passport_number,
        license_number,
        pan,
        credit_card_number,
        account_number,
        'INVALID'
    ) AS FOUND
FROM identification;
```

SQL checks from left to right.

If passport is NULL, it checks the driving licence, then PAN, and so on.

If everything is NULL, it returns INVALID.

### ISNULL vs COALESCE

| ISNULL | COALESCE |
|---|---|
| SQL Server-specific | ANSI SQL |
| Takes 2 arguments | Takes multiple arguments |
| Returns the first argument's data type | Uses data type precedence rules |

Senior insight: COALESCE is useful when handling multiple possible sources of a value.

## 14. CASE – Conditional Function

CASE is used to apply conditions and return different results.

Think of it like IF-ELSE in programming.

Your lecture covers two types.

### A. Simple CASE (Switch-case)

Here, SQL compares one column against different values.

Syntax:
```sql
CASE column_name
    WHEN value1 THEN result1
    WHEN value2 THEN result2
    ELSE default_result
END
```

Example: Department grading

Requirement:
- Department 10 → Grade A
- Department 20 → Grade B
- Remaining departments → Grade C

```sql
SELECT
    ename,
    deptno,
    CASE deptno
        WHEN 10 THEN 'A'
        WHEN 20 THEN 'B'
        ELSE 'C'
    END AS [Deptno Grade]
FROM emp;
```

How SQL evaluates:
- Checks whether deptno = 10.
- If yes, returns A.
- Otherwise checks whether deptno = 20.
- If yes, returns B.
- Otherwise returns C.

What happens if ELSE is missing?
```sql
SELECT
    ename,
    deptno,
    CASE deptno
        WHEN 10 THEN 'A'
        WHEN 20 THEN 'B'
    END AS [Deptno Grade]
FROM emp;
```

For departments other than 10 and 20, the result is NULL.

Remember: If ELSE is omitted, CASE returns NULL when no condition matches.

### B. CASE with different data types

Requirement:
- Clerks → Salary + 5000
- Analysts → Salary + 2000
- Others → No increment

Your lecture's first query:
```sql
SELECT
    ename,
    job,
    sal,
    CASE job
        WHEN 'Clerk' THEN sal + 5000
        WHEN 'Analyst' THEN sal + 2000
        ELSE 'No increment'
    END AS [Salary Increment Status]
FROM emp;
```

This produces a data type conversion error.

Why?

Because:
- sal + 5000 is numeric.
- sal + 2000 is numeric.
- 'No increment' is VARCHAR.

SQL Server tries to determine one common result data type for the CASE expression. Numeric types have higher precedence than VARCHAR, so it attempts to convert 'No increment' into a number.

That conversion fails.

Solution: Convert numeric results into VARCHAR.
```sql
SELECT
    ename,
    job,
    sal,
    CASE job
        WHEN 'Clerk' THEN CAST(sal + 5000 AS VARCHAR(20))
        WHEN 'Analyst' THEN CAST(sal + 2000 AS VARCHAR(20))
        ELSE 'No increment'
    END AS [Salary Increment Status]
FROM emp;
```

Now all results are strings.

### C. Searched CASE (IF – ELSE IF – ELSE)

Unlike simple CASE, this version checks complete Boolean conditions.

Syntax:
```sql
CASE
    WHEN condition1 THEN result1
    WHEN condition2 THEN result2
    ELSE default_result
END
```

Example: Salary grading

Requirement:
- Salary >= 2700 → High
- Salary >= 1800 → Medium
- Otherwise → Low

```sql
SELECT
    ename,
    sal,
    CASE
        WHEN sal >= 2700 THEN 'High'
        WHEN sal >= 1800 THEN 'Medium'
        ELSE 'Low'
    END AS [Salary Grade]
FROM emp;
```

Important: Condition sequence matters!

Consider:
```sql
CASE
    WHEN sal >= 1800 THEN 'Medium'
    WHEN sal >= 2700 THEN 'High'
    ELSE 'Low'
END
```

This is incorrect for your requirement.

Why?

Suppose salary = 3000.
- First condition: 3000 >= 1800 → TRUE.
- SQL returns Medium.
- It never checks the second condition.

Therefore, always put more specific or higher-threshold conditions first when they overlap.

Senior-level rule: CASE evaluates conditions in order and returns the result for the first matching WHEN condition.

### D. Real-world example: Customer credit status
note: In a searched CASE statement (not restricted to particular column), each WHEN can have an entirely different condition and can reference different columns

Your lecture combines NULLIF and CASE.
```sql
SELECT
    custid,
    custname,
    credit_used,
    total_approved,
    CASE
        WHEN NULLIF(total_approved, credit_used) IS NULL
        THEN 'There is no credit balance available'
        ELSE
            CAST(
                (total_approved - credit_used)
                AS VARCHAR(20)
            ) + ' credit available'
    END AS Status
FROM cust_credit_details;
```

Understand the logic:
1. NULLIF compares approved credit and used credit.
2. If both are equal, it returns NULL.
3. CASE checks whether the result is NULL.
4. If equal, it displays the message.
5. Otherwise, it calculates the remaining credit.

Example:

| Approved | Used | Status |
|---|---|---|
| 10000 | 10000 | No credit balance available |
| 10000 | 7000 | 3000 credit available |

## 15. LEFT() and RIGHT() – String Functions

These functions extract characters from the beginning or end of a string.

### LEFT()

Returns characters from the left side.
```sql
SELECT LEFT('abcdefg', 3);
```

Output: abc

### RIGHT()

Returns characters from the right side.
```sql
SELECT RIGHT('abcdefg', 3);
```

Output: efg

### Practical example

```sql
SELECT 'xxxx' + RIGHT('abcdefg', 3);
```

Output:

xxxxefg

Real-world usage:
- Extracting the last four digits of an account number.
- Extracting prefixes from product codes.
- Formatting reference numbers.

## 16. Numeric Functions

Numeric functions perform mathematical operations on numbers.

### A. ROUND()

Used to round a number to the specified number of decimal places.

Syntax:
```sql
ROUND(number, decimal_places)
```

Examples:
```sql
SELECT ROUND(89.9873, 2);
```

Output: 89.99
```sql
SELECT ROUND(89.98, 0);
```

Output: 90
```sql
SELECT ROUND(89.98, 1);
```

Output: 90.00 or 90.0, depending on how the result is displayed.

More examples:
```sql
SELECT ROUND(89.28, 1);
-- 89.30

SELECT ROUND(45.785432, 3);
-- 45.785

SELECT ROUND(78.111, 0);
-- 78
```

### B. DECIMAL and CONVERT()

Sometimes we want to control how many decimal places are stored or displayed.

SQL Server supports:
```sql
DECIMAL(precision, scale)
```

- Precision = Total number of digits.
- Scale = Number of digits after the decimal point.

Example:
```sql
SELECT CONVERT(DECIMAL(10,2), 89.934567);
```

Output:

89.93

Explanation:
- 10 = Maximum total digits.
- 2 = Digits after the decimal point.

Another example:
```sql
SELECT CONVERT(
    DECIMAL(10,4),
    ROUND(45.785432, 4)
);
```

Output: 45.7854

Senior-level insight: ROUND changes the numeric value by rounding. CONVERT changes its data type and precision/scale. They are not interchangeable.

### C. CEILING()

Returns the smallest integer greater than or equal to the given number.
```sql
SELECT CEILING(78.111);
```

Output: 79

Even though the decimal portion is small, it rounds upward to the next integer.

### D. FLOOR()

Returns the largest integer less than or equal to the given number.
```sql
SELECT FLOOR(78.9998);
```

Output: 78

### Difference between ROUND, CEILING and FLOOR

| Function | Input | Output |
|---|---|---|
| ROUND(x, 0) | 78.7 | 79 |
| CEILING(x) | 78.1 | 79 |
| FLOOR(x) | 78.9 | 78 |

### Remember these functions

- ROUND → Normal mathematical rounding.
- CEILING → Always towards positive infinity.
- FLOOR → Always towards negative infinity.

# Lecture 3 – Final Revision

Here is everything covered in this lecture:

| Topic | Important functions/operators |
|---|---|
| NULL checking | IS NULL, IS NOT NULL |
| Pattern matching | LIKE, NOT LIKE |
| Wildcards | %, _ |
| Expression columns | Arithmetic expressions |
| Concatenation | +, CAST |
| Sorting | ORDER BY, ASC, DESC |
| String functions | UPPER, LOWER, LEN, SUBSTRING, LTRIM, RTRIM |
| NULL handling | ISNULL, NULLIF, COALESCE |
| Conditional logic | CASE |
| String extraction | LEFT, RIGHT |
| Numeric functions | ROUND, CONVERT, CEILING, FLOOR |
