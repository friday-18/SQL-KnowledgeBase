# Lecture 01: Database Concepts and Data Integrity

SQL Server — Beginner to Advanced Learning Handbook

## 1. Understanding Databases

### 1.1 What is a Database?

A database is an organized collection of related data that can be stored, accessed, managed, updated, and retrieved efficiently.

Consider an organization that maintains information about:

- Employees
- Departments
- Customers
- Products
- Sales transactions
- Salaries

If this information is stored in an organized manner and can be accessed efficiently, it forms a database.

#### Why do we need databases?

Imagine an organization with 10,000 employees.

It needs to:

- Store employee information.
- Update employee salaries.
- Track department assignments.
- Identify employees working under a particular manager.
- Generate salary reports.
- Restrict access to confidential employee information.
- Recover information if something goes wrong.

A database management system helps accomplish these tasks systematically.

### 1.2 Broad Categories of Databases

Databases are commonly classified into two broad categories based on their data models and approaches.

| SQL / Relational Databases | NoSQL Databases |
|---|---|
| Primarily use relational data models. | Use non-relational data models. |
| Data is generally organized into tables. | Data may be organized as documents, key-value pairs, graphs, or wide-column structures. |
| Relationships are established using keys. | Relationships are handled differently depending on the database model. |
| SQL is used to query and manage data. | Query mechanisms vary by database. |
| Often support structured schemas and relational constraints. | Schema flexibility varies by implementation. |

#### Examples

Relational databases:

- Microsoft SQL Server
- PostgreSQL
- MySQL
- Oracle Database

NoSQL databases:

- MongoDB
- Redis
- Apache Cassandra
- Neo4j

Important: SQL is a query language, whereas RDBMS is a database management approach. They are related but are not the same thing.

Our primary focus throughout this course will be Microsoft SQL Server, which is an RDBMS that uses Transact-SQL (T-SQL).

## 2. Flat File System (FFS)

### 2.1 What is a Flat File System?

Before relational database management systems became widely adopted, organizations frequently maintained data using files.

A flat file system stores information in files, commonly using formats such as:

- Text files (.txt)
- CSV files (.csv)
- Fixed-width text files

In a traditional flat-file approach, multiple types of information can be stored together in a single file.

#### Example: Employee Information in a Flat File

Imagine an organization maintaining employee information in one CSV file.

| EmpID | EmpName | Department | Manager | ManagerPhone | Salary |
|---|---|---|---|---|---|
| 101 | Rahul | IT | Amit | 9876543210 | 50000 |
| 102 | Priya | HR | Sneha | 9876543211 | 45000 |
| 103 | Karan | IT | Amit | 9876543210 | 60000 |
| 104 | Neha | Finance | Raj | 9876543212 | 55000 |

Notice that employee information, department information, and manager information are stored together.

This creates several problems as the organization grows.

### 2.2 Drawbacks of Flat File Systems

#### 1. Data Redundancy

Data redundancy means storing the same information unnecessarily in multiple places.

For example:

- Amit's name is repeated.
- Amit's phone number is repeated.
- IT department information is repeated.

If Amit manages 100 employees, his information might be repeated 100 times.

Problems caused by redundancy:

- Additional storage requirements.
- More data maintenance.
- Greater possibility of inconsistent information.
- Increased processing during updates.

#### 2. Update Anomalies

Suppose Amit changes his phone number.

If his phone number appears in 100 employee records, all 100 records must be updated.

If only 95 records are updated, the file contains inconsistent information.

This is known as an update anomaly.

#### 3. Insertion Anomalies

Suppose a new department, Marketing, is created.

However, no employees have joined that department yet.

If department information is stored only alongside employee records, it may be difficult to store the new department independently.

This is called an insertion anomaly.

#### 4. Deletion Anomalies

Suppose the only employee belonging to the Finance department leaves the organization.

Deleting that employee's record may also remove the only available information about the Finance department.

This is called a deletion anomaly.

#### 5. Lack of Data Type Enforcement

Traditional plain-text files do not inherently enforce database column types.

For example:

| EmpID | Salary |
|---|---|
| 101 | 50000 |
| 102 | ABC |
| 103 | Fifty Thousand |

A database application can validate these values, but the flat file itself does not inherently guarantee that Salary contains numeric values.

#### 6. Lack of Business Rule Enforcement

Consider these business rules:

- Salary must be greater than or equal to ₹10,000.
- Employee ID must be unique.
- Employee name is mandatory.
- Department ID must refer to an existing department.

A plain CSV file does not inherently enforce these rules.

Validation must be implemented through external programs or processes.

#### 7. Difficult Reporting

To generate reports from flat files, organizations generally need external programs or tools.

A non-technical user may find this difficult.

#### 8. Limited Built-in Security

A simple text file does not provide the same database-level security features as an RDBMS.

For example, it does not inherently provide SQL Server-style:

- User authentication.
- Role-based access control.
- Table-level permissions.
- Column-level permissions.

#### 9. Difficult Concurrency Management

Suppose two employees try to update the same file simultaneously.

Without appropriate coordination, their changes may conflict or overwrite each other.

#### 10. Backup and Recovery Limitations

Flat files can certainly be backed up, but traditional flat-file approaches do not inherently provide the integrated transaction logging, point-in-time recovery, and database recovery capabilities available in an RDBMS.

### 2.3 Summary: Flat File System Problems

| Problem | Explanation |
|---|---|
| Data redundancy | Repeated information |
| Update anomaly | Multiple records must be updated |
| Insertion anomaly | Difficult to add independent information |
| Deletion anomaly | Deleting one record may remove other information |
| Data validation | No inherent database-level type enforcement |
| Business rules | No inherent relational constraints |
| Reporting | Often requires external programming |
| Security | Limited built-in access control |
| Concurrency | Difficult simultaneous updates |
| Recovery | Requires separate backup and recovery processes |

## 3. Relational Database Management System (RDBMS)

### 3.1 Introduction

The relational database model was formally introduced by Dr. Edgar F. Codd in 1970.

The objective was to organize data into related tables rather than maintaining everything in one large file.

An RDBMS is a database management system based on the relational model.

Examples include:

- Microsoft SQL Server
- Oracle Database
- MySQL
- PostgreSQL

### 3.2 How Does RDBMS Solve the Problems of Flat Files?

Instead of storing all information in one table, we divide information into subject-specific tables.

For example, consider the following three tables.

#### Table 1: Employees

| EmpID | EmpName | DeptID | Salary |
|---|---|---|---|
| 101 | Rahul | 10 | 50000 |
| 102 | Priya | 20 | 45000 |
| 103 | Karan | 10 | 60000 |
| 104 | Neha | 30 | 55000 |

#### Table 2: Departments

| DeptID | DeptName |
|---|---|
| 10 | IT |
| 20 | HR |
| 30 | Finance |

#### Table 3: Managers

| ManagerID | ManagerName |
|---|---|
| 1 | Amit |
| 2 | Sneha |
| 3 | Raj |

