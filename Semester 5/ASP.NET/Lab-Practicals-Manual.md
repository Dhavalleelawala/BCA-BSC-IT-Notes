# Lab Practicals Manual — ASP.NET

**Course Code:** 006301505  
**Course Name:** ASP.NET  
**Practical Hours:** 4 hrs/week × 15 = **60 hrs**  
**Assessment:** Laboratory Assessment + context programs  

---

## How to use this manual

1. Create **one** Visual Studio solution `AspNetLab`.  
2. Use **ASP.NET Web Application (.NET Framework) → Web Forms**.  
3. Type the code. Do not only copy.  
4. For database practicals, create `CollegeDB` as in Unit 3.  
5. Keep screenshots of output for the file.

**Connection string used below** (change if your SQL is different):

```text
Data Source=(localdb)\MSSQLLocalDB;Initial Catalog=CollegeDB;Integrated Security=True
```

---

## Practical Index

| No. | Practical | Unit | Duration |
|---|---|---|---|
| 1 | First Web Forms app: inline vs code-behind, Button event | 1 | 6 hrs |
| 2 | Web server controls + HTML server controls | 2 | 6 hrs |
| 3 | Validation + Master Page + Theme/CSS | 2 | 6 hrs |
| 4 | PostBack, ListBox, GridView, Repeater, DataList, FormView, RowDataBound | 2 | 6 hrs |
| 5 | Navigation + Login UI | 2 | 6 hrs |
| 6 | ADO.NET DataReader + GridView SELECT | 3 | 6 hrs |
| 7 | ADO.NET CRUD + DataAdapter + CommandBuilder | 3 | 6 hrs |
| 8 | Response, Cookies, QueryString, Session | 4 | 6 hrs |
| 9 | Web.config, User Control, SiteMapPath, try-catch / SqlException | 5 | 6 hrs |
| 10 | ASMX web service + consume; MVC idea (one controller demo or written flow) | 5 | 6 hrs |
| | **Total** | | **60 hrs** |

---

# Practical 1: First ASP.NET page (Unit 1)

## Objective
Install Visual Studio, create a Web Forms project, compare **inline** and **code-behind**, handle **Click** and `IsPostBack`.

## Steps
1. Workload: **ASP.NET and web development**.  
2. New project → **ASP.NET Web Application (.NET Framework)** → **Web Forms**.  
3. Add two pages as below. Press **F5**.

## A) Code-behind adder

**`P1_Add.aspx`**

```aspx
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="P1_Add.aspx.cs" Inherits="AspNetLab.P1_Add" %>
<!DOCTYPE html>
<html>
<head runat="server"><title>Add</title></head>
<body>
<form id="form1" runat="server">
  <h3>Event-driven add (code-behind)</h3>
  <asp:TextBox ID="txtA" runat="server" />
  +
  <asp:TextBox ID="txtB" runat="server" />
  <asp:Button ID="btnAdd" runat="server" Text="Add" OnClick="btnAdd_Click" />
  <br /><asp:Label ID="lbl" runat="server" Font-Bold="true" />
</form>
</body>
</html>
```

**`P1_Add.aspx.cs`**

```csharp
using System;
namespace AspNetLab
{
    public partial class P1_Add : System.Web.UI.Page
    {
        protected void Page_Load(object sender, EventArgs e)
        {
            if (!IsPostBack)
                lbl.Text = "First visit. Type numbers and click Add.";
        }
        protected void btnAdd_Click(object sender, EventArgs e)
        {
            int a = Convert.ToInt32(txtA.Text);
            int b = Convert.ToInt32(txtB.Text);
            lbl.Text = "Sum = " + (a + b);
        }
    }
}
```

## B) Same idea inline (for comparison)

Use `<script runat="server">` as in Unit 1. Write 5 lines in your journal: **why code-behind is better**.

## Viva
What is `runat="server"`? What is `IsPostBack`? What is an event handler?

---

# Practical 2: Server controls (Unit 2)

## Objective
Use Label, TextBox, DropDownList, CheckBox, RadioButton, Button, and one HTML server control.

**`P2_Register.aspx`** (inside `form runat="server"`)

