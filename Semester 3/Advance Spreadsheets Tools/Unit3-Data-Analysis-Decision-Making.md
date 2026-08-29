# Unit 3: Data Analysis & Decision Making

**Subject:** Advance Spreadsheets Tools  
**Course:** BCA / B.Sc. (IT) — Semester 3  
**Hours:** 6 | **Weightage:** 20%

---

## Learning Outcomes

- Perform What-If Analysis (Scenario, Goal Seek, Data Tables)  
- Use Solver Add-in for optimization  
- Create Pivot Tables and Advanced Filters  
- Use Slicers and interactive charts  
- Prepare basic Excel dashboards  

---

# 1. What-If Analysis

> **Definition:**  
> What-If Analysis means changing input values to see how results change — used for planning and decision making.

Excel tools:

1. Scenario Manager  
2. Goal Seek  
3. Data Tables  
4. Solver (advanced)

Path: **Data → What-If Analysis**

---

## 1.1 Scenario Manager

Save different sets of input values and switch between them.

### Example

Loan scenarios: Best Case / Normal / Worst Case interest rates.

Steps:

1. Data → What-If Analysis → Scenario Manager  
2. Add → Name scenario  
3. Select changing cells  
4. Enter values → OK  
5. Show / Summary report  

### Practice

Sales plan: Optimistic, Realistic, Pessimistic price & quantity scenarios.

---

## 1.2 Goal Seek

> Finds the **input value** needed to achieve a desired formula result.

```
Data → What-If Analysis → Goal Seek
```

### Example 1

What marks needed in Subject3 to get 60% average?

- Set cell: Percentage cell  
- To value: 60  
- By changing: Subject3 cell  

### Example 2

What sales amount needed to get profit 50000?

### Notes

- Works with **one** input variable  
- For multiple variables use Solver  

---

## 1.3 Data Tables

Shows many results of a formula by varying one or two inputs.

### One-Variable Data Table

1. List input values in a column/row  
2. Formula at top/side  
3. Data → What-If → Data Table  
4. Row input / Column input cell  

Example: EMI for interest rates 8%, 9%, 10%, 11%, 12%.

### Two-Variable Data Table

Varies two inputs (e.g., Rate and Tenure) and shows EMI matrix.

---

# 2. Solver Add-in

## 2.1 What is Solver?

> Optimization tool that finds best solution (Max/Min/Exact value) by changing multiple cells under constraints.

## 2.2 Enable Solver

1. File → Options → Add-ins  
2. Manage: Excel Add-ins → Go  
3. Check **Solver Add-in** → OK  
4. Appears under Data tab  

## 2.3 Solver Parameters

| Item | Meaning |
|---|---|
| Set Objective | Target cell (profit, cost) |
| To | Max / Min / Value Of |
| By Changing Variable Cells | Inputs Solver can change |
| Constraints | Limits (e.g., budget ≤ 100000, qty ≥ 0) |

### Example

Maximize profit from products A and B:

- Limited raw material  
- Limited labor hours  
- Non-negative production  

### Practice Idea

College fest budget allocation to maximize expected participation under cost limits.

---

# 3. Pivot Table (Basic to Useful)

## 3.1 Definition

> A **Pivot Table** summarizes large data quickly (sum, count, average) by categories without formulas.

## 3.2 Create Pivot Table

1. Select data (preferably Excel Table: Ctrl + T)  
2. Insert → PivotTable  
3. Choose location  
4. Drag fields:

| Area | Use |
|---|---|
| Rows | Categories (Course, City) |
| Columns | Sub-categories (Month, Gender) |
| Values | Numbers (Sum of Fees, Count of Students) |
| Filters | Overall filter (Year) |

## 3.3 Common Summaries

- Sum of Sales by Region  
- Count of Students by Course  
- Average Marks by Subject  
- Year-wise fee collection  

## 3.4 Pivot Tips

- Refresh after source data changes (Right-click → Refresh)  
- Use clear headers, no blank rows in source  
- Value Field Settings → Sum/Count/Average/% of total  

---

# 4. Advanced Filter

## 4.1 Normal Filter vs Advanced Filter

| AutoFilter | Advanced Filter |
|---|---|
| Simple dropdown filters | Complex criteria |
| Filter in same place | Can copy to another location |
| Limited AND/OR in one row style | Criteria range supports AND/OR |

## 4.2 Steps

1. Create **Criteria Range** with same headers  
2. Data → Advanced  
3. Select List range, Criteria range  
4. Filter in place OR Copy to another location  

### Criteria examples

AND conditions → same row  
OR conditions → different rows

```
Course   Marks
FYBCA    >60

Course
FYBCA
SYBCA
```

Second example returns FYBCA OR SYBCA.

---

# 5. Slicers

