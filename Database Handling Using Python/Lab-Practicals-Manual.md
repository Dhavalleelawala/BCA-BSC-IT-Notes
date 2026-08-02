# Lab Practicals Manual — Database Handling Using Python

**Course Code:** 006301301  
**Course Name:** Database Handling Using Python  
**Practical Hours:** 4 hrs/week × 15 = **60 hrs**  
**Assessment:** Laboratory Assessment + Context problems/programs  

---

## Practical Index

| No. | Practical | Unit | Duration (hrs) |
|---|---|---|---|
| 1 | Perform Data filter commands in SQLite 3 | 1 | 6 |
| 2 | Perform Trigger on database | 1 | 3 |
| 3 | Import file data into table | 2 | 3 |
| 4 | Output table data into file | 2 | 3 |
| 5 | WAP to connect Python with sqlite3 and perform CRUD | 3 | 6 |
| 6 | WAP to perform fetchone() and fetchall() | 3 | 3 |
| 7 | WAP to open CSV file for read, write, append | 4 | 5 |
| 8 | WAP — writerow(), writerows(), DictReader(), DictWriter() | 4 | 8 |
| 9 | Perform different methods to create DataFrame | 4 | 8 |
| 10 | WAP — head(), tail(), range of rows | 4 | 3 |
| 11 | Perform different Numpy methods | 4 | 6 |
| 12 | WAP — file data into different graphs | 5 | 6 |
| | **Total** | | **60** |

---

# Practical 1: Data Filter Commands in SQLite 3

## Objective
Practice filtering: DISTINCT, WHERE, BETWEEN, IN, LIKE, UNION, INTERSECT, EXCEPT, LIMIT, IS NULL, HAVING, GROUP BY, ORDER BY, CASE.

## Setup

```sql
sqlite3 lab1.db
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

CREATE TABLE alumni (student_id INTEGER, name TEXT, course TEXT);
INSERT INTO alumni VALUES (1, 'Asha', 'BCA'), (8, 'Dev', 'BCA'), (3, 'Neha', 'BSc');
```

## Tasks / Queries

```sql
SELECT DISTINCT course FROM students;
SELECT * FROM students WHERE marks > 70;
SELECT * FROM students WHERE marks BETWEEN 60 AND 85;
SELECT * FROM students WHERE city IN ('Surat', 'Rajkot');
SELECT * FROM students WHERE name LIKE 'A%';
SELECT * FROM students WHERE age IS NULL;
SELECT * FROM students ORDER BY marks DESC LIMIT 3;

SELECT course, COUNT(*), AVG(marks)
FROM students
GROUP BY course
HAVING AVG(marks) > 70;

SELECT name, marks,
CASE WHEN marks >= 75 THEN 'A' WHEN marks >= 60 THEN 'B' ELSE 'C' END AS grade
FROM students;

SELECT name FROM students UNION SELECT name FROM alumni;
SELECT name FROM students INTERSECT SELECT name FROM alumni;
SELECT name FROM students EXCEPT SELECT name FROM alumni;
```

## Viva
- WHERE vs HAVING?  
- LIKE `%` vs `_`?  
- Why `IS NULL` not `= NULL`?  

---

# Practical 2: Triggers on Database

## Objective
Create BEFORE/AFTER triggers on INSERT, UPDATE, DELETE; drop trigger; simulate enable/disable.

## Solution

```sql
sqlite3 lab2.db

CREATE TABLE products (
    product_id INTEGER PRIMARY KEY,
    name TEXT,
    price REAL
);

CREATE TABLE product_log (
    log_id INTEGER PRIMARY KEY AUTOINCREMENT,
    product_id INTEGER,
    action TEXT,
    old_price REAL,
    new_price REAL,
    log_time TEXT
);

CREATE TABLE trigger_control (
    name TEXT PRIMARY KEY,
    enabled INTEGER
);
INSERT INTO trigger_control VALUES ('product_log', 1);

-- AFTER INSERT
CREATE TRIGGER trg_ai_product
AFTER INSERT ON products
WHEN (SELECT enabled FROM trigger_control WHERE name='product_log') = 1
BEGIN
  INSERT INTO product_log(product_id, action, new_price, log_time)
  VALUES (NEW.product_id, 'INSERT', NEW.price, datetime('now'));
END;

-- BEFORE UPDATE validate
CREATE TRIGGER trg_bu_price
BEFORE UPDATE OF price ON products
BEGIN
  SELECT CASE WHEN NEW.price <= 0 THEN RAISE(ABORT, 'Price must be > 0') END;
END;

-- AFTER UPDATE log
CREATE TRIGGER trg_au_price
AFTER UPDATE OF price ON products
WHEN (SELECT enabled FROM trigger_control WHERE name='product_log') = 1
BEGIN
  INSERT INTO product_log(product_id, action, old_price, new_price, log_time)
  VALUES (OLD.product_id, 'UPDATE', OLD.price, NEW.price, datetime('now'));
END;

-- AFTER DELETE
CREATE TRIGGER trg_ad_product
AFTER DELETE ON products
BEGIN
  INSERT INTO product_log(product_id, action, old_price, log_time)
  VALUES (OLD.product_id, 'DELETE', OLD.price, datetime('now'));
END;
```

