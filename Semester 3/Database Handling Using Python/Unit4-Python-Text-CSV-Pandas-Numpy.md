# Unit 4: Python Interaction with Text and CSV (Pandas & Numpy)

**Course:** Database Handling Using Python (006301301) — Semester 3  
**Hours:** 6 | **Weightage:** 20%  
**Level:** Beginner to Intermediate  

---

## Table of Contents

1. [File Handling Basics](#1-file-handling-basics)
2. [CSV Module — Classes & Functions](#2-csv-module--classes--functions)
3. [DictReader and DictWriter](#3-dictreader-and-dictwriter)
4. [DataFrames with Pandas](#4-dataframes-with-pandas)
5. [Numpy Basics for Analysis](#5-numpy-basics-for-analysis)
6. [Central Tendency Measures](#6-central-tendency-measures)
7. [Important DataFrame Functions](#7-important-dataframe-functions)
8. [Summary Cheat Sheet](#8-summary-cheat-sheet)
9. [Exam Practice Questions](#9-exam-practice-questions)

---

## Learning Outcomes

- Open text/CSV files in read, write, and append modes  
- Use `csv.reader`, `writer`, `writerows`, `DictReader`, `DictWriter`  
- Create DataFrames; read/write CSV and Excel  
- Extract specific rows and columns  
- Compute mean, median, mode, variance, standard deviation  
- Use `head`, `tail`, `loc`, `iloc`, `values`, `to_numpy()`, `describe()`  

---

# 1. File Handling Basics

## 1.1 File modes

| Mode | Meaning |
|---|---|
| `'r'` | Read (file must exist) |
| `'w'` | Write (creates new / overwrites) |
| `'a'` | Append (add at end) |
| `'r+'` | Read and write |
| `'x'` | Create exclusive (fail if exists) |

## 1.2 Text file example

```python
# Write
with open("notes.txt", "w") as f:
    f.write("Hello SQLite\n")
    f.write("Python File Handling\n")

# Read
with open("notes.txt", "r") as f:
    content = f.read()
    print(content)

# Append
with open("notes.txt", "a") as f:
    f.write("Appended line\n")
```

> Prefer `with open(...)` — it auto-closes the file.

---

# 2. CSV Module — Classes & Functions

CSV = **Comma Separated Values**

```python
import csv
```

## 2.1 Important functions / classes

| Name | Purpose |
|---|---|
| `open()` | Open file (built-in) |
| `csv.reader()` | Read rows as lists |
| `csv.writer()` | Write rows as lists |
| `writerow()` | Write one row |
| `writerows()` | Write multiple rows |
| `csv.DictReader()` | Read rows as dictionaries |
| `csv.DictWriter()` | Write rows as dictionaries |

## 2.2 Write CSV — writer() & writerow()

```python
import csv

with open("students.csv", "w", newline="") as f:
    writer = csv.writer(f)
    writer.writerow(["student_id", "name", "course", "marks"])  # header
    writer.writerow([1, "Asha", "BCA", 78.5])
    writer.writerow([2, "Ravi", "BCA", 66.0])
```

> `newline=""` avoids blank lines on Windows.

## 2.3 Write multiple rows — writerows()

```python
import csv

rows = [
    ["student_id", "name", "course", "marks"],
    [1, "Asha", "BCA", 78.5],
    [2, "Ravi", "BCA", 66.0],
    [3, "Neha", "BSc", 88.0],
    [4, "Amit", "BCA", 55.5],
    [5, "Pooja", "BSc", 91.0],
]

with open("students.csv", "w", newline="") as f:
    writer = csv.writer(f)
    writer.writerows(rows)
```

## 2.4 Read CSV — reader()

```python
import csv

with open("students.csv", "r", newline="") as f:
    reader = csv.reader(f)
    for row in reader:
        print(row)
```

### Skip header

```python
with open("students.csv", "r", newline="") as f:
    reader = csv.reader(f)
    header = next(reader)
    print("Header:", header)
    for row in reader:
        print(row[1], row[3])  # name, marks
```

## 2.5 Append mode

```python
with open("students.csv", "a", newline="") as f:
    writer = csv.writer(f)
    writer.writerow([6, "Kiran", "BBA", 72.0])
```

---

# 3. DictReader and DictWriter

## 3.1 DictWriter

```python
import csv

fields = ["student_id", "name", "course", "marks"]
data = [
    {"student_id": 1, "name": "Asha", "course": "BCA", "marks": 78.5},
    {"student_id": 2, "name": "Ravi", "course": "BCA", "marks": 66.0},
    {"student_id": 3, "name": "Neha", "course": "BSc", "marks": 88.0},
]

with open("students_dict.csv", "w", newline="") as f:
    writer = csv.DictWriter(f, fieldnames=fields)
    writer.writeheader()
    writer.writerows(data)
```

## 3.2 DictReader

```python
import csv

with open("students_dict.csv", "r", newline="") as f:
    reader = csv.DictReader(f)
    for row in reader:
        print(row["name"], row["marks"])
```

### Filter while reading

```python
with open("students_dict.csv", "r", newline="") as f:
    reader = csv.DictReader(f)
    for row in reader:
        if float(row["marks"]) >= 75:
            print(row["name"], row["marks"])
```

| Approach | Each row is |
|---|---|
| `csv.reader` | `list` → access by index `row[0]` |
| `csv.DictReader` | `dict` → access by key `row["name"]` |

---

# 4. DataFrames with Pandas

Install (once):

```powershell
pip install pandas openpyxl
```

```python
import pandas as pd
import numpy as np
```

## 4.1 What is a DataFrame?

A **DataFrame** is a 2-D labeled data structure (like an Excel sheet / SQL table) with rows and columns.

## 4.2 Create DataFrame — different methods

### From dictionary

```python
data = {
    "name": ["Asha", "Ravi", "Neha", "Amit", "Pooja"],
    "course": ["BCA", "BCA", "BSc", "BCA", "BSc"],
    "marks": [78.5, 66.0, 88.0, 55.5, 91.0],
    "age": [20, 21, 19, 22, 20]
}
df = pd.DataFrame(data)
print(df)
```

### From list of lists

```python
rows = [
    ["Asha", "BCA", 78.5],
    ["Ravi", "BCA", 66.0],
    ["Neha", "BSc", 88.0],
]
df2 = pd.DataFrame(rows, columns=["name", "course", "marks"])
```

### From CSV

```python
df = pd.read_csv("students.csv")
print(df)
```

### From Excel

```python
df = pd.read_excel("students.xlsx")          # needs openpyxl
df.to_excel("output.xlsx", index=False)
```

### Write CSV

```python
df.to_csv("students_out.csv", index=False)
```

## 4.3 Extract specific attributes (columns) and rows

```python
# One column (Series)
print(df["name"])
print(df.marks)

# Multiple columns
print(df[["name", "marks"]])

# Specific rows by position
print(df[0:3])          # first 3 rows (slicing)

# Conditional rows
print(df[df["marks"] > 70])
print(df[(df["course"] == "BCA") & (df["marks"] >= 70)])
```

---

# 5. Numpy Basics for Analysis

```powershell
pip install numpy
```

```python
import numpy as np
```

## 5.1 Creating arrays

```python
a = np.array([10, 20, 30, 40, 50])
b = np.arange(1, 11)          # 1 to 10
c = np.zeros(5)
d = np.ones((2, 3))
e = np.linspace(0, 1, 5)     # 5 values from 0 to 1
```

## 5.2 Useful numpy methods

```python
marks = np.array([78.5, 66.0, 88.0, 55.5, 91.0])

print(marks.mean())
print(np.median(marks))
print(marks.std())
print(marks.var())
print(marks.min(), marks.max())
print(marks.sum())
print(marks.shape)
print(marks.reshape(5, 1))
```

### From DataFrame to Numpy

```python
arr = df["marks"].to_numpy()
print(arr)
print(type(arr))
```

---

# 6. Central Tendency Measures

| Measure | Meaning | Numpy / Pandas |
|---|---|---|
| **Mean** | Average | `mean()` |
| **Median** | Middle value | `median()` |
| **Mode** | Most frequent value | `mode()` (Pandas / scipy) |
| **Variance** | Spread from mean | `var()` |
| **Std Deviation** | Square root of variance | `std()` |

## 6.1 Using Numpy

```python
import numpy as np

marks = np.array([78.5, 66.0, 88.0, 55.5, 91.0, 66.0])

mean = np.mean(marks)
median = np.median(marks)
variance = np.var(marks)          # population by default
std_dev = np.std(marks)

print("Mean:", mean)
print("Median:", median)
print("Variance:", variance)
print("Std Dev:", std_dev)
```

### Mode with Numpy (manual / unique counts)

```python
vals, counts = np.unique(marks, return_counts=True)
mode = vals[np.argmax(counts)]
print("Mode:", mode)
```

## 6.2 Using Pandas

```python
import pandas as pd

df = pd.read_csv("students.csv")

print("Mean:", df["marks"].mean())
print("Median:", df["marks"].median())
print("Mode:", df["marks"].mode()[0])
print("Variance:", df["marks"].var())      # sample variance (ddof=1)
print("Std Dev:", df["marks"].std())
```

### Group-wise statistics

```python
print(df.groupby("course")["marks"].mean())
print(df.groupby("course")["marks"].agg(["mean", "median", "std", "var"]))
```

### Formula reminders (exam)

- Mean = Σx / n  
- Variance (population) = Σ(x − mean)² / n  
- Std Dev = √variance  

---

# 7. Important DataFrame Functions

Assume:

```python
import pandas as pd
df = pd.DataFrame({
    "name": ["Asha", "Ravi", "Neha", "Amit", "Pooja", "Kiran"],
    "course": ["BCA", "BCA", "BSc", "BCA", "BSc", "BBA"],
    "marks": [78.5, 66.0, 88.0, 55.5, 91.0, 72.0],
    "age": [20, 21, 19, 22, 20, 21]
})
```

## 7.1 head() and tail()

```python
print(df.head())      # first 5 rows (default)
print(df.head(3))     # first 3
print(df.tail())      # last 5
print(df.tail(2))     # last 2
```

## 7.2 loc — label-based indexing

```python
print(df.loc[0])                    # row with index label 0
print(df.loc[0:2, ["name", "marks"]])
print(df.loc[df["marks"] > 70, ["name", "marks"]])
```

## 7.3 iloc — integer position-based indexing

```python
print(df.iloc[0])           # first row
print(df.iloc[0:3])         # first 3 rows
print(df.iloc[0:3, 0:2])    # rows 0-2, columns 0-1
print(df.iloc[:, 2])        # all rows, 3rd column (marks)
```

| Method | Selects by |
|---|---|
| `loc` | Labels / conditions |
| `iloc` | Integer positions |

## 7.4 values and to_numpy()

```python
print(df.values)              # NumPy array of all data
print(df["marks"].values)
print(df.to_numpy())          # preferred modern method
print(df[["marks", "age"]].to_numpy())
```

## 7.5 describe()

Summary statistics for numeric columns:

```python
print(df.describe())
```

Typical output includes: count, mean, std, min, 25%, 50%, 75%, max.

```python
print(df["marks"].describe())
print(df.describe(include="all"))  # include non-numeric too
```

## 7.6 Other useful functions (bonus for labs)

```python
print(df.shape)        # (rows, cols)
print(df.columns)
print(df.dtypes)
print(df.info())
print(len(df))         # number of rows
print(df.sort_values("marks", ascending=False))
```

---

# 8. Summary Cheat Sheet

### csv module

```python
import csv
with open("f.csv", "w", newline="") as f:
    w = csv.writer(f)
    w.writerow(["a", "b"])
    w.writerows([[1, 2], [3, 4]])

with open("f.csv", "r", newline="") as f:
    for row in csv.reader(f):
        print(row)

with open("f.csv", "r", newline="") as f:
    for row in csv.DictReader(f):
        print(row["a"])
```

### pandas / numpy

```python
import pandas as pd
import numpy as np

df = pd.read_csv("students.csv")
df.to_csv("out.csv", index=False)
df.to_excel("out.xlsx", index=False)

df.head(); df.tail()
df.loc[0:2, ["name"]]
df.iloc[0:2, 0:2]
df["marks"].mean()
df.describe()
df.to_numpy()
```

| Task | Tool |
|---|---|
| Simple CSV read/write | `csv` module |
| Analysis & Excel | `pandas` |
| Numeric arrays / math | `numpy` |

---

# 9. Exam Practice Questions

## A. Short Answer (2–5 marks)

1. List file modes used in Python file handling.  
2. Difference between `writerow()` and `writerows()`.  
3. Difference between `csv.reader` and `csv.DictReader`.  
4. What is a DataFrame?  
5. Define mean, median, mode, variance, standard deviation.  
6. Difference between `loc` and `iloc`.  
7. What does `describe()` return?  
8. How do `values` and `to_numpy()` differ in use?  

## B. Programs

1. WAP to write 5 student records to CSV using `writerows()`.  
2. WAP to read CSV using `DictReader` and print names with marks > 70.  
3. WAP to create DataFrame and display `head()`, `tail()`.  
4. WAP to read Excel/CSV and compute mean, median, mode, variance, std.  
5. WAP demonstrating `loc`, `iloc`, and `describe()`.  

## C. Practical Exercises

1. Create `sales.csv` and append new rows.  
2. Load into DataFrame; extract `product` and `amount` columns.  
3. Convert marks column to numpy array and compute statistics.  
4. Export filtered DataFrame (marks ≥ 60) to Excel.  

---

**Previous:** [Unit 3 — Python + SQLite](Unit3-Python-Interaction-with-SQLite.md)  
**Next:** [Unit 5 — Data Visualization](Unit5-Data-Visualization-Matplotlib.md)
