# Unit 1: Introduction to Advance Spreadsheets

**Subject:** Advance Spreadsheets Tools  
**Course:** BCA / B.Sc. (IT) — Semester 3  
**Hours:** 6 | **Weightage:** 20%

---

## Learning Outcomes

Students will be able to:

- Use Excel templates and customize Ribbon / QAT  
- Link worksheets and create hyperlinks  
- Use important shortcut keys and protect worksheets  
- Integrate Excel with Word and PowerPoint  
- Explain Google Spreadsheet features  
- Configure print options and page setup  

---

# 1. Templates

## 1.1 What is a Template?

> **Definition:**  
> A **template** is a pre-designed Excel workbook with ready formatting, formulas, and layout that can be reused for similar tasks.

Examples: Invoice, Attendance, Budget, Calendar, Marksheet.

## 1.2 Why Use Templates?

1. Saves time  
2. Gives professional look  
3. Reduces formatting errors  
4. Standardizes office documents  

## 1.3 How to Use a Template (Excel)

1. File → New  
2. Search template (e.g., “Invoice”, “Budget”)  
3. Click Create / Download  
4. Edit data and Save As your own file  

## 1.4 Create Your Own Template

1. Design workbook (headers, formulas, formatting)  
2. File → Save As  
3. Save as type: **Excel Template (*.xltx)**  
4. Next time open from Personal templates  

### Practice

Create a simple **Student Marksheet Template** with columns: Roll No, Name, Sub1, Sub2, Sub3, Total, Percentage, Grade.

---

# 2. Customized Ribbon & Quick Access Toolbar

## 2.1 Ribbon

The **Ribbon** is the top menu area containing tabs like Home, Insert, Page Layout, Formulas, Data, Review, View.

### Customize Ribbon

1. File → Options → **Customize Ribbon**  
2. Create new tab / new group  
3. Add frequently used commands  
4. Click OK  

Example: Create tab **“My Tools”** with Sort, Filter, PivotTable, Protect Sheet.

## 2.2 Quick Access Toolbar (QAT)

> **QAT** is the small toolbar (usually top-left) for one-click access to favorite commands.

Default buttons often include: Save, Undo, Redo.

### Customize QAT

1. Click dropdown arrow on QAT → More Commands  
   **OR** File → Options → Quick Access Toolbar  
2. Add commands (e.g., Print Preview, Freeze Panes, Format Painter)  
3. Optionally place QAT **Below the Ribbon**

### Practice

Add these to QAT: Freeze Panes, Sort Ascending, Filter, Camera (optional), Print Preview.

---

# 3. Linking Between Worksheets

## 3.1 Why Link Sheets?

To avoid retyping data and keep values automatically updated across sheets.

Example:

- Sheet1 = Marks entry  
- Sheet2 = Result summary linked from Sheet1  

## 3.2 Create Formula Link

On Sheet2 cell A1 type:

```
=Sheet1!A1
```

Or:

1. Type `=` in destination cell  
2. Go to source sheet  
3. Click source cell  
4. Press Enter  

### 3-D Reference (same cell across sheets)

```
=SUM(Jan:Mar!B2)
```

Adds B2 from sheets Jan through Mar.

## 3.3 Link Between Workbooks

```
=[Book1.xlsx]Sheet1!A1
```

Keep source workbook path correct; if moved, links may break.

### Practice

Create workbook with sheets: Attendance, Marks, Summary.  
In Summary, show Total Present and Average Marks using links.

---

# 4. Hyperlinks in Excel

## 4.1 Definition

> A **hyperlink** is a clickable link that opens a webpage, file, email, or another location in the workbook.

## 4.2 Insert Hyperlink

1. Select cell  
2. Insert → Link **OR** Ctrl + K  
3. Choose:
   - Existing File or Web Page  
   - Place in This Document  
   - Email Address  
4. OK  

### Examples

- Link to website: `https://www.google.com`  
- Link to Sheet2 cell A1  
- Link to PDF notes file  