Each table represents a particular subject.

Information is connected using common columns and relational keys.

#### Visual Representation

```mermaid
erDiagram
    DEPARTMENTS ||--o{ EMPLOYEES : contains
    EMPLOYEES ||--o{ EMPLOYEES : manages

    DEPARTMENTS {
        int DeptID PK
        string DeptName
    }

    EMPLOYEES {
        int EmpID PK
        string EmpName
        int DeptID FK
        int ManagerID FK
        decimal Salary
    }
```

Here:

- Department information is stored separately.
- Employee information is stored separately.
- DeptID connects Employees with Departments.
- ManagerID can connect one employee to another employee.

This avoids unnecessarily repeating department information in every employee record.

### 3.3 Important Features of RDBMS

#### 1. Subject-Specific Tables

Information is divided into logical tables.

Examples:

- Employee table
- Department table
- Customer table
- Product table
- Order table

#### 2. Relationships Between Tables

Tables can be connected using keys.

For example:

Employees.DeptID references Departments.DeptID.

#### 3. Reduced Data Redundancy

Information is stored in appropriate tables and reused through relationships.

Some repeated identifiers are expected and necessary.

For example, DeptID may repeat across employee records because many employees can belong to the same department.

This is controlled redundancy, not necessarily a design problem.

#### 4. Easy Data Modification

An employee's salary can be updated directly.

```sql
UPDATE Employees
SET Salary = 65000
WHERE EmpID = 103;
```

Only the intended employee record needs to be updated.

#### 5. Data Type Support

SQL Server supports several data types.

| Data Type | Purpose | Example |
|---|---|---|
| INT | Whole numbers | 101 |
| VARCHAR(100) | Variable-length text | Rahul |
| CHAR(2) | Fixed-length text | IN |
| DATE | Date | 2026-12-17 |
| DECIMAL(10,2) | Exact decimal values | 50000.50 |
| BIT | Boolean-like values | 0 or 1 |
| DATETIME2 | Date and time | 2026-12-17 10:30:00 |

#### 6. Business Rule Enforcement

SQL Server provides constraints to prevent invalid data.

Examples:

- PRIMARY KEY
- FOREIGN KEY
- UNIQUE
- NOT NULL
- CHECK
- DEFAULT

We will study each of these in detail.

#### 7. SQL-Based Reporting

SQL makes it possible to retrieve and analyze data without writing a separate application for every report.

Example:

```sql
SELECT
    DeptID,
    COUNT(*) AS TotalEmployees,
    AVG(Salary) AS AverageSalary
FROM Employees
GROUP BY DeptID;
```

This generates an employee summary grouped by department.

#### 8. Security

SQL Server provides:

- Logins
- Database users
- Roles
- Permissions
- Schemas
- Object-level access control

#### 9. Backup and Recovery

SQL Server supports database backup and recovery mechanisms.

Examples:

- Full backup
- Differential backup
- Transaction log backup
- Point-in-time recovery, subject to recovery model and backup availability

#### 10. Transaction Management

RDBMS systems support transactions.

For example, transferring money between two bank accounts requires two related operations:

1. Deduct money from Account A.
2. Add money to Account B.

Both operations should succeed together, or the transaction should be rolled back.

This is related to ACID properties, which we will explore in a later chapter.

### 3.4 FFS vs RDBMS: Comparison

| Feature | Flat File System | RDBMS |
|---|---|---|
| Data organization | Files | Related tables |
| Data redundancy | Often high | Controlled through design |
| Data types | External validation generally required | Built-in data types |
| Data integrity | External validation | Constraints |
| Relationships | No inherent relational mechanism | Primary and foreign keys |
| Reporting | Often requires external programs | SQL |
| Security | Limited inherent controls | Database security |
| Concurrent access | Requires external coordination | Transaction and concurrency mechanisms |
| Backup | Separate file-based processes | Integrated database backup facilities |
| Data updates | Can be difficult to coordinate | Structured update operations |

Important clarification: RDBMS does not automatically eliminate redundancy or guarantee correct reports. Good database design, constraints, transactions, and correct SQL queries are still necessary.

## 4. Data Integrity

### 4.1 What is Data Integrity?

Data integrity means maintaining the accuracy, consistency, validity, and reliability of data throughout its lifecycle.

Consider an employee database.

The organization may define these rules:

- Every employee must have a unique Employee ID.
- Every employee must have a name.
- Salary cannot be less than ₹10,000.
- Department ID must refer to an existing department.
- An employee's driving license number must not be duplicated.

These are business rules.

SQL Server provides constraints to enforce such rules at the database level.

### 4.2 Types of Data Integrity Constraints

The major constraints covered in this lecture are:

- PRIMARY KEY
- UNIQUE
- NOT NULL
- FOREIGN KEY
- CHECK
- DEFAULT

Let's understand each one.

## 5. Primary Key (PK)

### 5.1 Definition

A Primary Key is a column or combination of columns that uniquely identifies every record in a table.

In simple language:

A Primary Key answers the question: Which exact record are we talking about?

#### Example: Employee Table

| EmpID | EmpName | Salary |
|---|---|---|
| 101 | Rahul | 50000 |
| 102 | Priya | 45000 |
| 103 | Karan | 60000 |

Here, EmpID uniquely identifies each employee.

Therefore, EmpID can be the Primary Key.

### 5.2 Properties of a Primary Key

#### Rule 1: Values Must Be Unique

Two records cannot have the same Primary Key value.

Invalid example:

| EmpID | EmpName |
|---|---|
| 101 | Rahul |
| 101 | Priya |

#### Rule 2: Values Cannot Be NULL

Every record must have a Primary Key value.

#### Rule 3: Only One Primary Key Constraint Per Table

A table can have only one Primary Key constraint.

However, that Primary Key can consist of multiple columns.

This leads to the concept of a Composite Primary Key.

#### Rule 4: Primary Key Automatically Enforces Uniqueness and NOT NULL

SQL Server automatically enforces these properties.

### 5.3 SQL Server Example

```sql
CREATE TABLE Employees
(
    EmpID INT PRIMARY KEY,
    EmpName VARCHAR(100),
    Salary DECIMAL(10,2)
);
```

Insert valid data:

```sql
INSERT INTO Employees
VALUES (101, 'Rahul', 50000);
```

Attempt duplicate insertion:

```sql
INSERT INTO Employees
VALUES (101, 'Priya', 45000);
```

Result: SQL Server rejects the insertion because EmpID 101 already exists.

Attempt NULL insertion:

```sql
INSERT INTO Employees
VALUES (NULL, 'Karan', 60000);
```

Result: SQL Server rejects the insertion because the Primary Key cannot be NULL.

## 6. Unique Key (UK)

### 6.1 Definition

A UNIQUE constraint ensures that values in a column or combination of columns do not contain duplicate key combinations.

It is used when a value must be unique but is not necessarily the table's Primary Key.

