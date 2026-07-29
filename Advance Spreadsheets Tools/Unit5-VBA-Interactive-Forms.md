# Unit 5: Excel Automation & Interactive Worksheets II (VBA Forms)

**Subject:** Advance Spreadsheets Tools  
**Course:** BCA / B.Sc. (IT) — Semester 3  
**Hours:** 6 | **Weightage:** 20%

---

## Learning Outcomes

- Use Quick Access Toolbar with custom tools/macros  
- Understand basic VBA programming concepts in Excel  
- Create UserForm registration system  
- Perform Insert, Update, Search, Delete using VBA  

---

# 1. Quick Access Toolbar (Advanced Use)

(Revision + extension from Units 1 & 4)

## 1.1 Purpose

Keep frequently used commands and macros always visible.

## 1.2 Add Commands / Macros

1. File → Options → Quick Access Toolbar  
2. Popular Commands / All Commands / Macros  
3. Add → Modify icon → OK  

## 1.3 Practical Student Setup

Add to QAT:

- Save  
- Freeze Panes  
- Sort  
- Filter  
- Print Preview  
- Macros: `ClearForm`, `AddRecord`, `RefreshDash`

## 1.4 Import/Export QAT (optional knowledge)

Customization can be exported for lab PCs, but not mandatory for exams.

---

# 2. Basic VBA Programming in Excel

## 2.1 What is VBA?

> **VBA (Visual Basic for Applications)** is the programming language used to automate Microsoft Office applications, including Excel.

## 2.2 Open VBA Editor

- Developer → Visual Basic  
- Or press **Alt + F11**

## 2.3 VBA Editor Parts

| Part | Use |
|---|---|
| Project Explorer | Workbooks, sheets, modules, forms |
| Properties Window | Object properties |
| Code Window | Write procedures |
| Immediate Window | Test lines (`Ctrl + G`) |

## 2.4 Module vs Sheet Code vs UserForm

- **Module:** general macros (`Sub` / `Function`)  
- **Sheet code:** events for that sheet  
- **UserForm:** custom dialog UI  

Insert → Module / UserForm

---

# 3. VBA Language Basics

## 3.1 Procedure Types

```vb
Sub Hello()
    MsgBox "Welcome to VBA"
End Sub
```

```vb
Function AddNum(a As Double, b As Double) As Double
    AddNum = a + b
End Function
```

## 3.2 Variables

```vb
Dim name As String
Dim age As Integer
Dim fees As Double
Dim i As Long
```

## 3.3 Referring to Cells

```vb
Range("A1").Value = "Riya"
Range("B1").Value = 85
Cells(1, 1).Value = "Riya"      ' row 1, column 1
Worksheets("Data").Range("A2").Value = 101
```

## 3.4 Message / Input

```vb
MsgBox "Record Saved"
name = InputBox("Enter Name:")
```

## 3.5 Conditions

```vb
If Range("B2").Value >= 35 Then
    Range("C2").Value = "Pass"
Else
    Range("C2").Value = "Fail"
End If
```

## 3.6 Loops (basic)

```vb
Dim i As Integer
For i = 2 To 10
    Cells(i, 3).Value = Cells(i, 1).Value + Cells(i, 2).Value
Next i
```

## 3.7 With Statement

```vb
With Range("A1")
    .Value = "Name"
    .Font.Bold = True
End With
```

---

# 4. Making a Registration Form (Worksheet Style)

Before UserForm, students can make sheet-based form:

### Sheet: `Form`

Labels + input cells:

- B2 = Reg No  
- B3 = Name  
- B4 = Course  
- B5 = Mobile  
- B6 = Email  

Buttons: Add, Clear, Search, Update, Delete

### Sheet: `Database`

Headers in row 1: RegNo | Name | Course | Mobile | Email

This is simpler for beginners; UserForm is next level.

---

# 5. UserForm in Excel VBA

## 5.1 What is UserForm?

> A custom dialog box with text boxes, labels, combo boxes, and command buttons for data entry.

## 5.2 Create UserForm

