# Unit 2: Formulas, Charts and Data

**Course:** Database Management System (006301109) — Semester 1  
**Hours:** 6 | **Weightage:** 20%  
**Level:** Beginner  

---

## Table of Contents

1. [Charts — 2D and 3D](#1-charts--2d-and-3d)
2. [Formulas and Functions](#2-formulas-and-functions)
3. [Logical Functions](#3-logical-functions)
4. [Date and Time Functions](#4-date-and-time-functions)
5. [Data Tools — Sort, Filter, Text to Columns, Remove Duplicates, Consolidate](#5-data-tools--sort-filter-text-to-columns-remove-duplicates-consolidate)
6. [Summary & Exercises](#6-summary--exercises)

---

## Learning Outcomes

- Create column, line, pie, bar, and scatter charts (2D/3D)  
- Use SUM, AVERAGE, COUNT, MAX, MIN, SUMIF, PMT, STDEV, IF/AND/OR/NOT  
- Use date/time functions  
- Sort, filter, split text, remove duplicates, consolidate data  

---

# 1. Charts — 2D and 3D

A **chart** is a graphical representation of worksheet data.

## 1.1 Common chart types

| Chart | Best for |
|---|---|
| **Column** | Compare values across categories (vertical bars) |
| **Bar** | Compare categories (horizontal bars); good for long labels |
| **Line** | Show **trend over time** / continuous sequence |
| **Pie** | Show **parts of a whole** (percent share) |
| **Scatter (XY)** | Relationship between two numeric variables |

### Column vs Bar vs Line (exam favourite)

| Point | Column | Bar | Line |
|---|---|---|---|
| Orientation | Vertical | Horizontal | Connected points |
| Main use | Compare categories | Compare categories (esp. many/long names) | Trends over time |
| Time series | OK | Less common | Best |

## 1.2 Creating a chart (typical steps)

1. Select data (including headers)  
2. Insert → Charts → choose type (Column / Line / Pie / Bar / Scatter)  
3. Add Chart Title, Axis Titles, Legend  
4. Switch 2D ↔ 3D from chart styles / chart type  

```
Month   Sales
Jan     12000
Feb     15000
Mar     11000
Apr     18000
```

- Column/Bar: compare monthly sales  
- Line: sales trend Jan→Apr  
- Pie: share of each month in total (if meaningful)  

---

# 2. Formulas and Functions

All formulas start with `=`.

## 2.1 Basic statistical / aggregate functions

Assume marks in `B2:B11`.

| Function | Example | Meaning |
|---|---|---|
| SUM | `=SUM(B2:B11)` | Total |
| AVERAGE | `=AVERAGE(B2:B11)` | Mean |
| COUNT | `=COUNT(B2:B11)` | Count of numeric cells |
| MAX | `=MAX(B2:B11)` | Largest |
| MIN | `=MIN(B2:B11)` | Smallest |
| STDEV / STDEV.S | `=STDEV(B2:B11)` | Standard deviation (sample) |

> In newer Excel: `STDEV.S` (sample), `STDEV.P` (population). Calc may use `STDEV`.

## 2.2 SUMIF

Adds cells that meet a condition.

```
=SUMIF(A2:A11, "BCA", B2:B11)
```

→ Sum of marks in `B2:B11` where course in `A2:A11` is BCA.

## 2.3 PMT — Loan payment

Calculates installment for a loan.

```
=PMT(rate, nper, pv)
```

| Argument | Meaning |
|---|---|
| rate | Interest rate **per period** |
| nper | Number of periods |
| pv | Present value (loan amount) — usually negative for outgoing convention |

**Example:** Loan ₹1,00,000, 12% annual, 5 years, monthly payment:

```
=PMT(12%/12, 5*12, -100000)
```

---

# 3. Logical Functions

| Function | Meaning | Example |
|---|---|---|
| IF | Conditional result | `=IF(B2>=40,"Pass","Fail")` |
| AND | True if all true | `=AND(B2>=40, C2>=40)` |
| OR | True if any true | `=OR(B2>=75, C2>=75)` |
| NOT | Reverse logic | `=NOT(A2="Yes")` |
| TRUE / FALSE | Boolean constants | used in formulas/tests |

### Nested IF example (grades)

```
=IF(B2>=75,"A",IF(B2>=60,"B",IF(B2>=40,"C","F")))
```

### IF with AND

```
=IF(AND(B2>=40, C2>=40), "Pass", "Fail")
```

---

# 4. Date and Time Functions

| Function | Purpose | Example |
|---|---|---|
| DATE | Create date from Y,M,D | `=DATE(2026,8,2)` |
| DAY | Day number from date | `=DAY(A1)` |
| MONTH | Month number | `=MONTH(A1)` |
| TIME | Create time | `=TIME(14,30,0)` |
| NOW | Current date + time | `=NOW()` |
| HOUR | Hour part | `=HOUR(NOW())` |
| MINUTE | Minute part | `=MINUTE(A1)` |
| SECOND | Second part | `=SECOND(A1)` |
| DAYS360 | Days between dates (360-day year) | `=DAYS360(A1,B1)` |
| WEEKDAY | Day of week number | `=WEEKDAY(A1)` |

**WEEKDAY:** often returns 1=Sunday … 7=Saturday (depends on return_type argument).

```
=WEEKDAY(DATE(2026,8,2), 2)   // option: Monday=1 style
```

---

# 5. Data Tools — Sort, Filter, Text to Columns, Remove Duplicates, Consolidate

## 5.1 Sort data

Data → Sort  
- Sort by one or more columns (A→Z / Z→A, smallest→largest)  
- Example: Sort students by Marks descending  

## 5.2 Filter data

Data → Filter (AutoFilter arrows on headers)  
- Show only rows matching criteria (e.g., Course = BCA, Marks > 70)  

## 5.3 Text to Columns

Split one column into multiple using delimiter.

Example: `Asha Patel` in one cell → First / Last name  
Data → Text to Columns → Delimited → Space/Comma  

## 5.4 Remove Duplicates

Data → Remove Duplicates  
- Deletes repeated rows based on selected columns  

## 5.5 Consolidate data

Combine values from multiple ranges/sheets using:

| Function option | Result |
|---|---|
| Sum | Total |
| Count | Count of values |
| Max | Maximum |
| Min | Minimum |
| Average | Mean |

Typical: Data → Consolidate → choose function → add references from sheets.

Example: Total sales from Jan, Feb, Mar sheets into Summary sheet.

---

# 6. Summary & Exercises

### Formula cheat sheet

```
=SUM(A1:A10)
=AVERAGE(A1:A10)
=COUNT(A1:A10)
=MAX(A1:A10)
=MIN(A1:A10)
=SUMIF(A1:A10,"BCA",B1:B10)
=STDEV(B1:B10)
=PMT(10%/12,60,-200000)
=IF(B1>=40,"Pass","Fail")
=AND(B1>=40,C1>=40)
=NOW()
=MONTH(A1)
```

### Lab-style exercises

1. Enter student data and compute SUM, AVERAGE, MAX, MIN, COUNT, STDEV.  
2. Use SUMIF for total marks of one course.  
3. Calculate EMI using PMT.  
4. Create Column, Line, Pie, Bar, and Scatter charts from suitable data.  
5. Apply Sort and Filter; remove duplicate emails.  
6. Use DATE/DAY/MONTH/WEEKDAY/NOW on a date column.  
7. Consolidate monthly totals into one sheet.  

### Exam questions

1. Difference among column, bar, and line charts.  
2. Explain SUMIF and PMT with examples.  
3. Write IF formula for Pass/Fail.  
4. What is Filter? What is Remove Duplicates?  
5. Explain ANY four date functions.  

---

**Previous:** [Unit 1 — Worksheet](Unit1-Concepts-of-Worksheet.md)  
**Next:** [Unit 3 — Concepts of Database](Unit3-Concepts-of-Database.md)