#### Example

An employee table may have:

- EmpID
- DrivingLicenseNumber
- VisaNumber
- EmpName

EmpID uniquely identifies an employee.

However, DrivingLicenseNumber and VisaNumber must also be unique when supplied.

These columns can have UNIQUE constraints.

### 6.2 Properties of UNIQUE Constraint

- Duplicate key values are not allowed.
- A table can have multiple UNIQUE constraints.
- A UNIQUE constraint does not automatically make a column NOT NULL.
- NULL handling in SQL Server requires special attention.

#### Important SQL Server Concept: UNIQUE and NULL

For a single-column UNIQUE constraint in SQL Server, only one NULL is allowed.

Example:

| DrivingLicenseNumber |
|---|
| DL123 |
| DL456 |
| NULL |

This is valid.

However, inserting another NULL into the same column under that UNIQUE constraint will fail.

This differs from some other database systems.

If a business requirement allows multiple employees to have no driving license number, use a filtered unique index instead.

```sql
CREATE UNIQUE INDEX UX_Employees_DrivingLicense
ON Employees (DrivingLicenseNumber)
WHERE DrivingLicenseNumber IS NOT NULL;
```

This allows:

- Multiple employees with NULL.
- No duplicate non-NULL license numbers.

### 6.3 SQL Server Example

```sql
CREATE TABLE Employees
(
    EmpID INT PRIMARY KEY,
    DrivingLicenseNumber VARCHAR(20) UNIQUE,
    EmpName VARCHAR(100)
);
```

Here:

- EmpID is the Primary Key.
- DrivingLicenseNumber is a Unique Key.

## 7. NOT NULL (NN)

### 7.1 Definition

NOT NULL ensures that a column must contain a value.

It prevents NULL values from being inserted into that column.

#### Example

Consider the Employee table.

An employee cannot exist without an employee name.

Therefore, EmpName should be NOT NULL.

| EmpID | EmpName |
|---|---|
| 101 | Rahul |
| 102 | Priya |
| 103 | NULL |

The third record should not be permitted if EmpName is mandatory.

### 7.2 Properties

- Value is mandatory.
- Values can repeat.
- Multiple columns in the same table can have NOT NULL.
- NOT NULL does not enforce uniqueness.

#### SQL Server Example

```sql
CREATE TABLE Employees
(
    EmpID INT PRIMARY KEY,
    EmpName VARCHAR(100) NOT NULL,
    Nationality VARCHAR(50) NOT NULL
);
```

Valid insertion:

```sql
INSERT INTO Employees
VALUES (101, 'Rahul', 'Indian');
```

Invalid insertion:

```sql
INSERT INTO Employees
VALUES (102, NULL, 'Indian');
```

SQL Server rejects the second insertion.

## 8. Foreign Key (FK)

### 8.1 Definition

A Foreign Key is a column or combination of columns that references a candidate key in another table or in the same table.

In SQL Server, the referenced key must be a Primary Key or an appropriate UNIQUE key/index.

The Foreign Key establishes and enforces a relationship between records.

#### Example: Departments and Employees

Departments table:

| DeptID | DeptName |
|---|---|
| 10 | IT |
| 20 | HR |
| 30 | Finance |

Employees table:

| EmpID | EmpName | DeptID |
|---|---|---|
| 101 | Rahul | 10 |
| 102 | Priya | 20 |
| 103 | Karan | 10 |
| 104 | Neha | 30 |

Here:

- Departments.DeptID is the Primary Key.
- Employees.DeptID is the Foreign Key.

Why?

Because the employee's DeptID refers to the department in which the employee works.

### 8.2 Properties of Foreign Key

#### Rule 1: Foreign Key Values Can Repeat

Multiple employees can belong to the same department.

Example:

| EmpID | EmpName | DeptID |
|---|---|---|
| 101 | Rahul | 10 |
| 102 | Priya | 10 |
| 103 | Karan | 10 |

All three employees belong to IT.

Therefore, DeptID = 10 repeats.

#### Rule 2: Foreign Key Can Be NULL

An employee may not yet have a department assigned.

For example:

| EmpID | EmpName | DeptID |
|---|---|---|
| 101 | Rahul | 10 |
| 102 | Priya | NULL |

This is allowed if the Foreign Key column is nullable.

The NULL indicates that no department has been assigned.

Important: NULL does not mean that a department with ID 0 or an empty string exists.

It means the relationship is currently unspecified or absent.

#### Rule 3: Multiple Foreign Keys Are Allowed

A table can contain multiple Foreign Keys referencing different tables.

Example:

Employees:

| EmpID | DeptID | ManagerID |
|---|---|---|
| 101 | 10 | NULL |
| 102 | 20 | 101 |

Here:

- DeptID references Departments.
- ManagerID references Employees itself.

#### Rule 4: Foreign Keys Enforce Referential Integrity

Suppose the Departments table contains only:

10, 20, 30.

Now attempt:

```sql
INSERT INTO Employees
VALUES (105, 'Amit', 99);
```

SQL Server rejects this insertion because department 99 does not exist.

This prevents orphan records.

### 8.3 SQL Server Example

```sql
CREATE TABLE Departments
(
    DeptID INT PRIMARY KEY,
    DeptName VARCHAR(100) NOT NULL
);
```

```sql
CREATE TABLE Employees
(
    EmpID INT PRIMARY KEY,
    EmpName VARCHAR(100) NOT NULL,
    DeptID INT NULL,

    CONSTRAINT FK_Employees_Departments
    FOREIGN KEY (DeptID)
    REFERENCES Departments(DeptID)
);
```

### 8.4 Parent Table and Child Table

A parent table contains the referenced candidate key.

A child table contains the Foreign Key that references it.

Example:

| Table | Role |
|---|---|
| Departments | Parent |
| Employees | Child |

Because Employees.DeptID references Departments.DeptID.

#### Important Clarification

A child table does not have to be a fact table in a data warehouse.

Parent and child describe a referential relationship.

Fact and dimension describe data warehouse modeling roles.

They are related concepts but are not interchangeable.

### 8.5 Self-Referencing Foreign Key

A Foreign Key can also reference the same table.

Consider employees and managers.

| EmpID | EmpName | ManagerID |
|---|---|---|
| 101 | Amit | NULL |
| 102 | Rahul | 101 |
| 103 | Priya | 101 |
| 104 | Karan | 102 |

Here:

- EmpID is the Primary Key.
- ManagerID is a Foreign Key referencing EmpID in the same table.

SQL:

```sql
CREATE TABLE Employees
(
    EmpID INT PRIMARY KEY,
    EmpName VARCHAR(100) NOT NULL,
    ManagerID INT NULL,

    CONSTRAINT FK_Employees_Manager
    FOREIGN KEY (ManagerID)
    REFERENCES Employees(EmpID)
);
```

## 9. CHECK Constraint (CH)

### 9.1 Definition

A CHECK constraint restricts the values that can be entered into a column or a combination of columns by evaluating a logical condition.

