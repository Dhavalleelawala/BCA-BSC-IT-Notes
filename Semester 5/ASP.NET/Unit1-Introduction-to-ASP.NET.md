# Unit 1: Introduction to ASP.NET

**Course:** ASP.NET (006301505) — Semester 5  
**Hours:** 6 | **Weightage:** 20% | **CO:** CO1, CO2  
**Textbooks:** Dave Mercer — *ASP.NET – A Beginner’s Guide* · Mridula Parihar et al. — *ASP.NET Bible*

---

## How to read this unit

| Block | What it is |
|---|---|
| **In simple words** | Easy meaning (2-mark / 3-mark style) |
| **Hard words** | Technical term **(plain meaning in brackets)** |
| **In detail** | Full explanation you can rewrite in your own words |
| **Practical example** | Type this in Visual Studio and see the result |
| **Say it your way** | One sentence starter so you practise using **your** words |

**Lab setup (do this once):**

1. Download **Visual Studio 2022 Community** (free) from Microsoft.  
2. During install, tick **ASP.NET and web development**.  
3. File → New → Project → **ASP.NET Web Application (.NET Framework)** → name it `Unit1Demo` → choose **Web Forms** → Create.  
4. Press **F5** to run. A browser opens with your site.

> These notes use **C#** (C Sharp — a programming language like C, used in .NET). You already know **C** and **HTML**, so C# will feel familiar.

---

## Table of Contents

