# Unit 3: Python Interaction with SQLite

**Course:** Database Handling Using Python (006301301) — Semester 3  
**Hours:** 6 | **Weightage:** 20%  
**Level:** Beginner to Intermediate  

---

## Table of Contents

1. [Modules in Python](#1-modules-in-python)
2. [PYTHONPATH, Namespace & Scope](#2-pythonpath-namespace--scope)
3. [Packages in Python](#3-packages-in-python)
4. [Importing sqlite3 — connect() & execute()](#4-importing-sqlite3--connect--execute)
5. [fetchone() and fetchall()](#5-fetchone-and-fetchall)
6. [CRUD with execute() & commit()](#6-crud-with-execute--commit)
7. [Complete Worked Examples](#7-complete-worked-examples)
8. [Summary Cheat Sheet](#8-summary-cheat-sheet)
9. [Exam Practice Questions](#9-exam-practice-questions)

---

## Learning Outcomes

- Explain modules, packages, namespace, and scope  
- Set / understand PYTHONPATH  
- Connect Python to SQLite using `sqlite3`  
- Run SQL via `execute()` and save with `commit()`  
- Fetch single and multiple rows with `fetchone()` / `fetchall()`  
- Perform SELECT, INSERT, UPDATE, DELETE from Python  

---

# 1. Modules in Python

## 1.1 What is a Module?

A **module** is a Python file (`.py`) containing functions, classes, and variables that can be reused in other programs.

> **Exam definition:** *A module is a file containing Python definitions and statements, imported to reuse code.*

## 1.2 Why use modules?

1. Code reusability  
2. Better organization  
3. Avoid name conflicts  
4. Share libraries across projects  

## 1.3 Types of modules

| Type | Example |
|---|---|
| Built-in | `math`, `os`, `sys`, `sqlite3` |
| User-defined | `mymodule.py` created by you |
| Third-party | `numpy`, `pandas`, `matplotlib` |

## 1.4 Creating and using a module

**File: `calc.py`**

```python
def add(a, b):
    return a + b

def multiply(a, b):
    return a * b

PI = 3.14159
```

**File: `main.py`**

```python
import calc

print(calc.add(10, 5))
print(calc.multiply(4, 3))
print(calc.PI)
```

### Other import styles

```python
from calc import add, PI
print(add(2, 3))
print(PI)

from calc import *   # import all (not recommended in large programs)

import calc as c
print(c.add(1, 2))
```

---

# 2. PYTHONPATH, Namespace & Scope

## 2.1 Setting PYTHONPATH

`PYTHONPATH` is an environment variable listing directories where Python looks for modules.

### Windows PowerShell (temporary for session)

```powershell
$env:PYTHONPATH = "C:\Users\Admin\Desktop\mylibs"
python -c "import sys; print(sys.path)"
```

### Windows permanent

1. Environment Variables → New User variable  
2. Name: `PYTHONPATH`  
3. Value: `C:\Users\Admin\Desktop\mylibs`  

### Inside Python

```python
import sys
print(sys.path)          # list of search paths
sys.path.append(r"C:\Users\Admin\Desktop\mylibs")
```

## 2.2 Namespace

A **namespace** is a mapping of names to objects (like a dictionary).

| Namespace | Example |
|---|---|
| Built-in | `len`, `print`, `int` |
| Global | Names defined at file top level |
| Local | Names inside a function |

```python
x = 10          # global namespace

def show():
    y = 5       # local namespace
    print(x, y)

show()
```

## 2.3 Scope

**Scope** = region of a program where a namespace is directly accessible.

### LEGB Rule (order of name lookup)

1. **L**ocal  
2. **E**nclosing (nested functions)  
3. **G**lobal  
4. **B**uilt-in  

```python
x = "global"

def outer():
    x = "enclosing"
    def inner():
        x = "local"
        print(x)   # local
    inner()
    print(x)       # enclosing

outer()
print(x)           # global
```

```python
count = 0

def increment():
    global count
    count += 1

increment()
print(count)  # 1
```

---

# 3. Packages in Python

A **package** is a folder containing modules and an `__init__.py` file (makes the folder a package).

```
mypackage/
    __init__.py
    mathops.py
    stringops.py
```

**mathops.py**

```python
def square(n):
    return n * n
```

**Usage**

```python
from mypackage import mathops
print(mathops.square(5))

# or
from mypackage.mathops import square
print(square(5))
```

> `sqlite3` is a **built-in package/module** shipped with Python — no pip install needed.

---

# 4. Importing sqlite3 — connect() & execute()

## 4.1 Import and connect

```python
import sqlite3

# Connect to database file (creates file if not exists)
conn = sqlite3.connect("college.db")

# Create a cursor object to execute SQL
cursor = conn.cursor()
```

### In-memory database (temporary)

```python
conn = sqlite3.connect(":memory:")
```

## 4.2 execute()

```python
cursor.execute("""
CREATE TABLE IF NOT EXISTS students (
    student_id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    age INTEGER,
    course TEXT,
    marks REAL
)
""")
```

## 4.3 commit() and close()

```python
conn.commit()   # save changes permanently
conn.close()    # close connection
```

> **Important:** DML changes (INSERT/UPDATE/DELETE) are saved only after `commit()` (unless isolation mode differs).

## 4.4 Minimal template

```python
import sqlite3

conn = sqlite3.connect("college.db")
cur = conn.cursor()

cur.execute("SELECT name FROM sqlite_master WHERE type='table';")
print(cur.fetchall())

conn.close()
```

---

# 5. fetchone() and fetchall()

After a SELECT, use fetch methods to read results.

| Method | Returns |
|---|---|
| `fetchone()` | Next single row as tuple (or `None`) |
| `fetchall()` | All remaining rows as list of tuples |
| `fetchmany(n)` | Next n rows |

## 5.1 fetchone() — single row

```python
import sqlite3

conn = sqlite3.connect("college.db")
cur = conn.cursor()

cur.execute("SELECT * FROM students WHERE student_id = ?", (1,))
row = cur.fetchone()

if row:
    print("ID:", row[0])
    print("Name:", row[1])
    print("Age:", row[2])
else:
    print("No record found")

conn.close()
```

### Loop with fetchone()

```python
cur.execute("SELECT name, marks FROM students")
while True:
    row = cur.fetchone()
    if row is None:
        break
    print(row[0], row[1])
```

## 5.2 fetchall() — multiple rows

```python
cur.execute("SELECT student_id, name, marks FROM students")
rows = cur.fetchall()

print("Total rows:", len(rows))
for r in rows:
    print(r)
```

## 5.3 fetchmany()

```python
cur.execute("SELECT * FROM students")
batch = cur.fetchmany(3)
print(batch)
```

## 5.4 Column names

```python
cur.execute("SELECT * FROM students")
print([desc[0] for desc in cur.description])
rows = cur.fetchall()
```

---

# 6. CRUD with execute() & commit()

CRUD = **C**reate (Insert), **R**ead (Select), **U**pdate, **D**elete

## 6.1 CREATE TABLE

```python
import sqlite3

conn = sqlite3.connect("college.db")
cur = conn.cursor()

cur.execute("""
CREATE TABLE IF NOT EXISTS students (
    student_id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    age INTEGER,
    course TEXT,
    marks REAL
)
""")
conn.commit()
conn.close()
```

## 6.2 INSERT

### Single insert

```python
cur.execute(
    "INSERT INTO students (name, age, course, marks) VALUES (?, ?, ?, ?)",
    ("Asha", 20, "BCA", 78.5)
)
conn.commit()
```

> Always use `?` placeholders — never concatenate user input into SQL (prevents SQL injection).

### Multiple inserts — executemany()

```python
data = [
    ("Ravi", 21, "BCA", 66.0),
    ("Neha", 19, "BSc", 88.0),
    ("Amit", 22, "BCA", 55.5),
    ("Pooja", 20, "BSc", 91.0),
]
cur.executemany(
    "INSERT INTO students (name, age, course, marks) VALUES (?, ?, ?, ?)",
    data
)
conn.commit()
```

## 6.3 SELECT (READ)

```python
cur.execute("SELECT * FROM students")
for row in cur.fetchall():
    print(row)

cur.execute("SELECT name, marks FROM students WHERE course = ?", ("BCA",))
print(cur.fetchall())
```

## 6.4 UPDATE

```python
cur.execute(
    "UPDATE students SET marks = ?, course = ? WHERE student_id = ?",
    (82.0, "BCA", 1)
)
conn.commit()
print("Rows updated:", cur.rowcount)
```

## 6.5 DELETE

```python
cur.execute("DELETE FROM students WHERE student_id = ?", (4,))
conn.commit()
print("Rows deleted:", cur.rowcount)
```

---

# 7. Complete Worked Examples

## Example 1: Full CRUD program

```python
import sqlite3

def connect_db():
    return sqlite3.connect("college.db")

def create_table():
    conn = connect_db()
    cur = conn.cursor()
    cur.execute("""
    CREATE TABLE IF NOT EXISTS students (
        student_id INTEGER PRIMARY KEY AUTOINCREMENT,
        name TEXT NOT NULL,
        age INTEGER,
        course TEXT,
        marks REAL
    )
    """)
    conn.commit()
    conn.close()

def insert_student(name, age, course, marks):
    conn = connect_db()
    cur = conn.cursor()
    cur.execute(
        "INSERT INTO students (name, age, course, marks) VALUES (?, ?, ?, ?)",
        (name, age, course, marks)
    )
    conn.commit()
    print("Inserted ID:", cur.lastrowid)
    conn.close()

def show_all():
    conn = connect_db()
    cur = conn.cursor()
    cur.execute("SELECT * FROM students")
    rows = cur.fetchall()
    conn.close()
    return rows

def show_one(student_id):
    conn = connect_db()
    cur = conn.cursor()
    cur.execute("SELECT * FROM students WHERE student_id = ?", (student_id,))
    row = cur.fetchone()
    conn.close()
    return row

def update_marks(student_id, marks):
    conn = connect_db()
    cur = conn.cursor()
    cur.execute(
        "UPDATE students SET marks = ? WHERE student_id = ?",
        (marks, student_id)
    )
    conn.commit()
    print("Updated:", cur.rowcount)
    conn.close()

def delete_student(student_id):
    conn = connect_db()
    cur = conn.cursor()
    cur.execute("DELETE FROM students WHERE student_id = ?", (student_id,))
    conn.commit()
    print("Deleted:", cur.rowcount)
    conn.close()

# Demo
if __name__ == "__main__":
    create_table()
    insert_student("Asha", 20, "BCA", 78.5)
    insert_student("Ravi", 21, "BCA", 66.0)
    print("All:", show_all())
    print("One:", show_one(1))
    update_marks(1, 85.0)
    delete_student(2)
    print("Final:", show_all())
```

## Example 2: fetchone vs fetchall side by side

```python
import sqlite3

conn = sqlite3.connect("college.db")
cur = conn.cursor()

print("--- fetchone ---")
cur.execute("SELECT name FROM students ORDER BY student_id")
print(cur.fetchone())  # first row only
print(cur.fetchone())  # next row

print("--- fetchall ---")
cur.execute("SELECT name FROM students ORDER BY student_id")
print(cur.fetchall())  # all rows as list

conn.close()
```

## Example 3: Using context manager (best practice)

```python
import sqlite3

with sqlite3.connect("college.db") as conn:
    cur = conn.cursor()
    cur.execute("SELECT COUNT(*) FROM students")
    total = cur.fetchone()[0]
    print("Total students:", total)
# auto-commit on success with context manager for DML in many cases;
# still call conn.commit() explicitly for clarity in exams/labs.
```

## Example 4: Error handling

```python
import sqlite3

try:
    conn = sqlite3.connect("college.db")
    cur = conn.cursor()
    cur.execute("INSERT INTO students (name, age, course, marks) VALUES (?, ?, ?, ?)",
                ("Neha", 19, "BSc", 88))
    conn.commit()
except sqlite3.Error as e:
    print("Database error:", e)
    conn.rollback()
finally:
    if conn:
        conn.close()
```

---

# 8. Summary Cheat Sheet

| Concept | Key point |
|---|---|
| Module | `.py` file with reusable code |
| Package | Folder with `__init__.py` + modules |
| Namespace | Mapping of names → objects |
| Scope / LEGB | Local → Enclosing → Global → Built-in |
| PYTHONPATH | Extra module search directories |
| connect() | Open DB connection |
| cursor() | Execute SQL |
| execute() | Run one SQL statement |
| executemany() | Run SQL for many parameter sets |
| commit() | Save changes |
| rollback() | Undo uncommitted changes |
| fetchone() | One row |
| fetchall() | All rows |
| close() | Close connection |

### CRUD skeleton

```python
import sqlite3
conn = sqlite3.connect("db.db")
cur = conn.cursor()
cur.execute("SQL ?", (param,))
conn.commit()
row = cur.fetchone()
rows = cur.fetchall()
conn.close()
```

---

# 9. Exam Practice Questions

## A. Short Answer (2–5 marks)

1. What is a module? How do you import it?  
2. What is PYTHONPATH?  
3. Explain namespace and scope with LEGB rule.  
4. What is a package? Role of `__init__.py`?  
5. Write code to connect Python with SQLite.  
6. Difference between `fetchone()` and `fetchall()`.  
7. Why is `commit()` needed?  
8. Why use `?` placeholders in execute()?  

## B. Programs (5–10 marks)

1. WAP to create a table `books` and insert 3 records using Python.  
2. WAP to display all records using `fetchall()`.  
3. WAP to display one record using `fetchone()`.  
4. WAP to update price of a book and delete one book.  
5. WAP menu-driven CRUD for `students` table.  

## C. Practical Exercises

1. Create `library.db` from Python.  
2. Insert 5 books using `executemany()`.  
3. Print books with price > 200 using parameterized query.  
4. Demonstrate rollback on error.  
5. Create your own module `dbhelper.py` with connect/insert/select functions and import it in `main.py`.  

---

**Previous:** [Unit 2 — Backup & CSV](Unit2-Database-Backup-CSV-Handling.md)  
**Next:** [Unit 4 — Text, CSV, Pandas & Numpy](Unit4-Python-Text-CSV-Pandas-Numpy.md)