In simple language:

CHECK controls which values are allowed.

#### Example 1: Salary

Business rule:

Salary must be greater than or equal to 10,000.

```sql
CREATE TABLE Employees
(
    EmpID INT PRIMARY KEY,
    Salary DECIMAL(10,2)
        CHECK (Salary >= 10000)
);
```

Valid:

```sql
INSERT INTO Employees
VALUES (101, 25000);
```

Invalid:

```sql
INSERT INTO Employees
VALUES (102, 5000);
```

#### Example 2: Age

Age must be between 18 and 60.

```sql
CREATE TABLE Employees
(
    EmpID INT PRIMARY KEY,
    Age INT CHECK (Age BETWEEN 18 AND 60)
);
```

#### Example 3: Gender

```sql
CREATE TABLE Employees
(
    EmpID INT PRIMARY KEY,
    Gender VARCHAR(10)
        CHECK (Gender IN ('Male', 'Female', 'Other'))
);
```

#### Example 4: Salary and Bonus

Suppose bonus cannot exceed 50% of salary.

```sql
CREATE TABLE Employees
(
    EmpID INT PRIMARY KEY,
    Salary DECIMAL(10,2),
    Bonus DECIMAL(10,2),

    CHECK (Bonus <= Salary * 0.50)
);
```

### 9.2 Properties of CHECK

- Multiple CHECK constraints can exist in a table.
- A CHECK constraint can enforce a condition on one column.
- It can also enforce a condition involving multiple columns.
- It does not automatically enforce NOT NULL.
- In SQL Server, a CHECK expression that evaluates to UNKNOWN because of NULL generally passes the constraint.

Therefore, if a column must contain a valid value, combine CHECK with NOT NULL.

Example:

```sql
Age INT NOT NULL
    CHECK (Age BETWEEN 18 AND 60)
```

This guarantees that Age is present and within the allowed range.

## 10. Composite Keys

A composite key consists of two or more columns that collectively identify a record or establish uniqueness.

The individual columns may contain repeated values.

The combination must satisfy the required uniqueness rule.

### 10.1 Composite Primary Key (Composite PK)

#### Definition

A Composite Primary Key is a Primary Key consisting of two or more columns.

#### Example: Student Course Enrollment

Suppose students can enroll in multiple courses.

Students table:

| StudentID | StudentName |
|---|---|
| 1 | Rahul |
| 2 | Priya |
| 3 | Karan |

Courses table:

| CourseID | CourseName |
|---|---|
| 101 | SQL |
| 102 | Python |
| 103 | Power BI |

Enrollment table:

| StudentID | CourseID | EnrollmentDate |
|---|---|---|
| 1 | 101 | 2026-01-01 |
| 1 | 102 | 2026-01-02 |
| 2 | 101 | 2026-01-03 |
| 3 | 103 | 2026-01-04 |

Observe:

- StudentID repeats.
- CourseID repeats.
- But the combination StudentID + CourseID is unique.

Therefore, the combination can become a Composite Primary Key.

#### SQL Server Implementation

```sql
CREATE TABLE Enrollments
(
    StudentID INT,
    CourseID INT,
    EnrollmentDate DATE,

    CONSTRAINT PK_Enrollments
    PRIMARY KEY (StudentID, CourseID)
);
```

#### Valid Insertion

```sql
INSERT INTO Enrollments
VALUES (1, 101, '2026-01-01');

INSERT INTO Enrollments
VALUES (1, 102, '2026-01-02');
```

Both are valid.

#### Invalid Insertion

```sql
INSERT INTO Enrollments
VALUES (1, 101, '2026-02-01');
```

This fails because the combination (1, 101) already exists.

Even though the enrollment date is different, the Primary Key combination cannot repeat.

### 10.2 Composite Foreign Key (Composite FK)

#### Definition

A Composite Foreign Key consists of multiple columns that collectively reference a composite candidate key in another table.

Consider the following tables.

Parent table: CourseOfferings

| CourseID | SemesterID | Faculty |
|---|---|---|
| 101 | 1 | Amit |
| 101 | 2 | Sneha |
| 102 | 1 | Raj |

The combination CourseID + SemesterID is unique.

Child table: Enrollments

| EnrollmentID | StudentID | CourseID | SemesterID |
|---|---|---|---|
| 1 | 10 | 101 | 1 |
| 2 | 11 | 101 | 2 |
| 3 | 12 | 102 | 1 |

The child table must reference a valid combination from CourseOfferings.

#### SQL Server Implementation

```sql
CREATE TABLE CourseOfferings
(
    CourseID INT,
    SemesterID INT,
    Faculty VARCHAR(100),

    CONSTRAINT PK_CourseOfferings
    PRIMARY KEY (CourseID, SemesterID)
);
```

```sql
CREATE TABLE Enrollments
(
    EnrollmentID INT PRIMARY KEY,
    StudentID INT NOT NULL,
    CourseID INT,
    SemesterID INT,

    CONSTRAINT FK_Enrollments_CourseOfferings
    FOREIGN KEY (CourseID, SemesterID)
    REFERENCES CourseOfferings(CourseID, SemesterID)
);
```

#### Important Concept: Composite Foreign Key and NULL

In SQL Server, a composite Foreign Key is not checked in the usual way when at least one component is NULL.

Therefore, if the business requirement is that both values must be supplied, define both columns as NOT NULL.

```sql
CourseID INT NOT NULL,
SemesterID INT NOT NULL
```

This ensures the complete relationship is provided.

### 10.3 Composite Unique Key (Composite UK)

A Composite UNIQUE constraint ensures that a combination of multiple columns is unique.

Example:

A customer should not have two orders with the same external reference within the same company.

| CompanyID | ExternalReference |
|---|---|
| 1 | REF100 |
| 1 | REF101 |
| 2 | REF100 |

Here:

- CompanyID can repeat.
- ExternalReference can repeat.
- Their combination must be unique.

SQL:

```sql
CREATE TABLE Orders
(
    OrderID INT PRIMARY KEY,
    CompanyID INT,
    ExternalReference VARCHAR(50),

    CONSTRAINT UQ_Company_ExternalReference
    UNIQUE (CompanyID, ExternalReference)
);
```

#### Important SQL Server NULL Behavior

A UNIQUE constraint does not automatically require every component to be NOT NULL.

However, SQL Server treats NULL as a value for uniqueness enforcement.

For example, with a composite UNIQUE constraint, the same combination (1, NULL) cannot be inserted twice.

If the business rule allows multiple NULL references, a filtered unique index may be more appropriate.

## 11. Default Constraint

### 11.1 Definition

A DEFAULT constraint automatically supplies a predefined value when a user does not provide a value for a column.

#### Business Scenario

Suppose 95% of employees belong to India.

Instead of asking every user to enter Nationality, the organization can set India as the default value.

#### Example

