# Unit 0: Preparation — SQLite Installation, DDL, DML, Constraints & Views

**Course:** Database Handling Using Python (006301301) — Semester 3  
**Purpose:** Lab preparation before Unit 1 — must be shown practically  
**Level:** Beginner  

---

## Table of Contents

1. [What is SQLite?](#1-what-is-sqlite)
2. [Installation, Setup & Configuration](#2-installation-setup--configuration)
3. [DDL — Data Definition Language](#3-ddl--data-definition-language)
4. [DML — Data Manipulation Language](#4-dml--data-manipulation-language)
5. [Constraints](#5-constraints)
6. [Views](#6-views)
7. [Summary Cheat Sheet](#7-summary-cheat-sheet)
8. [Exercises](#8-exercises)

---

## Learning Outcomes

After this preparation unit, students will be able to:

- Install and configure SQLite on Windows  
- Create, alter, drop, and rename tables and columns  
- Insert, update, delete, and replace data  
- Apply Primary Key, Unique, Foreign Key, NULL, and CHECK constraints  
- Create and drop views  

---

# 1. What is SQLite?

**SQLite** is a lightweight, serverless, self-contained relational database engine.

| Feature | Meaning |
|---|---|
| **Serverless** | No separate database server process — DB is a single file |
| **Zero configuration** | No setup/admin needed after install |
| **Self-contained** | One library + one `.db` file |
| **Cross-platform** | Works on Windows, Linux, Android, iOS |
| **ACID compliant** | Reliable transactions |

> **Exam tip:** SQLite stores the entire database in a **single disk file** (e.g., `college.db`).

### Where is SQLite used?

- Mobile apps (Android, iOS)  
- Desktop apps (browsers, IDEs)  
- Embedded systems  
- Prototyping and student projects  

---

# 2. Installation, Setup & Configuration

## 2.1 Download & Install (Windows)

### Step 1: Download

1. Go to: https://www.sqlite.org/download.html  
2. Under **Precompiled Binaries for Windows**, download:
   - `sqlite-tools-win-x64-*.zip` (command-line shell)
   - `sqlite-dll-win-x64-*.zip` (optional DLL)

### Step 2: Extract

1. Create folder: `C:\sqlite`  
2. Extract zip contents into `C:\sqlite`  
3. You should see files like:
   - `sqlite3.exe`
   - `sqldiff.exe`
   - `sqlite3_analyzer.exe`

### Step 3: Add to PATH (Configuration)

1. Search **Environment Variables** in Windows  
2. Edit **Path** → Add `C:\sqlite`  
3. Click OK and restart Command Prompt / PowerShell  

### Step 4: Verify Installation

```powershell
sqlite3 --version
```

**Expected output (example):**
```
3.45.1 2024-01-30 16:01:20 ...
```

## 2.2 Opening SQLite Shell

```powershell
# Start SQLite and create/open a database file
sqlite3 college.db
```

You will see:
```
SQLite version 3.x.x
Enter ".help" for usage hints.
sqlite>
```

## 2.3 Useful Dot Commands (SQLite Shell)

| Command | Purpose |
|---|---|
| `.help` | Show all commands |
| `.databases` | List open databases |
| `.tables` | List all tables |
| `.schema tablename` | Show CREATE statement of a table |
| `.mode column` | Display results in columns |
| `.headers on` | Show column headers |
| `.quit` or `.exit` | Exit SQLite |

**Recommended first setup inside shell:**

```sql
.headers on
.mode column
```

---

# 3. DDL — Data Definition Language

DDL commands define and modify **structure** of the database (not data).

| Command | Purpose |
|---|---|
| CREATE | Create table / database objects |
| ALTER | Modify table structure |
| DROP | Delete table |
| RENAME | Rename table or column |
| VACUUM | Reclaim unused space / optimize DB file |

---

## 3.1 CREATE TABLE

```sql
CREATE TABLE students (
    student_id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    age INTEGER,
    email TEXT,
    course TEXT
);
```

**Verify:**

```sql
.tables
.schema students
```

### Create table with IF NOT EXISTS

```sql
CREATE TABLE IF NOT EXISTS students (
    student_id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    age INTEGER,
    email TEXT,
    course TEXT
);
```

---

## 3.2 ALTER TABLE

### Add a column

```sql
ALTER TABLE students ADD COLUMN city TEXT;
```

### Rename a table

```sql
ALTER TABLE students RENAME TO learners;
-- or (SQLite also supports)
ALTER TABLE learners RENAME TO students;
```

### Rename a column (SQLite 3.25.0+)

```sql
ALTER TABLE students RENAME COLUMN city TO hometown;
```

### Drop a column (SQLite 3.35.0+)

```sql
ALTER TABLE students DROP COLUMN hometown;
```

> **Note:** Older SQLite versions do not support DROP COLUMN. Workaround: create new table → copy data → drop old → rename new.

---

## 3.3 DROP TABLE

```sql
DROP TABLE students;
```

Safer version:

```sql
DROP TABLE IF EXISTS students;
```

> **Warning:** DROP permanently deletes the table and all its data.

---

## 3.4 RENAME (summary)

| Action | Syntax |
|---|---|
| Rename table | `ALTER TABLE old_name RENAME TO new_name;` |
| Rename column | `ALTER TABLE t RENAME COLUMN old_col TO new_col;` |

---

## 3.5 VACUUM

When you DELETE rows, SQLite marks space as free but the file size may not shrink.

```sql
VACUUM;
```

**What VACUUM does:**

1. Rebuilds the database file  
2. Reclaims unused space  
3. Defragments data  
4. Can improve performance  

```sql
-- Example workflow
DELETE FROM students WHERE age < 18;
VACUUM;
```

---

# 4. DML — Data Manipulation Language

DML commands work with **data** inside tables.

| Command | Purpose |
|---|---|
| INSERT | Add new rows |
| UPDATE | Modify existing rows |
| DELETE | Remove rows |
| REPLACE | Insert or replace a row |

---

## 4.1 INSERT

### Insert single row

```sql
INSERT INTO students (student_id, name, age, email, course)
VALUES (1, 'Asha', 20, 'asha@mail.com', 'BCA');
```

### Insert without column list (must match order)

```sql
INSERT INTO students VALUES (2, 'Ravi', 21, 'ravi@mail.com', 'BCA');
```

### Insert multiple rows

```sql
INSERT INTO students (student_id, name, age, email, course) VALUES
(3, 'Neha', 19, 'neha@mail.com', 'BSc'),
(4, 'Amit', 22, 'amit@mail.com', 'BCA'),
(5, 'Pooja', 20, 'pooja@mail.com', 'BSc');
```

### View data

```sql
SELECT * FROM students;
```

---

## 4.2 UPDATE

```sql
UPDATE students
SET age = 21, course = 'BCA'
WHERE student_id = 3;
```

> **Always use WHERE** — without WHERE, **all rows** get updated.

```sql
-- Dangerous (updates ALL rows)
UPDATE students SET course = 'BCA';
```

---

## 4.3 DELETE

```sql
DELETE FROM students WHERE student_id = 5;
```

Delete all rows (table structure remains):

```sql
DELETE FROM students;
```

---

## 4.4 REPLACE

`REPLACE` = if PRIMARY KEY / UNIQUE conflict → **delete old row + insert new row**.

```sql
-- If student_id = 1 already exists, old row is replaced
REPLACE INTO students (student_id, name, age, email, course)
VALUES (1, 'Asha Patel', 21, 'asha.p@mail.com', 'BCA');
```

| INSERT | REPLACE |
|---|---|
| Fails on duplicate primary key | Overwrites conflicting row |
| Keeps old row | Deletes old, inserts new |

---

# 5. Constraints

Constraints enforce **rules** on data to keep it valid and consistent.

| Constraint | Meaning |
|---|---|
| PRIMARY KEY | Uniquely identifies each row; NOT NULL |
| UNIQUE | All values in column must be unique |
| FOREIGN KEY | Links to primary key of another table |
| NOT NULL | Column cannot be empty |
| CHECK | Value must satisfy a condition |
| NULL | Column can hold empty value (default) |

---

## 5.1 PRIMARY KEY

```sql
CREATE TABLE departments (
    dept_id INTEGER PRIMARY KEY,
    dept_name TEXT NOT NULL
);
```

Composite primary key (two columns together unique):

```sql
CREATE TABLE enrollments (
    student_id INTEGER,
    subject_id INTEGER,
    PRIMARY KEY (student_id, subject_id)
);
```

---

## 5.2 UNIQUE

```sql
CREATE TABLE users (
    user_id INTEGER PRIMARY KEY,
    username TEXT UNIQUE,
    email TEXT UNIQUE NOT NULL
);
```

---

## 5.3 FOREIGN KEY

First enable foreign keys in SQLite (required each connection):

```sql
PRAGMA foreign_keys = ON;
```

```sql
CREATE TABLE departments (
    dept_id INTEGER PRIMARY KEY,
    dept_name TEXT NOT NULL
);

CREATE TABLE employees (
    emp_id INTEGER PRIMARY KEY,
    emp_name TEXT NOT NULL,
    dept_id INTEGER,
    FOREIGN KEY (dept_id) REFERENCES departments(dept_id)
);
```

**Example data:**

```sql
INSERT INTO departments VALUES (10, 'IT'), (20, 'HR');

INSERT INTO employees VALUES (1, 'Kiran', 10);
INSERT INTO employees VALUES (2, 'Meera', 20);

-- This FAILS (dept_id 99 does not exist)
INSERT INTO employees VALUES (3, 'Raj', 99);
```

---

## 5.4 NULL / NOT NULL

```sql
CREATE TABLE products (
    product_id INTEGER PRIMARY KEY,
    product_name TEXT NOT NULL,   -- must have value
    description TEXT              -- can be NULL
);
```

```sql
INSERT INTO products VALUES (1, 'Laptop', NULL);   -- OK
INSERT INTO products VALUES (2, NULL, 'No name');  -- ERROR
```

---

## 5.5 CHECK Constraint

```sql
CREATE TABLE marks (
    student_id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    score INTEGER CHECK (score >= 0 AND score <= 100),
    age INTEGER CHECK (age >= 16)
);
```

```sql
INSERT INTO marks VALUES (1, 'Asha', 85, 19);   -- OK
INSERT INTO marks VALUES (2, 'Ravi', 110, 20);  -- ERROR (score > 100)
```

---

## 5.6 All Constraints Together (Complete Example)

```sql
PRAGMA foreign_keys = ON;

CREATE TABLE courses (
    course_id INTEGER PRIMARY KEY,
    course_name TEXT UNIQUE NOT NULL
);

CREATE TABLE students (
    student_id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    email TEXT UNIQUE,
    age INTEGER CHECK (age >= 16 AND age <= 60),
    course_id INTEGER,
    FOREIGN KEY (course_id) REFERENCES courses(course_id)
);
```

---

# 6. Views

A **View** is a virtual table based on a SELECT query. It does not store data itself (in SQLite simple views); it shows data from base tables.

## 6.1 CREATE VIEW

```sql
CREATE VIEW bca_students AS
SELECT student_id, name, email, age
FROM students
WHERE course = 'BCA';
```

**Use the view like a table:**

```sql
SELECT * FROM bca_students;
SELECT name FROM bca_students WHERE age > 20;
```

## 6.2 DROP VIEW

```sql
DROP VIEW bca_students;
-- or
DROP VIEW IF EXISTS bca_students;
```

## 6.3 Why use Views?

1. Simplify complex queries  
2. Restrict columns/rows for security  
3. Reuse frequently used SELECT logic  
4. Present data in a friendly format  

### Practical example

```sql
CREATE TABLE sales (
    sale_id INTEGER PRIMARY KEY,
    product TEXT,
    amount REAL,
    region TEXT
);

INSERT INTO sales VALUES
(1, 'Pen', 50, 'West'),
(2, 'Book', 200, 'East'),
(3, 'Pen', 40, 'West'),
(4, 'Bag', 25, 'North');

CREATE VIEW west_sales AS
SELECT product, amount FROM sales WHERE region = 'West';

SELECT * FROM west_sales;
```

---

# 7. Summary Cheat Sheet

| Category | Commands |
|---|---|
| DDL | CREATE, ALTER, DROP, RENAME, VACUUM |
| DML | INSERT, UPDATE, DELETE, REPLACE |
| Keys | PRIMARY KEY, UNIQUE, FOREIGN KEY |
| Other constraints | NOT NULL, CHECK, NULL |
| Views | CREATE VIEW, DROP VIEW |
| Shell | `.tables`, `.schema`, `.headers on`, `.mode column`, `.quit` |

### Quick practice database setup

```sql
sqlite3 lab_prep.db

.headers on
.mode column
PRAGMA foreign_keys = ON;

CREATE TABLE courses (
    course_id INTEGER PRIMARY KEY,
    course_name TEXT UNIQUE NOT NULL
);

CREATE TABLE students (
    student_id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    email TEXT UNIQUE,
    age INTEGER CHECK (age >= 16),
    course_id INTEGER,
    FOREIGN KEY (course_id) REFERENCES courses(course_id)
);

INSERT INTO courses VALUES (1, 'BCA'), (2, 'BSc');
INSERT INTO students VALUES
(101, 'Asha', 'asha@mail.com', 20, 1),
(102, 'Ravi', 'ravi@mail.com', 21, 1),
(103, 'Neha', 'neha@mail.com', 19, 2);

CREATE VIEW bca_list AS
SELECT student_id, name, email FROM students WHERE course_id = 1;

SELECT * FROM bca_list;
```

---

# 8. Exercises

## A. Short Answer (2–3 marks)

1. What is SQLite? List any four features.  
2. Differentiate DDL and DML with examples.  
3. What does VACUUM do?  
4. Explain PRIMARY KEY vs UNIQUE.  
5. What is a FOREIGN KEY? Why enable `PRAGMA foreign_keys = ON`?  
6. What is a VIEW? How is it different from a table?  
7. Difference between DELETE and DROP.  
8. Difference between INSERT and REPLACE.  

## B. Practical Exercises

1. Install SQLite and print version using `sqlite3 --version`.  
2. Create database `library.db` with tables:
   - `books(book_id, title, author, price)`  
   - `members(member_id, name, phone)`  
3. Add column `publisher` to `books` using ALTER.  
4. Insert 5 books and 3 members.  
5. Update price of one book.  
6. Delete one member.  
7. Add CHECK so price > 0.  
8. Create a view `cheap_books` for books with price < 300.  
9. Rename table `members` to `library_members`.  
10. Run VACUUM on `library.db`.  

## C. Lab Viva Questions

1. Is SQLite a client-server database? Why / why not?  
2. Can a table have two PRIMARY KEYs?  
3. What happens if you UPDATE without WHERE?  
4. Can a VIEW store data independently?  
5. When would you use REPLACE instead of INSERT?  

---

**Next:** [Unit 1 — Introduction to SQLite](Unit1-Introduction-to-SQLite.md)
