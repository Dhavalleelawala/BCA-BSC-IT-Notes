# Unit 4: Excel Automation & Interactive Worksheets I (Macros)

**Subject:** Advance Spreadsheets Tools  
**Course:** BCA / B.Sc. (IT) — Semester 3  
**Hours:** 6 | **Weightage:** 20%

---

## Learning Outcomes

- Explain what a Macro is and why it is used  
- Enable Developer tab  
- Record, run, edit, and delete macros  
- Assign macro to a command button  
- Create custom macro button on Quick Access Toolbar  
- Save workbooks as macro-enabled files (`.xlsm`)  

---

# 1. Introduction to Macros

## 1.1 Definition

> **Macro:** A set of recorded instructions (VBA code) that automates repetitive tasks in Excel with one click or shortcut.

Example tasks:

- Format report daily  
- Clear entry form  
- Sort + filter + print in one action  
- Copy data from entry sheet to database sheet  

## 1.2 Advantages

1. Saves time  
2. Reduces human errors  
3. Standardizes repeated processes  
4. Can be assigned to buttons for non-technical users  
5. Foundation for VBA programming (Unit 5)

## 1.3 Important File Type

| Extension | Meaning |
|---|---|
| `.xlsx` | Normal workbook (macros not saved) |
| `.xlsm` | **Macro-enabled workbook** (required) |
| `.xltm` | Macro-enabled template |

> Always Save As → **Excel Macro-Enabled Workbook (*.xlsm)**

---

# 2. Enable Developer Tab

Macros tools are on **Developer** tab (hidden by default).

Steps:

1. File → Options → Customize Ribbon  
2. Right side: check **Developer**  
3. OK  

Developer tab includes: Visual Basic, Macros, Record Macro, Add-ins, Insert (Form/ActiveX controls), etc.

---

# 3. Macro Security Settings

File → Options → Trust Center → Trust Center Settings → **Macro Settings**

Common options:

- Disable all macros without notification  
- Disable all macros with notification (**recommended for students**)  
- Enable all macros (not safe for unknown files)  
- Disable all macros except digitally signed macros  

When opening `.xlsm`, click **Enable Content** if you trust the file.

---

# 4. Recording a Macro

## 4.1 Steps to Record

1. Developer → **Record Macro**  
   (or View → Macros → Record Macro)  
2. Fill dialog:

| Field | Example |
|---|---|
| Macro name | `FormatReport` (no spaces) |
| Shortcut key | Ctrl + Shift + R (optional) |
| Store macro in | This Workbook |
| Description | Formats header and applies filter |

3. Click OK → perform actions carefully  
4. Developer → **Stop Recording**

### Naming rules

- Must start with letter  
- No spaces (use `_`)  
- No special characters  
- Not a reserved name like cell reference style conflicts  

Valid: `ClearForm`, `Sort_By_Name`  
Invalid: `1macro`, `My Macro`

## 4.2 Absolute vs Relative Recording

Developer → **Use Relative References** (toggle)

| Mode | Behavior |
|---|---|
| Absolute (default) | Always acts on same cells recorded (e.g., A1) |
| Relative | Acts relative to active cell position |

Use Relative when macro should work from any starting cell.

---

# 5. Running a Macro

Ways to run:

1. Developer → Macros → select → **Run**  
2. Assigned keyboard shortcut  
3. Command button / shape click  
4. QAT custom button  
5. Visual Basic → Run (F5)

---

# 6. Editing / Viewing Macro Code

1. Developer → Macros → select → **Edit**  
   OR Developer → Visual Basic  
2. Opens VBA Editor (`Alt + F11`)  
3. Code is inside Module (e.g., `Module1`)

### Sample recorded code look

```vb
Sub FormatReport()
    Rows("1:1").Font.Bold = True
    Range("A1").CurrentRegion.Select
    Selection.AutoFilter
End Sub
```

Students should recognize:

- `Sub ... End Sub` = macro procedure  
- `Range("A1")` = cell reference  
- Actions recorded as VBA statements  

(Detailed VBA coding continues in Unit 5.)

---

# 7. Deleting a Macro

Developer → Macros → select macro → **Delete**

Also remove unused buttons linked to deleted macros.

---

# 8. Assign Macro to a Command Button