```sql
CREATE TABLE Employees
(
    EmpID INT PRIMARY KEY,
    EmpName VARCHAR(100) NOT NULL,
    Nationality VARCHAR(50)
        CONSTRAINT DF_Employees_Nationality
        DEFAULT ('Indian')
);
```

#### Insertion Without Nationality

```sql
INSERT INTO Employees (EmpID, EmpName)
VALUES (101, 'Rahul');
```

Result:

| EmpID | EmpName | Nationality |
|---|---|---|
| 101 | Rahul | Indian |

The default value is automatically applied.

#### Explicitly Providing a Different Value

```sql
INSERT INTO Employees
VALUES (102, 'John', 'American');
```

Result:

| EmpID | EmpName | Nationality |
|---|---|---|
| 102 | John | American |

The user-provided value overrides the default.

#### Using DEFAULT Explicitly

```sql
INSERT INTO Employees
VALUES (103, 'Priya', DEFAULT);
```

Result: Nationality becomes Indian.

### 11.2 Important Properties

- Default values are applied when a column is omitted from the INSERT statement or DEFAULT is explicitly specified.
- A default value can be overridden by supplying another value.
- A default does not automatically prevent NULL.
- DEFAULT and NOT NULL can be combined.
- Defaults can be constants or permitted expressions.

#### Important Difference: Omitted Value vs NULL

Suppose:

```sql
Nationality VARCHAR(50) DEFAULT 'Indian'
```

This statement:

```sql
INSERT INTO Employees (EmpID, EmpName)
VALUES (104, 'Amit');
```

Uses the default.

But this statement:

```sql
INSERT INTO Employees
VALUES (105, 'Neha', NULL);
```

Explicitly inserts NULL.

The default does not replace an explicitly supplied NULL.

If NULL is not allowed, combine DEFAULT with NOT NULL.

```sql
Nationality VARCHAR(50) NOT NULL
    DEFAULT ('Indian')
```

## 12. Combining Multiple Constraints on One Column

A single column can have multiple constraints.

This is important because one business rule may not be sufficient to validate a column completely.

Let's understand the combinations from the lecture notes.

### 12.1 UNIQUE + NOT NULL

Scenario: Invoice Number.

Business requirements:

- Invoice Number must be unique.
- Invoice Number must always be provided.

```sql
CREATE TABLE Invoices
(
    InvoiceID INT PRIMARY KEY,

    InvoiceNumber VARCHAR(30)
        NOT NULL,

    CONSTRAINT UQ_Invoices_InvoiceNumber
        UNIQUE (InvoiceNumber)
);
```

This combination guarantees:

- No duplicate invoice numbers.
- No NULL invoice numbers.

### 12.2 PRIMARY KEY + CHECK

Scenario: Roll Number.

Business requirements:

- Roll Number must uniquely identify a student.
- Roll Number must be greater than zero.

```sql
CREATE TABLE Students
(
    RollNo INT
        CONSTRAINT PK_Students PRIMARY KEY,

    CONSTRAINT CHK_Students_RollNo
        CHECK (RollNo > 0)
);
```

The Primary Key enforces uniqueness and NOT NULL.

The CHECK constraint enforces the business range.

### 12.3 NOT NULL + CHECK

Scenario: Age.

Business requirements:

- Age is mandatory.
- Age must be between 18 and 60.

```sql
CREATE TABLE Employees
(
    EmpID INT PRIMARY KEY,

    Age INT NOT NULL
        CHECK (Age BETWEEN 18 AND 60)
);
```

Both constraints are necessary because CHECK alone does not prevent NULL.

### 12.4 FOREIGN KEY + CHECK

Scenario: Employee Department.

Business requirements:

- Department must exist.
- Department ID must be positive.

```sql
CREATE TABLE Departments
(
    DeptID INT PRIMARY KEY
);
```

```sql
CREATE TABLE Employees
(
    EmpID INT PRIMARY KEY,

    DeptID INT NULL,

    CONSTRAINT FK_Employees_Departments
        FOREIGN KEY (DeptID)
        REFERENCES Departments(DeptID),

    CONSTRAINT CHK_Employees_DeptID
        CHECK (DeptID > 0)
);
```

Here, a NULL DeptID is permitted because the CHECK condition evaluates to UNKNOWN, which SQL Server allows.

If the department must be assigned, make DeptID NOT NULL as well.

### 12.5 PRIMARY KEY + FOREIGN KEY

Scenario: EmployeeDepartment Mapping.

This is especially useful in many-to-many relationships.

Suppose an employee can work in multiple departments and each department can have multiple employees.

Create a junction table.

```sql
CREATE TABLE EmployeeDepartment
(
    EmpID INT,
    DeptID INT,

    CONSTRAINT PK_EmployeeDepartment
        PRIMARY KEY (EmpID, DeptID),

    CONSTRAINT FK_ED_Employee
        FOREIGN KEY (EmpID)
        REFERENCES Employees(EmpID),

    CONSTRAINT FK_ED_Department
        FOREIGN KEY (DeptID)
        REFERENCES Departments(DeptID)
);
```

Here:

- EmpID participates in the Composite Primary Key.
- DeptID participates in the Composite Primary Key.
- Both columns are Foreign Keys.
- The combination uniquely identifies an employee-department relationship.

### 12.6 FOREIGN KEY + NOT NULL

Scenario: Order Customer.

Every order must belong to an existing customer.

```sql
CREATE TABLE Customers
(
    CustomerID INT PRIMARY KEY
);
```

```sql
CREATE TABLE Orders
(
    OrderID INT PRIMARY KEY,

    CustomerID INT NOT NULL,

    CONSTRAINT FK_Orders_Customers
        FOREIGN KEY (CustomerID)
        REFERENCES Customers(CustomerID)
);
```

This guarantees:

- CustomerID cannot be NULL.
- CustomerID must exist in Customers.

### 12.7 NOT NULL + DEFAULT

Scenario: Country.

The country should default to India and must not be NULL.

```sql
CREATE TABLE Employees
(
    EmpID INT PRIMARY KEY,

    Country VARCHAR(50)
        NOT NULL
        DEFAULT ('India')
);
```

### 12.8 CHECK + DEFAULT

Scenario: Account Status.

The default status should be Active.

Only Active, Inactive, and Suspended are allowed.

```sql
CREATE TABLE Accounts
(
    AccountID INT PRIMARY KEY,

    Status VARCHAR(20)
        DEFAULT ('Active')
        CHECK (Status IN ('Active', 'Inactive', 'Suspended'))
);
```

This allows only the approved values and automatically assigns Active when the value is omitted.

Note that NULL is still permitted in this example. Add NOT NULL if it is mandatory.

## 13. Additional Useful Constraint Combinations

The following combinations are also common in real-world database design.