### Edit / Remove

Right-click → Edit Hyperlink / Remove Hyperlink

### Practice

In Index sheet, create menu links: Attendance | Marks | Fees | Dashboard.

---

# 5. Shortcut Keys (Important for Exams & Speed)

| Shortcut | Action |
|---|---|
| Ctrl + N | New workbook |
| Ctrl + O | Open |
| Ctrl + S | Save |
| Ctrl + P | Print |
| Ctrl + C / X / V | Copy / Cut / Paste |
| Ctrl + Z / Y | Undo / Redo |
| Ctrl + B / I / U | Bold / Italic / Underline |
| Ctrl + Arrow | Jump to edge of data |
| Ctrl + Space | Select column |
| Shift + Space | Select row |
| Ctrl + Shift + L | Toggle Filter |
| Ctrl + T | Create Table |
| Ctrl + ; | Insert current date |
| Ctrl + Shift + ; | Insert current time |
| Ctrl + ` | Show formulas |
| Ctrl + Home | Go to A1 |
| F2 | Edit cell |
| F4 | Absolute reference toggle ($A$1) |
| Alt + = | AutoSum |
| Ctrl + K | Insert hyperlink |
| Ctrl + 1 | Format Cells |

### Practice

Without mouse, create a small table, apply filter, AutoSum, and save.

---

# 6. Worksheet Protection

## 6.1 Why Protect?

To prevent accidental or unauthorized changes to formulas and structure.

## 6.2 Protect Worksheet

1. Review → **Protect Sheet**  
2. Set password (optional but recommended)  
3. Choose allowed actions (Select locked cells, Sort, etc.)  
4. OK  

## 6.3 Unlock Input Cells Before Protecting

By default all cells are Locked. To allow data entry in some cells:

1. Select input cells  
2. Ctrl + 1 → Protection → uncheck **Locked**  
3. Then Protect Sheet  

Result: users can edit only unlocked cells; formulas remain safe.

## 6.4 Protect Workbook Structure

Review → Protect Workbook  
Prevents insert/delete/rename/move of sheets.

## 6.5 Hide Formulas

Format Cells → Protection → Hidden + Protect Sheet  
Formulas not visible in formula bar.

### Practice

Make marksheet where only Marks columns are editable; Total/Grade locked & protected.

---

# 7. Integrating Excel with MS Word & PowerPoint

## 7.1 Excel → Word

### Method A: Copy Paste

1. Copy Excel range  
2. In Word: Paste / Paste Special  
   - Keep Source Formatting  
   - Link & Keep Source Formatting (updates when Excel changes)  
   - Picture  

### Method B: Insert Object

Word → Insert → Object → Create from File → Browse Excel file  
Optional: Link to file / Display as icon

### Use Cases

- Project report tables  
- Invoice inside letter  
- Result summary in assignment  

## 7.2 Excel → PowerPoint

1. Copy chart/table from Excel  
2. PowerPoint → Paste Special  
   - Excel Chart (linked)  
   - Picture (static)  
3. Or Insert → Chart and edit data  

### Best Practice

Use **linked charts** for presentations that must update with latest data.

### Practice

1. Create sales chart in Excel  
2. Paste linked chart into PowerPoint slide  
3. Change Excel data and refresh link  

---

# 8. Google Spreadsheet Overview & Features

## 8.1 What is Google Sheets?

> Cloud-based spreadsheet by Google, usable in browser, with real-time collaboration.

Open: [https://sheets.google.com](https://sheets.google.com)

## 8.2 Key Features

| Feature | Benefit |
|---|---|
| Cloud storage | Access anywhere |
| Real-time collaboration | Multiple users edit together |
| Auto-save | No manual save needed |
| Comments / Chat | Team discussion |
| IMPORTRANGE | Pull data from other Sheets |
| GOOGLEFINANCE / QUERY | Special web functions |
| Version history | Restore older versions |
| Share permissions | Viewer / Commenter / Editor |
| Add-ons | Extra tools |
| Offline mode | Work without internet (with setup) |

## 8.3 Excel vs Google Sheets (Exam Table)

| Point | MS Excel | Google Sheets |
|---|---|---|
| Installation | Desktop app (+Online) | Browser / App |
| Collaboration | Good (365) | Excellent real-time |
| Macros / VBA | Strong VBA | Apps Script (JS) |
| Advanced analysis | Solver, Power Pivot etc. | Improving, fewer advanced tools |
| Offline | Full | Limited |
| Cost | License / 365 | Free with Google account |

### Practice

Create shared attendance sheet in Google Sheets and share with classmate as Editor.

---

# 9. Excel Print Options and Settings

## 9.1 Basic Print

File → Print **OR** Ctrl + P

Check: Printer, Copies, Orientation, Paper size, Margins, Scaling.

## 9.2 Important Print Settings

| Setting | Purpose |
|---|---|
| Orientation | Portrait / Landscape |
| Paper Size | A4 / Letter |
| Margins | Normal / Narrow / Custom |
| Scaling | Fit Sheet on One Page |
| Print Area | Print only selected range |
| Titles (rows to repeat) | Repeat header on each page |
| Gridlines | Show/hide cell lines in print |
| Page Break Preview | Adjust page breaks visually |

## 9.3 Set Print Area

1. Select range  
2. Page Layout → Print Area → Set Print Area  

## 9.4 Repeat Header Row on Each Page

Page Layout → Print Titles → Rows to repeat at top → select header row

## 9.5 Page Breaks

View → Page Break Preview  
Drag blue lines to adjust.

## 9.6 Headers & Footers

Insert → Header & Footer  
Add page number, date, file name.

### Practice Checklist

Prepare marksheet for A4 print:

- Landscape  
- Fit to 1 page wide  
- Header row repeated  
- Page number in footer  
- Print area set  

---

# Lab Exercises (Unit 1)

1. Download/create Invoice template and customize company name.  
2. Customize Ribbon with a personal tab of 5 commands.  
3. Add 6 commands to Quick Access Toolbar.  
4. Create 3 sheets and link summary values.  
5. Create Index sheet with hyperlinks to each sheet.  
6. Protect sheet allowing only Name & Marks entry.  
7. Paste Excel chart into Word (linked) and PowerPoint.  
8. Create Google Sheet attendance and share it.  
9. Configure print settings for A4 one-page output.  

---

# Exam Practice Questions — Unit 1

## Short Questions (2–5 marks)

1. What is an Excel template? Give two examples.  
2. How do you customize the Quick Access Toolbar?  
3. What is worksheet linking? Write one example formula.  
4. How do you insert a hyperlink in Excel?  
5. List any eight Excel shortcut keys.  
6. Explain worksheet protection. Why unlock cells before protecting?  
7. How can Excel be integrated with MS Word?  
8. Write any five features of Google Spreadsheet.  
9. Differentiate Excel and Google Sheets.  
10. Explain Print Area and Print Titles.  

## Long Questions (8–12 marks)

1. Explain Templates, Ribbon customization, and QAT with steps.  
2. Explain linking worksheets, hyperlinks, and protection with practical example of student marksheet.  
3. Explain Excel integration with Word and PowerPoint.  
4. Explain Google Sheets features and compare with MS Excel.  
5. Explain Excel print options and page setup in detail.  

## Practical Exam Tasks

1. Create protected marksheet template with hyperlinks to Instructions sheet.  
2. Link monthly sheets into a Yearly Summary.  
3. Prepare printable invoice (A4, logo placeholder, page number).  

---

# Quick Revision Box

- Template = reusable workbook design (`.xltx`)  
- QAT = one-click favorite commands  
- Link formula = `=Sheet1!A1`  
- Hyperlink = Ctrl + K  
- Protect after unlocking input cells  
- Google Sheets = cloud + collaboration  
- Print Titles = repeat header rows  

---

**End of Unit 1**