1. Alt + F11  
2. Insert → **UserForm**  
3. Use Toolbox to add:
   - Labels  
   - TextBoxes (`txtReg`, `txtName`, `txtCourse`, `txtMobile`, `txtEmail`)  
   - CommandButtons (`cmdAdd`, `cmdUpdate`, `cmdSearch`, `cmdDelete`, `cmdClear`, `cmdClose`)  
4. Set properties: Name, Caption, Width  

## 5.3 Show UserForm

In a module:

```vb
Sub ShowRegForm()
    UserForm1.Show
End Sub
```

Assign `ShowRegForm` to a sheet button: **Open Registration Form**

---

# 6. Registration System — Insert, Update, Search, Delete

Assume:

- Database sheet name = `Database`  
- Headers in row 1  
- Data from row 2 onward  
- Columns: A=RegNo, B=Name, C=Course, D=Mobile, E=Email  

---

## 6.1 INSERT (Add New Record)

Logic:

1. Validate required fields  
2. Find next empty row  
3. Write values from textboxes  
4. Clear form / message  

```vb
Private Sub cmdAdd_Click()
    Dim ws As Worksheet
    Dim lastRow As Long

    Set ws = ThisWorkbook.Worksheets("Database")

    If Trim(Me.txtReg.Value) = "" Or Trim(Me.txtName.Value) = "" Then
        MsgBox "Reg No and Name are required", vbExclamation
        Exit Sub
    End If

    lastRow = ws.Cells(ws.Rows.Count, "A").End(xlUp).Row + 1

    ws.Cells(lastRow, 1).Value = Me.txtReg.Value
    ws.Cells(lastRow, 2).Value = Me.txtName.Value
    ws.Cells(lastRow, 3).Value = Me.txtCourse.Value
    ws.Cells(lastRow, 4).Value = Me.txtMobile.Value
    ws.Cells(lastRow, 5).Value = Me.txtEmail.Value

    MsgBox "Record Inserted Successfully", vbInformation
    Call ClearForm
End Sub
```

---

## 6.2 SEARCH

Logic: find RegNo in column A; if found, load values into textboxes.

```vb
Private Sub cmdSearch_Click()
    Dim ws As Worksheet
    Dim foundCell As Range

    Set ws = ThisWorkbook.Worksheets("Database")

    If Trim(Me.txtReg.Value) = "" Then
        MsgBox "Enter Reg No to search", vbExclamation
        Exit Sub
    End If

    Set foundCell = ws.Columns("A").Find(What:=Me.txtReg.Value, LookAt:=xlWhole)

    If foundCell Is Nothing Then
        MsgBox "Record Not Found", vbCritical
    Else
        Me.txtName.Value = foundCell.Offset(0, 1).Value
        Me.txtCourse.Value = foundCell.Offset(0, 2).Value
        Me.txtMobile.Value = foundCell.Offset(0, 3).Value
        Me.txtEmail.Value = foundCell.Offset(0, 4).Value
        MsgBox "Record Found at row " & foundCell.Row, vbInformation
    End If
End Sub
```

---

## 6.3 UPDATE

Logic: find RegNo; overwrite other columns with form values.

```vb
Private Sub cmdUpdate_Click()
    Dim ws As Worksheet
    Dim foundCell As Range

    Set ws = ThisWorkbook.Worksheets("Database")
    Set foundCell = ws.Columns("A").Find(What:=Me.txtReg.Value, LookAt:=xlWhole)

    If foundCell Is Nothing Then
        MsgBox "Record Not Found. Cannot Update.", vbCritical
        Exit Sub
    End If

    foundCell.Offset(0, 1).Value = Me.txtName.Value
    foundCell.Offset(0, 2).Value = Me.txtCourse.Value
    foundCell.Offset(0, 3).Value = Me.txtMobile.Value
    foundCell.Offset(0, 4).Value = Me.txtEmail.Value

    MsgBox "Record Updated Successfully", vbInformation
End Sub
```

---

## 6.4 DELETE

Logic: find RegNo; delete entire row; confirm first.

