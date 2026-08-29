# Unit 4: Normalization and Concepts of SQL

**Course:** Database Management System (006301109) — Semester 1  
**Hours:** 6 | **Weightage:** 20%  
**Level:** Intermediate  

---

## Table of Contents

1. [Why Normalization? Anomalies](#1-why-normalization-anomalies)
2. [Dependency Concepts & Armstrong Axioms](#2-dependency-concepts--armstrong-axioms)
3. [Normal Forms — 1NF, 2NF, 3NF, BCNF](#3-normal-forms--1nf-2nf-3nf-bcnf)
4. [Introduction to SQL](#4-introduction-to-sql)
5. [SQL Data Types](#5-sql-data-types)
6. [DDL Statements](#6-ddl-statements)
7. [DML and DQL Statements](#7-dml-and-dql-statements)
8. [Summary & Exercises](#8-summary--exercises)

---

## Learning Outcomes

- Explain insertion, update, deletion anomalies  
- Apply 1NF, 2NF, 3NF, BCNF  
- Use SQL datatypes and write DDL/DML/DQL statements  

---

# 1. Why Normalization? Anomalies

**Normalization** organizes tables to reduce redundancy and avoid anomalies.

## Anomalies

| Anomaly | Problem |
|---|---|
| **Insertion anomaly** | Cannot insert a fact without another unrelated fact |
| **Update anomaly** | Same data repeated; update in one place, miss others → inconsistency |
| **Deletion anomaly** | Deleting a row loses unrelated needed information |

### Example (unnormalized / poor design)

| RollNo | Name | Course | Instructor | InstructorPhone |
|---|---|---|---|---|
| 1 | Asha | DBMS | Shah | 99999 |
| 2 | Ravi | DBMS | Shah | 99999 |
| 3 | Neha | Java | Patel | 88888 |

- Update anomaly: Shah’s phone changes → update many rows  
- Insertion anomaly: New course with no student yet — hard to store instructor cleanly  
- Deletion anomaly: Delete Neha → may lose Java instructor info if only row  

---

# 2. Dependency Concepts & Armstrong Axioms

## 2.1 Functional Dependency (FD)

`X → Y` means attribute set Y is functionally determined by X  
(for each X value, exactly one Y value).

Example: `RollNo → Name`

## 2.2 Full / Partial / Transitive dependency

| Type | Meaning |
|---|---|
| **Full functional dependency** | Y depends on whole key, not part of it |
| **Partial dependency** | Non-key attribute depends on part of a composite key |
| **Transitive dependency** | If A→B and B→C then A→C (C depends on A via B); problematic when B,C non-key |

## 2.3 Armstrong’s Axioms (inference rules for FDs)

**Axioms:**

1. **Reflexivity:** If Y ⊆ X then X → Y  
2. **Augmentation:** If X → Y then XZ → YZ  
3. **Transitivity:** If X → Y and Y → Z then X → Z  

**Additional derived rules (often asked):**

- Union, Decomposition, Pseudotransitivity  

---

# 3. Normal Forms — 1NF, 2NF, 3NF, BCNF

## 3.1 1NF — First Normal Form

- Atomic (indivisible) values only  
- No repeating groups / multi-valued cells  

**Violate:** `Phone = 999,888` in one cell  
**Fix:** separate rows or separate phone table  

## 3.2 2NF — Second Normal Form

- Must be in 1NF  
- **No partial dependency** of non-prime attributes on part of candidate key  

Applies mainly when key is composite.

Example key `(StudentId, CourseId)`:

- `StudentId → StudentName` is partial → move StudentName to Student table  

## 3.3 3NF — Third Normal Form

- Must be in 2NF  
- **No transitive dependency** of non-prime attributes on candidate keys  

If `RollNo → DeptId` and `DeptId → DeptName`  
then `DeptName` should be in Department table, not Student.

## 3.4 BCNF — Boyce-Codd Normal Form

- Stricter than 3NF  
- For every non-trivial FD `X → Y`, **X must be a super key**  

Sometimes 3NF tables still have anomalies when there are overlapping candidate keys → decompose to BCNF.

### Ladder

```
Unnormalized → 1NF → 2NF → 3NF → BCNF
```

### Mini worked example

**Unnormalized:** Student with multiple subjects in one row → split rows (**1NF**).  
**2NF:** Separate student details from enrollments if composite key.  
**3NF:** Separate department name from student via DeptId.  

---

# 4. Introduction to SQL

**SQL (Structured Query Language)** — language to define and manipulate relational databases.

| Category | Purpose | Examples |
|---|---|---|
| **DDL** | Define structure | CREATE, ALTER, DROP, TRUNCATE, RENAME |
| **DML** | Change data | INSERT, UPDATE, DELETE |
| **DQL** | Query data | SELECT |
| **DCL** | Access control | GRANT, REVOKE (extra) |
| **TCL** | Transactions | COMMIT, ROLLBACK (extra) |

---

# 5. SQL Data Types

| Type | Use | Notes |
|---|---|---|
| INT | Integer | Common |
| FLOAT / DOUBLE | Approximate real numbers | |
| CHAR(n) | Fixed-length string | |
| VARCHAR(n) | Variable-length string | MySQL/SQL Server |
| VARCHAR2(n) | Variable string | Oracle |
| NUMBER(p,s) | Numeric | Oracle |
| TEXT | Long text | MySQL etc. |
| DATE | Date values | |

```sql
CREATE TABLE students (
  student_id INT,
  name VARCHAR(50),
  marks FLOAT,
  join_date DATE
);
```

---

# 6. DDL Statements

## CREATE

```sql
CREATE TABLE employees (
  emp_id INT PRIMARY KEY,
  emp_name VARCHAR(50) NOT NULL,
  salary NUMBER(10,2),      -- Oracle style
  dept_id INT
);
```

## ALTER

```sql
ALTER TABLE employees ADD email VARCHAR(100);
ALTER TABLE employees MODIFY emp_name VARCHAR(80);   -- MySQL
ALTER TABLE employees DROP COLUMN email;
```

## DROP

```sql
DROP TABLE employees;   -- removes table + data
```

## TRUNCATE

```sql
TRUNCATE TABLE employees;  -- deletes all rows; keeps structure
```

## RENAME

```sql
RENAME TABLE employees TO staff;          -- MySQL
ALTER TABLE employees RENAME TO staff;   -- some dialects
RENAME employees TO staff;               -- Oracle
```

| Command | Structure | Data |
|---|---|---|
| DROP | Removed | Lost |
| TRUNCATE | Kept | All rows removed |
| DELETE (DML) | Kept | Selected/all rows removed (logged differently) |

---

# 7. DML and DQL Statements

## INSERT

```sql
INSERT INTO employees (emp_id, emp_name, salary, dept_id)
VALUES (1, 'Asha', 40000, 10);

INSERT INTO employees VALUES (2, 'Ravi', 35000, 20);
```

## UPDATE

```sql
UPDATE employees
SET salary = 45000
WHERE emp_id = 1;
```

## DELETE

```sql
DELETE FROM employees WHERE emp_id = 2;
```

## SELECT (DQL)

```sql
SELECT * FROM employees;
SELECT emp_name, salary FROM employees;
SELECT emp_name FROM employees WHERE salary > 30000;
```

---

# 8. Summary & Exercises

### Normalization checklist

| Form | Rule |
|---|---|
| 1NF | Atomic values |
| 2NF | No partial dependency |
| 3NF | No transitive dependency |
| BCNF | Left side of FD is super key |

### SQL checklist

```sql
CREATE / ALTER / DROP / TRUNCATE / RENAME
INSERT / UPDATE / DELETE
SELECT
```

### Exercises

1. Find anomalies in a given redundant table and normalize to 3NF.  
2. Create `students` and `courses` tables with appropriate datatypes.  
3. Practice ALTER ADD/DROP column, TRUNCATE vs DROP.  
4. Insert 5 rows; update one; delete one; select filtered rows.  

### Exam questions

1. Explain insertion, update, deletion anomalies.  
2. Explain 1NF, 2NF, 3NF, BCNF with examples.  
3. What are Armstrong’s axioms?  
4. Difference between DDL and DML.  
5. Difference between DROP, TRUNCATE, DELETE.  
6. Write SQL datatypes used for name, marks, and date.  

---

**Previous:** [Unit 3 — Database Concepts](Unit3-Concepts-of-Database.md)  
**Next:** [Unit 5 — Queries, Constraints, Views](Unit5-SQL-Queries-Constraints-Views.md)