### Test

```sql
INSERT INTO products VALUES (1, 'Pen', 10);
UPDATE products SET price = 15 WHERE product_id = 1;
UPDATE products SET price = -5 WHERE product_id = 1;  -- should fail
SELECT * FROM product_log;

-- Disable logging
UPDATE trigger_control SET enabled = 0 WHERE name='product_log';
INSERT INTO products VALUES (2, 'Book', 50);  -- no log row for INSERT

-- Drop trigger
DROP TRIGGER IF EXISTS trg_ad_product;
```

## Viva
- NEW vs OLD?  
- How to disable trigger in SQLite?  

---

# Practical 3: Import File Data into Table

## Objective
Import CSV into SQLite table.

## Steps

1. Create `items.csv`:

```csv
item_id,name,price,category
1,Pen,10,Stationery
2,Notebook,50,Stationery
3,Mouse,400,Electronics
4,Keyboard,800,Electronics
```

2. Import:

```sql
sqlite3 lab3.db

CREATE TABLE items (
    item_id INTEGER PRIMARY KEY,
    name TEXT,
    price REAL,
    category TEXT
);

.mode csv
.import --skip 1 items.csv items
SELECT * FROM items;
```

## Viva
- Why `--skip 1`?  
- What if table does not exist before import?  

---

# Practical 4: Output Table Data into File

## Objective
Export table to CSV and text; dump table/database.

## Solution

```sql
sqlite3 lab3.db

.headers on
.mode csv
.output items_export.csv
SELECT * FROM items;
.output stdout

.mode column
.output items.txt
SELECT * FROM items WHERE category = 'Electronics';
.output stdout
```

```powershell
sqlite3 lab3.db ".dump items" > items_dump.sql
sqlite3 lab3.db .schema > schema.sql
sqlite3 lab3.db .dump > full_backup.sql
```

## Viva
- `.dump` vs `.schema`?  
- How to restore from dump?  

---

# Practical 5: Python + sqlite3 CRUD

## Objective
Connect Python to SQLite and perform Create, Read, Update, Delete.

## Program

```python
import sqlite3

conn = sqlite3.connect("lab5.db")
cur = conn.cursor()

cur.execute("""
CREATE TABLE IF NOT EXISTS students (
    student_id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    course TEXT,
    marks REAL
)
""")

# CREATE (Insert)
cur.execute("INSERT INTO students (name, course, marks) VALUES (?, ?, ?)",
            ("Asha", "BCA", 78.5))
cur.executemany(
    "INSERT INTO students (name, course, marks) VALUES (?, ?, ?)",
    [("Ravi", "BCA", 66), ("Neha", "BSc", 88), ("Amit", "BCA", 55.5)]
)
conn.commit()

# READ
cur.execute("SELECT * FROM students")
print("All records:", cur.fetchall())

# UPDATE
cur.execute("UPDATE students SET marks = ? WHERE name = ?", (85.0, "Asha"))
conn.commit()
print("Updated rows:", cur.rowcount)

# DELETE
cur.execute("DELETE FROM students WHERE name = ?", ("Amit",))
conn.commit()
print("Deleted rows:", cur.rowcount)

cur.execute("SELECT * FROM students")
print("Final:", cur.fetchall())
conn.close()
```

## Viva
- Why `commit()`?  
- Why use `?` placeholders?  

---

# Practical 6: fetchone() and fetchall()

