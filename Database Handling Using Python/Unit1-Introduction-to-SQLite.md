# Unit 1: Introduction to SQLite

**Course:** Database Handling Using Python (006301301) — Semester 3  
**Hours:** 6 | **Weightage:** 20%  
**Level:** Beginner to Intermediate  

---

## Table of Contents

1. [SQLite Advantages, Features & Fundamentals](#1-sqlite-advantages-features--fundamentals)
2. [SQLite Datatypes](#2-sqlite-datatypes)
3. [Transactions — Rollback & Commit](#3-transactions--rollback--commit)
4. [Data Filtering](#4-data-filtering)
5. [Conditional Logic — CASE](#5-conditional-logic--case)
6. [SQLite Joins](#6-sqlite-joins)
7. [SQLite Triggers](#7-sqlite-triggers)
8. [Summary Cheat Sheet](#8-summary-cheat-sheet)
9. [Exam Practice Questions](#9-exam-practice-questions)

---

## Learning Outcomes

- Explain SQLite features and advantages  
- Describe dynamic typing, manifest typing, and type affinity  
- Use transactions with COMMIT and ROLLBACK  
- Filter data using WHERE, DISTINCT, BETWEEN, IN, LIKE, NULL, LIMIT, etc.  
- Use GROUP BY, HAVING, ORDER BY, and CASE  
- Perform INNER, LEFT, CROSS, SELF, and FULL OUTER joins  
- Create, drop, enable, and disable BEFORE/AFTER triggers  

---

# 1. SQLite Advantages, Features & Fundamentals

## 1.1 Advantages of SQLite

| Advantage | Explanation |
|---|---|
| **Serverless** | No separate DB server needed |
| **Zero configuration** | No installation/admin for apps |
| **Single file database** | Entire DB in one `.db` / `.sqlite` file |
| **Cross-platform** | Same file works on many OS |
| **Lightweight** | Small library size (~few hundred KB) |
| **Reliable (ACID)** | Safe transactions |
| **Public domain** | Free to use |
| **Self-contained** | Few external dependencies |

## 1.2 Features

1. Implements most of SQL-92 standard  
2. Supports transactions, views, triggers, indexes  
3. Dynamic typing system  
4. Can handle databases up to 281 TB (theoretical)  
5. Used widely in mobile & embedded apps  

## 1.3 Fundamentals — How SQLite Works

```
Application  -->  SQLite Library (sqlite3)  -->  Database File (college.db)
```

- No client-server network  
- Reads/writes happen directly on the file  
- Ideal for local storage, demos, and medium workloads  

### Sample database for this unit

```sql
sqlite3 college.db
.headers on
.mode column

CREATE TABLE students (
    student_id INTEGER PRIMARY KEY,
    name TEXT,
    age INTEGER,
    course TEXT,
    city TEXT,
    marks REAL
);

INSERT INTO students VALUES
(1, 'Asha', 20, 'BCA', 'Surat', 78.5),
(2, 'Ravi', 21, 'BCA', 'Ahmedabad', 66.0),
(3, 'Neha', 19, 'BSc', 'Surat', 88.0),
(4, 'Amit', 22, 'BCA', 'Vadodara', 55.5),
(5, 'Pooja', 20, 'BSc', 'Ahmedabad', 91.0),
(6, 'Kiran', 21, 'BBA', 'Surat', 72.0),
(7, 'Meera', NULL, 'BCA', 'Rajkot', 60.0);
```

---

# 2. SQLite Datatypes

## 2.1 Dynamic Type System

Most SQL databases use **static typing** (column type is strict).  
SQLite uses **dynamic typing** — the type is associated with the **value**, not rigidly with the column.

```sql
CREATE TABLE demo (id INTEGER, value TEXT);
INSERT INTO demo VALUES (1, 'Hello');
INSERT INTO demo VALUES (2, 100);      -- number stored in TEXT column — allowed!
INSERT INTO demo VALUES ('abc', 3.14); -- string in INTEGER column — allowed!
```

## 2.2 Manifest Typing

SQLite recommends a type when you declare a column, but does **not strictly enforce** it. This recommended type is called **manifest typing**.

## 2.3 Type Affinity

Every column has a **type affinity** — preferred storage class.

| Affinity | Preferred storage |
|---|---|
| INTEGER | Integer numbers |
| REAL | Floating-point numbers |
| TEXT | Text strings |
| BLOB | Binary data (as-is) |
| NUMERIC | Convert to INTEGER/REAL when possible |

### How affinity is determined from declared type

| Declared type contains | Affinity |
|---|---|
| INT | INTEGER |
| CHAR, CLOB, TEXT | TEXT |
| BLOB / no type | BLOB |
| REAL, FLOA, DOUB | REAL |
| Otherwise | NUMERIC |

## 2.4 Five Storage Classes

| Storage Class | Description | Example |
|---|---|---|
| **NULL** | Missing / unknown value | `NULL` |
| **INTEGER** | Signed integer (1–8 bytes) | `42`, `-7` |
| **REAL** | 8-byte floating point | `78.5` |
| **TEXT** | Text string (UTF-8/16) | `'Asha'` |
| **BLOB** | Binary Large Object | Image / file bytes |

```sql
CREATE TABLE sample_types (
    id INTEGER,
    price REAL,
    title TEXT,
    photo BLOB,
    remark NULL   -- unusual; typically omit or use TEXT
);

INSERT INTO sample_types (id, price, title, photo, remark)
VALUES (1, 99.50, 'Book', NULL, NULL);
```

> **Exam definition:**  
> *SQLite has five storage classes: NULL, INTEGER, REAL, TEXT, and BLOB. It uses dynamic typing with type affinity.*

---

# 3. Transactions — Rollback & Commit

A **transaction** is a group of SQL statements treated as **one unit of work**.

## 3.1 ACID Properties (brief)

| Property | Meaning |
|---|---|
| Atomicity | All succeed or all fail |
| Consistency | DB remains valid |
| Isolation | Concurrent transactions don't interfere wrongly |
| Durability | Committed data survives crash |

## 3.2 BEGIN, COMMIT, ROLLBACK

```sql
BEGIN TRANSACTION;   -- or just BEGIN;

UPDATE students SET marks = marks + 5 WHERE course = 'BCA';
UPDATE students SET city = 'Surat' WHERE student_id = 2;

COMMIT;   -- save permanently
```

If something goes wrong:

```sql
BEGIN;

DELETE FROM students WHERE age < 18;
-- Oops! Wrong condition
ROLLBACK;   -- undo all changes since BEGIN
```

### Example: Safe money-like transfer pattern

```sql
BEGIN;

UPDATE accounts SET balance = balance - 500 WHERE acc_id = 1;
UPDATE accounts SET balance = balance + 500 WHERE acc_id = 2;

COMMIT;
```

| Command | Effect |
|---|---|
| BEGIN | Start transaction |
| COMMIT | Save changes permanently |
| ROLLBACK | Undo changes since BEGIN |

> By default, SQLite auto-commits each statement. Use explicit transactions for multi-step safety.

---

# 4. Data Filtering

## 4.1 SELECT Basics

```sql
SELECT * FROM students;
SELECT name, marks FROM students;
SELECT name AS student_name, marks AS score FROM students;
```

## 4.2 DISTINCT

Removes duplicate values.

```sql
SELECT DISTINCT course FROM students;
SELECT DISTINCT city, course FROM students;
```

## 4.3 WHERE

```sql
SELECT * FROM students WHERE course = 'BCA';
SELECT * FROM students WHERE marks > 70;
SELECT * FROM students WHERE course = 'BCA' AND marks >= 70;
SELECT * FROM students WHERE city = 'Surat' OR city = 'Rajkot';
SELECT * FROM students WHERE NOT course = 'BBA';
```

### Comparison operators

| Operator | Meaning |
|---|---|
| `=` | Equal |
| `!=` or `<>` | Not equal |
| `>`, `>=`, `<`, `<=` | Comparisons |

## 4.4 BETWEEN

Inclusive range:

```sql
SELECT * FROM students WHERE marks BETWEEN 60 AND 80;
SELECT * FROM students WHERE age BETWEEN 19 AND 21;
```

## 4.5 IN

```sql
SELECT * FROM students WHERE city IN ('Surat', 'Ahmedabad', 'Rajkot');
SELECT * FROM students WHERE course NOT IN ('BBA');
```

## 4.6 LIKE (Pattern Matching)

| Pattern | Meaning |
|---|---|
| `%` | Any sequence of characters |
| `_` | Exactly one character |

```sql
SELECT * FROM students WHERE name LIKE 'A%';     -- starts with A
SELECT * FROM students WHERE name LIKE '%a';     -- ends with a
SELECT * FROM students WHERE name LIKE '%ee%';   -- contains ee
SELECT * FROM students WHERE name LIKE '_avi';   -- _ + avi (e.g. Ravi)
SELECT * FROM students WHERE city LIKE 'A______d'; -- A + 6 chars + d
```

## 4.7 IS NULL / IS NOT NULL

```sql
SELECT * FROM students WHERE age IS NULL;
SELECT * FROM students WHERE age IS NOT NULL;
```

> Never write `WHERE age = NULL` — it does not work as expected. Always use `IS NULL`.

## 4.8 LIMIT

```sql
SELECT * FROM students LIMIT 3;          -- first 3 rows
SELECT * FROM students LIMIT 3 OFFSET 2; -- skip 2, take next 3
```

## 4.9 ORDER BY

```sql
SELECT * FROM students ORDER BY marks ASC;   -- ascending (default)
SELECT * FROM students ORDER BY marks DESC;  -- descending
SELECT * FROM students ORDER BY course, marks DESC;
```

## 4.10 GROUP BY

Groups rows that share same value(s).

```sql
SELECT course, COUNT(*) AS total
FROM students
GROUP BY course;

SELECT course, AVG(marks) AS avg_marks
FROM students
GROUP BY course;

SELECT city, MAX(marks), MIN(marks)
FROM students
GROUP BY city;
```

### Common aggregate functions

| Function | Purpose |
|---|---|
| COUNT(*) | Number of rows |
| SUM(col) | Total |
| AVG(col) | Average |
| MAX(col) | Maximum |
| MIN(col) | Minimum |

## 4.11 HAVING

`HAVING` filters **after** grouping (WHERE filters before grouping).

```sql
SELECT course, AVG(marks) AS avg_marks
FROM students
GROUP BY course
HAVING AVG(marks) > 70;
```

| Clause | Filters |
|---|---|
| WHERE | Individual rows |
| HAVING | Groups |

## 4.12 UNION, INTERSECT, EXCEPT

First create another table for examples:

```sql
CREATE TABLE alumni (
    student_id INTEGER,
    name TEXT,
    course TEXT
);

INSERT INTO alumni VALUES
(1, 'Asha', 'BCA'),
(8, 'Dev', 'BCA'),
(3, 'Neha', 'BSc');
```

### UNION — combine results, remove duplicates

```sql
SELECT name FROM students
UNION
SELECT name FROM alumni;
```

### UNION ALL — keep duplicates

```sql
SELECT name FROM students
UNION ALL
SELECT name FROM alumni;
```

### INTERSECT — common rows only

```sql
SELECT name FROM students
INTERSECT
SELECT name FROM alumni;
```

### EXCEPT — in first query but not second

```sql
SELECT name FROM students
EXCEPT
SELECT name FROM alumni;
```

| Operator | Result |
|---|---|
| UNION | A ∪ B (unique) |
| UNION ALL | A ∪ B (with duplicates) |
| INTERSECT | A ∩ B |
| EXCEPT | A − B |

---

# 5. Conditional Logic — CASE

`CASE` works like if-else inside SQL.

```sql
SELECT name, marks,
CASE
    WHEN marks >= 90 THEN 'A+'
    WHEN marks >= 75 THEN 'A'
    WHEN marks >= 60 THEN 'B'
    WHEN marks >= 50 THEN 'C'
    ELSE 'F'
END AS grade
FROM students;
```

### Simple CASE form

```sql
SELECT name, course,
CASE course
    WHEN 'BCA' THEN 'Computer Applications'
    WHEN 'BSc' THEN 'Science'
    WHEN 'BBA' THEN 'Business'
    ELSE 'Other'
END AS course_full
FROM students;
```

---

# 6. SQLite Joins

Joins combine rows from two or more tables based on related columns.

### Extra tables for join examples

```sql
CREATE TABLE departments (
    dept_id INTEGER PRIMARY KEY,
    dept_name TEXT
);

CREATE TABLE employees (
    emp_id INTEGER PRIMARY KEY,
    emp_name TEXT,
    dept_id INTEGER,
    salary REAL
);

INSERT INTO departments VALUES (10, 'IT'), (20, 'HR'), (30, 'Finance');

INSERT INTO employees VALUES
(1, 'Asha', 10, 40000),
(2, 'Ravi', 20, 35000),
(3, 'Neha', 10, 42000),
(4, 'Amit', NULL, 30000),
(5, 'Pooja', 40, 38000);  -- dept 40 does not exist
```

## 6.1 INNER JOIN

Returns only matching rows in both tables.

```sql
SELECT e.emp_name, d.dept_name, e.salary
FROM employees e
INNER JOIN departments d
ON e.dept_id = d.dept_id;
```

**Result:** Asha–IT, Ravi–HR, Neha–IT  
(Amit and Pooja excluded — no match)

## 6.2 LEFT JOIN (LEFT OUTER JOIN)

All rows from left table + matches from right (NULL if no match).

```sql
SELECT e.emp_name, d.dept_name
FROM employees e
LEFT JOIN departments d
ON e.dept_id = d.dept_id;
```

**Result includes** Amit (NULL dept) and Pooja (NULL dept).

## 6.3 CROSS JOIN

Cartesian product — every row of A with every row of B.

```sql
SELECT e.emp_name, d.dept_name
FROM employees e
CROSS JOIN departments d;
```

If employees has 5 rows and departments has 3 → **15 rows**.

## 6.4 SELF JOIN

Join a table to itself.

```sql
CREATE TABLE staff (
    emp_id INTEGER PRIMARY KEY,
    emp_name TEXT,
    manager_id INTEGER
);

INSERT INTO staff VALUES
(1, 'Director', NULL),
(2, 'Asha', 1),
(3, 'Ravi', 1),
(4, 'Neha', 2);

SELECT a.emp_name AS employee, b.emp_name AS manager
FROM staff a
LEFT JOIN staff b
ON a.manager_id = b.emp_id;
```

## 6.5 FULL OUTER JOIN

All rows from both tables (matches + unmatched from left + unmatched from right).

SQLite does **not** have native `FULL OUTER JOIN` keyword in older versions. Emulate with UNION:

```sql
SELECT e.emp_name, d.dept_name
FROM employees e
LEFT JOIN departments d ON e.dept_id = d.dept_id

UNION

SELECT e.emp_name, d.dept_name
FROM departments d
LEFT JOIN employees e ON e.dept_id = d.dept_id;
```

(SQLite 3.39+ supports RIGHT and FULL OUTER JOIN natively in newer builds — mention both for exams.)

### Join comparison table

| Join | Includes |
|---|---|
| INNER | Only matches |
| LEFT | All left + matches |
| CROSS | All combinations |
| SELF | Table joined with itself |
| FULL OUTER | All left + all right |

---

# 7. SQLite Triggers

A **trigger** is a stored set of SQL statements that **automatically runs** when an event occurs on a table (INSERT, UPDATE, DELETE).

## 7.1 Concepts

| Term | Meaning |
|---|---|
| BEFORE trigger | Runs before the triggering action |
| AFTER trigger | Runs after the triggering action |
| ON INSERT | Fires when row is inserted |
| ON UPDATE | Fires when row is updated |
| ON DELETE | Fires when row is deleted |

### Special tables inside triggers

| Name | Meaning |
|---|---|
| `NEW` | New row values (INSERT / UPDATE) |
| `OLD` | Old row values (UPDATE / DELETE) |

## 7.2 CREATE TRIGGER — AFTER INSERT

Log every new student:

```sql
CREATE TABLE student_log (
    log_id INTEGER PRIMARY KEY AUTOINCREMENT,
    student_id INTEGER,
    action TEXT,
    action_time TEXT
);

CREATE TRIGGER trg_after_insert_student
AFTER INSERT ON students
BEGIN
    INSERT INTO student_log (student_id, action, action_time)
    VALUES (NEW.student_id, 'INSERT', datetime('now'));
END;
```

**Test:**

```sql
INSERT INTO students VALUES (8, 'Dev', 20, 'BCA', 'Surat', 70);
SELECT * FROM student_log;
```

## 7.3 BEFORE UPDATE Trigger

Prevent marks from going above 100:

```sql
CREATE TRIGGER trg_before_update_marks
BEFORE UPDATE OF marks ON students
BEGIN
    SELECT CASE
        WHEN NEW.marks > 100 THEN
            RAISE(ABORT, 'Marks cannot exceed 100')
    END;
END;
```

```sql
UPDATE students SET marks = 105 WHERE student_id = 1;  -- aborted
```

## 7.4 AFTER DELETE Trigger

```sql
CREATE TRIGGER trg_after_delete_student
AFTER DELETE ON students
BEGIN
    INSERT INTO student_log (student_id, action, action_time)
    VALUES (OLD.student_id, 'DELETE', datetime('now'));
END;
```

## 7.5 BEFORE INSERT Example — Auto set default city

```sql
CREATE TRIGGER trg_before_insert_city
BEFORE INSERT ON students
FOR EACH ROW
WHEN NEW.city IS NULL
BEGIN
    UPDATE students SET city = city; -- placeholder pattern
    -- Better approach: use DEFAULT on column, or:
END;
```

Cleaner BEFORE INSERT using NEW assignment pattern via REPLACE-style logic isn't like MySQL; in SQLite prefer DEFAULT or validate:

```sql
CREATE TRIGGER trg_check_age
BEFORE INSERT ON students
BEGIN
    SELECT CASE
        WHEN NEW.age IS NOT NULL AND NEW.age < 16 THEN
            RAISE(ABORT, 'Age must be at least 16')
    END;
END;
```

## 7.6 DROP TRIGGER

```sql
DROP TRIGGER trg_after_insert_student;
DROP TRIGGER IF EXISTS trg_after_delete_student;
```

## 7.7 Disable and Enable Trigger

SQLite has **no direct DISABLE TRIGGER** command (unlike some other DBMS).

### Practical approaches:

**Method 1 — Drop and recreate** when needed.

**Method 2 — Use a control flag table:**

```sql
CREATE TABLE trigger_control (
    name TEXT PRIMARY KEY,
    enabled INTEGER  -- 1 = on, 0 = off
);

INSERT INTO trigger_control VALUES ('log_students', 1);

CREATE TRIGGER trg_conditional_log
AFTER INSERT ON students
WHEN (SELECT enabled FROM trigger_control WHERE name = 'log_students') = 1
BEGIN
    INSERT INTO student_log (student_id, action, action_time)
    VALUES (NEW.student_id, 'INSERT', datetime('now'));
END;

-- Disable
UPDATE trigger_control SET enabled = 0 WHERE name = 'log_students';

-- Enable
UPDATE trigger_control SET enabled = 1 WHERE name = 'log_students';
```

> **Exam answer:** SQLite does not have ALTER TRIGGER DISABLE. Use DROP/CREATE or a WHEN condition with a flag table.

## 7.8 List triggers

```sql
SELECT name, tbl_name, sql FROM sqlite_master WHERE type = 'trigger';
```

---

# 8. Summary Cheat Sheet

| Topic | Key Points |
|---|---|
| Storage classes | NULL, INTEGER, REAL, TEXT, BLOB |
| Typing | Dynamic typing + type affinity |
| Transaction | BEGIN → COMMIT / ROLLBACK |
| Filter | WHERE, DISTINCT, BETWEEN, IN, LIKE, IS NULL, LIMIT |
| Group | GROUP BY + HAVING |
| Set ops | UNION, INTERSECT, EXCEPT |
| Logic | CASE WHEN … THEN … ELSE … END |
| Joins | INNER, LEFT, CROSS, SELF, FULL (emulated/native) |
| Trigger | BEFORE/AFTER + INSERT/UPDATE/DELETE; NEW/OLD |

### Filter one-liners

```sql
SELECT DISTINCT course FROM students;
SELECT * FROM students WHERE marks BETWEEN 60 AND 90;
SELECT * FROM students WHERE city IN ('Surat','Rajkot');
SELECT * FROM students WHERE name LIKE 'A%';
SELECT * FROM students WHERE age IS NULL;
SELECT course, AVG(marks) FROM students GROUP BY course HAVING AVG(marks) > 70;
SELECT * FROM students ORDER BY marks DESC LIMIT 3;
```

---

# 9. Exam Practice Questions

## A. Remember / Understand (2–5 marks)

1. List advantages of SQLite.  
2. Explain dynamic typing and type affinity.  
3. Name five SQLite storage classes with examples.  
4. What is a transaction? Explain COMMIT and ROLLBACK.  
5. Difference between WHERE and HAVING.  
6. Difference between UNION and UNION ALL.  
7. What is a trigger? Explain BEFORE and AFTER triggers.  
8. What are NEW and OLD in triggers?  

## B. Apply (5–8 marks)

1. Write SQL to display students whose names start with 'A' and marks > 70.  
2. Write SQL to find average marks per course for courses having more than 2 students.  
3. Write INNER JOIN and LEFT JOIN queries for employees and departments.  
4. Write a trigger that logs deleted student IDs into `student_log`.  
5. Demonstrate CASE to assign grades based on marks.  

## C. Analyse / Create (8–10 marks)

1. Create tables `orders` and `customers`. Write queries using INNER, LEFT, and CROSS joins with sample data.  
2. Design BEFORE INSERT and AFTER UPDATE triggers for a `products` table to validate price > 0 and log price changes.  
3. Explain with example how INTERSECT and EXCEPT work.  

## D. Practical Exercises

1. Create `library.db` and practice all filtering clauses on a `books` table.  
2. Create two related tables and practice all join types.  
3. Create AFTER INSERT, BEFORE UPDATE, AFTER DELETE triggers and test them.  
4. Implement enable/disable trigger using a flag table.  

---

**Previous:** [Unit 0 — Preparation](Unit0-Preparation-SQLite-DDL-DML-Constraints.md)  
**Next:** [Unit 2 — Database Backup & CSV Handling](Unit2-Database-Backup-CSV-Handling.md)
