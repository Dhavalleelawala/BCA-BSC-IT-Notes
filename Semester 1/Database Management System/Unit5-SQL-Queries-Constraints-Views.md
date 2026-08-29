# Unit 5: Queries (Single Table), Constraints, Functions & Views

**Course:** Database Management System (006301109) — Semester 1  
**Hours:** 8 | **Weightage:** 26%  
**Level:** Intermediate  

---

## Table of Contents

1. [SELECT with WHERE and Operators](#1-select-with-where-and-operators)
2. [ORDER BY, GROUP BY, DISTINCT](#2-order-by-group-by-distinct)
3. [EXISTS / NOT EXISTS and Alias](#3-exists--not-exists-and-alias)
4. [Constraints](#4-constraints)
5. [SQL Functions — Aggregate & Scalar](#5-sql-functions--aggregate--scalar)
6. [Sequences](#6-sequences)
7. [Views](#7-views)
8. [Summary & Exercises](#8-summary--exercises)

---

## Learning Outcomes

- Write single-table queries with WHERE, LIKE, IN, BETWEEN, wildcards  
- Use ORDER BY, GROUP BY, DISTINCT, AND/OR  
- Apply table/attribute constraints including ON DELETE CASCADE  
- Use aggregate/scalar functions, sequences, and views  

---

# Sample Table for Examples

```sql
CREATE TABLE students (
  student_id INT PRIMARY KEY,
  name VARCHAR(50) NOT NULL,
  course VARCHAR(20),
  city VARCHAR(30),
  marks INT,
  email VARCHAR(100)
);

INSERT INTO students VALUES
(1, 'Asha', 'BCA', 'Surat', 78, 'asha@mail.com'),
(2, 'Ravi', 'BCA', 'Ahmedabad', 66, 'ravi@mail.com'),
(3, 'Neha', 'BSc', 'Surat', 88, 'neha@mail.com'),
(4, 'Amit', 'BCA', 'Vadodara', 55, 'amit@mail.com'),
(5, 'Pooja', 'BSc', 'Ahmedabad', 91, 'pooja@mail.com');
```

---

# 1. SELECT with WHERE and Operators

## 1.1 Comparison operators

| Operator | Meaning |
|---|---|
| `=` | Equal |
| `!=` or `<>` | Not equal |
| `>` `<` `>=` `<=` | Comparisons |

```sql
SELECT * FROM students WHERE marks >= 70;
SELECT name FROM students WHERE course = 'BCA';
SELECT * FROM students WHERE city != 'Surat';
```

## 1.2 AND, OR, NOT

```sql
SELECT * FROM students WHERE course = 'BCA' AND marks >= 70;
SELECT * FROM students WHERE city = 'Surat' OR city = 'Rajkot';
SELECT * FROM students WHERE NOT course = 'BSc';
```

## 1.3 BETWEEN, IN, NOT IN

```sql
SELECT * FROM students WHERE marks BETWEEN 60 AND 90;
SELECT * FROM students WHERE city IN ('Surat', 'Ahmedabad');
SELECT * FROM students WHERE course NOT IN ('BBA');
```

## 1.4 LIKE and wildcard operators

| Wildcard | Meaning |
|---|---|
| `%` | Any sequence of characters |
| `_` | Exactly one character |

```sql
SELECT * FROM students WHERE name LIKE 'A%';     -- starts with A
SELECT * FROM students WHERE name LIKE '%a';     -- ends with a
SELECT * FROM students WHERE name LIKE '_avi';   -- Ravi
SELECT * FROM students WHERE email LIKE '%@mail.com';
```

## 1.5 Alias

```sql
SELECT name AS student_name, marks AS score FROM students;
SELECT s.name, s.marks FROM students AS s WHERE s.marks > 70;
```

---

# 2. ORDER BY, GROUP BY, DISTINCT

## ORDER BY

```sql
SELECT * FROM students ORDER BY marks ASC;
SELECT * FROM students ORDER BY marks DESC;
SELECT * FROM students ORDER BY course, marks DESC;
```

## DISTINCT

```sql
SELECT DISTINCT course FROM students;
SELECT DISTINCT city, course FROM students;
```

## GROUP BY

```sql
SELECT course, COUNT(*) AS total, AVG(marks) AS avg_marks
FROM students
GROUP BY course;
```

> Syllabus is **single table only** — keep queries on one table.

---

# 3. EXISTS / NOT EXISTS and Alias

`EXISTS` checks whether a subquery returns at least one row.

Even for single-table practice, pattern is:

```sql
SELECT name FROM students s
WHERE EXISTS (
  SELECT 1 FROM students t
  WHERE t.course = s.course AND t.marks > 90
);
```

```sql
SELECT name FROM students s
WHERE NOT EXISTS (
  SELECT 1 FROM students t
  WHERE t.student_id = s.student_id AND t.marks < 40
);
```

> In many Sem-1 labs, EXISTS is demonstrated with correlated subquery on same/related table. Focus on idea: returns TRUE if subquery has rows.

### USE keyword (MySQL)

```sql
USE college_db;   -- select database to work with
```

---

# 4. Constraints

Constraints enforce rules on data.

## Attribute-level vs Table-level

```sql
-- Attribute level
name VARCHAR(50) NOT NULL

-- Table level
CONSTRAINT pk_student PRIMARY KEY (student_id)
```

## Common constraints

| Constraint | Meaning |
|---|---|
| NOT NULL | Value required |
| UNIQUE | No duplicates |
| PRIMARY KEY | Unique + NOT NULL identifier |
| FOREIGN KEY | References another table’s PK |
| CHECK | Value must satisfy condition |
| DEFAULT | Auto value if none supplied |

```sql
CREATE TABLE courses (
  course_id INT PRIMARY KEY,
  course_name VARCHAR(50) UNIQUE NOT NULL
);

CREATE TABLE enroll (
  student_id INT,
  course_id INT,
  marks INT DEFAULT 0 CHECK (marks >= 0 AND marks <= 100),
  PRIMARY KEY (student_id, course_id),
  FOREIGN KEY (student_id) REFERENCES students(student_id) ON DELETE CASCADE,
  FOREIGN KEY (course_id) REFERENCES courses(course_id)
);
```

### ON DELETE CASCADE

If parent row is deleted, matching child rows are **automatically deleted**.

```sql
FOREIGN KEY (student_id) REFERENCES students(student_id) ON DELETE CASCADE
```

---

# 5. SQL Functions — Aggregate & Scalar

## 5.1 Aggregate functions

| Function | Purpose |
|---|---|
| AVG() | Average |
| MAX() | Maximum |
| MIN() | Minimum |
| SUM() | Total |
| COUNT() | Number of rows/values |
| FIRST() | First value (supported in some DBMS / MS Access; not standard in all) |

```sql
SELECT AVG(marks), MAX(marks), MIN(marks), SUM(marks), COUNT(*) FROM students;
SELECT course, AVG(marks) FROM students GROUP BY course;
```

> If `FIRST()` is unavailable (MySQL), explain as Access/compatible function, or use `ORDER BY ... LIMIT 1` equivalent for labs.

## 5.2 Scalar functions

| Function | Purpose | Example |
|---|---|---|
| UCASE() / UPPER() | Uppercase | `SELECT UCASE(name) FROM students;` |
| LCASE() / LOWER() | Lowercase | `SELECT LCASE(name) FROM students;` |
| ROUND() | Round number | `SELECT ROUND(78.56, 1);` → 78.6 |
| MID() / SUBSTRING() | Extract substring | `SELECT MID(name,1,3) FROM students;` |

```sql
SELECT UPPER(name), ROUND(marks/10.0, 2), SUBSTRING(email, 1, 4) FROM students;
```

---

# 6. Sequences

A **sequence** generates numeric values automatically (classic in Oracle).

```sql
-- Oracle-style
CREATE SEQUENCE student_seq
  START WITH 1
  INCREMENT BY 1
  NOCACHE;

INSERT INTO students (student_id, name, course, city, marks, email)
VALUES (student_seq.NEXTVAL, 'Kiran', 'BBA', 'Surat', 72, 'kiran@mail.com');
```

### MySQL alternative often used in labs

```sql
student_id INT PRIMARY KEY AUTO_INCREMENT
```

### SQL Server

```sql
CREATE SEQUENCE student_seq START WITH 1 INCREMENT BY 1;
```

---

# 7. Views

A **view** is a virtual table based on a SELECT query.

## Create simple view

```sql
CREATE VIEW bca_students AS
SELECT student_id, name, marks, city
FROM students
WHERE course = 'BCA';

SELECT * FROM bca_students;
```

## Updating a view

```sql
UPDATE bca_students SET marks = 80 WHERE student_id = 1;
-- Works only if view is updatable (simple views; rules depend on DBMS)
```

## Drop view

```sql
DROP VIEW bca_students;
```

## View vs Table

| Point | Table | View |
|---|---|---|
| Storage | Physically stores data | Stores query definition (usually) |
| Data | Real data | Shows data from base tables |
| Purpose | Core storage | Security, simplicity, reuse of queries |
| Indexes | Can have | Generally limited / depends |

---

# 8. Summary & Exercises

### Query patterns

```sql
SELECT cols FROM table
WHERE condition
GROUP BY col
ORDER BY col DESC;
```

### Constraint keywords

`NOT NULL | UNIQUE | PRIMARY KEY | FOREIGN KEY | CHECK | DEFAULT | ON DELETE CASCADE`

### Exercises

1. List BCA students with marks between 60 and 90, ordered by marks DESC.  
2. Show distinct cities.  
3. Average marks per course using GROUP BY.  
4. Names starting with ‘A’ using LIKE.  
5. Create table with PK, FK, CHECK, DEFAULT, ON DELETE CASCADE.  
6. Use AVG, MAX, MIN, SUM, COUNT.  
7. Demonstrate UPPER/LOWER/ROUND/SUBSTRING.  
8. Create sequence (or AUTO_INCREMENT) and insert rows.  
9. Create view for high scorers (marks ≥ 75); drop it.  

### Exam questions

1. Explain WHERE operators with examples.  
2. LIKE wildcards `%` and `_`.  
3. GROUP BY vs ORDER BY.  
4. Attribute-level vs table-level constraints.  
5. What is ON DELETE CASCADE?  
6. Aggregate vs scalar functions.  
7. What is a sequence?  
8. Difference between view and table.  

---

**Previous:** [Unit 4 — Normalization & SQL](Unit4-Normalization-and-SQL.md)  
**Next:** [Lab Practicals Manual](Lab-Practicals-Manual.md)