1. [Need-to-know first: web idea in simple language](#1-need-to-know-first-web-idea-in-simple-language)
2. [.NET Framework](#2-net-framework)
3. [Compile Code](#3-compile-code)
4. [Code Behind and Inline Coding](#4-code-behind-and-inline-coding)
5. [The Common Language Runtime (CLR)](#5-the-common-language-runtime-clr)
6. [Object Oriented Concepts](#6-object-oriented-concepts)
7. [Event Driven Programming](#7-event-driven-programming)
8. [Unit Summary Cheat Sheet](#8-unit-summary-cheat-sheet)
9. [Exam Practice](#9-exam-practice)

---

## Learning Outcomes

- Explain ASP.NET and the .NET Framework in simple words  
- Tell the difference between source code, compiled code, and MSIL  
- Write a page using **inline** coding and using **code-behind**  
- Explain CLR, JIT, CTS, and CLS  
- Use class, object, inheritance, and encapsulation in a small C# example  
- Handle a **Button Click** event on a web page  

---

# 1. Need-to-know first: web idea in simple language

### In simple words

A **website** is a set of pages on the internet. A **web application** is a website that **does work** — login, save marks, print a result. **ASP.NET** is Microsoft’s way to build those working websites.

### Hard words

| Term | Meaning |
|---|---|
| **WWW** (World Wide Web) | The collection of websites we open in a browser |
| **Browser** (web browser) | Program that shows pages — Chrome, Edge, Firefox |
| **Server** (web server) | Computer that **stores** the website and **sends** pages |
| **Client** (the visitor’s computer) | Your PC/phone that **asks** for a page |
| **HTTP** (HyperText Transfer Protocol) | The rule for asking and sending web pages |
| **IIS** (Internet Information Services) | Microsoft’s web server software |
| **Static page** | HTML that never changes (like a printed notice) |
| **Dynamic page** | Page that **changes** — today’s date, logged-in name, data from a database |
| **ASP.NET** (Active Server Pages .NET) | Microsoft technology to make **dynamic** websites using .NET |

### In detail

**How a page reaches you**

```
You (browser / client)
        |
        |  1. Type a URL (web address)  e.g. https://college.edu/result.aspx
        v
Web server (IIS) + ASP.NET
        |
        |  2. ASP.NET runs C# code, may read a database
        v
HTML is sent back
        |
        v
Browser shows the page  (you do NOT see the C# source)
```

**Why we need ASP.NET (not only HTML)**

HTML can draw a form. HTML **cannot** by itself:

- check a password against a database  
- remember a student after login  
- calculate total marks and save them  

ASP.NET runs **on the server**. It can do those jobs, then send **plain HTML** to the browser.

**ASP.NET Web Forms file types you will see**

| File | What it is |
|---|---|
| `.aspx` | The web page (like HTML + ASP.NET controls) |
| `.aspx.cs` | C# code for that page (**code-behind**) |
| `.master` | Shared layout (header/footer) — Unit 2 |
| `Web.config` | Settings file — Unit 5 |
| `.css` | Look and colour of the page |

**ASP vs ASP.NET (exam favourite)**

| Point | Classic ASP | ASP.NET |
|---|---|---|
| Language | Mostly VBScript mixed in HTML | C# or VB.NET, cleaner |
| Compiled? | Interpreted (line by line) | Compiled (faster) |
| OOP | Weak | Full object-oriented |
| Controls | Few | Rich server controls (Unit 2) |
| Error handling | Harder | Better (try-catch, Unit 5) |

**Say it your way:**  
*“ASP.NET is Microsoft’s tool that runs on a server to build websites that can change and save data, not only show fixed HTML.”*

---

# 2. .NET Framework

### In simple words

The **.NET Framework** is a **big toolbox + engine** from Microsoft. You write programs (desktop, web, services). The framework gives you ready-made libraries (code you can reuse) and a runtime (the engine that **runs** your program).

### Hard words

| Term | Meaning |
|---|---|
| **Framework** (ready-made platform) | A complete set of tools and rules so you do not start from zero |
| **Library / BCL** (Base Class Library) | Ready classes for strings, files, dates, web, database |
| **Runtime** | The engine that **executes** your program |
| **Language interoperability** (many languages together) | C#, VB.NET, F# can all use the same .NET libraries |
| **ASP.NET** | The **web** part of .NET |
| **ADO.NET** | The **database** part of .NET (Unit 3) |

### In detail

Think of .NET like a **college campus**:

| Part of campus | .NET part | Job |
|---|---|---|
| Classroom rules + electricity | **CLR** (Common Language Runtime) | Runs and manages programs |
| Library building | **BCL / FCL** (class libraries) | Ready code: `String`, `DateTime`, `File`, `SqlConnection` |
| Different courses, same campus | **Languages** | C#, VB.NET, … |
| Website building | **ASP.NET** | Web Forms / MVC |
| Office records | **ADO.NET** | Talk to SQL Server, etc. |

**Main building blocks of .NET Framework**

1. **CLR** (Common Language Runtime) — the engine (next main topic).  
2. **CTS** (Common Type System) — common data types so `int` in C# matches `Integer` in VB.NET.  
3. **CLS** (Common Language Specification) — a **subset** of CTS rules so different languages can work together.  
4. **BCL / FCL** — thousands of ready classes.  
5. **Languages** — C# is what we use in this course.  
6. **ASP.NET** — web applications.  
7. **ADO.NET** — database access.

**Versions (enough for viva)**

You may hear **.NET Framework 4.8** (Windows, Web Forms — this course) and **.NET 6/8** (newer, cross-platform). For **this UGC paper**, we use **ASP.NET Web Forms on .NET Framework**.

**Why .NET is useful for students**

- You already know **C** — C# syntax is close (`if`, `for`, arrays).  
- One framework for web + database.  
- Visual Studio helps with errors and debugging (finding mistakes).

### Practical example — prove you are on .NET

Add a Label on `Default.aspx` and in `Page_Load` write:

```csharp
protected void Page_Load(object sender, EventArgs e)
{
    Label1.Text = "CLR version: " + Environment.Version.ToString();
}
```

**Expected idea of output:** a version number (proves the runtime is working).

**Say it your way:**  
*“The .NET Framework is Microsoft’s platform that gives a runtime (CLR) and ready libraries so we can build web sites with ASP.NET.”*

---

# 3. Compile Code

### In simple words

**Compile** means: convert the program **you wrote** into a form the computer can run. In .NET this happens in **two steps**, not one.

### Hard words

| Term | Meaning |
|---|---|
| **Source code** | The C# / ASPX you type |
| **Compiler** (translator program) | Tool that converts source code to another form |
| **MSIL / IL / CIL** (Microsoft Intermediate Language / Intermediate Language / Common Intermediate Language) | In-between language, not yet CPU machine code |
| **JIT** (Just-In-Time compiler) | Converts IL to **native** (CPU) code **when the program runs** |
| **Assembly** (`.dll` or `.exe`) | The compiled package of your project |
| **Native code** | Instructions the processor (CPU) actually executes |

### In detail

**In C (what you already know)**

```
hello.c  →  C compiler  →  hello.exe (machine code for one type of CPU)
```

**In .NET (two-step compile)**

```
Your C# files (.cs, .aspx.cs)
        |
        v
   C# compiler (csc)
        |
        v
   MSIL inside an Assembly (.dll)
        |
        v   (when the page is requested)
   JIT compiler inside CLR
        |
        v
   Native machine code for THIS computer
        |
        v
   Page runs, HTML goes to browser
```

**Why two steps?**

- The same `.dll` can run on different machines: **JIT** makes CPU-specific code **on that machine**.  
- Several languages (C#, VB.NET) compile to the **same IL**, so they can work together.

**ASP.NET extra point — first request can be slower**

The first time someone opens `Student.aspx`, ASP.NET may compile that page. Later requests are faster because the compiled result is **cached** (saved in memory for reuse).

**Compile-time vs run-time (exam)**

| | Compile time | Run time |
|---|---|---|
| When | While converting source → IL | While the site is running |
| Example error | Missing `;` , wrong type | Division by zero, file not found |
| Who catches it | Compiler / Visual Studio red underline | CLR / your try-catch (Unit 5) |

### Practical example — see a compile error

```csharp
int marks = "eighty";  // WRONG: string cannot go into int
```

Visual Studio shows an error **before** you run. That is **compile-time**.

Now this compiles, but fails **when you run** if `b` is 0:

```csharp
int a = 10, b = 0;
int c = a / b;   // run-time error: divide by zero
```

**Say it your way:**  
*“In .NET, my C# is first compiled to IL (a middle language). When the page runs, JIT turns IL into machine code for that computer.”*

---

# 4. Code Behind and Inline Coding

### In simple words

There are **two places** you can write C# for a page:

1. **Inline** — C# mixed **inside** the `.aspx` file.  
2. **Code-behind** — C# in a **separate** `.aspx.cs` file (the professional way).

### Hard words

| Term | Meaning |
|---|---|
| **Inline coding** (code in the same page file) | Script in the `.aspx` file |
| **Code-behind** (code in a separate file) | Logic in `.aspx.cs`, design in `.aspx` |
| **Separation of concerns** (keep jobs separate) | HTML look in one file, C# logic in another |
| **Partial class** | One class split across two files (`aspx` + `cs`) that the compiler joins |
| **`Inherits`** | The `.aspx` page **belongs to** the C# class |

### In detail

#### A) Inline coding

C# sits in a `<script runat="server">` block **in the same** `.aspx` file.

**When students use it:** very small demos, lab first hour.  
**Problem:** page becomes messy; designer and programmer fight in one file.

#### B) Code-behind (recommended)

| File | Job |
|---|---|
| `Hello.aspx` | Controls, HTML, labels, buttons |
| `Hello.aspx.cs` | Events, calculations, database later |

The `.aspx` file has a line like:

```aspx
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="Hello.aspx.cs" Inherits="Unit1Demo.Hello" %>
```

| Attribute | Meaning |
|---|---|
| `Language="C#"` | Server code is C# |
| `CodeBehind="Hello.aspx.cs"` | Logic file name |
| `Inherits="Unit1Demo.Hello"` | Class name in that file |
| `AutoEventWireup="true"` | `Page_Load` is connected automatically |

**Comparison table (write this in exams)**

| Point | Inline | Code-behind |
|---|---|---|
| Where is C#? | Inside `.aspx` | Separate `.aspx.cs` |
| Easy to maintain? | No, for big pages | Yes |
| Team work | Hard | Designer vs programmer can split work |
| Recommended | Small examples | Real college / company projects |
| Compilation | Mixed with markup | Class compiled into assembly |

### Practical example — same output, two styles

**1) Inline — `InlineHello.aspx`**

```aspx
<%@ Page Language="C#" %>
<!DOCTYPE html>
<html>
<head runat="server">
  <title>Inline</title>
</head>
<body>
  <form id="form1" runat="server">
    <asp:Button ID="btnGreet" runat="server" Text="Greet me" OnClick="btnGreet_Click" />
    <asp:Label ID="lblMsg" runat="server" />
  </form>
  <script runat="server">
    protected void btnGreet_Click(object sender, EventArgs e)
    {
        lblMsg.Text = "Hello student! This is INLINE coding.";
    }
  </script>
</body>
</html>
```

**2) Code-behind — `Hello.aspx`**

```aspx
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="Hello.aspx.cs" Inherits="Unit1Demo.Hello" %>
<!DOCTYPE html>
<html>
<head runat="server">
  <title>Code Behind</title>
</head>
<body>
  <form id="form1" runat="server">
    <asp:Button ID="btnGreet" runat="server" Text="Greet me" OnClick="btnGreet_Click" />
    <asp:Label ID="lblMsg" runat="server" />
  </form>
</body>
</html>
```

**`Hello.aspx.cs`**

```csharp
using System;

namespace Unit1Demo
{
    public partial class Hello : System.Web.UI.Page
    {
        protected void btnGreet_Click(object sender, EventArgs e)
        {
            lblMsg.Text = "Hello student! This is CODE-BEHIND.";
        }
    }
}
```

**Output (both):** after click, the label shows the hello message.

**Need this:** every server control needs `runat="server"` so ASP.NET can see it. The page must have one `<form runat="server">`.

**Say it your way:**  
*“Inline puts C# inside the aspx file. Code-behind keeps C# in a .cs file so the page stays clean. In college projects we use code-behind.”*

---

# 5. The Common Language Runtime (CLR)

### In simple words

The **CLR** is the **heart / engine** of .NET. It **loads** your program, **runs** it, **manages memory**, and **handles many errors**. You do not talk to the CPU directly; you talk to the CLR.

### Hard words

| Term | Meaning |
|---|---|
| **CLR** (Common Language Runtime) | The engine that runs all .NET programs |
| **Managed code** | Code that runs **under** the CLR (your C#) |
| **Unmanaged code** | Old C/C++ that talks to Windows directly, not via CLR |
| **Garbage collection (GC)** | Automatic cleaning of unused memory |
| **JIT** (Just-In-Time) | IL → native code at run time |
| **CTS** (Common Type System) | Shared rules for data types |
| **CLS** (Common Language Specification) | Rules so many languages can work together |
| **Exception** (runtime error object) | An error the program can catch |
| **Security / CAS** (Code Access Security — older idea) | Limits what code is allowed to do |

### In detail

**Main jobs of CLR (learn this list)**

1. **Convert IL to native code** using JIT.  
2. **Memory management** — allocate memory; **garbage collector** frees unused objects. In C you used `malloc`/`free`. In C# you usually **do not** free memory by hand.  
3. **Type safety** — stops many wrong conversions (e.g. treating a string as an integer without conversion).  
4. **Exception handling** — structured errors (`try` / `catch`) — more in Unit 5.  
5. **Security** — checks permissions.  
6. **Thread support** — can run more than one task (advanced).  
7. **Language independence** — C# and VB.NET both run on the **same** CLR.

**Picture**

```
   C# source          VB.NET source
        \                /
         \              /
          v            v
           IL + metadata  (inside .dll)
                  |
                  v
            +-----------+
            |    CLR    |  JIT, GC, security, exceptions
            +-----------+
                  |
                  v
            Native code + Windows / IIS
```

**CLR vs .NET Framework (don’t mix them in the exam)**

| | .NET Framework | CLR |
|---|---|---|
| What | Whole platform (libraries + runtime + languages) | Only the **runtime engine** |
| Contains | CLR + BCL + ASP.NET + ADO.NET + … | JIT, GC, type checker, … |

**Say it your way:**  
*“CLR is the engine of .NET. It runs managed code, converts IL to machine code with JIT, and cleans memory with garbage collection.”*

---

# 6. Object Oriented Concepts

### In simple words

**OOP** (Object-Oriented Programming) means we design programs as **objects** (things) that have **data** and **actions**. A **Student** object can have `Name`, `Marks` and an action `ShowResult()`.

You used **functions** and **structs** in C. C# uses **classes** as the main building block.

### Hard words

| Term | Meaning |
|---|---|
| **Class** (blueprint / mould) | Design of a thing — e.g. `Student` |
| **Object** (instance) | A real item made from the class — e.g. `s1` is one student |
| **Encapsulation** (wrapping / hiding) | Keep data private; use methods to read/write |
| **Inheritance** (reuse by child class) | New class **gets** features of an old class |
| **Polymorphism** (many forms) | Same method name, different behaviour |
| **Abstraction** (show only what is needed) | Hide inner details; show a simple face |
| **Property** | C# style getter/setter for a field |
| **Constructor** | Special method that **runs when object is created** |
| **Namespace** | Surname for classes so names don’t clash (`System.Web.UI`) |

### In detail

ASP.NET pages themselves are classes: `public partial class Hello : System.Web.UI.Page`  
`Hello` **inherits** from `Page`. That is OOP on every web page.

#### 6.1 Class and object

```csharp
public class Student
{
    public string Name;
    public int Marks;

    public string Grade()
    {
        if (Marks >= 40) return "Pass";
        return "Fail";
    }
}

// use:
Student s1 = new Student();
s1.Name = "Riya";
s1.Marks = 72;
```

#### 6.2 Encapsulation

```csharp
public class Student
{
    private int marks;   // hidden

    public int Marks
    {
        get { return marks; }
        set
        {
            if (value < 0 || value > 100)
                throw new Exception("Marks must be 0 to 100");
            marks = value;
        }
    }
}
```

We **protect** marks so nobody can set 500 by mistake.

#### 6.3 Inheritance

```csharp
public class Person
{
    public string Name { get; set; }
}

public class Student : Person   // Student IS-A Person
{
    public int RollNo { get; set; }
}
```

`Student` automatically has `Name`.

#### 6.4 Polymorphism (simple)

```csharp
public class Shape
{
    public virtual double Area() { return 0; }
}

public class Circle : Shape
{
    public double R { get; set; }
    public override double Area() { return 3.14 * R * R; }
}
```

`Area()` has **many forms**.

#### 6.5 Abstraction

A **button** on a web page: you call `btnSave.Text = "Save"`. You do **not** need to know how the browser draws the button. That is abstraction.

**OOP in ASP.NET (why this unit includes it)**

| OOP idea | Where you see it |
|---|---|
| Class / object | Each page is a class; `Button`, `Label` are objects |
| Inheritance | Your page `: System.Web.UI.Page` |
| Encapsulation | Properties like `TextBox1.Text` |
| Events | Methods that run when something happens (next topic) |

### Practical example — OOP on a web page

**`OOPDemo.aspx`** — Button + Label  

**`OOPDemo.aspx.cs`**

```csharp
using System;

public class Book
{
    public string Title { get; set; }
    public int Pages { get; set; }

    public string Info()
    {
        return Title + " has " + Pages + " pages.";
    }
}

public partial class OOPDemo : System.Web.UI.Page
{
    protected void btnShow_Click(object sender, EventArgs e)
    {
        Book b = new Book();
        b.Title = "ASP.NET Notes";
        b.Pages = 120;
        lblOut.Text = b.Info();
    }
}
```

**Output:** `ASP.NET Notes has 120 pages.`

**Say it your way:**  
*“A class is a design. An object is a real copy. Encapsulation hides data. Inheritance lets a child class reuse a parent. Polymorphism means one name, many behaviours.”*

---

# 7. Event Driven Programming

### In simple words

In old **C console** programs, **you** decide the order: first `scanf`, then calculate, then `printf`.  
In **event-driven** programs, the user does something (click, select, load page) and **that event** starts a piece of code.

A website is event-driven: nobody clicks → your click method does not run.

### Hard words

| Term | Meaning |
|---|---|
| **Event** (something that happened) | Click, page load, text changed, selected index changed |
| **Event handler** (method that answers the event) | e.g. `btnSave_Click` |
| **Delegate** (type-safe function pointer) | How .NET connects event → method (advanced viva) |
| **PostBack** (page sent back to server) | Browser sends the form to the server so the event can run (Unit 2) |
| **Page Life Cycle** (steps of one request) | Init → Load → Event handlers → Render → Unload |
| **`Page_Load`** | Event that runs **every time** the page loads (first time and after every click) |
| **`IsPostBack`** | `false` on first visit; `true` after a button click |

### In detail

**Console (C) vs Web (ASP.NET)**

| Console C | ASP.NET Web Forms |
|---|---|
| Starts at `main()` | Starts when a **request** comes |
| Order is fixed in code | Order depends on **user actions** |
| One user, one run | Many users, many clicks |

**Important events on a page**

| Event | When it runs | Typical use |
|---|---|---|
| `Page_Load` | Every request | Fill dropdown first time |
| `Button.Click` | User clicks that button | Save / calculate |
| `SelectedIndexChanged` | User changes a list | Load related data |
| `Page_Unload` | After HTML is sent | Cleanup (rare in this course) |

**Page life cycle (enough for this unit)**

```
1. Page request comes from browser
2. Page_Init     (controls created)
3. Page_Load     (your Page_Load runs)
4. Control events (Click, etc.)   ← only on PostBack
5. Render        (HTML is built)
6. HTML sent to browser
```

**Golden rule with `Page_Load`**

```csharp
protected void Page_Load(object sender, EventArgs e)
{
    if (!IsPostBack)
    {
        // runs ONLY the first time the page is opened
        ddlCity.Items.Add("Ahmedabad");
        ddlCity.Items.Add("Surat");
    }
}
```

If you fill the dropdown **without** `if (!IsPostBack)`, every click **adds the items again**. Students lose marks for this in lab viva.

### Practical example — event-driven calculator (add two numbers)

**`Add.aspx`**

```aspx
<form id="form1" runat="server">
  Number 1: <asp:TextBox ID="txtA" runat="server" /><br />
  Number 2: <asp:TextBox ID="txtB" runat="server" /><br />
  <asp:Button ID="btnAdd" runat="server" Text="Add" OnClick="btnAdd_Click" />
  <asp:Label ID="lblSum" runat="server" Font-Bold="true" />
</form>
```

**`Add.aspx.cs`**

```csharp
using System;

public partial class Add : System.Web.UI.Page
{
    protected void Page_Load(object sender, EventArgs e)
    {
        if (!IsPostBack)
        {
            lblSum.Text = "Enter numbers and click Add.";
        }
    }

    protected void btnAdd_Click(object sender, EventArgs e)
    {
        int a = Convert.ToInt32(txtA.Text);
        int b = Convert.ToInt32(txtB.Text);
        lblSum.Text = "Sum = " + (a + b);
    }
}
```

**What happens when you click Add**

1. Browser **posts** the form to the server (PostBack).  
2. `Page_Load` runs (`IsPostBack` is true).  
3. `btnAdd_Click` runs.  
4. New HTML with the sum comes back.

That chain **is** event-driven programming on the web.

**Say it your way:**  
*“Event-driven means code runs when something happens, like a click. In ASP.NET, a click sends the page to the server (PostBack) and the matching event method runs.”*

---

# 8. Unit Summary Cheat Sheet

| Topic | One-line revision |
|---|---|
| ASP.NET | Microsoft server-side technology for dynamic websites |
| .NET Framework | Platform = CLR + libraries + languages + ASP.NET + ADO.NET |
| Compile | Source → IL (compile) → native code (JIT at run time) |
| Inline | C# inside `.aspx` |
| Code-behind | C# in `.aspx.cs` (preferred) |
| CLR | Runtime engine: JIT, GC, security, exceptions |
| CTS / CLS | Common types / rules for many languages |
| Class / Object | Blueprint / real copy |
| Encapsulation | Hide data, use properties |
| Inheritance | Child reuses parent |
| Event | Click, Load, … handled by a method |
| `IsPostBack` | First visit vs after button click |

**Full forms (2 marks)**

- ASP.NET — Active Server Pages .NET  
- CLR — Common Language Runtime  
- CTS — Common Type System  
- CLS — Common Language Specification  
- IL / MSIL / CIL — (Microsoft / Common) Intermediate Language  
- JIT — Just-In-Time (compiler)  
- IIS — Internet Information Services  
- OOP — Object-Oriented Programming  
- BCL — Base Class Library  
- GC — Garbage Collection  

---

# 9. Exam Practice

### 2 marks

1. What is ASP.NET?  
2. What is the .NET Framework?  
3. What is CLR?  
4. What is JIT?  
5. What is MSIL?  
6. What is code-behind?  
7. What is an event?  
8. What is `IsPostBack`?

### 3–4 marks

1. Difference: ASP vs ASP.NET.  
2. Difference: inline coding vs code-behind.  
3. Explain two-step compilation in .NET.  
4. List any four functions of CLR.  
5. Explain class and object with a C# snippet.  
6. What is event-driven programming? Give a web example.

### 5–7 marks

1. Draw and explain .NET Framework architecture (CLR, libraries, ASP.NET, languages).  
2. Explain OOP pillars (encapsulation, inheritance, polymorphism, abstraction) with ASP.NET examples.  
3. Explain page life cycle and write a Button Click program that adds two numbers.

### Write in your own words (practice)

Close the notes. Explain to a friend:

1. Why HTML alone is not enough for a result portal.  
2. Why we prefer code-behind.  
3. What happens from clicking a button to seeing “Sum = 30”.

---

**Next:** [Unit 2 — Server Controls](./Unit2-Server-Controls.md)  
**Related:** [Lab Practical 1](./Lab-Practicals-Manual.md) · [Syllabus](./00-Course-Syllabus.md)