```aspx
Name: <asp:TextBox ID="txtName" runat="server" /><br />
Course:
<asp:DropDownList ID="ddl" runat="server">
  <asp:ListItem>BCA</asp:ListItem>
  <asp:ListItem>B.Sc. IT</asp:ListItem>
</asp:DropDownList><br />
<asp:CheckBox ID="chk" runat="server" Text="Hostel" /><br />
<asp:RadioButton ID="rbM" runat="server" GroupName="g" Text="Male" />
<asp:RadioButton ID="rbF" runat="server" GroupName="g" Text="Female" /><br />
City (HTML): <input type="text" id="txtCity" runat="server" /><br />
<asp:Button ID="btn" runat="server" Text="Show" OnClick="btn_Click" />
<asp:Label ID="lbl" runat="server" />
```

```csharp
protected void btn_Click(object sender, EventArgs e)
{
    string g = rbM.Checked ? "Male" : (rbF.Checked ? "Female" : "-");
    lbl.Text = txtName.Text + " | " + ddl.SelectedValue + " | Hostel=" + chk.Checked
             + " | " + g + " | City=" + txtCity.Value;
}
```

## Viva
Web server control vs HTML server control. Why `GroupName` on radio buttons?

---

# Practical 3: Validation + Master + Theme (Unit 2)

## Objective
RequiredField, Range, RegularExpression, Compare, ValidationSummary. One Master Page. One theme folder.

### Master
Create `Site.master` with heading **ASP.NET Lab** and `ContentPlaceHolder` `MainContent`. Make `P3_Valid.aspx` a content page.

### Theme
Folder `App_Themes/Green/green.css` — `body { font-family: Arial; }`  
Page directive: `Theme="Green"`

### Validators
Copy the student form from Unit 2 (Name, Marks 0–100, Email, password confirm). In Click:

```csharp
if (Page.IsValid)
    lbl.Text = "Valid — ready to save.";
```

## Viva
Why `Page.IsValid`? Difference Theme vs CSS file only?

---

# Practical 4: Lists and data binding (Unit 2)

## Objective
ListBox multi-select; bind a `List<Student>` to GridView, Repeater, DataList; colour fail rows; show one record in FormView.

```csharp
public class Student
{
    public int RollNo { get; set; }
    public string Name { get; set; }
    public int Marks { get; set; }
}

List<Student> GetList()
{
    return new List<Student> {
        new Student{ RollNo=1, Name="Asha", Marks=78 },
        new Student{ RollNo=2, Name="Ravi", Marks=35 },
        new Student{ RollNo=3, Name="Neha", Marks=91 }
    };
}
```

Bind in `if (!IsPostBack)`:

```csharp
var data = GetList();
gv.DataSource = data; gv.DataBind();
rpt.DataSource = data; rpt.DataBind();
dl.DataSource = data; dl.DataBind();
fv.DataSource = data; fv.DataBind();  // FormView shows first unless paging enabled
```

`OnRowDataBound` — if Marks &lt; 40, `e.Row.BackColor = Pink`.

ListBox: print all selected cities.

## Viva
`DataBind()`. `Eval`. GridView vs Repeater.

---

# Practical 5: Navigation + Login (Unit 2)

## Objective
`Web.sitemap` + Menu + SiteMapPath. Login control **or** custom login (TextBox + button). After success go to `Home.aspx`.

**`Web.sitemap`** — Home, Register, Student List, About.

On master:

```aspx
<asp:SiteMapDataSource ID="smds" runat="server" />
<asp:Menu ID="Menu1" runat="server" DataSourceID="smds" Orientation="Horizontal" />
<asp:SiteMapPath ID="SiteMapPath1" runat="server" />
```

Login (simple Authenticate as in Unit 2). **Classroom users only.**

## Viva
What if sitemap URL does not match the page URL?

---

# Practical 6: DataReader (Unit 3)

## Objective
Create `CollegeDB.Students`. Display all rows with **SqlDataReader** and also in GridView via DataTable.Load.

