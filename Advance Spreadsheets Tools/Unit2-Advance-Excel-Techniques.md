# Unit 2: Advance Excel Techniques

**Subject:** Advance Spreadsheets Tools  
**Course:** BCA / B.Sc. (IT) — Semester 3  
**Hours:** 6 | **Weightage:** 20%

---

## Learning Outcomes

- Write IF, AND, OR, nested IF formulas  
- Use SUMIF/SUMIFS, COUNTIF/COUNTIFS, Date & Time functions  
- Apply Data Validation and create dropdown lists  
- Build Attendance, Marksheet, Inventory, Billing & EMI sheets  
- Use VLOOKUP, HLOOKUP, INDEX + MATCH  
- Apply Conditional Formatting  

---

# 1. Advance Formulas & Functions

## 1.1 IF Function

> **Syntax:** `=IF(condition, value_if_true, value_if_false)`

```
=IF(B2>=35,"Pass","Fail")
```

### Nested IF

```
=IF(B2>=90,"A+",IF(B2>=75,"A",IF(B2>=60,"B",IF(B2>=35,"C","F"))))
```

---

## 1.2 IF with AND / OR

### AND — all conditions true

```
=IF(AND(B2>=35,C2>=35),"Pass","Fail")
```

### OR — any one true

```
=IF(OR(B2="Yes",C2="Yes"),"Eligible","Not Eligible")
```

| Function | Meaning |
|---|---|
| AND | TRUE only if all are TRUE |
| OR | TRUE if at least one is TRUE |
| NOT | Reverses TRUE/FALSE |

---

## 1.3 SUMIF and SUMIFS

### SUMIF — one condition

```
=SUMIF(range, criteria, [sum_range])
=SUMIF(A2:A20,"Maths",C2:C20)
```

Sums marks in C where subject in A is Maths.

### SUMIFS — multiple conditions

```
=SUMIFS(sum_range, criteria_range1, criteria1, ...)
=SUMIFS(D2:D100,A2:A100,"FYBCA",B2:B100,"Male")
```

---

## 1.4 COUNTIF and COUNTIFS

### COUNTIF

```
=COUNTIF(B2:B50,"Present")
=COUNTIF(C2:C50,">=35")
```

### COUNTIFS

```
=COUNTIFS(A2:A50,"FYBCA",B2:B50,"Present")
```

Related:

```
=COUNT(A2:A50)      ' counts numbers only
=COUNTA(A2:A50)     ' counts non-empty
=COUNTBLANK(A2:A50) ' counts blanks
```

---

## 1.5 Date & Time Functions

| Function | Example | Result idea |
|---|---|---|
| TODAY() | `=TODAY()` | Current date |
| NOW() | `=NOW()` | Date + time |
| DATE | `=DATE(2026,7,29)` | Make date |
| YEAR/MONTH/DAY | `=YEAR(A1)` | Extract part |
| EDATE | `=EDATE(A1,6)` | Date after 6 months |
| EOMONTH | `=EOMONTH(A1,0)` | Month end |
| NETWORKDAYS | `=NETWORKDAYS(A1,B1)` | Working days |
| DATEDIF | `=DATEDIF(A1,B1,"Y")` | Age in years |
| TEXT | `=TEXT(A1,"DD-MMM-YYYY")` | Format as text |

### Age example

```
=DATEDIF(B2,TODAY(),"Y")
```

### EMI due date example

```
=EDATE(StartDate, InstallmentNo)
```

---

# 2. Data Validation & Listing

## 2.1 What is Data Validation?

> Restricts type of data entered in a cell (whole number, list, date, custom formula, etc.).

Steps:

1. Select cells  
2. Data → Data Validation  
3. Choose Allow (List / Whole number / Decimal / Date / Text length / Custom)  
4. Set criteria → OK  

## 2.2 Dropdown List

Allow = **List**  
Source = `Present,Absent` or `=$H$2:$H$10`