## Objective
Demonstrate single-row and multi-row fetch.

## Program

```python
import sqlite3

conn = sqlite3.connect("lab5.db")
cur = conn.cursor()

print("=== fetchone ===")
cur.execute("SELECT student_id, name, marks FROM students ORDER BY student_id")
row = cur.fetchone()
print("First row:", row)
row2 = cur.fetchone()
print("Second row:", row2)

print("\n=== fetchall ===")
cur.execute("SELECT student_id, name, marks FROM students ORDER BY student_id")
rows = cur.fetchall()
print("Total:", len(rows))
for r in rows:
    print(r)

print("\n=== fetchone loop ===")
cur.execute("SELECT name FROM students")
while True:
    r = cur.fetchone()
    if r is None:
        break
    print(r[0])

conn.close()
```

## Viva
- Return type of fetchone vs fetchall?  
- What does fetchone return when no row left?  

---

# Practical 7: CSV Read, Write, Append

## Objective
Open CSV in read, write, and append modes.

## Program

```python
import csv

# WRITE
with open("employees.csv", "w", newline="") as f:
    w = csv.writer(f)
    w.writerow(["emp_id", "name", "dept", "salary"])
    w.writerow([1, "Asha", "IT", 40000])
    w.writerow([2, "Ravi", "HR", 35000])

# READ
print("Reading:")
with open("employees.csv", "r", newline="") as f:
    for row in csv.reader(f):
        print(row)

# APPEND
with open("employees.csv", "a", newline="") as f:
    w = csv.writer(f)
    w.writerow([3, "Neha", "IT", 42000])

print("\nAfter append:")
with open("employees.csv", "r", newline="") as f:
    for row in csv.reader(f):
        print(row)
```

## Viva
- Meaning of `newline=""`?  
- Difference between `'w'` and `'a'`?  

---

# Practical 8: writerow, writerows, DictReader, DictWriter

## Objective
Use list-based and dict-based CSV APIs.

## Program

```python
import csv

# writerow + writerows
with open("books.csv", "w", newline="") as f:
    w = csv.writer(f)
    w.writerow(["book_id", "title", "price"])
    w.writerows([
        [1, "Python Basics", 299],
        [2, "SQLite Guide", 399],
        [3, "Data Science", 499],
    ])

# DictWriter
fields = ["book_id", "title", "price"]
with open("books_dict.csv", "w", newline="") as f:
    dw = csv.DictWriter(f, fieldnames=fields)
    dw.writeheader()
    dw.writerow({"book_id": 1, "title": "Python Basics", "price": 299})
    dw.writerows([
        {"book_id": 2, "title": "SQLite Guide", "price": 399},
        {"book_id": 3, "title": "Data Science", "price": 499},
    ])

# DictReader
print("Books price > 300:")
with open("books_dict.csv", "r", newline="") as f:
    for row in csv.DictReader(f):
        if int(row["price"]) > 300:
            print(row["title"], row["price"])
```

## Viva
- writerow vs writerows?  
- Advantage of DictReader?  

---

# Practical 9: Different Methods to Create DataFrame

## Objective
Create DataFrames from dict, list, CSV, Excel.

## Program

```python
import pandas as pd

# 1) From dictionary
df1 = pd.DataFrame({
    "name": ["Asha", "Ravi", "Neha"],
    "marks": [78, 66, 88]
})
print("From dict:\n", df1)

# 2) From list of lists
df2 = pd.DataFrame(
    [["Asha", "BCA", 78], ["Ravi", "BCA", 66]],
    columns=["name", "course", "marks"]
)
print("\nFrom list:\n", df2)

# 3) From CSV
df1.to_csv("temp_students.csv", index=False)
df3 = pd.read_csv("temp_students.csv")
print("\nFrom CSV:\n", df3)

# 4) From / to Excel
df1.to_excel("temp_students.xlsx", index=False)
df4 = pd.read_excel("temp_students.xlsx")
print("\nFrom Excel:\n", df4)

# 5) From numpy array
import numpy as np
arr = np.array([[1, 20], [2, 21], [3, 19]])
df5 = pd.DataFrame(arr, columns=["id", "age"])
print("\nFrom numpy:\n", df5)
```

## Viva
- What is a DataFrame?  
- Packages needed for Excel read/write?  

---

# Practical 10: head(), tail(), Range of Rows