```vb
Private Sub cmdDelete_Click()
    Dim ws As Worksheet
    Dim foundCell As Range
    Dim ans As VbMsgBoxResult

    Set ws = ThisWorkbook.Worksheets("Database")
    Set foundCell = ws.Columns("A").Find(What:=Me.txtReg.Value, LookAt:=xlWhole)

    If foundCell Is Nothing Then
        MsgBox "Record Not Found", vbCritical
        Exit Sub
    End If

    ans = MsgBox("Delete this record?", vbYesNo + vbQuestion)
    If ans = vbYes Then
        foundCell.EntireRow.Delete
        MsgBox "Record Deleted", vbInformation
        Call ClearForm
    End If
End Sub
```

---

## 6.5 CLEAR + CLOSE

```vb
Private Sub ClearForm()
    Me.txtReg.Value = ""
    Me.txtName.Value = ""
    Me.txtCourse.Value = ""
    Me.txtMobile.Value = ""
    Me.txtEmail.Value = ""
    Me.txtReg.SetFocus
End Sub

Private Sub cmdClear_Click()
    Call ClearForm
End Sub

Private Sub cmdClose_Click()
    Unload Me
End Sub
```

---

# 7. Suggested Project Structure (for Internal/Practical)

Workbook: `StudentRegistration.xlsm`

| Sheet / Object | Purpose |
|---|---|
| Home | Title + button Open Form |
| Database | Stored records |
| UserForm1 | Registration UI |
| Module1 | `ShowRegForm` |

### Extra features (optional scoring)

- Dropdown ComboBox for Course  
- Prevent duplicate RegNo on Insert  
- Count total records label  
- Export filtered list  

### Duplicate check snippet

```vb
If Not ws.Columns("A").Find(What:=Me.txtReg.Value, LookAt:=xlWhole) Is Nothing Then
    MsgBox "Reg No already exists", vbExclamation
    Exit Sub
End If
```

---

# 8. Common Errors & Fixes

| Error / Issue | Fix |
|---|---|
| Macro button does nothing | Enable Content; assign correct macro |
| `Subscript out of range` | Wrong sheet name |
| UserForm controls empty names | Set Name property properly |
| Find always fails | Trim spaces; LookAt:=xlWhole |
| Data written to wrong row | Recheck lastRow logic |
| Lost macros | Saved as `.xlsx` instead of `.xlsm` |

---

# Lab Exercises (Unit 5)

1. Write VBA `Sub` to display MsgBox and write name to A1.  
2. Write loop to number rows 1–10 in column A.  
3. Create UserForm with Name, Course, Mobile.  
4. Implement Insert into Database sheet.  
5. Implement Search by RegNo.  
6. Implement Update and Delete with confirmation.  
7. Add Clear and Close buttons.  
8. Add QAT button to open the form.  
9. Full mini-project demo for viva.  

---

# Exam Practice Questions — Unit 5

## Short (2–5 marks)

1. What is VBA?  
2. How do you open VBA editor?  
3. Differentiate Sub and Function.  
4. How to refer to cell A1 in VBA?  
5. What is a UserForm?  
6. Write VBA statement to show a message box.  
7. Explain Insert operation logic in registration form.  
8. How does Search using `Find` work?  
9. Why use `.xlsm` for VBA projects?  
10. Write syntax of a simple If condition in VBA.  

## Long (8–12 marks)

1. Explain basic VBA programming constructs with examples (variables, range, if, loop, msgbox).  
2. Explain steps to create UserForm registration system.  
3. Explain Insert, Update, Search, Delete operations with VBA logic/code.  
4. Design complete Student Registration project architecture and workflow.  

## Practical Exam Tasks

1. Create UserForm to add student records to Database sheet.  
2. Add Search + Update for existing RegNo.  
3. Add Delete with Yes/No confirmation and Clear button.  

---

# Mini Code Bank (Revise Before Exam)

```vb
' Show form
UserForm1.Show

' Next empty row
lastRow = ws.Cells(ws.Rows.Count, "A").End(xlUp).Row + 1

' Write data
ws.Cells(lastRow, 1).Value = Me.txtReg.Value

' Find
Set foundCell = ws.Columns("A").Find(What:=Me.txtReg.Value, LookAt:=xlWhole)

' Delete row
foundCell.EntireRow.Delete

' Close form
Unload Me
```

---

**End of Unit 5**