Useful for: Gender, Course, Status, City, Category.

## 2.3 Other Validation Examples

- Marks between 0 and 100  
- Mobile number length = 10  
- Date not in future  
- Prevent duplicates (custom formula)

### Practice tip

Always set Input Message + Error Alert for student projects.

---

# 3. Practical Mini Systems

## 3.1 Student Attendance Sheet

### Suggested columns

Date | Roll No | Name | Status (Present/Absent) | Remark

### Useful formulas

```
=COUNTIF(D2:D32,"Present")     ' days present for a student block
=COUNTIF(D:D,"Absent")
=IF(D2="Present",1,0)
```

### Features to include

- Dropdown for Present/Absent  
- Conditional formatting: Present=Green, Absent=Red  
- Monthly present count & percentage  

```
Attendance % = Present / Total Working Days
```

---

## 3.2 Marksheet

### Columns

Roll | Name | Sub1 | Sub2 | Sub3 | Total | Percentage | Grade | Result

### Formulas

```
=SUM(C2:E2)                 ' Total
=AVERAGE(C2:E2)             ' OR Total/3
=IF(F2>=35,"Pass","Fail")   ' if out of pass logic on total/each subject
```

Grade nested IF example:

```
=IF(G2>=90,"O",IF(G2>=75,"A",IF(G2>=60,"B",IF(G2>=50,"C",IF(G2>=35,"D","F")))))
```

Protect formula cells; unlock marks entry cells.

---

## 3.3 Inventory Management System

### Columns

Item Code | Item Name | Category | Opening Qty | Inward | Outward | Closing Qty | Reorder Level | Status

```
Closing Qty = Opening + Inward - Outward
=IF(G2<=H2,"Reorder","OK")
```

Add:

- Dropdown for Category  
- Conditional formatting for Reorder  
- SUMIF for stock by category  

---

## 3.4 Billing System

### Columns

Bill No | Date | Item | Qty | Rate | Amount | Tax % | Tax Amt | Net Amount

```
Amount     = Qty * Rate
Tax Amt    = Amount * Tax%/100
Net Amount = Amount + Tax Amt
Grand Total = SUM(Net Amount column)
```

Add Invoice header: Customer name, Bill date (`=TODAY()`), Invoice number.

---

## 3.5 EMI Calculator

### Excel PMT function

```
=PMT(rate, nper, pv)
```

- rate = monthly interest rate (annual%/12)  
- nper = number of months  
- pv = loan amount (as negative or interpret sign)

Example:

Loan = 500000, Annual interest = 10%, Tenure = 5 years

```
=PMT(10%/12, 5*12, 500000)
```

### Simple EMI formula (concept)

```
EMI = [P × R × (1+R)^N] / [(1+R)^N − 1]
```

Where R = monthly rate, N = months, P = principal.

Create inputs: Principal, Rate, Tenure → output EMI, Total Payment, Total Interest.

---

# 4. VLOOKUP & HLOOKUP

## 4.1 VLOOKUP (Vertical Lookup)

> Searches a value in the **first column** of a range and returns a value from another column in the same row.

```
=VLOOKUP(lookup_value, table_array, col_index_num, [range_lookup])
```

- `range_lookup` = FALSE / 0 → exact match (recommended for codes/IDs)  
- TRUE / 1 → approximate match (sorted data)

### Example

Student table A2:D100 = Roll, Name, Course, Fees

```
=VLOOKUP(G2,A2:D100,2,FALSE)   ' Name for roll in G2
=VLOOKUP(G2,A2:D100,4,FALSE)   ' Fees
```

### Limitations of VLOOKUP

1. Lookup column must be leftmost  
2. Cannot look left  
3. Breaks if columns inserted (column index hard-coded)  

---

## 4.2 HLOOKUP (Horizontal Lookup)

> Searches in the **first row**, returns value from a lower row.