| Combination | Business Scenario | Purpose |
|---|---|---|
| PK + CHECK | Positive Roll Number | Unique and valid value |
| UK + NN | Invoice Number | Mandatory and unique |
| UK + CHECK | Transaction Reference | Unique and follows business rules |
| NN + DEFAULT | Country | Mandatory with a default |
| NN + CHECK + DEFAULT | Age or Status | Mandatory, valid, default value |
| FK + NN | Customer ID in Orders | Mandatory valid relationship |
| FK + CHECK | Department ID | Valid referenced department and additional condition |
| PK + FK | Junction table | Unique relationship and referential integrity |
| PK + DEFAULT | System-generated identifier | Primary key with automatic default generation |
| UK + DEFAULT | Business reference | Default value with uniqueness, where appropriate |
| UK + CHECK + NN | Email address | Mandatory, unique, and meets a validation condition |
| Composite PK + Multiple FKs | Enrollment table | Uniquely identifies a relationship |

Note: Constraints should be selected according to actual business requirements, not added merely because combinations are technically possible.

## 14. Practical Scenarios from the Original Lecture

Let's now solve all the scenarios provided in the original notes.

### Scenario 1: Primary Key + CHECK

Column: RollNo

Requirements:

- RollNo must be unique.
- RollNo must be greater than zero.

```sql
CREATE TABLE Student
(
    RollNo INT PRIMARY KEY
        CHECK (RollNo > 0),

    StudentName VARCHAR(100) NOT NULL
);
```

### Scenario 2: UNIQUE + NOT NULL

Column: InvoiceNumber

Requirements:

- InvoiceNumber cannot repeat.
- InvoiceNumber cannot be NULL.

```sql
CREATE TABLE Invoice
(
    InvoiceID INT PRIMARY KEY,

    InvoiceNumber VARCHAR(30)
        NOT NULL
        UNIQUE
);
```

### Scenario 3: UNIQUE + CHECK

Column: TransactionID

Requirements:

- TransactionID must be unique.
- TransactionID must be positive.

```sql
CREATE TABLE Transactions
(
    TransactionID INT
        UNIQUE
        CHECK (TransactionID > 0),

    Amount DECIMAL(10,2)
);
```

Here, NULL is still allowed by the CHECK constraint. SQL Server's UNIQUE constraint permits only one NULL in this single-column case.

If TransactionID is mandatory, add NOT NULL.

### Scenario 4: NOT NULL + DEFAULT

Column: Country

Requirements:

- Country must be provided.
- If the user omits the value, default to India.

```sql
CREATE TABLE Employee
(
    EmpID INT PRIMARY KEY,

    Country VARCHAR(50)
        NOT NULL
        DEFAULT ('India')
);
```

### Scenario 5: CHECK + NOT NULL + DEFAULT

Column: Age

Requirements:

- Age must be mandatory.
- Age must be between 18 and 60.
- If omitted, use 25 as the default.

```sql
CREATE TABLE Employee
(
    EmpID INT PRIMARY KEY,

    Age INT
        NOT NULL
        DEFAULT (25)
        CHECK (Age BETWEEN 18 AND 60)
);
```

### Scenario 6: PRIMARY KEY + FOREIGN KEY

This scenario is best demonstrated using a junction table.

```sql
CREATE TABLE StudentCourse
(
    StudentID INT,
    CourseID INT,

    CONSTRAINT PK_StudentCourse
        PRIMARY KEY (StudentID, CourseID),

    CONSTRAINT FK_SC_Student
        FOREIGN KEY (StudentID)
        REFERENCES Students(RollNo),

    CONSTRAINT FK_SC_Course
        FOREIGN KEY (CourseID)
        REFERENCES Courses(CourseID)
);
```

This assumes Students.RollNo and Courses.CourseID are valid referenced keys.

The combination uniquely identifies the student-course relationship.

## 15. Integrated Example: Employee Database

Now let's bring all the concepts together.

Consider an organization with the following employee information requirements.

| EmployeeID | DrivingLicenseNumber | VisaNumber | EmployeeName | Nationality | Salary | ManagerID |
|---|---|---|---|---|---|---|
| 101 | DL1001 | VISA1001 | Amit | Indian | 80000 | NULL |
| 102 | DL1002 | VISA1002 | Rahul | Indian | 50000 | 101 |
| 103 | DL1003 | NULL | Priya | Indian | 60000 | 101 |
| 104 | DL1004 | VISA1004 | John | American | 70000 | 102 |

### 15.1 Identify the Constraints

| Column | Constraint | Reason |
|---|---|---|
| EmployeeID | PK | Uniquely identifies employees |
| DrivingLicenseNumber | UK | Driving license numbers must be unique |
| VisaNumber | UK | Visa numbers must be unique when provided |
| EmployeeName | NN | Employee name is mandatory |
| Nationality | DEFAULT + NN | Defaults to Indian and cannot be NULL |
| Salary | NN + CHECK | Mandatory and must meet salary rules |
| ManagerID | FK | Must reference an existing employee |
| ManagerID | NULL allowed | Top-level managers may not have a manager |

#### Additional Business Rules

- EmployeeID must be positive.
- Salary must be at least ₹10,000.
- DrivingLicenseNumber must be unique when provided.
- VisaNumber must be unique when provided.
- An employee may not manage themselves.

### 15.2 SQL Server Implementation

```sql
CREATE TABLE Employees
(
    EmployeeID INT
        CONSTRAINT PK_Employees PRIMARY KEY,

    DrivingLicenseNumber VARCHAR(30) NULL,

    VisaNumber VARCHAR(30) NULL,

    EmployeeName VARCHAR(100)
        NOT NULL,

    Nationality VARCHAR(50)
        NOT NULL
        CONSTRAINT DF_Employees_Nationality
        DEFAULT ('Indian'),

    Salary DECIMAL(12,2)
        NOT NULL
        CONSTRAINT CHK_Employees_Salary
        CHECK (Salary >= 10000),

    ManagerID INT NULL,

    CONSTRAINT CHK_Employees_EmployeeID
        CHECK (EmployeeID > 0),

    CONSTRAINT CHK_Employees_Manager
        CHECK (ManagerID IS NULL OR ManagerID <> EmployeeID),

    CONSTRAINT FK_Employees_Manager
        FOREIGN KEY (ManagerID)
        REFERENCES Employees(EmployeeID)
);
```

Because this example allows multiple employees to have no license or visa number, use filtered unique indexes:

```sql
CREATE UNIQUE INDEX UX_Employees_DrivingLicense
ON Employees(DrivingLicenseNumber)
WHERE DrivingLicenseNumber IS NOT NULL;
```

```sql
CREATE UNIQUE INDEX UX_Employees_VisaNumber
ON Employees(VisaNumber)
WHERE VisaNumber IS NOT NULL;
```

These filtered indexes enforce uniqueness only for non-NULL values.

### 15.3 Insert Sample Data

Insert the top-level manager first.

```sql
INSERT INTO Employees
(
    EmployeeID,
    DrivingLicenseNumber,
    VisaNumber,
    EmployeeName,
    Salary
)
VALUES
(
    101,
    'DL1001',
    'VISA1001',
    'Amit',
    80000
);
```