> **Slicer** is a visual filter button panel for Pivot Tables / Tables (Excel 2010+ for Pivot).

### Add Slicer

1. Click PivotTable  
2. PivotTable Analyze → Insert Slicer  
3. Choose fields (Course, Month, City)  
4. Click buttons to filter  

### Benefits

- Interactive dashboards  
- Easy for non-technical users  
- Multiple filters visually clear  

Can connect one slicer to multiple pivots (Report Connections).

---

# 6. Charts & Interactive Charts

## 6.1 Common Chart Types

| Chart | Best for |
|---|---|
| Column / Bar | Compare categories |
| Line | Trends over time |
| Pie / Doughnut | Part of whole (few categories) |
| Combo | Actual vs Target |
| Area | Cumulative trends |
| Scatter | Relationship between two measures |

Insert → Charts

## 6.2 Make Charts Dynamic / Interactive

Methods:

1. Charts based on **Pivot charts** + Slicers  
2. Charts on Excel Tables (auto expand)  
3. Form controls / dropdown to choose series (advanced)  
4. Dynamic named ranges (advanced)

### Pivot Chart

Insert → PivotChart (or from PivotTable)  
Then add slicers for interactivity.

## 6.3 Chart Formatting Tips for Dashboards

- Clear title  
- Remove clutter (extra gridlines/legend if not needed)  
- Consistent colors  
- Data labels where useful  
- Avoid 3D charts for exams/professional look  

---

# 7. Graphical Representation & Dashboard Preparation

## 7.1 What is a Dashboard?

> A single-screen visual summary of KPIs (Key Performance Indicators) using tables, pivots, charts, and slicers for quick decisions.

### Typical Student Dashboard Sections

1. Title / college logo / date (`=TODAY()`)  
2. KPI cards: Total Students, Pass %, Average Marks, Fees Collected  
3. Charts: Course-wise strength, Month-wise fees, Pass vs Fail  
4. Slicers: Course, Gender, Semester  
5. Detail pivot table  

## 7.2 Dashboard Design Steps

1. Collect clean raw data in one sheet (`Data`)  
2. Create helper calculations / Pivot sheets  
3. Design `Dashboard` sheet layout  
4. Place KPI formulas (COUNTIF, SUMIF, AVERAGEIF)  
5. Insert charts & slicers  
6. Hide raw sheets if needed; protect dashboard  

## 7.3 Sample KPI Formulas

```
=COUNTA(A2:A1000)                    ' total records
=COUNTIF(Status,"Pass")/COUNTA(Status)
=SUMIF(Month,"Jan",Fees)
=AVERAGEIF(Course,"FYBCA",Marks)
```

## 7.4 Good Practices

- One screen, no scroll if possible  
- Separate Raw Data / Pivot / Dashboard sheets  
- Use freeze panes carefully  
- Keep colors limited and meaningful  
- Update-friendly (Tables + Pivots)  

---

# Lab Exercises (Unit 3)

1. Goal Seek: required sales for target profit.  
2. One-variable data table for EMI vs interest rate.  
3. Scenario Manager for three budget cases.  
4. Enable Solver and solve a simple max-profit problem.  
5. Create Pivot Table: Course-wise student count & average marks.  
6. Advanced Filter to extract students with Marks > 70 in FYBCA.  
7. Add slicers and Pivot Chart.  
8. Build a one-page Student Result Dashboard.  

---

# Exam Practice Questions — Unit 3

## Short (2–5 marks)

1. What is What-If Analysis? List its tools.  
2. Explain Goal Seek with example.  
3. What is a Data Table?  
4. What is Solver Add-in? Where is it used?  
5. Define Pivot Table. Write steps to create it.  
6. Differentiate AutoFilter and Advanced Filter.  
7. What is a Slicer?  
8. List any four chart types and uses.  
9. What is a Dashboard in Excel?  
10. Write any four KPIs for student dashboard.  

## Long (8–12 marks)

1. Explain What-If Analysis tools: Scenario, Goal Seek, Data Tables with examples.  
2. Explain Solver Add-in: enabling, parameters, and practical example.  
3. Explain Pivot Tables, Advanced Filter, and Slicers for data analysis.  
4. Explain charts and dashboard preparation steps with layout example.  

## Practical Tasks

1. From sales data, create pivot + chart + slicer dashboard.  
2. Use Goal Seek and Data Table on EMI sheet.  
3. Prepare Result Analysis Dashboard (Pass%, course-wise chart).  

---

# Quick Revision Box

- Goal Seek = 1 input → desired output  
- Data Table = many results for varied inputs  
- Solver = multi-variable optimization  
- Pivot = summarize fast  
- Slicer = visual interactive filter  
- Dashboard = KPIs + charts + pivots on one sheet  

---

**End of Unit 3**
