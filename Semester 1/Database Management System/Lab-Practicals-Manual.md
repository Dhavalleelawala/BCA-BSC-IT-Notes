# Lab Practicals Manual — Database Management System

**Course Code:** 006301109  
**Practical Hours:** 4 hrs/week × 15 = **60 hrs**  

---

## Practical Index

| No. | Practical | Unit | Hours |
|---|---|---|---|
| 1 | Create worksheet and save data as CSV | 1 | 6 |
| 2 | Insert picture, shapes, textbox, header & footer | 1 | 6 |
| 3 | Worksheet with SUM, AVERAGE, COUNT, MAX, MIN, SUMIF, PMT, STDEV | 2 | 6 |
| 4 | Date/day functions + sort & filter | 2 | 6 |
| 5 | Create a table (spreadsheet table / structured data) | 3 | 6 |
| 6 | Create a database table (SQL) | 3 | 6 |
| 7 | DDL: CREATE, DROP, TRUNCATE, RENAME, ALTER | 4 | 6 |
| 8 | Aggregate & scalar functions | 4 | 6 |
| 9 | Creating a sequence | 5 | 6 |
| 10 | WHERE operators, wildcards, ORDER BY, GROUP BY, DISTINCT | 5 | 6 |
| | **Total** | | **60** |

> Tools: Excel / LibreOffice Calc / OpenOffice Calc + MySQL / SQLite / Oracle XE (as available in lab).

---

# Practical 1: New Worksheet + Save as CSV

## Objective
Create a worksheet, enter data, save workbook and export CSV.

## Steps
1. Open spreadsheet app → blank workbook  
2. Rename sheet to `Students`  
3. Enter headers: `RollNo | Name | Course | Marks`  
4. Enter at least 8 rows of data  
5. Format header (bold, fill colour)  
6. File → Save As → `practical1.xlsx` (or `.ods`)  
7. File → Save As → type **CSV** → `students.csv`  
8. Open CSV in Notepad to verify comma-separated values  

## Viva
- Workbook vs worksheet?  
- What is lost when saving as CSV?  

---

# Practical 2: Picture, Shapes, Text Box, Header & Footer

## Objective
Insert visual objects and page header/footer.

## Steps
1. Use/create `College_Report` sheet with title  
2. Insert → Pictures → place college logo  
3. Insert → Shapes → add rectangle/arrow; add text  
4. Insert → Text Box → type “Department of Computer Science”  
5. Insert → Header & Footer → add:
   - Header: College name  
   - Footer: Page number + date  
6. Print Preview and show faculty  

## Viva
- Purpose of header & footer?  
- Difference between text box and cell text?  

---

# Practical 3: Statistical Formulas + PMT + STDEV

## Objective
Use SUM, AVERAGE, COUNT, MAX, MIN, SUMIF, PMT, STDEV.

## Sample data

| A (Course) | B (Marks) |
|---|---|
| BCA | 78 |
| BCA | 66 |
| BSc | 88 |
| BCA | 55 |
| BSc | 91 |

## Formulas

```
=SUM(B2:B6)
=AVERAGE(B2:B6)
=COUNT(B2:B6)
=MAX(B2:B6)
=MIN(B2:B6)
=SUMIF(A2:A6,"BCA",B2:B6)
=STDEV(B2:B6)
=PMT(12%/12, 5*12, -100000)
```

## Viva
- What does SUMIF do?  
- Meaning of arguments in PMT?  

---

# Practical 4: Date Functions + Sort + Filter

## Objective
Use date functions; sort and filter data.

## Tasks
1. Create columns: `Name | JoinDate | Day | Month | Weekday | Today`  
2. Enter join dates  
3. Formulas:
   - `=DAY(B2)`
   - `=MONTH(B2)`
   - `=WEEKDAY(B2)`
   - `=NOW()` or `=TODAY()` in a cell  
   - Optional: `=HOUR(NOW())`, `=MINUTE(NOW())`, `=DAYS360(B2,TODAY())`  
4. Data → Sort by JoinDate  
5. Data → Filter → show only one course / date range  
6. Demonstrate Remove Duplicates on a Name/Email column  

## Viva
- Difference between NOW and TODAY (if asked)?  
- What is AutoFilter?  

---

# Practical 5: Create a Table (Spreadsheet)

## Objective
Create a structured table with proper columns for database-like data.

## Tasks
1. Create sheet `Employee`  
2. Columns: `Emp_ID, Emp_Name, Emp_City, Emp_Email, Salary`  
3. Enter 10 rows  
4. Format as Table (Excel) OR define clear header + borders (Calc)  
5. Apply Freeze Top Row  
6. Sort by Salary DESC; Filter by City  