Notice that:

- Nationality was not provided.
- SQL Server automatically inserts Indian.
- ManagerID was not provided and remains NULL.

Insert subordinate employees:

```sql
INSERT INTO Employees
(
    EmployeeID,
    DrivingLicenseNumber,
    VisaNumber,
    EmployeeName,
    Nationality,
    Salary,
    ManagerID
)
VALUES
(102, 'DL1002', 'VISA1002', 'Rahul', 'Indian', 50000, 101),
(103, 'DL1003', NULL, 'Priya', 'Indian', 60000, 101),
(104, 'DL1004', 'VISA1004', 'John', 'American', 70000, 102);
```

### 15.4 Retrieve the Data

```sql
SELECT *
FROM Employees;
```

Expected result:

| EmployeeID | DrivingLicenseNumber | VisaNumber | EmployeeName | Nationality | Salary | ManagerID |
|---|---|---|---|---|---|---|
| 101 | DL1001 | VISA1001 | Amit | Indian | 80000 | NULL |
| 102 | DL1002 | VISA1002 | Rahul | Indian | 50000 | 101 |
| 103 | DL1003 | NULL | Priya | Indian | 60000 | 101 |
| 104 | DL1004 | VISA1004 | John | American | 70000 | 102 |

### 15.5 Test the Constraints

#### Test 1: Duplicate Employee ID

```sql
INSERT INTO Employees
(
    EmployeeID,
    EmployeeName,
    Salary
)
VALUES
(
    101,
    'Neha',
    50000
);
```

Expected: Rejected due to Primary Key violation.

#### Test 2: NULL Employee Name

```sql
INSERT INTO Employees
(
    EmployeeID,
    EmployeeName,
    Salary
)
VALUES
(
    105,
    NULL,
    50000
);
```

Expected: Rejected due to NOT NULL violation.

#### Test 3: Invalid Salary

```sql
INSERT INTO Employees
(
    EmployeeID,
    EmployeeName,
    Salary
)
VALUES
(
    106,
    'Neha',
    5000
);
```

Expected: Rejected due to CHECK violation.

#### Test 4: Invalid Manager ID

```sql
INSERT INTO Employees
(
    EmployeeID,
    EmployeeName,
    Salary,
    ManagerID
)
VALUES
(
    107,
    'Neha',
    50000,
    999
);
```

Expected: Rejected due to Foreign Key violation.

Manager 999 does not exist.

#### Test 5: Duplicate Driving License

```sql
INSERT INTO Employees
(
    EmployeeID,
    DrivingLicenseNumber,
    EmployeeName,
    Salary
)
VALUES
(
    108,
    'DL1001',
    'Neha',
    50000
);
```

Expected: Rejected due to unique index violation.

#### Test 6: Default Nationality

```sql
INSERT INTO Employees
(
    EmployeeID,
    EmployeeName,
    Salary
)
VALUES
(
    109,
    'Sneha',
    45000
);
```

Expected:

Nationality automatically becomes Indian.

## 16. Important SQL Server Concepts and Common Misconceptions

These are particularly important for interviews and practical database development.

| Concept | Correct Understanding |
|---|---|
| Primary Key | Only one PK constraint per table, but it can contain multiple columns |
| Unique Key | Multiple UNIQUE constraints can exist per table |
| Primary Key | Automatically enforces uniqueness and NOT NULL |
| Unique + NULL | SQL Server permits one NULL in a single-column UNIQUE constraint |
| Foreign Key | Can reference a PK or an appropriate UNIQUE candidate key |
| Foreign Key | Can reference the same table |
| Foreign Key | Can repeat |
| Foreign Key | Can be NULL unless NOT NULL is separately applied |
| CHECK | Does not automatically prevent NULL |
| DEFAULT | Does not replace an explicitly inserted NULL |
| Composite PK | Individual columns can repeat; the combination cannot |
| Composite FK | References a composite candidate key |
| NOT NULL | Does not guarantee uniqueness |
| DEFAULT | Is not a restriction on the values users may provide |

### 16.1 PRIMARY KEY vs UNIQUE

| Property | PRIMARY KEY | UNIQUE |
|---|---|---|
| Uniqueness | Required | Required |
| NULL allowed | No | Yes, with SQL Server-specific NULL behavior |
| Number per table | One | Multiple |
| Composite columns | Yes | Yes |
| Used as FK target | Yes | Yes, if appropriately declared |

### 16.2 PRIMARY KEY vs FOREIGN KEY

| Property | PRIMARY KEY | FOREIGN KEY |
|---|---|---|
| Purpose | Identifies records | Establishes relationships |
| Duplicate values | Not allowed | Allowed |
| NULL | Not allowed | Allowed unless NOT NULL |
| Number per table | One constraint | Multiple constraints |
| References another table | Not necessarily | Yes, by definition |

### 16.3 UNIQUE vs NOT NULL

| Property | UNIQUE | NOT NULL |
|---|---|---|
| Prevents duplicates | Yes | No |
| Prevents NULL | No | Yes |
| Multiple constraints per table | Yes | Yes |

## 17. Knowledge Check: Practice Exercises

Try solving these before looking at the solutions.

#### Beginner Level

Q1. What is the difference between a database and a DBMS?

Q2. What is data redundancy? Explain with an employee example.

Q3. How does an RDBMS reduce insertion, deletion, and update anomalies?

Q4. Can a table have two Primary Keys?

Q5. Can a Foreign Key contain duplicate values?

Q6. Can a Foreign Key contain NULL?

Q7. What is the difference between UNIQUE and PRIMARY KEY?

Q8. Does CHECK automatically prevent NULL values?

#### Intermediate Level

Q9. Create a Student table with:

- StudentID: Primary Key.
- StudentName: NOT NULL.
- Age: Mandatory, between 18 and 35.
- Country: Default India.

Q10. Create a Department table and an Employee table where DeptID is a Foreign Key.

Q11. Create a StudentCourse table with a Composite Primary Key consisting of StudentID and CourseID.

Q12. Create an Invoice table where InvoiceNumber must be unique and mandatory.

Q13. Create an Account table where Status defaults to Active and only Active, Inactive, or Suspended are permitted.

#### Advanced Level

Q14. An employee can work in multiple departments. Create a suitable database structure to represent this many-to-many relationship.

Q15. An employee may have multiple certifications, but the same employee cannot have the same certification twice. Design the table with appropriate constraints.

Q16. Design an employee table containing:

- EmployeeID: PK.
- Email: Unique and mandatory.
- Salary: Mandatory and greater than or equal to 10,000.
- Country: Mandatory, default India.
- ManagerID: Self-referencing FK and nullable.

Q17. A customer may have multiple orders. Every order must belong to an existing customer. Create appropriate tables and constraints.

## 18. Practice Exercise Solutions

### Solution 1: Student Table