```csharp
string cs = ConfigurationManager.ConnectionStrings["CollegeDB"].ConnectionString;
using (SqlConnection con = new SqlConnection(cs))
{
    SqlCommand cmd = new SqlCommand("SELECT RollNo, Name, Course, Marks FROM Students", con);
    con.Open();
    SqlDataReader dr = cmd.ExecuteReader();
    DataTable dt = new DataTable();
    dt.Load(dr);
    gv.DataSource = dt;
    gv.DataBind();
}
```

Put connection string in `Web.config` (see Practical 9 if you have not yet).

Also show `ExecuteScalar` count in a Label.

## Viva
Connected architecture. Why close the connection?

---

# Practical 7: CRUD + Adapter + CommandBuilder (Unit 3)

## Objective
Insert, Update, Delete with **parameters**. Fill GridView with **DataAdapter**. Change one cell in a DataSet and `Update` using **CommandBuilder**.

Use Unit 3 full CRUD code on `P7_Student.aspx`.

Extra:

```csharp
SqlDataAdapter da = new SqlDataAdapter("SELECT * FROM Students", con);
SqlCommandBuilder cb = new SqlCommandBuilder(da);
DataSet ds = new DataSet();
da.Fill(ds, "Students");
ds.Tables["Students"].Rows[0]["Marks"] = 88;
da.Update(ds, "Students");
```

## Viva
Why `WHERE` on UPDATE/DELETE? What is SQL injection? Why CommandBuilder needs a primary key?

---

# Practical 8: Client–server state (Unit 4)

## Objective
Four mini-pages.

### A) QueryString
`P8_Send.aspx` redirects to `P8_Show.aspx?roll=1&name=Asha`  
Show page reads `Request.QueryString`.

### B) Cookie
Button sets `UserName` cookie for 2 days. Second page reads it. Third button expires it.

### C) Session login
`student` / `123` → `Session["User"]` → `P8_Home.aspx` blocks if session null → Logout `Abandon`.

### D) Response
`Response.Write` a line; another button `Response.Redirect("P8_Home.aspx")`.

Write a **comparison table** (cookie / session / query string) in the journal.

## Viva
HTTP stateless. Redirect vs Transfer.

---

# Practical 9: Config, user control, errors (Unit 5)

## Objective
1. `connectionStrings` + `appSettings` in `Web.config`; read with `ConfigurationManager`.  
2. User control `NoticeBox.ascx` with property `Message`.  
3. SiteMapPath on master.  
4. Insert with duplicate RollNo — `catch (SqlException)`.  
5. `customErrors` pointing to `Error.aspx` (set `mode="On"` to test).

**User control use** — Unit 5 snippet.

**Bad convert demo**

```csharp
try { int n = Convert.ToInt32(txt.Text); }
catch (FormatException) { lbl.Text = "Type a number."; }
```

## Viva
Unstructured vs structured errors. Why not show raw SQL errors to the public?

---

# Practical 10: Web service + MVC intro (Unit 5)

## Objective
1. Add **Web Service (ASMX)** `CalcService.asmx` with `[WebMethod] int Add(int a,int b)` and `string Grade(int marks)`.  
2. Add **Service Reference**, call `Add` from a Web Form, show result.  
3. **MVC intro (choose one as faculty asks):**  
   - Create a tiny **ASP.NET MVC** project: `HomeController.Index` returns `View()` with a welcome string, **or**  
   - If MVC project template is not allowed in the same lab PC, write in the journal a **labelled diagram** of Model–View–Controller and a table Web Forms vs MVC (from Unit 5).

## Viva
WSDL. `[WebMethod]`. What is a proxy? What does the Controller do?

---

# Mini project idea (optional extra / SEE practical)

**Student Portal:** Master + theme + validated form + CRUD on `Students` + session login + GridView + SiteMapPath.

---

# Common lab mistakes

1. Forgetting `form runat="server"`.  
2. Filling DropDownList every Load without `!IsPostBack`.  
3. Hard-coding connection string on 10 pages (use `Web.config`).  
4. UPDATE without WHERE.  
5. Not checking `Session` on inner pages.  
6. Validators present but no `Page.IsValid`.

---

**Syllabus:** [00-Course-Syllabus.md](./00-Course-Syllabus.md) · **Units:** [Unit1](./Unit1-Introduction-to-ASP.NET.md) → [Unit5](./Unit5-Advance-ASP.NET.md)