```
=HLOOKUP(lookup_value, table_array, row_index_num, [range_lookup])
```

Useful when months are in a row header.

---

# 5. INDEX & MATCH

## 5.1 Why INDEX + MATCH?

More flexible than VLOOKUP:

- Can lookup left  
- Safer when columns move  
- Powerful two-way lookups  

### MATCH — finds position

```
=MATCH(lookup_value, lookup_array, 0)   ' exact
```

### INDEX — returns value at position

```
=INDEX(return_range, row_num, [col_num])
```

### Combined

```
=INDEX(C2:C100, MATCH(G2, A2:A100, 0))
```

Meaning: Find G2 in column A, return corresponding value from column C.

### Two-way lookup (matrix)

```
=INDEX(data, MATCH(rowHeader, rowHeaders,0), MATCH(colHeader, colHeaders,0))
```

---

# 6. Conditional Formatting

## 6.1 Definition

> Automatically changes cell appearance based on rules/values.

Home → Conditional Formatting

## 6.2 Common Rules

1. Highlight Cell Rules → Greater Than / Less Than / Between / Text that Contains  
2. Top/Bottom Rules  
3. Data Bars / Color Scales / Icon Sets  
4. New Rule → Use formula  

### Examples

- Marks < 35 → Red fill  
- Attendance = "Absent" → Red text  
- Top 10 scorers → Green  
- Duplicate values highlight  

### Formula rule example

Select range → New Rule → Formula:

```
=$E2="Fail"
```

Format with red fill.

---

# Lab Exercises (Unit 2)

1. Create marksheet with Total, %, Grade, Pass/Fail using IF/AND.  
2. Attendance sheet with dropdown + COUNTIF present days.  
3. Inventory with closing stock & reorder alert.  
4. Billing invoice with tax and grand total.  
5. EMI calculator using PMT.  
6. VLOOKUP to fetch student name/fees from master list.  
7. INDEX-MATCH alternative to VLOOKUP.  
8. Conditional formatting for Fail/Absent/Reorder.  

---

# Exam Practice Questions — Unit 2

## Short (2–5 marks)

1. Explain IF and nested IF with example.  
2. Differentiate SUMIF and SUMIFS.  
3. Write COUNTIF formula to count “Present”.  
4. Explain any four Date functions.  
5. What is Data Validation? How to create dropdown list?  
6. Explain VLOOKUP syntax with example.  
7. Differentiate VLOOKUP and HLOOKUP.  
8. What is INDEX-MATCH? Why preferred over VLOOKUP?  
9. What is Conditional Formatting? Give two examples.  
10. Write EMI/PMT formula explanation.  

## Long (8–12 marks)

1. Explain advance formulas IF, AND, SUMIF/SUMIFS, COUNTIF/COUNTIFS with examples.  
2. Design and explain Student Marksheet system with formulas and protection.  
3. Explain VLOOKUP, HLOOKUP, INDEX-MATCH with comparison.  
4. Explain Data Validation and Conditional Formatting with attendance/inventory examples.  
5. Explain Billing and EMI calculator design in Excel.  

## Practical Tasks

1. Build complete Marksheet dashboard formulas.  
2. Create Inventory file with category-wise SUMIF stock value.  
3. Use VLOOKUP + Conditional Formatting in one workbook.  

---

# Formula Cheat Sheet

```
=IF(AND(B2>=35,C2>=35),"Pass","Fail")
=SUMIF(A:A,"FY",D:D)
=SUMIFS(D:D,A:A,"FY",B:B,"Male")
=COUNTIF(C:C,"Present")
=COUNTIFS(A:A,"FY",C:C,"Absent")
=VLOOKUP(G2,A:D,2,FALSE)
=INDEX(C:C,MATCH(G2,A:A,0))
=PMT(10%/12,60,500000)
=DATEDIF(B2,TODAY(),"Y")
```

---

**End of Unit 2**