## Objective
Display first/last rows and select row ranges using loc/iloc/slicing.

## Program

```python
import pandas as pd

df = pd.DataFrame({
    "name": ["Asha", "Ravi", "Neha", "Amit", "Pooja", "Kiran", "Meera"],
    "course": ["BCA", "BCA", "BSc", "BCA", "BSc", "BBA", "BCA"],
    "marks": [78.5, 66.0, 88.0, 55.5, 91.0, 72.0, 60.0]
})

print("head():\n", df.head())
print("\nhead(3):\n", df.head(3))
print("\ntail():\n", df.tail())
print("\ntail(2):\n", df.tail(2))

print("\nSlice rows 1 to 3:\n", df[1:4])
print("\niloc 0:3, cols 0:2:\n", df.iloc[0:3, 0:2])
print("\nloc rows 0-2 name&marks:\n", df.loc[0:2, ["name", "marks"]])
```

## Viva
- Default number of rows in head()?  
- loc vs iloc?  

---

# Practical 11: Different Numpy Methods

## Objective
Practice array creation and statistical methods.

## Program

```python
import numpy as np

marks = np.array([78.5, 66.0, 88.0, 55.5, 91.0, 72.0, 66.0])

print("Array:", marks)
print("Shape:", marks.shape)
print("Mean:", np.mean(marks))
print("Median:", np.median(marks))
print("Variance:", np.var(marks))
print("Std Dev:", np.std(marks))
print("Min/Max:", marks.min(), marks.max())
print("Sum:", marks.sum())

print("arange:", np.arange(1, 11))
print("zeros:", np.zeros(5))
print("ones:", np.ones((2, 3)))
print("linspace:", np.linspace(0, 1, 5))
print("reshape:\n", marks.reshape(7, 1))

vals, counts = np.unique(marks, return_counts=True)
print("Mode:", vals[np.argmax(counts)])

# From DataFrame column
import pandas as pd
df = pd.DataFrame({"marks": marks})
arr = df["marks"].to_numpy()
print("to_numpy:", arr)
```

## Viva
- mean vs median?  
- variance vs standard deviation?  

---

# Practical 12: File Data into Different Graphs

## Objective
Read CSV and plot Scatter, Line, Histogram, Bar charts.

## Setup CSV `plot_data.csv`

```csv
name,course,marks,attendance
Asha,BCA,78.5,90
Ravi,BCA,66.0,75
Neha,BSc,88.0,95
Amit,BCA,55.5,60
Pooja,BSc,91.0,88
Kiran,BBA,72.0,80
```

## Program

```python
import pandas as pd
import matplotlib.pyplot as plt

df = pd.read_csv("plot_data.csv")

plt.figure(figsize=(10, 8))

# Scatter
plt.subplot(2, 2, 1)
plt.scatter(df["attendance"], df["marks"], color="red")
plt.title("Scatter: Attendance vs Marks")
plt.xlabel("Attendance")
plt.ylabel("Marks")

# Line
plt.subplot(2, 2, 2)
x = list(range(1, len(df) + 1))
plt.plot(x, df["marks"], marker="o", label="Marks")
plt.plot(x, df["attendance"], marker="s", label="Attendance")
plt.title("Line Chart")
plt.xlabel("Index")
plt.legend()

# Histogram
plt.subplot(2, 2, 3)
plt.hist(df["marks"], bins=5, edgecolor="black")
plt.title("Histogram: Marks")
plt.xlabel("Marks")
plt.ylabel("Frequency")

# Bar
plt.subplot(2, 2, 4)
avg = df.groupby("course")["marks"].mean()
plt.bar(avg.index, avg.values, color="teal")
plt.title("Bar: Avg Marks by Course")
plt.xlabel("Course")
plt.ylabel("Average Marks")

plt.tight_layout()
plt.savefig("lab12_charts.png")
plt.show()
```

## Viva
- When to use histogram vs bar chart?  
- Purpose of legend and subplot?  

---

# Lab Submission Checklist

For each practical, submit:

1. Aim / Objective  
2. Software used (SQLite / Python version / libraries)  
3. Source code or SQL script  
4. Input sample (CSV / table data)  
5. Output screenshots  
6. Conclusion  

---

**Related notes:** [Unit Index](00-INDEX-README.md) · [Practice Exam](Practice-Exam-Full-Paper.md)
