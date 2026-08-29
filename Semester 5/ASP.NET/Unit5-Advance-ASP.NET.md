# Unit 5: Advance ASP.NET

**Course:** ASP.NET (006301505) — Semester 5  
**Hours:** 6 | **Weightage:** 20% | **CO:** CO1, CO4  
**Textbooks:** Dave Mercer — *ASP.NET – A Beginner’s Guide* · Dino Esposito — *Programming ASP.NET 4* · Imar Spaanjaars — *Beginning ASP.NET 3.5 in C# and VB*

---

## How to read this unit

Unit 5 is the **“professional extras”** on top of pages and database:

- settings file (`Web.config`)  
- reusable pieces (user control, sitemap path)  
- remembering users (user profile)  
- talking to other programs (web services)  
- dealing with mistakes (error handling)  
- a **new style** of building sites: **MVC**

You do not need to become an MVC expert. You **do** need a clear exam answer: what MVC is and how it differs from Web Forms.

---

## Table of Contents

1. [Web.config](#1-webconfig)
2. [SiteMapPath Server Control](#2-sitemappath-server-control)
3. [User Control](#3-user-control)
4. [User Profile](#4-user-profile)
5. [Web Services — basics](#5-web-services--basics)
6. [Interacting with Web Services](#6-interacting-with-web-services)
7. [Error Handling (Unstructured, Structured, Database)](#7-error-handling-unstructured-structured-database)
8. [Introduction to MVC Framework](#8-introduction-to-mvc-framework)
9. [Unit Summary Cheat Sheet](#9-unit-summary-cheat-sheet)
10. [Exam Practice](#10-exam-practice)

---

## Learning Outcomes

- Put connection strings and custom settings in `Web.config`  
- Show breadcrumb navigation with SiteMapPath  
- Create and use a User Control  
- Explain User Profile  
- Create a simple ASMX web service and call it  
- Handle errors with try-catch and custom error pages  
- Explain MVC (Model–View–Controller) at beginner level  

---

# 1. Web.config

### In simple words

**`Web.config`** is an **XML settings file** for the whole website. Instead of writing the database password inside every `.cs` file, you write it **once** here.

### Hard words

| Term | Meaning |
|---|---|
| **XML** (eXtensible Markup Language) | Text with tags like `<connectionStrings>` |
| **Configuration** (settings) | How the app should behave |
| **`appSettings`** | Your own keys: college name, page size |
| **`connectionStrings`** | Database addresses |
| **`system.web`** | ASP.NET section: compilation, session, errors, pages |
| **`customErrors`** | What to show when something breaks |
| **`authentication`** | How users log in (Windows / Forms) |

### In detail

Visual Studio creates `Web.config` automatically. **Never** put this file on a public Git site with real passwords.

**Useful pieces**

```xml
<?xml version="1.0"?>
<configuration>
  <connectionStrings>
    <add name="CollegeDB"
         connectionString="Data Source=(localdb)\MSSQLLocalDB;Initial Catalog=CollegeDB;Integrated Security=True"
         providerName="System.Data.SqlClient" />
  </connectionStrings>

  <appSettings>
    <add key="CollegeName" value="ABC College" />
    <add key="MaxMarks" value="100" />
  </appSettings>

  <system.web>
    <compilation debug="true" targetFramework="4.8" />
    <pages theme="Green" />
    <sessionState mode="InProc" timeout="20" />
    <customErrors mode="On" defaultRedirect="Error.aspx">
      <error statusCode="404" redirect="NotFound.aspx" />
    </customErrors>
    <authentication mode="Forms">
      <forms loginUrl="Login.aspx" timeout="20" />
    </authentication>
  </system.web>
</configuration>
```

**Read in C#**

```csharp
using System.Configuration;
using System.Web.Configuration;

string cs = ConfigurationManager.ConnectionStrings["CollegeDB"].ConnectionString;
string college = ConfigurationManager.AppSettings["CollegeName"];
```

**`debug="true"`** — extra error details (good in lab, **turn off** on a live public site).

**Say it your way:**  
*“Web.config is the XML file for site settings: connection string, theme, session timeout, and custom error pages. We read it with ConfigurationManager so we do not hard-code secrets in every page.”*

---

# 2. SiteMapPath Server Control

### In simple words

**SiteMapPath** shows **breadcrumbs** **(you are here path)**: `Home > Student > Details`. Users can click a parent level to go back.

(You met this in Unit 2 with Menu and TreeView. Unit 5 lists it again — revise and use it on the master page.)

### Hard words

| Term | Meaning |
|---|---|
| **Breadcrumb** | Path of folders / pages |
| **`Web.sitemap`** | XML map of the site |
| **`ParentLevelsDisplayed`** | How many parents to show |
| **`PathSeparator`** | Character between levels (`>` or `/`) |

### Practical example

Need `Web.sitemap` (see Unit 2). Then on `Site.master`:

```aspx
<asp:SiteMapPath ID="SiteMapPath1" runat="server"
    PathSeparator=" > "
    Font-Size="Small"
    ParentLevelsDisplayed="3" />
```

The **current page URL** must match a `url` in `Web.sitemap`, or the control looks empty.

**Say it your way:**  
*“SiteMapPath reads Web.sitemap and shows the path to the current page so navigation is clear.”*

---

# 3. User Control

### In simple words

A **User Control** is a **mini page** you reuse: a header, a login box, a “latest notices” strip. File extension is **`.ascx`**. You drop it on many pages like a Lego brick.

### Hard words

| Term | Meaning |
|---|---|
| **User Control** (`.ascx`) | Reusable block of UI + optional code |
| **Custom control** | Compiled DLL control (harder; not required here) |
| **`@Register`** | Tell the page about the `.ascx` |
| **`@Control`** | First line of the `.ascx` file |

### In detail

**Master Page vs User Control**

| | Master Page | User Control |
|---|---|---|
| Job | Whole **layout** of the site | **Piece** inside a page |
| File | `.master` | `.ascx` |
| How many | Usually one (or few) | Many small ones |

**Create `NoticeBox.ascx`**

```aspx
<%@ Control Language="C#" AutoEventWireup="true" CodeBehind="NoticeBox.ascx.cs"
    Inherits="AdvDemo.NoticeBox" %>
<div style="border:1px solid #333;padding:8px;background:#ffc;">
  <b>Notice:</b>
  <asp:Label ID="lblNotice" runat="server" />
</div>
```

```csharp
public partial class NoticeBox : System.Web.UI.UserControl
{
    public string Message
    {
        get { return lblNotice.Text; }
        set { lblNotice.Text = value; }
    }
}
```

**Use on a page**

```aspx
<%@ Register Src="~/NoticeBox.ascx" TagPrefix="uc" TagName="Notice" %>
...
<uc:Notice ID="n1" runat="server" />
```

```csharp
protected void Page_Load(object sender, EventArgs e)
{
    n1.Message = "MSE starts next Monday.";
}
```

**Say it your way:**  
*“A user control is a reusable .ascx piece. We register it on a page and can set properties from C#. It is smaller than a master page.”*

---

# 4. User Profile

### In simple words

A **User Profile** stores **extra facts about a logged-in user** that are not just name and password: city, theme, mobile. ASP.NET can save this in a profile database and you read `Profile.City`.

### Hard words

| Term | Meaning |
|---|---|
| **Profile** | Per-user settings bag |
| **Anonymous profile** | Profile even before login (uses a cookie) |
| **`profile` section** | Declaration in `Web.config` |
| **Group** | Nested settings (`Profile.Address.City`) |

### In detail

This feature needs **ASP.NET membership / profile providers** (often a local ASPNETDB). In many college labs the provider is not set up. You still must **explain** it for theory.

**Declare in `Web.config`**

```xml
<profile>
  <properties>
    <add name="FullName" type="string" />
    <add name="City" type="string" />
    <add name="Theme" type="string" defaultValue="Green" />
  </properties>
</profile>
```

**Use (when profile is enabled on a Web Site project)**

```csharp
Profile.FullName = "Asha Patel";
Profile.City = "Surat";
Profile.Save();

lbl.Text = Profile.FullName + " from " + Profile.City;
```

**If profile is not configured in your Web Application project**, the exam answer is still:

1. Declare properties in `web.config`.  
2. Framework stores them per user.  
3. Read/write `Profile.PropertyName`.  
4. Call `Profile.Save()`.

**Simple lab substitute (honest and useful):** a `Users` table with columns `City`, `Theme` — that is a **manual profile**. Faculty like this if the built-in Profile API is not installed.

**Say it your way:**  
*“User Profile stores extra per-user data declared in web.config. We set Profile.City and Save. If the provider is not set up, we can store the same fields in our own Users table.”*

---

# 5. Web Services — basics

### In simple words

A **web service** is a **program on the web that other programs call**. It does not have to show a pretty page. It returns **data** (often XML or JSON). Example: a service `GetResult(roll)` returns marks.

### Hard words

| Term | Meaning |
|---|---|
| **Web service** | Software function available over the network |
| **SOAP** (Simple Object Access Protocol) | XML envelope used by old-style ASMX / WCF services |
| **WSDL** (Web Services Description Language) | “Menu” of methods the service offers |
| **ASMX** | Classic ASP.NET web service file (`.asmx`) — used in this course |
| **Endpoint** | The URL of the service |
| **XML** | Tagged text used to send structured data |
| **JSON** | Lighter text format `{ "marks": 80 }` (common today) |
| **HTTP** | The transport (GET/POST) |

### In detail

**Why web services?**

- College website and mobile app can **share** the same `GetResult` logic.  
- Two different languages can talk (C# service, other client).  
- Business logic sits in **one** place.

**ASMX skeleton**

Add item → **Web Service (ASMX)** → `ResultService.asmx`

```csharp
using System.Web.Services;

[WebService(Namespace = "http://college.edu/result")]
[WebServiceBinding(ConformsTo = WsiProfiles.BasicProfile1_1)]
public class ResultService : WebService
{
    [WebMethod]
    public int Add(int a, int b)
    {
        return a + b;
    }

    [WebMethod]
    public string Grade(int marks)
    {
        if (marks >= 40) return "Pass";
        return "Fail";
    }
}
```

`[WebMethod]` **(this function is callable from outside)** is required.

Run the `.asmx` in the browser. You get a test page and a link to **WSDL** (`ResultService.asmx?WSDL`).

**Say it your way:**  
*“A web service exposes methods over the internet. In ASP.NET we can create an ASMX service with [WebMethod]. WSDL describes those methods. Clients call them without opening a normal web page.”*

---

# 6. Interacting with Web Services

### In simple words

**Interacting** means **calling** the service from a web page (or another program), getting the result, and showing it.

### Hard words

| Term | Meaning |
|---|---|
| **Proxy / service reference** | Local stand-in class Visual Studio generates |
| **Consume** (use a service) | Call its methods |
| **Add Service Reference** | Visual Studio wizard that reads WSDL |

### In detail

**Steps (lab)**

1. Run `ResultService.asmx` once so the URL exists (e.g. `http://localhost:1234/ResultService.asmx`).  
2. In the **web application** project: right-click → **Add** → **Service Reference** → paste the URL + `?WSDL` → OK.  
3. Visual Studio creates a **proxy** class.  
4. Call it like a normal C# object.

```csharp
protected void btnCall_Click(object sender, EventArgs e)
{
    var svc = new ResultServiceRef.ResultServiceSoapClient();
    // name may vary slightly by VS version — check Solution Explorer
    int sum = svc.Add(10, 20);
    lbl.Text = "Service says 10+20 = " + sum;
}
```

If your template generated `ResultService` (old style `localhost.ResultService`):

```csharp
localhost.ResultService svc = new localhost.ResultService();
lbl.Text = svc.Grade(75);
```

**Need this:** the service project must be **running** or hosted in the same solution. Firewall / wrong URL is the usual lab error.

**Say it your way:**  
*“To interact with a web service we add a service reference from the WSDL. Visual Studio makes a proxy. We create that object and call methods as if they were local.”*

---

# 7. Error Handling (Unstructured, Structured, Database)

### In simple words

**Errors** happen: wrong number in a text box, database server down, file missing. **Error handling** means the site **does not crash ugly**; it **explains** and **recovers** if possible.

### Hard words

| Term | Meaning |
|---|---|
| **Exception** | An error object thrown at run time |
| **Unstructured error handling** | Old style: `On Error Resume Next` / `On Error GoTo` (VB) — jump around |
| **Structured error handling** | `try` / `catch` / `finally` (C# and modern VB) — **use this** |
| **`throw`** | Raise an exception on purpose |
| **SQL exception** | Database-related error (`SqlException`) |
| **`customErrors`** | Friendly page instead of yellow error screen |

### 7.1 Unstructured error handling

In **classic VB / VBScript / old VB.NET**:

```vb
On Error Resume Next     ' ignore errors (dangerous)
' ... code ...
If Err.Number <> 0 Then
    MsgBox(Err.Description)
End If
On Error GoTo Handler
```

**Problems:** hard to follow, easy to hide bugs, not used in good C# code.

**Exam line:** Unstructured handling uses `On Error Goto` / `Resume Next`. Control jumps around. It is **not** recommended in ASP.NET C#.

### 7.2 Structured error handling

```csharp
try
{
    // risky work
    int a = Convert.ToInt32(txtA.Text);
    int b = Convert.ToInt32(txtB.Text);
    lbl.Text = "Sum = " + (a / b);
}
catch (DivideByZeroException)
{
    lbl.Text = "Cannot divide by zero.";
}
catch (FormatException)
{
    lbl.Text = "Please enter numbers only.";
}
catch (Exception ex)
{
    lbl.Text = "Something went wrong: " + ex.Message;
}
finally
{
    // always runs — close files / connections if not using 'using'
}
```

| Block | When |
|---|---|
| `try` | Code that might fail |
| `catch` | What to do if that type of error happens |
| `finally` | Cleanup; runs **whether or not** there was an error |

**Page-level:** `Page_Error` event.  
**Application-level:** `Application_Error` in `Global.asax`.  
**Config-level:** `customErrors` in `Web.config` (user sees `Error.aspx`).

### 7.3 Error handling in database

Database errors: wrong connection string, table missing, duplicate primary key, timeout.

```csharp
try
{
    using (SqlConnection con = new SqlConnection(cs))
    {
        con.Open();
        cmd.ExecuteNonQuery();
    }
    lbl.Text = "Saved.";
}
catch (SqlException sqlEx)
{
    if (sqlEx.Number == 2627)  // unique/primary key violation (SQL Server)
        lbl.Text = "This roll number already exists.";
    else
        lbl.Text = "Database error: " + sqlEx.Message;
}
catch (Exception ex)
{
    lbl.Text = "Error: " + ex.Message;
}
```

**Good habits**

- `using` on `SqlConnection` so it **closes** even after an error.  
- Do **not** show full SQL or passwords on a public site.  
- Log details for the teacher/admin; show a **simple** message to the student.

**Say it your way:**  
*“Unstructured errors use On Error Goto. Structured errors use try-catch-finally. For databases we catch SqlException, tell the user a clear message, and always close the connection.”*

---

# 8. Introduction to MVC Framework

### In simple words

**MVC** **(Model–View–Controller)** is a **way to organise** a web app into three parts:

- **Model** — data and business rules (Student, marks calculation, database)  
- **View** — what the user **sees** (HTML)  
- **Controller** — receives the click/URL and **decides** what to do  

ASP.NET **Web Forms** (Units 1–4) uses pages + events. **ASP.NET MVC** uses controllers + views. This syllabus asks only an **introduction**.

### Hard words

| Term | Meaning |
|---|---|
| **MVC** | Model, View, Controller pattern |
| **Model** | Data + logic |
| **View** | UI |
| **Controller** | Traffic police between user and model |
| **Routing** | URL maps to a controller action (`/Home/Index`) |
| **Action** | A method on the controller |
| **Razor** | View engine (`@Model.Name` in `.cshtml`) |
| **Separation of concerns** | Each part has one job |

### In detail

**Web Forms vs MVC (exam table)**

| Point | Web Forms | MVC |
|---|---|---|
| Main file | `.aspx` + code-behind | Controller + `.cshtml` view |
| Event model | Click events, ViewState, PostBack | HTTP GET/POST to actions |
| ViewState | Yes (can be heavy) | No (by design) |
| Control over HTML | Medium | High |
| Testability | Harder | Easier |
| This course labs | Main style | Short intro only |

**Flow**

```
Browser asks  /Student/Details/5
        |
        v
   Routing finds StudentController.Details(5)
        |
        v
   Controller asks Model (DB) for roll 5
        |
        v
   Controller selects View and passes the student
        |
        v
   View draws HTML
        |
        v
   Browser shows the page
```

**Tiny mental example (not full project)**

```csharp
public class StudentController : Controller
{
    public ActionResult Details(int id)
    {
        Student s = db.Find(id);     // Model
        return View(s);              // View named Details.cshtml
    }
}
```

**View (idea)**

```html
<h2>@Model.Name</h2>
<p>Marks: @Model.Marks</p>
```

**Why MVC exists:** large teams — designers edit views, others edit models; URLs are clean; less hidden ViewState.

**Say it your way:**  
*“MVC splits the app into Model (data), View (screen), and Controller (decides). ASP.NET MVC is different from Web Forms because it does not rely on PostBack and ViewState. This course mainly uses Web Forms; MVC is an introduction.”*

---

# 9. Unit Summary Cheat Sheet

| Topic | Remember |
|---|---|
| Web.config | XML settings, connectionStrings, appSettings, customErrors, session |
| SiteMapPath | Breadcrumb from Web.sitemap |
| User Control | `.ascx` reusable block |
| User Profile | Extra user fields; Profile.Save() |
| Web service | [WebMethod] on .asmx; WSDL menu |
| Consume | Add service reference → proxy → call |
| Unstructured | On Error Goto (old VB) |
| Structured | try / catch / finally |
| DB errors | catch SqlException, use using() |
| MVC | Model–View–Controller; routing; no ViewState |

**Full forms:** SOAP, WSDL, MVC, XML, JSON, ASMX (ASP.NET Web Service file).

---

# 10. Exam Practice

### 2 marks

1. What is `Web.config`?  
2. What is a User Control?  
3. What is SiteMapPath?  
4. What is a web service?  
5. What is WSDL?  
6. What is MVC?  
7. What is `try-catch`?  
8. What is User Profile?

### 3–4 marks

1. Master Page vs User Control.  
2. Unstructured vs structured error handling.  
3. How do you read a connection string from `Web.config`?  
4. Steps to consume an ASMX service.  
5. Web Forms vs MVC (four points).

### 5–7 marks

1. Write a user control and show how a page uses it.  
2. Explain error handling in database with C# snippet.  
3. Explain MVC with a diagram and one student-details example.  
4. Design `Web.config` entries for connection string, theme, session timeout, and 404 page.

---

**Prev:** [Unit 4](./Unit4-Client-Server-Communication.md) · **Lab:** [Lab Practicals Manual](./Lab-Practicals-Manual.md) · **Index:** [00-INDEX-README.md](./00-INDEX-README.md)
