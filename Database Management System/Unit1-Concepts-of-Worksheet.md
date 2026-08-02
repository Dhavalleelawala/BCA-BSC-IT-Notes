# Unit 1: Concepts of Worksheet

**Course:** Database Management System (006301109) — Semester 1  
**Hours:** 4 | **Weightage:** 14%  
**Level:** Beginner  

---

## Table of Contents

1. [Fundamentals of Worksheet](#1-fundamentals-of-worksheet)
2. [Rows, Columns, Cells — Insert, Delete, Format](#2-rows-columns-cells--insert-delete-format)
3. [Cell Size, Rename, Protect, Lock](#3-cell-size-rename-protect-lock)
4. [Editing and Formatting Tools](#4-editing-and-formatting-tools)
5. [Number Formats](#5-number-formats)
6. [Pictures, Shapes, Text Box, Header & Footer](#6-pictures-shapes-text-box-header--footer)
7. [Symbols, Save, CSV](#7-symbols-save-csv)
8. [Spell Check, Protect, Linking Sheets](#8-spell-check-protect-linking-sheets)
9. [Print, Split, Hide, Freeze Panes](#9-print-split-hide-freeze-panes)
10. [Summary & Exercises](#10-summary--exercises)

---

## Learning Outcomes

- Create workbooks/worksheets and work with cell addresses  
- Format cells, rows, columns; protect sheets and lock cells  
- Insert pictures, shapes, headers/footers  
- Save as CSV; print and freeze panes  

---

# 1. Fundamentals of Worksheet

A **spreadsheet** is an application for storing data in rows and columns and performing calculations.

| Term | Meaning |
|---|---|
| **Workbook** | Entire spreadsheet file (e.g., `Marks.xlsx`) |
| **Worksheet** | Single sheet/tab inside a workbook (Sheet1, Sheet2…) |
| **Cell** | Intersection of a row and a column |
| **Cell address** | Column letter + row number (e.g., `A1`, `B12`) |
| **Formula bar** | Bar showing/editing cell content or formula |
| **Active cell** | Currently selected cell |

```
     A          B          C
1   Name       Marks      Grade     ← Row 1
2   Asha        85         A        ← Cell B2 = 85
3   Ravi        70         B
```

### Adding a worksheet

- Excel: Home → Insert → Insert Sheet / `+` near sheet tabs  
- Calc: Insert → Sheet  
- Right-click sheet tab → Insert / Move or Copy  

---

# 2. Rows, Columns, Cells — Insert, Delete, Format

| Action | How (typical) |
|---|---|
| Insert row | Right-click row number → Insert |
| Insert column | Right-click column letter → Insert |
| Delete row/column | Right-click → Delete |
| Format cells | Right-click cell → Format Cells (Number, Alignment, Font, Border, Fill, Protection) |

### Selecting ranges

- Single cell: click `A1`  
- Range: `A1:C10`  
- Entire column: click `A`  
- Entire row: click `1`  

---

# 3. Cell Size, Rename, Protect, Lock

## Row height & column width

- Drag boundary between row numbers / column letters  
- Or: Format → Row Height / Column Width  

## Rename sheet

- Double-click sheet tab → type new name (e.g., `Students`)  
- Or right-click tab → Rename  

## Protect sheet & lock cells

1. By default cells are **Locked** (takes effect only after Protect Sheet)  
2. To allow editing some cells: Format Cells → Protection → uncheck Locked  
3. Review → Protect Sheet → set password (optional)  

> Locked cells become read-only only **after** sheet protection is turned on.

---

# 4. Editing and Formatting Tools

| Tool | Purpose |
|---|---|
| **Cut** | Remove and place on clipboard |
| **Copy** | Duplicate to clipboard |
| **Paste** | Insert clipboard content |
| **Paste Special** | Paste only values / formulas / formats / etc. |
| **Format Painter** | Copy formatting from one cell to another |
| **Font size / face** | Change text size and font family |
| **Fill color** | Cell background colour |
| **Font color** | Text colour |
| **Alignment** | Left / Center / Right / Top / Middle / Bottom |
| **Indent** | Increase/decrease text indent inside cell |

### Paste Special uses

- Paste **Values** only (remove formulas)  
- Paste **Formats** only  
- Transpose (rows ↔ columns) in Excel  

---

# 5. Number Formats

| Format | Use |
|---|---|
| Number | General numeric display |
| Percent style `%` | Shows 0.25 as 25% |
| Comma style | Thousand separators (1,000) |
| Increase/Decrease decimal | More or fewer digits after decimal |

Examples:

- `0.85` → Percent → `85%`  
- `1234.5` → Comma style → `1,234.50` (depending on locale)  

---

# 6. Pictures, Shapes, Text Box, Header & Footer

| Object | Insert via (typical) |
|---|---|
| Picture | Insert → Pictures |
| Shapes | Insert → Shapes (rectangle, arrow…) |
| Text Box | Insert → Text Box |
| Header & Footer | Insert → Header & Footer / Page Layout view |

### Header & Footer uses

- Page number, date, file name, college name  
- Different first page / odd-even headers (advanced)  

---

# 7. Symbols, Save, CSV

## Symbols

Insert → Symbol (©, ₹, °, Greek letters, etc.)

## Save / Save As

| Command | Purpose |
|---|---|
| **Save** | Save to current file |
| **Save As** | Save with new name/location/format |

## Save as CSV

**CSV** = Comma Separated Values (plain text; opens in Notepad/DB tools)

1. File → Save As  
2. Choose type: **CSV (Comma delimited) (*.csv)**  
3. Note: only **active sheet** is typically saved; formatting/formulas may be lost (values kept)

---

# 8. Spell Check, Protect, Linking Sheets

## Spell check

Review → Spelling (or F7 in Excel)

## Protect workbook

Protects workbook **structure** (cannot insert/delete/rename/move sheets easily) — different from Protect Sheet.

## Linking spreadsheets

Reference another sheet/cell:

```
=Sheet2!A1
='Student Data'!B2
```

Across workbooks (Excel example):

```
=[Marks.xlsx]Sheet1!A1
```

---

# 9. Print, Split, Hide, Freeze Panes

| Feature | Purpose |
|---|---|
| **Print** | Print dialog with settings |
| **Quick Print** | Print with default settings |
| **Print Preview** | See how page will look |
| **Split** | Divide window into panes that scroll separately |
| **Hide** | Hide rows/columns/sheets |
| **Freeze Panes** | Keep header rows/columns visible while scrolling |

### Freeze Panes tips

- Freeze top row: View → Freeze Top Row  
- Freeze first column: Freeze First Column  
- Freeze up to active cell: select cell below/right of headers → Freeze Panes  

---

# 10. Summary & Exercises

### Cheat sheet

| Task | Key idea |
|---|---|
| Address | `A1` |
| Formula bar | Edit formulas/values |
| Protect | Lock cells + Protect Sheet |
| CSV | Text file for data exchange |
| Freeze | Keep headers visible |

### Exercises

1. Create workbook `College.xlsx` with sheets: Students, Marks, Summary.  
2. Enter 10 student names and marks; format header row (bold, fill).  
3. Set row height and column widths appropriately.  
4. Insert college logo picture and a header with page number.  
5. Protect the Marks sheet; allow only one input column unlocked.  
6. Save a copy as `students.csv`.  
7. Freeze top row and print preview the sheet.  

### Exam short questions

1. Workbook vs Worksheet  
2. What is cell address and formula bar?  
3. What is Paste Special?  
4. What is CSV? Why use it?  
5. Protect Sheet vs Protect Workbook  
6. What are Freeze Panes?  

---

**Next:** [Unit 2 — Formulas, Charts and Data](Unit2-Formulas-Charts-and-Data.md)