## Deliverable
Screenshot + file `practical5_employee.xlsx`

---

# Practical 6: Create a Database Table (SQL)

## Objective
Create SQL table in DBMS.

```sql
CREATE DATABASE college_lab;
USE college_lab;   -- MySQL

CREATE TABLE employee (
  emp_id INT PRIMARY KEY,
  emp_name VARCHAR(50) NOT NULL,
  emp_city VARCHAR(30),
  emp_email VARCHAR(100) UNIQUE,
  salary INT CHECK (salary > 0)
);

INSERT INTO employee VALUES
(1, 'Asha', 'Surat', 'asha@mail.com', 40000),
(2, 'Ravi', 'Ahmedabad', 'ravi@mail.com', 35000),
(3, 'Neha', 'Vadodara', 'neha@mail.com', 42000);

SELECT * FROM employee;
```

## Viva
- What is PRIMARY KEY?  
- Why UNIQUE on email?  

---

# Practical 7: DDL Statements

## Objective
Practice CREATE, ALTER, DROP, TRUNCATE, RENAME.

```sql
CREATE TABLE demo (id INT, name VARCHAR(20));

ALTER TABLE demo ADD marks INT;
ALTER TABLE demo ADD city VARCHAR(30);

RENAME TABLE demo TO demo_students;   -- MySQL
-- ALTER TABLE demo RENAME TO demo_students;

TRUNCATE TABLE demo_students;
INSERT INTO demo_students VALUES (1, 'Asha', 80, 'Surat');

DROP TABLE demo_students;
```

## Viva
- TRUNCATE vs DELETE vs DROP?  
- What does ALTER do?  

---

# Practical 8: Aggregate & Scalar Functions

## Objective
Use AVG, MAX, MIN, SUM, COUNT, FIRST (if available), UCASE, LCASE, ROUND, MID.

```sql
SELECT AVG(salary), MAX(salary), MIN(salary), SUM(salary), COUNT(*) FROM employee;

SELECT UCASE(emp_name), LCASE(emp_city) FROM employee;
SELECT ROUND(salary/1000.0, 2) FROM employee;
SELECT MID(emp_name, 1, 3) FROM employee;      -- or SUBSTRING(emp_name,1,3)

-- If FIRST() supported:
-- SELECT FIRST(emp_name) FROM employee;
-- Else alternative demo:
SELECT emp_name FROM employee ORDER BY emp_id LIMIT 1;
```

## Viva
- Aggregate vs scalar function?  
- What does ROUND(x,2) mean?  

---

# Practical 9: Creating a Sequence

## Objective
Create and use a sequence (Oracle) or AUTO_INCREMENT equivalent.

### Oracle-style

```sql
CREATE SEQUENCE emp_seq START WITH 100 INCREMENT BY 1;

CREATE TABLE staff (
  emp_id INT PRIMARY KEY,
  emp_name VARCHAR2(50)
);

INSERT INTO staff VALUES (emp_seq.NEXTVAL, 'Asha');
INSERT INTO staff VALUES (emp_seq.NEXTVAL, 'Ravi');
SELECT * FROM staff;
```

### MySQL equivalent for labs without SEQUENCE

```sql
CREATE TABLE staff (
  emp_id INT PRIMARY KEY AUTO_INCREMENT,
  emp_name VARCHAR(50)
);
INSERT INTO staff (emp_name) VALUES ('Asha'), ('Ravi');
```

## Viva
- What is a sequence?  
- START WITH and INCREMENT BY meaning?  

---

# Practical 10: WHERE, Wildcards, ORDER BY, GROUP BY, DISTINCT

## Objective
Write filter/query programs on a single table.

```sql
SELECT * FROM students WHERE marks >= 70;
SELECT * FROM students WHERE marks BETWEEN 60 AND 90;
SELECT * FROM students WHERE city IN ('Surat','Ahmedabad');
SELECT * FROM students WHERE course NOT IN ('BBA');
SELECT * FROM students WHERE name LIKE 'A%';
SELECT * FROM students WHERE name LIKE '_avi';
SELECT * FROM students WHERE marks != 55;
SELECT DISTINCT course FROM students;
SELECT * FROM students ORDER BY marks DESC;
SELECT course, COUNT(*), AVG(marks)
FROM students
GROUP BY course;
```

## Viva
- `%` vs `_` in LIKE?  
- GROUP BY purpose?  

---

# Lab Submission Checklist

For each practical:
1. Aim  
2. Tool/DB used  
3. Steps / SQL / formulas  
4. Input data  
5. Output screenshots  
6. Conclusion  

---

**Related:** [Index](00-INDEX-README.md) · [Practice Exam](Practice-Exam-Full-Paper.md)