## 8.1 Form Control Button (Recommended for beginners)

1. Developer → Insert → **Button (Form Control)**  
2. Draw button on sheet  
3. Assign Macro dialog appears → choose macro → OK  
4. Edit button text (e.g., “Generate Report”)  
5. Click button to run  

Right-click button → Assign Macro / Edit Text / Format Control

## 8.2 ActiveX Command Button

1. Developer → Insert → **Command Button (ActiveX Control)**  
2. Draw button  
3. Design Mode ON → double-click button to write VBA in click event  
4. Exit Design Mode to use  

ActiveX is more flexible but slightly more complex; Form Control is enough for most Sem-3 practicals.

## 8.3 Assign Macro to Shape

Insert shape/icon → Right-click → Assign Macro  
Useful for nicer dashboard buttons.

---

# 9. Custom Macro Button on Quick Access Toolbar

## 9.1 Steps

1. File → Options → **Quick Access Toolbar**  
2. Choose commands from: **Macros**  
3. Select your macro → Add  
4. Click Modify → choose icon & display name  
5. OK  

Now macro runs from QAT on top of Excel.

## 9.2 Why Useful?

- Available across sheets  
- One-click for frequent automation  
- Looks professional for demos/viva  

---

# 10. Practical Macro Examples for Class

## Example A: Clear Entry Form

Record steps:

1. Select input range  
2. Clear Contents  
3. Select first input cell  

Button text: **Clear Form**

## Example B: Sort Data by Name

Record:

1. Select table  
2. Data → Sort by Name A→Z  

## Example C: Print Dashboard

Record:

1. Go to Dashboard sheet  
2. Set print area / print preview actions (careful)  
3. Or simply activate sheet and call print dialog in VBA later  

## Example D: Copy Entry to Records

Record carefully:

1. Copy entry row  
2. Go to next empty row on Data sheet  
3. Paste values  
4. Return to entry sheet and clear inputs  

> For reliability, Unit 5 VBA is better than pure recording for “next empty row” logic.

---

# 11. Best Practices

1. Plan steps before recording  
2. Use clear macro names + description  
3. Keep macros small and single-purpose  
4. Save as `.xlsm` frequently  
5. Test on sample data first  
6. Avoid recording unnecessary sheet scrolling  
7. Prefer Relative References when needed  
8. Do not enable macros from unknown emails  

---

# Lab Exercises (Unit 4)

1. Enable Developer tab and set macro security to “with notification”.  
2. Record macro `BoldHeader` that bolds row 1 and applies filter.  
3. Assign Ctrl + Shift + B shortcut.  
4. Create Form Control button “Format Sheet” linked to macro.  
5. Add same macro to Quick Access Toolbar with custom icon.  
6. Record `ClearInputs` macro for a registration form range.  
7. Save workbook as `.xlsm` and reopen with Enable Content.  
8. Open VBA editor and identify your recorded `Sub`.  

---

# Exam Practice Questions — Unit 4

## Short (2–5 marks)

1. What is a Macro? Give two uses.  
2. Which file format stores macros?  
3. How do you enable Developer tab?  
4. Write steps to record and stop a macro.  
5. Differentiate absolute and relative macro recording.  
6. How can you run a macro? List three ways.  
7. How do you assign a macro to a command button?  
8. How do you add a macro button to Quick Access Toolbar?  
9. What is macro security? Why is it needed?  
10. Write naming rules for macros.  

## Long (8–12 marks)

1. Explain macros in Excel: meaning, advantages, recording, running, and saving.  
2. Explain step-by-step: record macro, assign to command button, and add to QAT.  
3. Explain absolute vs relative references in macros with practical example.  
4. Write a practical case (Attendance / Billing) where macros improve productivity.  

## Practical Exam Tasks

1. Record a macro that formats a marksheet header and sorts by Total descending; assign to button.  
2. Create “Clear Form” and “Save Record” recorded macros (basic) with two buttons.  
3. Add both macros to QAT and demonstrate.  

---

# Viva Quick Answers

- Macro = automated recorded steps  
- Store in `.xlsm`  
- Record from Developer tab  
- Button → Assign Macro  
- QAT → Options → Macros  
- Alt + F11 = VBA Editor  

---

**End of Unit 4**
