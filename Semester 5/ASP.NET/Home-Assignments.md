# Home Assignments — ASP.NET

**Course Code:** 006301505  
**Course Name:** ASP.NET  
**CA support:** Class Quiz / Self-Study / Seminar (PLE) + lab context programs  

---

## Instructions (students)

1. Submit **handwritten theory** plus **print/screenshot of working programs** as your faculty asks.  
2. Write programs yourself. Copied code can get zero.  
3. Cover page: Name, Roll No., Assignment No., Date.  
4. Use **simple words**. If you use a technical word, put the **meaning in brackets** once.  
5. Late policy as per department.

---

# Assignment 1 — Units 1 & 2 (Introduction + Controls)

**Marks:** 10 · **After Week 5** · **CO1, CO2, CO4**

### Q.1 (2)
What is ASP.NET? What is the **.NET Framework** (the platform that includes the runtime and libraries)? Why is **code-behind** (C# in a separate `.cs` file) better than **inline** coding?

### Q.2 (2)
Difference table (any four points each):
1. CLR (Common Language Runtime — the engine that runs .NET programs) vs .NET Framework  
2. Web server control vs HTML server control  
3. PostBack vs first GET request  
4. Master Page vs Theme  

### Q.3 (3) — Theory in your own words
Explain **event-driven programming** (code runs when something happens, like a click) with the page life cycle in short. What is `IsPostBack`?

### Q.4 (3) — Programs (code + output)
1. Code-behind page: add two numbers on Button Click.  
2. Registration strip: Name, DropDownList course, CheckBox hostel, RadioButton gender — display a summary.  
3. Form with RequiredFieldValidator + RangeValidator (marks 0–100) + ValidationSummary; save message only if `Page.IsValid`.

**Learning focus:** CLR, compile/IL idea, events, validators, attractive consistent UI.

---

# Assignment 2 — Units 3 & 4 (ADO.NET + Client–Server)

**Marks:** 10 · **After Week 11** · **CO3, CO1**

### Q.1 (2)
What is **ADO.NET** (the .NET database library)? Connected vs disconnected architecture (DataReader vs DataAdapter + DataSet).

### Q.2 (2)
1. Why must **UPDATE** and **DELETE** use **WHERE**?  
2. Cookie vs Session vs QueryString (table).  
3. What is a **provider** (SqlClient plug for SQL Server)?

### Q.3 (3) — Database programs
Using table `Students (RollNo, Name, Course, Marks)`:

1. Insert one row with **parameters** (`@Name`, …).  
2. Show all rows in a **GridView** using DataAdapter.Fill.  
3. Short note: what **CommandBuilder** does, plus one small Update-from-DataSet example.

### Q.4 (3) — Communication programs
1. Pass `roll` with **QueryString** to a details page (check null).  
2. Login with **Session**; Home page redirects if session is empty; Logout uses `Abandon`.  
3. Create a cookie `UserName` for 3 days; another page reads it.

**Learning focus:** CRUD, SQL injection safety, HTTP is stateless (does not remember by itself).

---

# Assignment 3 — Unit 5 (Advance + MVC intro)

**Marks:** 10 · **Before SEE** · **CO1, CO4**

### Q.1 (2)
What is `Web.config`? Write sample XML for a **connection string** and one **appSettings** key. How do you read them in C#?

### Q.2 (2)
1. User Control (`.ascx`) vs Master Page.  
2. Unstructured (`On Error Goto`) vs structured (`try-catch-finally`) error handling.  
3. What is a **web service**? What is **WSDL** (the menu of methods)?

### Q.3 (3)
Explain **MVC** (Model–View–Controller): one paragraph + a small diagram. Four differences: Web Forms vs MVC.

### Q.4 (3) — Programs / screenshots
1. User control `NoticeBox` with a `Message` property, used on a content page.  
2. `try-catch` around `Convert.ToInt32` and around `ExecuteNonQuery` (`SqlException`).  
3. ASMX `Add(a,b)` **or** a labelled screenshot of adding a service reference and calling it.

**Learning focus:** config, reuse, services, errors, MVC idea.

---

## Suggested seminar / self-study topics (CA 2c)

1. Why HTTP is stateless and how Session solves login  
2. SQL injection: unsafe string SQL vs parameters  
3. When to use GridView vs Repeater  
4. Is MVC “better” than Web Forms? (give balanced answer)  
5. What IIS does in an ASP.NET request  

---

## Declaration

This is my own work. I can explain every program in my own words.  
Signature: ______________  Date: ______________

**Related:** [Index](./00-INDEX-README.md) · [Lab Manual](./Lab-Practicals-Manual.md) · [Practice Exam](./Practice-Exam-Full-Paper.md)
