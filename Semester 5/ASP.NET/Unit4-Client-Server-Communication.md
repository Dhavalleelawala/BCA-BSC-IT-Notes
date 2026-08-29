# Unit 4: Client–Server Communication

**Course:** ASP.NET (006301505) — Semester 5  
**Hours:** 6 | **Weightage:** 20% | **CO:** CO1, CO4  
**Textbooks:** Dave Mercer — *ASP.NET – A Beginner’s Guide* · Matthew MacDonald — *The Complete Reference ASP.NET*

---

## How to read this unit

A website is a **conversation**: the **browser (client)** asks; the **server** answers. This unit is about **how they pass extra information**: hidden in the address, saved on the PC, or remembered on the server.

**Need this first**

HTTP is **stateless** **(does not remember you by default)**. Each request looks new. If you add items to a cart on page 1, page 2 will **forget** unless we use cookies, session, or query string.

---

## Table of Contents

1. [Communications with Web Browser](#1-communications-with-web-browser)
2. [Response Object](#2-response-object)
3. [Cookies](#3-cookies)
4. [Query String](#4-query-string)
5. [Session Management and Variable Scope](#5-session-management-and-variable-scope)
6. [Choosing the right tool (compare)](#6-choosing-the-right-tool-compare)
7. [Unit Summary Cheat Sheet](#7-unit-summary-cheat-sheet)
8. [Exam Practice](#8-exam-practice)

---

## Learning Outcomes

- Explain client–server talk and why HTTP is stateless  
- Use `Response.Write`, `Redirect`, `End`  
- Create, read, and expire cookies  
- Pass data in the URL with QueryString  
- Use Session for login; explain Application, ViewState, and variable scope  

---

# 1. Communications with Web Browser

### In simple words

The **browser** is the **client**. **IIS + ASP.NET** is the **server**. They communicate with **HTTP requests and HTTP responses**.

### Hard words

| Term | Meaning |
|---|---|
| **Client** | Browser (or app) that **asks** for a page |
| **Server** | Computer that **runs** ASP.NET and **sends** HTML |
| **Request** | What the browser sends (URL, form data, cookies) |
| **Response** | What the server sends back (HTML, headers, cookies) |
| **HTTP GET** | “Give me this page” — data can sit in the **URL** |
| **HTTP POST** | “Here is form data” — data in the **body** (not the address bar) |
| **Stateless** | Server does not automatically remember the last visit |
| **Header** | Extra info with the message (content type, set-cookie, …) |
| **Round trip** | One full ask-and-answer |

### In detail

```
Browser                              Server (IIS / ASP.NET)
   |                                        |
   |  ---- HTTP Request (GET/POST) -------> |
   |       URL, cookies, form fields        |
   |                                        |  Run Page_Load, events
   |                                        |  Read Session / DB
   |  <--- HTTP Response -------------------|
   |       HTML, Set-Cookie, Redirect       |
   |                                        |
   |  User sees the page                    |
```

**Request object** (`Request`) = incoming.  
**Response object** (`Response`) = outgoing (next topic).

Useful **Request** members (need-to-know):

| Property | Meaning |
|---|---|
| `Request.QueryString["id"]` | Value from URL |
| `Request.Cookies["user"]` | Cookie sent by browser |
| `Request.Form["txtName"]` | Posted form field (HTML name) |
| `Request.Url` | Full address |
| `Request.Browser` | Browser info |
| `Request.UserHostAddress` | IP (approximate) |

**GET vs POST (exam table)**

| | GET | POST |
|---|---|---|
| Where is data? | In URL | In request body |
| Visible? | Yes (address bar, history) | Not in URL |
| Bookmark? | Easy | No |
| Size limit | Smaller | Larger |
| Use | Search, links, QueryString | Passwords, long forms |

**Say it your way:**  
*“The browser sends a request; ASP.NET sends a response. HTTP is stateless, so we use cookies, query string or session if we must remember the user.”*

---

# 2. Response Object

### In simple words

**`Response`** is the server’s **mouth**. It writes HTML, sends the user to another page, or stops the page.

### Hard words

| Term | Meaning |
|---|---|
| **`HttpResponse`** | Class behind `Response` |
| **`Write`** | Send text/HTML to the browser |
| **`Redirect`** | Tell browser: “go to this other URL” |
| **`End`** | Stop processing this page |
| **`ContentType`** | What we are sending: `text/html`, `application/pdf` |
| **`AddHeader` / `AppendHeader`** | Extra response headers |
| **`Flush`** | Send buffered output now |
| **`Cookies`** | Collection of cookies we **send** to the browser |
| **Status code** | 200 OK, 302 Redirect, 404 Not Found |

### In detail

**Common methods**

```csharp
Response.Write("Hello from server");           // raw text into the page
Response.Redirect("Home.aspx");                // 302 — browser requests Home.aspx
Response.Redirect("Home.aspx?msg=ok");         // redirect + query string
Response.End();                                // stop (careful: can throw ThreadAbort)
```

**Redirect vs Transfer (good 3-mark)**

| | `Response.Redirect` | `Server.Transfer` |
|---|---|---|
| Who requests next page? | **Browser** (new request) | **Server** (internal) |
| URL in address bar | Changes | Usually **stays** on first page |
| Can go to another website? | Yes | No (same app) |
| Typical use | After login go to dashboard | Hide URL / keep context |

**Output a file (idea)**

```csharp
Response.ContentType = "text/plain";
Response.AddHeader("Content-Disposition", "attachment; filename=hello.txt");
Response.Write("This file was created by ASP.NET");
Response.End();
```

### Practical example — welcome + redirect

**`Go.aspx.cs`**

```csharp
protected void btnGo_Click(object sender, EventArgs e)
{
    if (txtName.Text.Trim() == "")
    {
        Response.Write("<script>alert('Please type a name');</script>");
        return;
    }
    Response.Redirect("Welcome.aspx?name=" + Server.UrlEncode(txtName.Text));
}
```

`Server.UrlEncode` **(make text safe for a URL)** turns spaces and special characters into `%20` etc.

**Say it your way:**  
*“Response.Write sends text to the browser. Response.Redirect sends the user to another page. Response.End stops the current page.”*

---

# 3. Cookies

### In simple words

A **cookie** is a **small note** the server asks the **browser to store**. Next time the browser visits, it **sends the note back**. Used for “remember me”, last theme, last city.

### Hard words

| Term | Meaning |
|---|---|
| **Cookie** | Small name–value text stored by the browser |
| **Persistent cookie** | Has **expiry date** — lives after closing the browser |
| **Session cookie** | **No expiry** — dies when the browser closes |
| **`HttpCookie`** | C# class for one cookie |
| **`Expires`** | How long to keep it |
| **`HttpOnly`** | JavaScript cannot read it (safer) |
| **Size limit** | About **4 KB** per cookie — not for big data |

### In detail

**Create (send) a cookie**

```csharp
HttpCookie ck = new HttpCookie("UserName");
ck.Value = txtName.Text;
ck.Expires = DateTime.Now.AddDays(7);   // persistent for 7 days
ck.HttpOnly = true;
Response.Cookies.Add(ck);
```

**Read a cookie**

```csharp
if (Request.Cookies["UserName"] != null)
{
    lbl.Text = "Welcome back, " + Request.Cookies["UserName"].Value;
}
```

**Delete a cookie** — you cannot wipe the user’s disk directly; you **expire** it in the past:

```csharp
if (Request.Cookies["UserName"] != null)
{
    HttpCookie ck = new HttpCookie("UserName");
    ck.Expires = DateTime.Now.AddDays(-1);
    Response.Cookies.Add(ck);
}
```

**Security (students must know)**

- Do **not** store passwords in cookies.  
- Cookies can be stolen (**session hijack** idea). Prefer Session for login.  
- Users can **disable** cookies.

**Multi-value cookie**

```csharp
HttpCookie ck = new HttpCookie("Pref");
ck["City"] = "Surat";
ck["Theme"] = "Green";
ck.Expires = DateTime.Now.AddMonths(1);
Response.Cookies.Add(ck);
// read: Request.Cookies["Pref"]["City"]
```

### Practical example

Page 1 button saves cookie; page 2 Label shows it. (Full code in lab practical 8.)

**Say it your way:**  
*“A cookie is a small text stored on the client. We add it with Response.Cookies and read it with Request.Cookies. Set Expires for a lasting cookie. Never store passwords there.”*

---

# 4. Query String

### In simple words

A **query string** is the **tail of the URL** after `?`.  
Example: `Details.aspx?roll=12&mode=view`  
Here `roll` is 12 and `mode` is view.

### Hard words

| Term | Meaning |
|---|---|
| **Query string** | Name=value pairs in the URL |
| **`?`** | Starts the query string |
| **`&`** | Separates pairs |
| **`Request.QueryString["roll"]`** | Read one value |
| **Visible** | Anyone can see and change it |

### In detail

**Pass data**

```csharp
Response.Redirect("Details.aspx?roll=" + txtRoll.Text);
```

**HyperLink**

```aspx
<asp:HyperLink ID="hl" runat="server" NavigateUrl="Details.aspx?roll=2" Text="See Ravi" />
```

**Read**

```csharp
protected void Page_Load(object sender, EventArgs e)
{
    if (Request.QueryString["roll"] != null)
    {
        lblRoll.Text = "Roll = " + Request.QueryString["roll"];
    }
    else
    {
        lblRoll.Text = "No roll number in the URL.";
    }
}
```

**Always check for null.** If the student opens `Details.aspx` with no `?roll=`, the program must not crash.

**Good uses:** product id, page number, search word.  
**Bad uses:** password, marks you don’t want edited in the address bar. For those, use **Session** and check on the server.

**Encode** names with spaces: `Server.UrlEncode(name)`.

**Say it your way:**  
*“Query string passes data in the URL after a question mark. It is easy to bookmark but visible and changeable, so it is not for secrets.”*

---

# 5. Session Management and Variable Scope

### In simple words

**Session** is a **cupboard on the server** for **one user**. After login, you store `Session["User"] = "Asha"`. Every page can read it until timeout or logout.

**Variable scope** means: **how long** a variable lives and **who** can see it.

### Hard words

| Term | Meaning |
|---|---|
| **Session** | Server-side data for **one browser session** |
| **`SessionID`** | Unique id (often kept in a cookie named `ASP.NET_SessionId`) |
| **Timeout** | Minutes of **idle** time before session dies (default often 20) |
| **`Abandon` / `Clear`** | End session / remove keys |
| **Application** | Data **shared by all users** of the site |
| **ViewState** | Per-page hidden field (Unit 2) |
| **Local variable** | Lives only inside a method |
| **Instance / page field** | Lives only for **this request** unless you store it |
| **Static** | Shared — dangerous on web if it holds user data |

### In detail

#### 5.1 Session

```csharp
// login success
Session["UserName"] = txtUser.Text;
Session["Role"] = "Student";
Session.Timeout = 20;   // 20 minutes
Response.Redirect("Home.aspx");
```

```csharp
// Home.aspx
if (Session["UserName"] == null)
{
    Response.Redirect("Login.aspx");  // not logged in
}
lbl.Text = "Hello " + Session["UserName"].ToString();
```

```csharp
// logout
Session.Clear();     // remove items
Session.Abandon();   // end this session
Response.Redirect("Login.aspx");
```

**Where is session stored? (viva)**

| Mode | Where | Note |
|---|---|---|
| InProc (default) | Server **memory** | Fast; lost if IIS restarts |
| StateServer | Separate Windows service | Survives app restart |
| SQLServer | Database | Best for many servers (web farm) |

Set in `web.config` (Unit 5). For lab, **InProc** is fine.

#### 5.2 Application state

```csharp
Application.Lock();
Application["Visits"] = Convert.ToInt32(Application["Visits"] ?? 0) + 1;
Application.UnLock();
lbl.Text = "Total visits = " + Application["Visits"];
```

`Lock` / `UnLock` stop two users updating at the **same time**.

#### 5.3 Variable scope table (syllabus: “Session Management and Variable Scope”)

| Scope | Lives | Seen by | Example |
|---|---|---|---|
| Local | One method | That method | `int sum = a+b;` in Click |
| Page field | One request | That page class | `int x;` as class field — **resets** next PostBack unless ViewState/Session |
| ViewState | That page, across PostBacks | Same user, same page | `ViewState["step"] = 2;` |
| Cookie | Until expiry | That browser, all pages (if path allows) | preference |
| QueryString | That URL | Anyone who has the link | `?id=5` |
| Session | Until timeout / abandon | **One user**, all pages | login name |
| Application | Until site restarts | **All users** | hit counter |

**Important student trap:** a C# field on the page class does **not** remember values after PostBack. HTTP is stateless; a **new page object** is created each request. Use ViewState or Session.

```csharp
int clickCount = 0;   // WRONG idea for a counter across clicks

protected void btn_Click(object sender, EventArgs e)
{
    clickCount++;     // always starts from 0 each request
}
```

Correct:

```csharp
int n = Convert.ToInt32(ViewState["n"] ?? 0);
n++;
ViewState["n"] = n;
```

### Practical example — mini login with Session

**`Login.aspx.cs`**

```csharp
protected void btnLogin_Click(object sender, EventArgs e)
{
    if (txtUser.Text == "student" && txtPass.Text == "123")
    {
        Session["UserName"] = txtUser.Text;
        Response.Redirect("Home.aspx");
    }
    else
        lblErr.Text = "Invalid login";
}
```

**`Home.aspx.cs`**

```csharp
protected void Page_Load(object sender, EventArgs e)
{
    if (Session["UserName"] == null)
        Response.Redirect("Login.aspx");
    lblHi.Text = "Logged in as " + Session["UserName"];
}

protected void btnLogout_Click(object sender, EventArgs e)
{
    Session.Abandon();
    Response.Redirect("Login.aspx");
}
```

**Say it your way:**  
*“Session stores data for one user on the server. It is good for login. Application is for all users. ViewState is only for one page. Local variables die when the method ends. Page fields die after each request.”*

---

# 6. Choosing the right tool (compare)

| Need | Use | Why |
|---|---|---|
| Pass id in a link | QueryString | Simple, bookmarkable |
| Remember theme 7 days | Cookie | Lives on client |
| Login name | Session | Not visible, per user |
| Hit counter | Application | Shared |
| Keep text box values after click | ViewState (automatic for many controls) | Per page |
| Password | **Never** query string or cookie | Session after check, or don’t store |

**Cookie vs Session (classic 4-mark)**

| | Cookie | Session |
|---|---|---|
| Stored | Client (browser) | Server |
| Size | Small (~4 KB) | Larger |
| Security | Weaker | Stronger |
| Survives closing browser? | If persistent | Usually no |
| Depends on cookies? | Yes | Usually uses a session-id cookie |

---

# 7. Unit Summary Cheat Sheet

| Object / idea | Job |
|---|---|
| Request | Incoming data |
| Response | Outgoing data / redirect |
| Cookie | Small client memory |
| QueryString | Data in URL |
| Session | Per-user server memory |
| Application | All-users server memory |
| ViewState | Per-page hidden state |
| Scope | How long and who sees a variable |

**Full forms:** HTTP — HyperText Transfer Protocol · URL — Uniform Resource Locator.

---

# 8. Exam Practice

### 2 marks

1. Why is HTTP called stateless?  
2. What is `Response.Redirect`?  
3. What is a cookie?  
4. What is a query string?  
5. What is Session?  
6. `Session.Abandon` vs `Session.Clear` (one line each).  
7. What is Application state?  
8. GET vs POST (two points).

### 3–4 marks

1. Cookie vs Session.  
2. Redirect vs Server.Transfer.  
3. Explain variable scope in ASP.NET with a table.  
4. How do you delete a cookie?

### 5–7 marks

1. Write login + home + logout using Session.  
2. Write code to create a 7-day cookie and read it on another page.  
3. Pass `roll` with QueryString and display student details (explain why Session is better for marks).  
4. Explain with a diagram: request, response, cookie, session.

---

**Prev:** [Unit 3](./Unit3-Database-Access.md) · **Next:** [Unit 5 — Advance ASP.NET](./Unit5-Advance-ASP.NET.md)
