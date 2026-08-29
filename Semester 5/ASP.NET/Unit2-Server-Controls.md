# Unit 2: Server Controls

**Course:** ASP.NET (006301505) — Semester 5  
**Hours:** 6 | **Weightage:** 20% | **CO:** CO1, CO2, CO4  
**Textbooks:** Dave Mercer — *ASP.NET – A Beginner’s Guide* · Mridula Parihar et al. — *ASP.NET Bible*

---

## How to read this unit

Same pattern as Unit 1: **simple words → hard words in brackets → detail → practical example → say it your way**.

**Need this first:** every ASP.NET Web Form page needs:

```aspx
<form id="form1" runat="server">
   ... all server controls go inside this form ...
</form>
```

`runat="server"` **(run on the server)** tells ASP.NET: “this control is not only HTML; I can use it in C#.”

---

## Table of Contents

1. [Web Server Controls vs HTML Server Controls](#1-web-server-controls-vs-html-server-controls)
2. [PostBack](#2-postback)
3. [Basic Web Server Controls](#3-basic-web-server-controls)
4. [HTML Server Controls (basic)](#4-html-server-controls-basic)
5. [Validation Controls](#5-validation-controls)
6. [ListBox, DataList, Repeater, FormView, GridView](#6-listbox-datalist-repeater-formview-gridview)
7. [Data Binding and Data Binding Events](#7-data-binding-and-data-binding-events)
8. [Navigation Controls](#8-navigation-controls)
9. [Login Control](#9-login-control)
10. [Master Page](#10-master-page)
11. [Themes and CSS](#11-themes-and-css)
12. [Unit Summary Cheat Sheet](#12-unit-summary-cheat-sheet)
13. [Exam Practice](#13-exam-practice)

---

## Learning Outcomes

- Explain PostBack and `IsPostBack`  
- Use Label, TextBox, Button, CheckBox, RadioButton, DropDownList, ListBox  
- Validate a form without writing long if-else  
- Bind data to GridView, DataList, Repeater, FormView  
- Use Menu / TreeView / SiteMapPath  
- Apply Master Page, Theme, and CSS for an attractive site (CO4)  

---

# 1. Web Server Controls vs HTML Server Controls

### In simple words

A **control** is a ready-made piece on the page: text box, button, grid.  
**Web server controls** start with `<asp:...>` and are made for ASP.NET.  
**HTML server controls** look like normal HTML (`<input>`) but with `runat="server"`.

### Hard words

| Term | Meaning |
|---|---|
| **Control** (page part you can program) | Button, text box, table of data, … |
| **Web server control** | `<asp:Button>` — rich, same look on many browsers |
| **HTML server control** | `<input runat="server">` — HTML tag + server ID |
| **Property** | Setting: `Text`, `BackColor`, `Visible` |
| **ID** | Name you use in C# (`txtName.Text`) |

### In detail

| Point | Web server control | HTML server control |
|---|---|---|
| Tag | `<asp:TextBox>` | `<input type="text" runat="server">` |
| Prefix | `asp:` | Normal HTML |
| Programming | Easy, many properties | Fewer properties |
| Browser output | ASP.NET **renders** (draws) suitable HTML | Almost the same HTML you wrote |
| Typical use | Most of this course | When you must keep old HTML |

**Say it your way:**  
*“Web server controls are ASP.NET’s own controls. HTML server controls are HTML tags that the server can also see because of runat=server.”*

---

# 2. PostBack

### In simple words

**PostBack** means: the page is **sent back to the same server page** because the user clicked a button (or changed a list with AutoPostBack). The server runs your C# and sends a **new HTML** page.

### Hard words

| Term | Meaning |
|---|---|
| **PostBack** (send form to same page) | Round trip: browser → server → browser |
| **HTTP POST** | Method that **sends form data** in the request body |
| **ViewState** (hidden saved state) | Hidden field that remembers control values between PostBacks |
| **AutoPostBack** | Control posts **as soon as** the user changes it (no extra button) |
| **`IsPostBack`** | `false` = first open; `true` = came back from a click |

### In detail

**Without PostBack**, C# on the server would never know you clicked “Save”.

```
First visit:  GET  Student.aspx     →  empty form   (IsPostBack = false)
Click Save:   POST Student.aspx     →  event runs   (IsPostBack = true)
```

**ViewState** stores things like “what was in the text box” in a hidden `__VIEWSTATE` field so values do not vanish after PostBack.

**AutoPostBack example:** a DropDownList of departments. When the student changes the department, you want subjects to load **immediately**:

```aspx
<asp:DropDownList ID="ddlDept" runat="server" AutoPostBack="true"
    OnSelectedIndexChanged="ddlDept_SelectedIndexChanged" />
```

**Cost:** every AutoPostBack hits the server. Do not put AutoPostBack on every keypress.

### Practical example

```csharp
protected void Page_Load(object sender, EventArgs e)
{
    if (!IsPostBack)
        lblInfo.Text = "First visit — fill the form.";
    else
        lblInfo.Text = "This is a PostBack.";
}
```

**Say it your way:**  
*“PostBack is when the same page is submitted to the server so click events can run. IsPostBack tells us if this is the first visit or a later submit.”*

---

# 3. Basic Web Server Controls

### In simple words

These are the everyday controls. You drag them from the Toolbox in Visual Studio or type the tags.

### Practical example — registration strip

```aspx
<asp:Label ID="lblName" runat="server" Text="Name:" />
<asp:TextBox ID="txtName" runat="server" /><br />

<asp:Label ID="lblCourse" runat="server" Text="Course:" />
<asp:DropDownList ID="ddlCourse" runat="server">
  <asp:ListItem Text="BCA" />
  <asp:ListItem Text="B.Sc. IT" />
</asp:DropDownList><br />

<asp:CheckBox ID="chkHostel" runat="server" Text="Need hostel" /><br />

<asp:RadioButton ID="rbMale" runat="server" GroupName="g" Text="Male" />
<asp:RadioButton ID="rbFemale" runat="server" GroupName="g" Text="Female" /><br />

<asp:Button ID="btnOk" runat="server" Text="Show" OnClick="btnOk_Click" />
<asp:Label ID="lblOut" runat="server" ForeColor="Green" />
```

```csharp
protected void btnOk_Click(object sender, EventArgs e)
{
    string gender = rbMale.Checked ? "Male" : (rbFemale.Checked ? "Female" : "Not selected");
    lblOut.Text = txtName.Text + " | " + ddlCourse.SelectedItem.Text
                + " | Hostel: " + chkHostel.Checked + " | " + gender;
}
```

### Control cheat table

| Control | Job | Important properties |
|---|---|---|
| `Label` | Show text | `Text`, `ForeColor` |
| `TextBox` | Type text | `Text`, `TextMode` (`Password`, `MultiLine`) |
| `Button` | Click | `Text`, `OnClick`, `CausesValidation` |
| `CheckBox` | Yes/No | `Checked`, `Text` |
| `CheckBoxList` | Many ticks | `Items`, `Selected` |
| `RadioButton` | One choice in a **GroupName** | `Checked`, `GroupName` |
| `RadioButtonList` | List of radio options | `SelectedValue` |
| `DropDownList` | Select one from list | `Items`, `SelectedValue`, `AutoPostBack` |
| `Image` | Picture | `ImageUrl` |
| `HyperLink` | Link (no PostBack) | `NavigateUrl` |
| `LinkButton` | Looks like link, **does** PostBack | `OnClick` |
| `Panel` | Box that groups controls | `Visible`, `GroupingText` |
| `Calendar` | Date picker | `SelectedDate` |
| `FileUpload` | Choose a file | `HasFile`, `SaveAs` |
| `HiddenField` | Hidden value | `Value` |

**TextMode examples:** `TextBox` with `TextMode="Password"` hides typing. `TextMode="MultiLine"` is like `<textarea>`.

**Say it your way:**  
*“Web server controls are ready tools. We set properties in aspx and read them in C# after a click.”*

---

# 4. HTML Server Controls (basic)

### In simple words

Take a normal HTML tag, add `runat="server"` and an `id`. Now C# can read it.

### Hard words

| Term | Meaning |
|---|---|
| **HTML server control** | HTML element promoted to the server |
| **`HtmlInputText`** | Server class for `<input type="text" runat="server">` |

### Practical example

```aspx
Name: <input type="text" id="txtHtmlName" runat="server" /><br />
<input type="submit" id="btnHtml" runat="server" value="Go" onserverclick="btnHtml_ServerClick" />
<span id="spnOut" runat="server"></span>
```

```csharp
protected void btnHtml_ServerClick(object sender, EventArgs e)
{
    spnOut.InnerText = "Hello " + txtHtmlName.Value;
}
```

Note: HTML controls use **`Value`** / **`InnerText`**, not always `Text`. Event is often **`onserverclick`**, not `OnClick`.

**Basic HTML server controls to remember**

| HTML | `runat="server"` use |
|---|---|
| `<input type="text">` | Name, password |
| `<input type="submit">` | Button |
| `<input type="checkbox">` | Tick |
| `<select>` | List |
| `<img>` | Image (`Src`) |
| `<a>` | Anchor |
| `<table>`, `<div>`, `<span>` | Layout / output |

**Say it your way:**  
*“HTML server controls are ordinary HTML tags that the server can program because of runat=server.”*

---

# 5. Validation Controls

### In simple words

**Validation** **(checking)** means: do not accept empty name, wrong email, or marks like 999. ASP.NET has **validation controls** that check **before** your save code runs (and also in the browser).

### Hard words

| Term | Meaning |
|---|---|
| **Validation** (check user input) | Is the data acceptable? |
| **Client-side validation** | Check in the **browser** (JavaScript) — fast |
| **Server-side validation** | Check on the **server** — safer (user can turn JS off) |
| **`RequiredFieldValidator`** | Field must not be empty |
| **`RangeValidator`** | Number / date between min and max |
| **`CompareValidator`** | Compare two fields (password = confirm) or type check |
| **`RegularExpressionValidator`** | Pattern (email, mobile) |
| **`CustomValidator`** | Your own rule in C# / JS |
| **`ValidationSummary`** | Show all errors together |
| **`ControlToValidate`** | Which text box to check |
| **`ValidationGroup`** | Only some buttons trigger some validators |

### In detail

Put a validator **next to** the text box. Set `ControlToValidate` to that text box’s ID.

**Important:** `Page.IsValid` in C# — always check on the server:

```csharp
protected void btnSave_Click(object sender, EventArgs e)
{
    if (Page.IsValid)
    {
        lblOut.Text = "Data is OK. We can save.";
    }
}
```

### Practical example — student form

```aspx
Name:
<asp:TextBox ID="txtName" runat="server" />
<asp:RequiredFieldValidator ID="rfvName" runat="server"
    ControlToValidate="txtName" ErrorMessage="Name is required"
    ForeColor="Red" Display="Dynamic" /><br />

Marks:
<asp:TextBox ID="txtMarks" runat="server" />
<asp:RequiredFieldValidator ID="rfvM" runat="server" ControlToValidate="txtMarks"
    ErrorMessage="Marks required" ForeColor="Red" Display="Dynamic" />
<asp:RangeValidator ID="rngM" runat="server" ControlToValidate="txtMarks"
    Type="Integer" MinimumValue="0" MaximumValue="100"
    ErrorMessage="Marks must be 0 to 100" ForeColor="Red" /><br />

Email:
<asp:TextBox ID="txtEmail" runat="server" />
<asp:RegularExpressionValidator ID="revE" runat="server"
    ControlToValidate="txtEmail"
    ValidationExpression="\w+([-+.']\w+)*@\w+([-.]\w+)*\.\w+([-.]\w+)*"
    ErrorMessage="Enter a valid email" ForeColor="Red" /><br />

Password:
<asp:TextBox ID="txtP1" runat="server" TextMode="Password" />
Confirm:
<asp:TextBox ID="txtP2" runat="server" TextMode="Password" />
<asp:CompareValidator ID="cvP" runat="server"
    ControlToValidate="txtP2" ControlToCompare="txtP1"
    ErrorMessage="Passwords do not match" ForeColor="Red" /><br />

<asp:Button ID="btnSave" runat="server" Text="Save" OnClick="btnSave_Click" />
<asp:ValidationSummary ID="vs" runat="server" ForeColor="Red" HeaderText="Please fix:" />
```

**Display:** `Dynamic` shows the message only when there is an error (does not reserve a big blank gap).

**Say it your way:**  
*“Validation controls automatically check the form. RequiredField means not empty, Range means between two values, RegularExpression checks the pattern like email, Compare checks two boxes, and ValidationSummary lists all errors.”*

---

# 6. ListBox, DataList, Repeater, FormView, GridView

### In simple words

These controls **show lists of data**. Some are simple (ListBox). Some look like **tables** (GridView). Some repeat a **template** you design (Repeater, DataList). FormView shows **one record** at a time (like a form).

### Hard words

| Term | Meaning |
|---|---|
| **ListBox** | List; user can pick one or many items |
| **GridView** | Table of rows and columns (most used in labs) |
| **DataList** | Repeats items in a layout you choose |
| **Repeater** | Lightest repeater — you design **all** HTML |
| **FormView** | One record, form layout; can insert/edit/delete |
| **Template** (layout design) | `ItemTemplate`, `HeaderTemplate`, … |
| **`SelectionMode`** | `Single` or `Multiple` for ListBox |

### 6.1 ListBox

```aspx
<asp:ListBox ID="lstCity" runat="server" SelectionMode="Multiple" Rows="4">
  <asp:ListItem>Ahmedabad</asp:ListItem>
  <asp:ListItem>Surat</asp:ListItem>
  <asp:ListItem>Vadodara</asp:ListItem>
</asp:ListBox>
<asp:Button ID="btnShow" runat="server" Text="Selected" OnClick="btnShow_Click" />
```

```csharp
protected void btnShow_Click(object sender, EventArgs e)
{
    string s = "";
    foreach (ListItem item in lstCity.Items)
    {
        if (item.Selected) s += item.Text + " ";
    }
    lblOut.Text = "You selected: " + s;
}
```

### 6.2 GridView (table)

Best for “show all students in a table”. Can sort, page, select a row.

```aspx
<asp:GridView ID="gvStudents" runat="server" AutoGenerateColumns="true"
    Caption="Student List" EmptyDataText="No records" />
```

Fill it in C# (see data binding below) with `gvStudents.DataSource = list; gvStudents.DataBind();`

You can also write **bound columns** by hand:

```aspx
<asp:GridView ID="gvStudents" runat="server" AutoGenerateColumns="false">
  <Columns>
    <asp:BoundField DataField="RollNo" HeaderText="Roll" />
    <asp:BoundField DataField="Name" HeaderText="Name" />
    <asp:BoundField DataField="Marks" HeaderText="Marks" />
  </Columns>
</asp:GridView>
```

### 6.3 DataList

Good for **card** layout (photo + name). Uses templates.

```aspx
<asp:DataList ID="dlBooks" runat="server" RepeatColumns="2">
  <ItemTemplate>
    <b><%# Eval("Title") %></b><br />
    Pages: <%# Eval("Pages") %><br /><br />
  </ItemTemplate>
</asp:DataList>
```

`Eval("Title")` **(evaluate / read that field)** prints the `Title` of the current row.

### 6.4 Repeater

No default table look. You write HTML. Fast and flexible.

```aspx
<asp:Repeater ID="rptBooks" runat="server">
  <HeaderTemplate><ul></HeaderTemplate>
  <ItemTemplate>
    <li><%# Eval("Title") %> — <%# Eval("Pages") %> pages</li>
  </ItemTemplate>
  <FooterTemplate></ul></FooterTemplate>
</asp:Repeater>
```

### 6.5 FormView

Shows **one** record. Templates: `ItemTemplate`, `EditItemTemplate`, `InsertItemTemplate`.

Use when you want “view student profile” rather than a full table.

### Comparison (exam table)

| Control | Shows | Layout | Typical use |
|---|---|---|---|
| ListBox | Items to pick | List | Multi-select cities |
| GridView | Many rows | Table | Admin lists, reports |
| DataList | Many items | Template, can be columns | Product cards |
| Repeater | Many items | Full custom HTML | Menus, custom lists |
| FormView | One record | Form templates | Detail / edit one student |

**Say it your way:**  
*“ListBox is for choosing items. GridView is a table. DataList and Repeater repeat a design for each record. FormView shows one record like a form.”*

---

# 7. Data Binding and Data Binding Events

### In simple words

**Data binding** **(connecting data to a control)** means: you have a list or a table of data, and you tell the control “show this.” Then you call `DataBind()`.

### Hard words

| Term | Meaning |
|---|---|
| **Data binding** | Attach a data source to a control |
| **DataSource** | The list / DataTable / DataSet you give |
| **`DataBind()`** | Command: “now draw the data” |
| **Bound field** | Column mapped to a field name |
| **`Eval` / `Bind`** | Read (Eval) or two-way (Bind) a field in a template |
| **Data-binding events** | Events while binding: `RowDataBound`, `ItemDataBound`, `DataBound` |

### In detail

**Simple binding (no database yet)** — enough for Unit 2 labs; Unit 3 uses SQL.

```csharp
public class Student
{
    public int RollNo { get; set; }
    public string Name { get; set; }
    public int Marks { get; set; }
}

protected void Page_Load(object sender, EventArgs e)
{
    if (!IsPostBack)
    {
        var list = new System.Collections.Generic.List<Student>
        {
            new Student { RollNo = 1, Name = "Asha", Marks = 78 },
            new Student { RollNo = 2, Name = "Ravi", Marks = 55 },
            new Student { RollNo = 3, Name = "Neha", Marks = 91 }
        };
        gvStudents.DataSource = list;
        gvStudents.DataBind();

        rptBooks.DataSource = list; // Repeater can use same list if templates match
        // For books demo, use a book list instead in lab.
    }
}
```

**Data binding events (syllabus)**

| Event | Control | When | Use |
|---|---|---|---|
| `DataBound` | GridView, etc. | After **all** rows bound | Show “Total rows: 10” |
| `RowDataBound` | **GridView** | For **each row** | Colour fail marks in red |
| `ItemDataBound` | Repeater, DataList, FormView | For **each item** | Same idea as RowDataBound |
| `RowCommand` | GridView | Button in a row clicked | Edit / Delete command |
| `SelectedIndexChanged` | GridView / List | User selected a row | Show details |

### Practical example — colour fail students (RowDataBound)

```aspx
<asp:GridView ID="gvStudents" runat="server" AutoGenerateColumns="true"
    OnRowDataBound="gvStudents_RowDataBound" />
```

```csharp
protected void gvStudents_RowDataBound(object sender, GridViewRowEventArgs e)
{
    if (e.Row.RowType == DataControlRowType.DataRow)
    {
        int marks = Convert.ToInt32(DataBinder.Eval(e.Row.DataItem, "Marks"));
        if (marks < 40)
            e.Row.BackColor = System.Drawing.Color.LightPink;
    }
}
```

**Say it your way:**  
*“Data binding means giving data to a control and calling DataBind. RowDataBound runs for each GridView row so we can change colour or text while binding.”*

---

# 8. Navigation Controls

### In simple words

**Navigation** **(moving between pages)** controls build menus and trees so students can open Home, About, Contact without typing URLs.

### Hard words

| Term | Meaning |
|---|---|
| **Menu** | Horizontal or vertical menu |
| **TreeView** | Folder-like tree of links |
| **SiteMapPath** (breadcrumb) | Home > Course > ASP.NET (you are here) |
| **SiteMap** | `Web.sitemap` XML file that lists the site structure |
| **`SiteMapDataSource`** | Control that reads the sitemap and feeds Menu/TreeView |

### In detail

**Step 1 — create `Web.sitemap`** in the project root:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<siteMap xmlns="http://schemas.microsoft.com/AspNet/SiteMap-File-1.0">
  <siteMapNode url="~/Home.aspx" title="Home">
    <siteMapNode url="~/About.aspx" title="About" />
    <siteMapNode url="~/Student.aspx" title="Student Form" />
    <siteMapNode url="~/List.aspx" title="Student List" />
  </siteMapNode>
</siteMap>
```

`~/` **(application root)** means “start from the website folder.”

**Step 2 — on Master Page or a page:**

```aspx
<asp:SiteMapDataSource ID="smds" runat="server" ShowStartingNode="true" />
<asp:Menu ID="mnu" runat="server" DataSourceID="smds" Orientation="Horizontal" />
<asp:TreeView ID="tv" runat="server" DataSourceID="smds" />
<asp:SiteMapPath ID="smp" runat="server" />
```

SiteMapPath is also listed again in Unit 5. Same control — learn it once.

**Say it your way:**  
*“We describe the site in Web.sitemap. Menu and TreeView show that map. SiteMapPath shows the path of the current page like breadcrumbs.”*

---

# 9. Login Control

### In simple words

ASP.NET can show a ready **login box** (user name + password + “Remember me”). For a full membership system you need a **membership database**. In college labs, faculty often accept either:

- the **Login control** connected to membership, **or**  
- a **custom login** with TextBoxes + Session (Unit 4).

### Hard words

| Term | Meaning |
|---|---|
| **Login control** | Ready UI for signing in |
| **Membership** | Built-in user store (users, passwords, roles) |
| **Authentication** (who are you?) | Login check |
| **Authorization** (what may you do?) | Admin vs student pages |

### Practical example — Login control (UI)

```aspx
<asp:Login ID="Login1" runat="server"
    DestinationPageUrl="~/Home.aspx"
    TitleText="Student Login"
    OnAuthenticate="Login1_Authenticate" />
```

**Simple custom check (easy for lab without membership setup):**

```csharp
protected void Login1_Authenticate(object sender, AuthenticateEventArgs e)
{
    if (Login1.UserName == "admin" && Login1.Password == "admin123")
        e.Authenticated = true;
    else
        e.Authenticated = false;
}
```

**Better real project:** store hashed passwords in SQL (Unit 3) and set `e.Authenticated` after a database check. Never submit a real password like `admin123` on the internet — this is a **classroom demo only**.

Related controls you may see in Toolbox: `LoginView`, `LoginStatus`, `LoginName`, `ChangePassword`, `CreateUserWizard`, `PasswordRecovery`.

**Say it your way:**  
*“The Login control is a ready login form. We can check the user in the Authenticate event. For a full site we connect it to a user table in the database.”*

---

# 10. Master Page

### In simple words

A **Master Page** is a **common dress** for the whole site: same header, menu, footer. Child pages only change the **middle content**.

### Hard words

| Term | Meaning |
|---|---|
| **Master Page** (`.master`) | Shared layout |
| **ContentPlaceHolder** | Hole in the master where the child page puts content |
| **Content page** | Normal `.aspx` that **uses** the master |
| **`MasterPageFile`** | Which master this page uses |

### In detail

Without a master page you copy-paste header 20 times. If the college logo changes, you edit 20 files. With a master page you edit **one** file.

**`Site.master`**

```aspx
<%@ Master Language="C#" AutoEventWireup="true" CodeBehind="Site.master.cs" Inherits="Unit2Demo.Site" %>
<!DOCTYPE html>
<html>
<head runat="server">
  <title>College Portal</title>
  <asp:ContentPlaceHolder ID="head" runat="server" />
</head>
<body>
  <form id="form1" runat="server">
    <h2>ABC College — ASP.NET Lab</h2>
    <asp:ContentPlaceHolder ID="MainContent" runat="server" />
    <p>© ABC College</p>
  </form>
</body>
</html>
```

**`Home.aspx` (content page)**

```aspx
<%@ Page Title="Home" Language="C#" MasterPageFile="~/Site.master"
    AutoEventWireup="true" CodeBehind="Home.aspx.cs" Inherits="Unit2Demo.Home" %>

<asp:Content ID="c1" ContentPlaceHolderID="MainContent" runat="server">
  <p>Welcome. This is only the middle part. Header and footer come from the master.</p>
</asp:Content>
```

**Rules**

- Content page has **no** full `<html>` of its own (the master has it).  
- `ContentPlaceHolderID` must match the master’s placeholder ID.  
- You can have **nested** masters (advanced). One master is enough for this course.

**Say it your way:**  
*“A master page is a common layout. Child pages fill ContentPlaceHolder areas so header and footer stay the same on every page.”*

---

# 11. Themes and CSS

### In simple words

**CSS** **(Cascading Style Sheets)** changes colours, fonts, spacing.  
A **Theme** in ASP.NET is a folder of CSS + optional **skins** (default property values for controls) so the whole site can switch look at once.

### Hard words

| Term | Meaning |
|---|---|
| **CSS** | Rules for look: colour, font, margin |
| **Theme** | Named look: folder `App_Themes/Green/` |
| **Skin file** (`.skin`) | Default properties for `asp` controls |
| **`Theme` / `StyleSheetTheme`** | Page or `web.config` setting to apply a theme |
| **SkinID** | Named skin when one control type has many looks |

### In detail

**Folder structure**

```
App_Themes/
  Blue/
    Blue.css
    Button.skin
  Green/
    Green.css
    Button.skin
```

**`Green.css`**

```css
body { font-family: Arial; background: #f3fff3; }
h2 { color: darkgreen; }
```

**`Button.skin`**

```aspx
<asp:Button runat="server" BackColor="DarkGreen" ForeColor="White" Font-Bold="true" />
```

Do **not** put `ID=` in a default skin. That skin applies to **all** buttons.

**Apply theme on one page**

```aspx
<%@ Page Language="C#" Theme="Green" ... %>
```

**Apply for whole site** — in `Web.config` (Unit 5 will show this file more):

```xml
<system.web>
  <pages theme="Green" />
</system.web>
```

**`StyleSheetTheme` vs `Theme`**

| | StyleSheetTheme | Theme |
|---|---|---|
| When applied | Earlier | Later (can **override** control properties) |
| Use | Base look | Strong look that wins |

**CO4 — attractive website:** combine Master Page (structure) + Theme/CSS (look) + sensible labels (usability). Attractive does **not** mean 20 colours; it means **clear, consistent, readable**.

**Say it your way:**  
*“CSS styles HTML. An ASP.NET theme is a folder of CSS and skin files. We apply it on a page or in web.config so all buttons and pages share one look.”*

---

# 12. Unit Summary Cheat Sheet

| Topic | Remember |
|---|---|
| `runat="server"` | Control is programmable in C# |
| PostBack | Form submitted to same page |
| ViewState | Remembers control values |
| Validators | Required, Range, Compare, Regex, Custom, Summary |
| `Page.IsValid` | Check on server before save |
| GridView | Table + RowDataBound |
| Repeater | Custom HTML repeat |
| DataList | Template list, can be multi-column |
| FormView | One record |
| ListBox | Selection list |
| Menu / TreeView / SiteMapPath | Navigation from `Web.sitemap` |
| Login | Ready login UI + Authenticate |
| Master Page | Shared header/footer |
| Theme | `App_Themes` + CSS + .skin |

---

# 13. Exam Practice

### 2 marks

1. What is PostBack?  
2. What is `runat="server"`?  
3. Name any four validation controls.  
4. What is a Master Page?  
5. What is data binding?  
6. What is a Theme in ASP.NET?  
7. GridView vs Repeater (one difference).  
8. What is ViewState?

### 3–4 marks

1. Web server control vs HTML server control.  
2. Explain RequiredFieldValidator and RangeValidator with tags.  
3. Explain `IsPostBack` with a DropDownList example.  
4. What is `RowDataBound`? Why is it used?  
5. How does SiteMapPath work with `Web.sitemap`?

### 5–7 marks

1. Write a form with Name, Marks, Email and suitable validators.  
2. Compare GridView, DataList, Repeater, FormView.  
3. Explain Master Page + Theme to make an attractive consistent site (CO4).  
4. Write steps to bind a list of students to a GridView and colour fail rows.

---

**Prev:** [Unit 1](./Unit1-Introduction-to-ASP.NET.md) · **Next:** [Unit 3 — Database Access](./Unit3-Database-Access.md)