```sql
CREATE TABLE Students
(
    StudentID INT PRIMARY KEY,

    StudentName VARCHAR(100) NOT NULL,

    Age INT NOT NULL
        CHECK (Age BETWEEN 18 AND 35),

    Country VARCHAR(50)
        NOT NULL
        DEFAULT ('India')
);
```

Explanation:

- StudentID identifies each student.
- StudentName cannot be NULL.
- Age must be between 18 and 35.
- Country defaults to India.

### Solution 2: Department and Employee

```sql
CREATE TABLE Departments
(
    DeptID INT PRIMARY KEY,
    DeptName VARCHAR(100) NOT NULL
);
```

```sql
CREATE TABLE Employees
(
    EmpID INT PRIMARY KEY,
    EmpName VARCHAR(100) NOT NULL,
    DeptID INT NOT NULL,

    CONSTRAINT FK_Employees_Departments
        FOREIGN KEY (DeptID)
        REFERENCES Departments(DeptID)
);
```

Explanation:

The Department table is the parent table.

The Employee table is the child table.

The Foreign Key ensures that employees cannot be assigned to nonexistent departments.

### Solution 3: Composite Primary Key

```sql
CREATE TABLE StudentCourse
(
    StudentID INT,
    CourseID INT,

    CONSTRAINT PK_StudentCourse
        PRIMARY KEY (StudentID, CourseID)
);
```

Explanation:

A student can enroll in multiple courses, and a course can have multiple students.

The combination uniquely identifies an enrollment.

### Solution 4: Invoice Table

```sql
CREATE TABLE Invoices
(
    InvoiceID INT PRIMARY KEY,

    InvoiceNumber VARCHAR(30)
        NOT NULL
        UNIQUE
);
```

Explanation:

The InvoiceNumber must be present and cannot be duplicated.

### Solution 5: Account Table

```sql
CREATE TABLE Accounts
(
    AccountID INT PRIMARY KEY,

    Status VARCHAR(20)
        NOT NULL
        DEFAULT ('Active')
        CHECK (Status IN ('Active', 'Inactive', 'Suspended'))
);
```

Explanation:

The default is Active.

Only three approved values are permitted.

### Solution 6: Many-to-Many Relationship

```sql
CREATE TABLE EmployeeDepartment
(
    EmpID INT,
    DeptID INT,

    CONSTRAINT PK_EmployeeDepartment
        PRIMARY KEY (EmpID, DeptID),

    CONSTRAINT FK_ED_Employees
        FOREIGN KEY (EmpID)
        REFERENCES Employees(EmpID),

    CONSTRAINT FK_ED_Departments
        FOREIGN KEY (DeptID)
        REFERENCES Departments(DeptID)
);
```

Explanation:

The junction table resolves the many-to-many relationship.

Each combination of employee and department can appear only once.

### Solution 7: Employee Certifications

```sql
CREATE TABLE Certifications
(
    CertificationID INT PRIMARY KEY,
    CertificationName VARCHAR(100) NOT NULL
);
```

```sql
CREATE TABLE EmployeeCertifications
(
    EmpID INT,
    CertificationID INT,
    CertificationDate DATE,

    CONSTRAINT PK_EmployeeCertifications
        PRIMARY KEY (EmpID, CertificationID),

    CONSTRAINT FK_EC_Employee
        FOREIGN KEY (EmpID)
        REFERENCES Employees(EmpID),

    CONSTRAINT FK_EC_Certification
        FOREIGN KEY (CertificationID)
        REFERENCES Certifications(CertificationID)
);
```

Explanation:

- Employees can have multiple certifications.
- A certification can belong to multiple employees.
- An employee cannot have the same certification twice.

### Solution 8: Complete Employee Table

```sql
CREATE TABLE Employees
(
    EmployeeID INT PRIMARY KEY,

    Email VARCHAR(150)
        NOT NULL
        UNIQUE,

    Salary DECIMAL(12,2)
        NOT NULL
        CHECK (Salary >= 10000),

    Country VARCHAR(50)
        NOT NULL
        DEFAULT ('India'),

    ManagerID INT NULL,

    CONSTRAINT FK_Employees_Manager
        FOREIGN KEY (ManagerID)
        REFERENCES Employees(EmployeeID)
);
```

Explanation:

- EmployeeID identifies the employee.
- Email must be unique and mandatory.
- Salary must meet the minimum requirement.
- Country defaults to India.
- ManagerID references another employee.
- ManagerID can be NULL for employees without an assigned manager.

### Solution 9: Customer and Orders

```sql
CREATE TABLE Customers
(
    CustomerID INT PRIMARY KEY,
    CustomerName VARCHAR(100) NOT NULL
);
```

```sql
CREATE TABLE Orders
(
    OrderID INT PRIMARY KEY,

    CustomerID INT NOT NULL,

    OrderDate DATE
        NOT NULL
        DEFAULT (CONVERT(DATE, GETDATE())),

    CONSTRAINT FK_Orders_Customers
        FOREIGN KEY (CustomerID)
        REFERENCES Customers(CustomerID)
);
```

Explanation:

- A customer can have multiple orders.
- Every order must belong to an existing customer.
- OrderDate defaults to the current date when omitted.

## 19. Lecture 1 — Final Revision Notes

### Important Definitions

| Term | Meaning |
|---|---|
| Database | Organized collection of related data |
| DBMS | Software used to manage databases |
| RDBMS | Database management system based on the relational model |
| Flat File | File-based data storage |
| Data Redundancy | Unnecessary duplication of information |
| Data Integrity | Accuracy, consistency, and validity of data |
| Primary Key | Uniquely identifies a record |
| Unique | Prevents duplicate key combinations |
| NOT NULL | Prevents missing values |
| Foreign Key | References a candidate key |
| CHECK | Enforces logical conditions |
| DEFAULT | Supplies a predefined value |
| Composite Key | Key formed from multiple columns |
| Parent Table | Table containing the referenced key |
| Child Table | Table containing the Foreign Key |

### The Most Important Things to Remember

- An RDBMS organizes information into related tables.
- Primary Keys uniquely identify records.
- Unique constraints prevent duplicate key combinations.
- NOT NULL ensures mandatory values.
- Foreign Keys enforce referential integrity.
- CHECK constraints enforce business conditions.
- DEFAULT constraints supply predefined values when values are omitted.
- Composite keys use multiple columns together.
- Multiple constraints can be applied to the same column.
- SQL Server has specific NULL behavior for UNIQUE constraints that must be understood.

## 20. What Comes Next?

In Lecture 1, we learned why databases are required and how relational databases maintain data integrity.

The natural next step is learning how to create and manage database objects in SQL Server.

Suggested next topics:

- Creating a database using CREATE DATABASE.
- Creating tables using CREATE TABLE.
- Understanding SQL Server schemas.
- Understanding data types in depth.
- Inserting records using INSERT.
- Retrieving records using SELECT.
- Modifying records using UPDATE.
- Removing records using DELETE.

End of Lecture 01 — Database Concepts and Data Integrity.