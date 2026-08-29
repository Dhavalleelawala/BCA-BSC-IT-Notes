# Practice Exam — Database Handling Using Python

**Course Code:** 006301301  
**Course Name:** Database Handling Using Python  
**Semester:** 3rd Sem | Major Course  
**Practice Paper for:** MSE / SEE (Theory + Practical orientation)  

**Time:** 3 Hours (Theory pattern)  
**Max Marks:** 50 (SEE Theory converted pattern — practice as 50)  

---

## Instructions

1. Attempt all questions as instructed.  
2. Draw neat diagrams / write clean SQL & Python code.  
3. Assume SQLite unless stated otherwise.  
4. Numbers in brackets indicate marks.  

---

# SECTION A — Remember & Understand (15%)

### Q.1 Answer any FIVE of the following: (2 marks each) = 10

1. List any four advantages of SQLite.  
2. Name the five SQLite storage classes.  
3. What is type affinity in SQLite?  
4. Define transaction. Write commands for COMMIT and ROLLBACK.  
5. What is a VIEW? Write syntax to create and drop a view.  
6. Difference between `fetchone()` and `fetchall()`.  
7. What is a module in Python? Give two import examples.  
8. Define mean, median, and mode.  

### Q.2 Answer any THREE: (3 marks each) = 9

1. Explain PRIMARY KEY, FOREIGN KEY, and CHECK constraints with examples.  
2. Differentiate WHERE and HAVING with one SQL example each.  
3. Explain BEFORE and AFTER triggers. What are NEW and OLD?  
4. What is PYTHONPATH? Explain namespace and scope (LEGB) briefly.  
5. Difference between `csv.reader` and `csv.DictReader`.  

---

# SECTION B — Apply (20%)

### Q.3 Write SQL for the following (any FOUR): (3 marks each) = 12

Use table:

`students(student_id, name, age, course, city, marks)`

1. Display distinct courses.  
2. Students whose name starts with 'A' and marks between 60 and 90.  
3. Average marks per course for courses having average > 70.  
4. Assign grade using CASE (A ≥ 75, B ≥ 60, else C).  
5. Students with NULL age.  
6. Top 3 students by marks.  

### Q.4 Write Python programs (any TWO): (5 marks each) = 10

1. Connect to SQLite, create `books(book_id, title, price)`, insert 3 rows, display all using `fetchall()`.  
2. Write CSV with `DictWriter`, then read with `DictReader` and print titles with price > 300.  
3. Create a DataFrame and print `head()`, `tail()`, `describe()`, and mean/std of a numeric column.  

---

# SECTION C — Analyse & Evaluate (20% + 10%)

### Q.5 Answer any TWO: (5 marks each) = 10

1. Compare INNER JOIN, LEFT JOIN, and CROSS JOIN with examples.  
2. Explain `.dump` vs `.schema`. Write steps to import a CSV into a table and export filtered rows to another CSV.  
3. Analyse when to use Scatter plot vs Histogram vs Bar chart. Give one real dataset example for each.  

### Q.6 Answer any ONE: (6 marks) = 6

1. Design tables `departments` and `employees` with FK. Write:
   - INSERT sample data  
   - LEFT JOIN query  
   - AFTER INSERT trigger that logs new employees into `emp_log`  
2. Write a complete Python program that:
   - Reads `sales.csv` into DataFrame  
   - Computes mean, median, variance, std deviation of `amount`  
   - Plots a bar chart of total amount by region with title and axis labels  

---

# SECTION D — Create (10%)

### Q.7 Compulsory: (8 marks) = 8

Create a mini system design + code outline for a **Student Marks Manager**:

1. SQLite table design with constraints  
2. Python CRUD functions (insert/update/delete/select)  
3. Export selected course students to CSV  
4. Plot histogram of marks  

*(Write schemas + important code snippets; full lengthy UI not required.)*

---

# PRACTICAL / LAB SPOT EXAM (Sample — 25 marks)

**Time:** 2 Hours  

| Q | Task | Marks |
|---|---|---|
| P1 | Create DB + table + insert 5 rows; run 4 filter queries (WHERE, LIKE, GROUP BY+HAVING, ORDER BY+LIMIT) | 8 |
| P2 | Create AFTER INSERT trigger and demonstrate logging | 5 |
| P3 | Python: CRUD + show fetchone and fetchall | 6 |
| P4 | Read CSV into DataFrame; show head/describe; draw any one chart | 6 |

### Sample practical problem statement

1. Create `library.db` with `books(book_id INTEGER PRIMARY KEY, title TEXT NOT NULL, author TEXT, price REAL CHECK(price>0), category TEXT)`.  
2. Insert at least 5 books.  
3. Export all books to `books.csv`.  
4. In Python, read `books.csv`, print books with price > 200, compute average price, and draw a bar chart of average price by category.  

---

# VIVA VOCE — Sample Questions

1. Is SQLite serverless? Explain.  
2. Can SQLite column of TEXT store an integer value? Why?  
3. What happens if UPDATE is written without WHERE?  
4. How do you enable foreign keys in SQLite?  
5. Difference between DELETE and DROP.  
6. How to dump only structure of a database?  
7. Why is `commit()` required after INSERT in Python?  
8. What does `RAISE(ABORT, ...)` do in a trigger?  
9. `loc` vs `iloc`?  
10. Which matplotlib function draws a histogram?  

---

# ANSWER KEY — Brief Pointers (for self-check)

### Selected short answers

- **Storage classes:** NULL, INTEGER, REAL, TEXT, BLOB  
- **fetchone:** next row tuple or None | **fetchall:** list of all remaining rows  
- **WHERE:** filters rows | **HAVING:** filters groups  
- **`.dump`:** structure + data | **`.schema`:** structure only  
- **Scatter:** relationship of two numeric vars | **Hist:** distribution | **Bar:** category comparison  

### Sample SQL (Q.3 style)

```sql
SELECT DISTINCT course FROM students;

SELECT * FROM students
WHERE name LIKE 'A%' AND marks BETWEEN 60 AND 90;

SELECT course, AVG(marks) AS avg_marks
FROM students
GROUP BY course
HAVING AVG(marks) > 70;

SELECT name, marks,
CASE WHEN marks >= 75 THEN 'A'
     WHEN marks >= 60 THEN 'B'
     ELSE 'C' END AS grade
FROM students;

SELECT * FROM students WHERE age IS NULL;
SELECT * FROM students ORDER BY marks DESC LIMIT 3;
```

### Sample Python connect + fetch

```python
import sqlite3
conn = sqlite3.connect("test.db")
cur = conn.cursor()
cur.execute("SELECT * FROM books")
print(cur.fetchone())
print(cur.fetchall())
conn.close()
```

---

### Marks mapping to Bloom’s (guideline)

| Level | Weight | Covered mainly in |
|---|---|---|
| Remember | 15% | Section A Q.1 |
| Understand | 25% | Section A Q.2 + parts of B |
| Apply | 20% | Section B |
| Analyse | 20% | Section C Q.5 |
| Evaluate | 10% | Section C Q.5/Q.6 |
| Create | 10% | Section D Q.7 |

---

**Study from:** [Unit Index](00-INDEX-README.md) · [Lab Manual](Lab-Practicals-Manual.md)
