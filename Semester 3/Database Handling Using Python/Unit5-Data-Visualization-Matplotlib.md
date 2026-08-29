# Unit 5: Data Visualization using DataFrame (Matplotlib)

**Course:** Database Handling Using Python (006301301) — Semester 3  
**Hours:** 6 | **Weightage:** 20%  
**Level:** Beginner to Intermediate  

---

## Table of Contents

1. [Introduction to Matplotlib](#1-introduction-to-matplotlib)
2. [Importing pyplot & Basic Plotting Tools](#2-importing-pyplot--basic-plotting-tools)
3. [Scatter Plot](#3-scatter-plot)
4. [Line Chart](#4-line-chart)
5. [Histogram](#5-histogram)
6. [Bar Chart](#6-bar-chart)
7. [Working with DataFrame Columns](#7-working-with-dataframe-columns)
8. [Summary Cheat Sheet](#8-summary-cheat-sheet)
9. [Exam Practice Questions](#9-exam-practice-questions)

---

## Learning Outcomes

- Import `matplotlib.pyplot` and create 2-D plots  
- Use `range()`, `subplot()`, `legend()`, `len()`, and column data  
- Draw scatter, line, histogram, and bar charts  
- Set title, xlabel, ylabel, and legends  
- Visualize DataFrame data for basic analysis  

---

# 1. Introduction to Matplotlib

**Matplotlib** is a Python library for creating static, animated, and interactive visualizations.

For this course we use **two-dimensional plots only** via `matplotlib.pyplot`.

```powershell
pip install matplotlib pandas
```

> **Exam definition:** *Matplotlib is a plotting library in Python used for data visualization. `pyplot` provides a MATLAB-like interface for 2-D graphs.*

### Why visualize data?

1. Spot trends and patterns quickly  
2. Compare categories  
3. Understand distribution of values  
4. Communicate results clearly  

---

# 2. Importing pyplot & Basic Plotting Tools

```python
import matplotlib.pyplot as plt
import pandas as pd
import numpy as np
```

## 2.1 Core functions used in syllabus

| Function | Purpose |
|---|---|
| `plt.plot()` | Line plot |
| `plt.scatter()` | Scatter plot |
| `plt.hist()` | Histogram |
| `plt.bar()` | Bar chart |
| `plt.title()` / `set_title()` | Chart title |
| `plt.xlabel()` / `plt.ylabel()` | Axis labels |
| `plt.legend()` | Show legend |
| `plt.subplot()` | Multiple plots in one figure |
| `range()` | Sequence of numbers |
| `len()` | Length of list/series |
| `df.columns` | Column names of DataFrame |

## 2.2 range() and len()

```python
x = list(range(1, 6))    # [1, 2, 3, 4, 5]
print(len(x))            # 5

names = ["Asha", "Ravi", "Neha"]
print(list(range(len(names))))  # [0, 1, 2]
```

## 2.3 subplot()

Divide figure into rows × columns and select active cell.

```python
plt.subplot(1, 2, 1)   # 1 row, 2 cols, plot number 1
plt.plot([1, 2, 3], [3, 2, 5])
plt.title("Left")

plt.subplot(1, 2, 2)   # plot number 2
plt.bar(["A", "B"], [10, 20])
plt.title("Right")

plt.tight_layout()
plt.show()
```

```
subplot(nrows, ncols, index)
```

## 2.4 legend()

```python
plt.plot([1, 2, 3], [2, 4, 1], label="Series A")
plt.plot([1, 2, 3], [4, 1, 3], label="Series B")
plt.legend()
plt.show()
```

## 2.5 Sample DataFrame for all charts

```python
import pandas as pd

df = pd.DataFrame({
    "name": ["Asha", "Ravi", "Neha", "Amit", "Pooja", "Kiran"],
    "course": ["BCA", "BCA", "BSc", "BCA", "BSc", "BBA"],
    "marks": [78.5, 66.0, 88.0, 55.5, 91.0, 72.0],
    "age": [20, 21, 19, 22, 20, 21],
    "attendance": [90, 75, 95, 60, 88, 80]
})

print(df.columns)
print(len(df))
```

---

# 3. Scatter Plot

## 3.1 Concept

A **scatter plot** shows relationship between two numeric variables as points.

Use when you want to see correlation (e.g., attendance vs marks).

## 3.2 Basic scatter plot

```python
import matplotlib.pyplot as plt

x = df["attendance"]
y = df["marks"]

plt.scatter(x, y)
plt.title("Attendance vs Marks")
plt.xlabel("Attendance (%)")
plt.ylabel("Marks")
plt.show()
```

## 3.3 Styled scatter plot

```python
plt.scatter(df["age"], df["marks"], color="red", marker="o", s=80)
plt.title("Age vs Marks")
plt.xlabel("Age")
plt.ylabel("Marks")
plt.grid(True)
plt.show()
```

| Parameter | Meaning |
|---|---|
| `color` | Point color |
| `marker` | Shape (`o`, `^`, `s`, `*`) |
| `s` | Size of points |

## 3.4 Using Axes methods (set_title style)

```python
fig, ax = plt.subplots()
ax.scatter(df["attendance"], df["marks"])
ax.set_title("Attendance vs Marks")
ax.set_xlabel("Attendance")
ax.set_ylabel("Marks")
plt.show()
```

---

# 4. Line Chart

## 4.1 Concept

A **line chart** connects data points with lines — good for trends over sequence/time.

## 4.2 Basic line plot — plot()

```python
x = list(range(1, len(df) + 1))
y = df["marks"]

plt.plot(x, y)
plt.title("Student Marks Trend")
plt.xlabel("Student Number")
plt.ylabel("Marks")
plt.show()
```

## 4.3 Multiple lines + legend()

```python
x = list(range(1, len(df) + 1))

plt.plot(x, df["marks"], marker="o", label="Marks")
plt.plot(x, df["attendance"], marker="s", label="Attendance")
plt.title("Marks and Attendance")
plt.xlabel("Student Index")
plt.ylabel("Value")
plt.legend()
plt.show()
```

## 4.4 Using set_title() / legend on Axes

```python
fig, ax = plt.subplots()
ax.plot(x, df["marks"], label="Marks")
ax.set_title("Marks Line Chart")
ax.set_xlabel("Index")
ax.set_ylabel("Marks")
ax.legend()
plt.show()
```

### Common plot styles

```python
plt.plot(x, y, "r--")     # red dashed
plt.plot(x, y, "bo-")     # blue circles with line
plt.plot(x, y, color="green", linestyle="-", linewidth=2, marker="o")
```

---

# 5. Histogram

## 5.1 Concept

A **histogram** shows distribution (frequency) of a numeric variable by grouping values into bins.

Example: How many students scored in 50–60, 60–70, etc.?

## 5.2 Basic histogram — hist()

```python
plt.hist(df["marks"])
plt.title("Distribution of Marks")
plt.xlabel("Marks")
plt.ylabel("Frequency")
plt.show()
```

## 5.3 Custom bins

```python
plt.hist(df["marks"], bins=[50, 60, 70, 80, 90, 100], color="skyblue", edgecolor="black")
plt.title("Marks Histogram")
plt.xlabel("Marks Range")
plt.ylabel("Number of Students")
plt.show()
```

```python
plt.hist(df["age"], bins=5, color="orange", edgecolor="black")
plt.title("Age Distribution")
plt.xlabel("Age")
plt.ylabel("Count")
plt.show()
```

| Argument | Purpose |
|---|---|
| `bins` | Number of bins or bin edges |
| `color` | Bar fill color |
| `edgecolor` | Border color |

---

# 6. Bar Chart

## 6.1 Concept

A **bar chart** compares categories using rectangular bars.

Example: Average marks per course.

## 6.2 Basic bar chart — bar()

```python
names = df["name"]
marks = df["marks"]

plt.bar(names, marks)
plt.title("Marks by Student")
plt.xlabel("Student Name")
plt.ylabel("Marks")
plt.xticks(rotation=45)
plt.tight_layout()
plt.show()
```

## 6.3 Aggregated bar chart from DataFrame

```python
avg = df.groupby("course")["marks"].mean()

plt.bar(avg.index, avg.values, color="teal")
plt.title("Average Marks by Course")
plt.xlabel("Course")
plt.ylabel("Average Marks")
plt.show()
```

## 6.4 Horizontal bar (optional)

```python
plt.barh(df["name"], df["marks"], color="purple")
plt.title("Marks by Student (Horizontal)")
plt.xlabel("Marks")
plt.ylabel("Student")
plt.show()
```

---

# 7. Working with DataFrame Columns

## 7.1 columns() / .columns

```python
print(df.columns)
for col in df.columns:
    print(col)
```

## 7.2 Complete multi-plot example (subplot)

```python
import matplotlib.pyplot as plt
import pandas as pd

df = pd.DataFrame({
    "name": ["Asha", "Ravi", "Neha", "Amit", "Pooja", "Kiran"],
    "course": ["BCA", "BCA", "BSc", "BCA", "BSc", "BBA"],
    "marks": [78.5, 66.0, 88.0, 55.5, 91.0, 72.0],
    "attendance": [90, 75, 95, 60, 88, 80]
})

plt.figure(figsize=(10, 8))

# 1 Scatter
plt.subplot(2, 2, 1)
plt.scatter(df["attendance"], df["marks"], color="red")
plt.title("Scatter: Attendance vs Marks")
plt.xlabel("Attendance")
plt.ylabel("Marks")

# 2 Line
plt.subplot(2, 2, 2)
x = list(range(1, len(df) + 1))
plt.plot(x, df["marks"], marker="o", label="Marks")
plt.title("Line: Marks")
plt.xlabel("Index")
plt.ylabel("Marks")
plt.legend()

# 3 Histogram
plt.subplot(2, 2, 3)
plt.hist(df["marks"], bins=5, edgecolor="black")
plt.title("Histogram: Marks")
plt.xlabel("Marks")
plt.ylabel("Frequency")

# 4 Bar
plt.subplot(2, 2, 4)
avg = df.groupby("course")["marks"].mean()
plt.bar(avg.index, avg.values)
plt.title("Bar: Avg Marks by Course")
plt.xlabel("Course")
plt.ylabel("Average")

plt.tight_layout()
plt.show()
```

## 7.3 Read CSV and plot (lab pattern)

```python
import pandas as pd
import matplotlib.pyplot as plt

df = pd.read_csv("students.csv")

plt.bar(df["name"], df["marks"])
plt.title("Student Marks from CSV")
plt.xlabel("Name")
plt.ylabel("Marks")
plt.xticks(rotation=45)
plt.tight_layout()
plt.show()
```

## 7.4 Save figure to file

```python
plt.plot(range(1, 7), df["marks"])
plt.title("Marks")
plt.savefig("marks_chart.png")
plt.show()
```

---

# 8. Summary Cheat Sheet

| Chart | Function | Best for |
|---|---|---|
| Scatter | `plt.scatter(x, y)` | Relationship between 2 numeric vars |
| Line | `plt.plot(x, y)` | Trends over sequence |
| Histogram | `plt.hist(data)` | Distribution / frequency |
| Bar | `plt.bar(categories, values)` | Compare categories |

### Common labels

```python
plt.title("My Title")
plt.xlabel("X Axis")
plt.ylabel("Y Axis")
plt.legend()
plt.show()
```

### Axes style (set_title)

```python
ax.set_title("Title")
ax.set_xlabel("X")
ax.set_ylabel("Y")
ax.legend()
```

### subplot reminder

```python
plt.subplot(rows, cols, index)
```

### Quick one-liners

```python
plt.scatter(df["attendance"], df["marks"]); plt.title("Scatter"); plt.show()
plt.plot(range(len(df)), df["marks"]); plt.legend(["Marks"]); plt.show()
plt.hist(df["marks"], bins=5); plt.xlabel("Marks"); plt.ylabel("Freq"); plt.show()
plt.bar(df["name"], df["marks"]); plt.title("Bar"); plt.show()
```

---

# 9. Exam Practice Questions

## A. Short Answer (2–5 marks)

1. What is Matplotlib? What is `pyplot`?  
2. Difference between scatter plot and line chart.  
3. What is a histogram? When do you use it?  
4. Purpose of `legend()`, `subplot()`, `xlabel()`, `ylabel()`.  
5. How do `title()` and `set_title()` relate?  
6. Write code to plot a simple bar chart.  

## B. Programs (5–10 marks)

1. WAP to draw a scatter plot of attendance vs marks with title and axis labels.  
2. WAP to draw a line chart comparing marks and attendance with legend.  
3. WAP to draw a histogram of marks with custom bins.  
4. WAP to draw a bar chart of average marks per course.  
5. WAP using `subplot()` to show all four chart types in one figure.  

## C. Practical Exercises

1. Load any CSV into DataFrame and plot all four chart types.  
2. Use `len()`, `range()`, and `df.columns` in your plotting program.  
3. Save one chart as PNG.  
4. Create a 2×2 subplot dashboard for a sales dataset.  

---

**Previous:** [Unit 4 — Text, CSV, Pandas & Numpy](Unit4-Python-Text-CSV-Pandas-Numpy.md)  
**Next:** [Lab Practicals Manual](Lab-Practicals-Manual.md)
