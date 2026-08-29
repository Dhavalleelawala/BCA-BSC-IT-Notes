# Practice Exam — ASP.NET

**Course Code:** 006301505  
**Course Name:** ASP.NET  
**Semester:** 5th Sem | Major Course  
**Practice Paper for:** MSE / SEE  

**Time:** 3 Hours  
**Max Marks:** 50 (practice pattern; SEE theory often scaled from 100→50)

---

## Instructions

1. Attempt questions as instructed.  
2. Write neat C# / ASPX / SQL.  
3. Prefer **simple words**. Technical terms may be used with **meaning in brackets** the first time.  
4. Numbers in brackets are marks.

---

# SECTION A — Remember & Understand

### Q.1 Answer any FIVE: (2 marks each) = 10

1. What is ASP.NET?  
2. What is CLR (Common Language Runtime)?  
3. What is PostBack?  
4. What is ADO.NET?  
5. What is a cookie?  
6. What is `Web.config`?  
7. What is a User Control?  
8. Expand: MSIL, JIT, IIS, MVC.

### Q.2 Answer any THREE: (3 marks each) = 9

1. Inline coding vs code-behind.  
2. DataReader vs DataAdapter (any four points).  
3. Cookie vs Session.  
4. RequiredFieldValidator and RangeValidator — purpose + one tag each.  
5. What is event-driven programming? Give a Button Click example in words.

---

# SECTION B — Apply

### Q.3 Write code for any FOUR: (3 marks each) = 12

1. C# Click handler: read two TextBoxes, display sum in a Label.  
2. Bind a `List` of 3 students (`Name`, `Marks`) to a GridView in `Page_Load` (`if (!IsPostBack)`).  
3. Parameterized INSERT into `Students(RollNo, Name, Marks)`.  
4. Read QueryString `id` and show it in a Label; handle missing `id`.  
5. Create a cookie `Theme=Green` that expires in 7 days.  
6. `try-catch` that catches `FormatException` when converting a TextBox to `int`.

### Q.4 Write programs (any TWO): (5 marks each) = 10

1. Login: if user=`admin` and pass=`admin123`, store Session and redirect to Home; else show error. Home checks Session.  
2. Page with Name + Email validators and `Page.IsValid` message.  
3. Fill GridView from SQL Server using DataAdapter and a connection string from `Web.config`.

---

# SECTION C — Analyse & Evaluate

### Q.5 Answer any TWO: (5 marks each) = 10

1. A student stores the password in a QueryString. Explain the risk and a better design.  
2. Compare Master Page + Theme vs copying HTML onto every page — which helps an **attractive consistent** site (CO4) and why?  
3. When would you choose DataReader instead of DataSet? When is CommandBuilder a poor choice?

### Q.6 Answer any ONE: (6 marks) = 6  
*(Section C remaining marks: use this as 6-mark long question in some papers; if your pattern is 50 marks without Q.6, treat as extra practice.)*

1. Draw request/response. Show where Cookie, Session, and ViewState live.  
2. Explain MVC with a diagram. How is it different from Web Forms PostBack?

---

# SECTION D — Create

### Q.7 Compulsory: (8 marks) = 8

Design a **Student Marks Portal** (files + important code, not a full novel):

1. Master Page with SiteMapPath  
2. Validated form to insert a student (ADO.NET parameters)  
3. GridView list (`SELECT` + DataAdapter)  
4. Session login before insert  
5. One `catch (SqlException)` message for duplicate RollNo  

Mention `Web.config` connection string.

---

# Practical / Viva Spot Questions

1. Why `runat="server"`?  
2. What happens if DropDownList is filled every `Page_Load` without `IsPostBack`?  
3. Write SQL: students with marks between 40 and 80, order by Name.  
4. `ExecuteNonQuery` vs `ExecuteScalar`.  
5. How do you delete a cookie?  
6. What is ViewState?  
7. What does `[WebMethod]` mean?  
8. `Server.Transfer` vs `Response.Redirect`.  
9. Why parameterized SQL?  
10. Full form of WSDL.

---

# Answer Pointers (brief)

| Area | Key points |
|---|---|
| .NET / CLR | Framework = libraries + CLR; CLR = JIT, GC, run managed code; source → IL → native |
| Web Forms | `aspx` + `aspx.cs`; events; PostBack; ViewState |
| Controls | `asp:` vs HTML `runat`; validators; GridView table; Repeater custom HTML |
| ADO.NET | SqlClient provider; Reader connected; Adapter+DataSet disconnected; CommandBuilder for one table + PK |
| State | Cookie client; Session server per user; QueryString URL; Application all users |
| Advance | Web.config settings; .ascx reuse; ASMX+WSDL; try-catch; MVC = Model View Controller |

**Write in your own words in the hall.** These pointers are only a checklist.

---

**Study path:** [Syllabus](./00-Course-Syllabus.md) · [Units 1–5](./00-INDEX-README.md) · [Lab Manual](./Lab-Practicals-Manual.md)
