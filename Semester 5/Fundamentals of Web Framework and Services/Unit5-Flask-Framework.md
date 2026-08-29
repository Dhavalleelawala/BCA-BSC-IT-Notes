# Unit 5: Python Web Framework — Flask

**Course:** Fundamentals of Web Framework and Services (006302503) — Semester 5  
**Hours:** 6 | **Weightage:** 20% | **CO:** CO4  
**Syllabus:** Flask install, WSGI, Jinja2, first app, routing, HTTP methods, templates, request object, sessions, file upload, redirect

---

## How to read this unit

Every topic has **simple words**, **full explanation**, and a **practice program**.  
Create a folder `flask_lab`, put `app.py` in it, HTML files in `templates/`, CSS in `static/`.

---

## Table of Contents

1. [Install Flask and Environment Setup](#1-install-flask-and-environment-setup)
2. [WSGI — Web Server Gateway Interface](#2-wsgi--web-server-gateway-interface)
3. [Jinja2 Template Engine](#3-jinja2-template-engine)
4. [Creating the Flask Class Object](#4-creating-the-flask-class-object)
5. [First Flask App — route(), run(), add_url_rule()](#5-first-flask-app--route-run-add_url_rule)
6. [URL Building and url_for()](#6-url-building-and-url_for)
7. [Flask HTTP Methods](#7-flask-http-methods)
8. [Dynamic Data with Jinja2 (Delimiters, Python in HTML, Static Files)](#8-dynamic-data-with-jinja2)
9. [Request Object, Forms, render_template()](#9-request-object-forms-render_template)
10. [Flask Session](#10-flask-session)
11. [File Uploading](#11-file-uploading)
12. [Redirecting](#12-redirecting)
13. [Complete Mini App (all pieces together)](#13-complete-mini-app)
14. [Unit Summary Cheat Sheet](#14-unit-summary-cheat-sheet)
15. [Exam Practice](#15-exam-practice)

---

## Learning Outcomes

- Install Flask in a virtual environment  
- Explain WSGI and Jinja2  
- Create routes with `route()` and `add_url_rule()`  
- Use `url_for()`, GET/POST, templates, sessions, upload, and `redirect()`  

---

# 1. Install Flask and Environment Setup

### In simple words

**Flask** is a small Python library for making websites. A **virtual environment** (`venv`) is a private folder of packages so Flask does not mix with other Python projects.

### In detail

Flask is a **micro-framework**: it gives routing, request, templates, and sessions. It does not force a huge project structure (unlike Django).

**Why venv?** Different projects can use different Flask versions. `pip install flask` inside venv stays inside that folder.

Typical folders:

```
flask_lab/
  app.py
  templates/     ← HTML (Jinja2)
  static/        ← CSS, JS, images
  uploads/       ← user files
  venv/          ← environment (do not submit this)
```

### Practice program 1 — Install (Windows)

Open Command Prompt:

```bash
mkdir flask_lab
cd flask_lab
python -m venv venv
venv\Scripts\activate
pip install flask
python -c "import flask; print(flask.__version__)"
```

**Linux / macOS**

```bash
python3 -m venv venv
source venv/bin/activate
pip install flask
```

Prompt becomes `(venv) ...` when the environment is on.

Deactivate later with: `deactivate`

---

# 2. WSGI — Web Server Gateway Interface

### In simple words

**WSGI** is a **standard agreement**: how a web server (Apache, Nginx, Gunicorn) should call a Python web app. Flask follows WSGI, so the same app can run on different servers.

### In detail

Without a standard, every framework would talk to Apache in a different way. **WSGI** = one calling style.

```
Browser  →  Web server  →  WSGI  →  Flask app (Python function)
                 ←  HTML response  ←
```

- **Development:** Flask’s built-in server (`app.run()`) uses **Werkzeug** (a WSGI toolkit).  
- **Production:** Gunicorn / Waitress / Apache + mod_wsgi — still WSGI.

**Exam 2 marks:** WSGI is the Python standard interface between a web server and a web application. Flask is a WSGI application.

You rarely write WSGI by hand. Flask hides it. A tiny raw WSGI app looks like:

```python
def app(environ, start_response):
    start_response("200 OK", [("Content-Type", "text/plain")])
    return [b"Hello WSGI"]
```

Flask’s `app` object is a callable like this, with extra features.

---

# 3. Jinja2 Template Engine

### In simple words

A **template engine** fills holes in HTML with Python values. **Jinja2** is Flask’s engine. You write `{{ name }}` in HTML; Flask replaces it with `"Asha"`.

### In detail

**Why not return HTML strings from Python?** Mixing long HTML inside `app.py` is messy. Templates keep **design** in `.html` files and **logic** in Python.

Jinja2 can:

- Print variables  
- Run `if` / `for`  
- Include CSS via `url_for('static', ...)`  
- Inherit layouts (`{% extends %}` — extra, not always in syllabus)

Templates must sit in a folder named **`templates`** next to `app.py` (Flask default).

---

# 4. Creating the Flask Class Object

### In simple words

`app = Flask(__name__)` creates your **application object**. All routes hang on this object.

### In detail

```python
from flask import Flask
app = Flask(__name__)
```

| Piece | Meaning |
|---|---|
| `Flask` | Class from the flask package |
| `__name__` | Current module name. Flask uses it to find `templates/` and `static/` |
| `app` | The WSGI application you will `run()` |

You can set config on it:

```python
app.secret_key = "exam-secret"   # needed for sessions
app.config["UPLOAD_FOLDER"] = "uploads"
```

---

# 5. First Flask App — route(), run(), add_url_rule()

### In simple words

A **route** maps a URL to a Python function.  
`/about` → `about()` returns the About page.  
`app.run()` starts a small server at `http://127.0.0.1:5000`.

### In detail

| Method | Role |
|---|---|
| `@app.route("/path")` | Decorator: bind URL to the next function |
| `app.add_url_rule("/path", "name", view_func)` | Same job without decorator |
| `app.run()` | Start development server |

`run()` useful arguments:

- `debug=True` — auto-reload on code change; show errors (lab only)  
- `host="127.0.0.1"` — this PC only  
- `port=5000` — default Flask port  

**Dynamic route:** `/user/<name>` captures a value from the URL.  
`<int:id>` only accepts integers.

### Practice program 2 — First app

**File:** `app.py`

```python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def home():
    return "Hello Flask!"

@app.route("/about")
def about():
    return "About page — Semester 5"

if __name__ == "__main__":
    app.run(debug=True)
```

Run: `python app.py`  
Open: `http://127.0.0.1:5000/` → `Hello Flask!`  
Open: `http://127.0.0.1:5000/about` → About page

### Practice program 3 — add_url_rule() and dynamic route

```python
from flask import Flask
app = Flask(__name__)

def contact():
    return "Email: office@college.edu"

app.add_url_rule("/contact", "contact", contact)

@app.route("/user/<name>")
def user(name):
    return f"Hello, {name}"

@app.route("/post/<int:id>")
def post(id):
    return f"Post number {id}"

if __name__ == "__main__":
    app.run(debug=True)
```

Visit `/contact`, `/user/Asha`, `/post/7`.

**route vs add_url_rule (exam):** both register a URL. `route` is the decorator style; `add_url_rule` is a method call. Same result.

---

# 6. URL Building and url_for()

### In simple words

Instead of hard-coding `/profile/Asha` in HTML, you write `url_for('profile', user='Asha')`. Flask **builds** the real URL from the **function name**. If you later change the path, links still work.

### In detail

**Advantages of URL building / `url_for()`** (learn 4 points):

1. One place to change the path (`@app.route`)  
2. No broken links after renaming URLs  
3. Works with dynamic parameters  
4. Builds static file URLs: `url_for('static', filename='style.css')`  
5. `redirect(url_for('home'))` is clearer than `redirect("/")`

First argument is the **Python function name**, not the path.

### Practice program 4 — url_for

```python
from flask import Flask, url_for, redirect

app = Flask(__name__)

@app.route("/")
def home():
    return "Home"

@app.route("/profile/<user>")
def profile(user):
    return f"Profile of {user}"

@app.route("/go")
def go():
    return redirect(url_for("profile", user="Asha"))

if __name__ == "__main__":
    app.run(debug=True)
```

Visit `/go` → browser jumps to `/profile/Asha`.

In a template:

```html
<a href="{{ url_for('home') }}">Home</a>
<a href="{{ url_for('profile', user='Ravi') }}">Ravi</a>
```

---

# 7. Flask HTTP Methods

### In simple words

The browser uses a **method** to talk to the server. **GET** means “show me the page”. **POST** means “here is form data, please save it”.

### In detail

| Method | Typical use |
|---|---|
| **GET** | Open a page, search `?q=` |
| **POST** | Submit login / register forms |
| **HEAD** | Like GET but **headers only** (no body) — used by caches |
| **PUT** | Replace / update a resource (APIs) |
| **DELETE** | Remove a resource (APIs) |

Default `@app.route("/")` allows **GET** only. For forms:

```python
@app.route("/login", methods=["GET", "POST"])
```

`request.method` tells you which one arrived.

### Practice program 5 — GET and POST on one URL

```python
from flask import Flask, request
app = Flask(__name__)

@app.route("/login", methods=["GET", "POST"])
def login():
    if request.method == "POST":
        return "Form submitted by POST"
    return "Show login form (GET)"

if __name__ == "__main__":
    app.run(debug=True)
```

Browser address bar = GET. HTML `method="post"` = POST.

---

# 8. Dynamic Data with Jinja2

## 8.1 Delimiters

### In simple words

**Delimiters** are the special brackets Jinja2 understands inside HTML.

### In detail

| Delimiter | Meaning | Example |
|---|---|---|
| `{{ ... }}` | Print a value | `{{ name }}` |
| `{% ... %}` | Statement (if, for, block) | `{% if marks >= 40 %}` |
| `{# ... #}` | Comment (not sent to browser) | `{# draft #}` |

## 8.2 Embedding Python-like statements in HTML

You do **not** put full Python in the template. You put **Jinja** `if` / `for`, which looks similar to Python.

## 8.3 Static files

CSS, JS, images go in **`static/`**. Link them with:

```html
<link rel="stylesheet" href="{{ url_for('static', filename='style.css') }}">
<img src="{{ url_for('static', filename='logo.png') }}">
```

Never use `/static/style.css` only in notes if the app is mounted under a sub-path — `url_for` is the syllabus method.

### Practice program 6 — Template + static CSS

**static/style.css**

```css
body { font-family: Arial; }
.pass { color: green; }
.fail { color: red; }
```

**templates/home.html**

```html
<!DOCTYPE html>
<html>
<head>
  <title>{{ title }}</title>
  <link rel="stylesheet" href="{{ url_for('static', filename='style.css') }}">
</head>
<body>
  <h1>Welcome {{ name }}</h1>

  {# comment: result line #}
  {% if marks >= 40 %}
    <p class="pass">Result: Pass</p>
  {% else %}
    <p class="fail">Result: Fail</p>
  {% endif %}

  <h3>Subjects</h3>
  <ul>
  {% for sub in subjects %}
    <li>{{ sub }}</li>
  {% endfor %}
  </ul>
</body>
</html>
```

**app.py (part)**

```python
from flask import Flask, render_template
app = Flask(__name__)

@app.route("/")
def home():
    return render_template(
        "home.html",
        title="Dashboard",
        name="Neha",
        marks=78,
        subjects=["PHP", "Python", "Flask"]
    )
```

**Output in browser:** Welcome Neha, Result: Pass, list of three subjects, styled by CSS.

---

# 9. Request Object, Forms, render_template()

### In simple words

The **`request`** object holds everything the browser sent: form boxes, `?q=` in the URL, and uploaded files. **`render_template()`** loads an HTML file from `templates/` and fills Jinja variables.

### In detail

| Attribute | Comes from | Example |
|---|---|---|
| `request.form` | POST body (form fields) | `request.form["name"]` |
| `request.args` | GET query string | `/search?q=flask` → `request.args.get("q")` |
| `request.files` | Uploaded files | `request.files["myfile"]` |
| `request.method` | GET / POST / … | |
| `redirect(...)` | Not a property — a **function** that sends the browser to another URL | |

**Form request object** in the syllabus = using `request.form` after POST.

Safer read: `request.form.get("name", "")` — no crash if the field is missing.

**render_template("file.html", key=value)**

- First argument: filename inside `templates/`  
- Other arguments: names you use as `{{ key }}` in HTML  

### Practice program 7 — GET args

```python
@app.route("/search")
def search():
    q = request.args.get("q", "")
    return f"You searched: {q}"
```

Visit `/search?q=flask` → `You searched: flask`

### Practice program 8 — Form + render_template

**templates/form.html**

```html
<form method="post">
  Name: <input type="text" name="name"><br>
  Course: <input type="text" name="course"><br>
  <button type="submit">Save</button>
</form>
```

**templates/success.html**

```html
<h2>Saved</h2>
<p>{{ name }} enrolled in {{ course }}</p>
```

```python
from flask import Flask, request, render_template
app = Flask(__name__)

@app.route("/register", methods=["GET", "POST"])
def register():
    if request.method == "POST":
        name = request.form.get("name", "")
        course = request.form.get("course", "")
        return render_template("success.html", name=name, course=course)
    return render_template("form.html")
```

GET `/register` shows the form. POST shows the success page.

---

# 10. Flask Session

### In simple words

A **session** remembers the user across pages: after login, `/dashboard` still knows the username. Data is stored using a **signed cookie**. You must set `app.secret_key`.

### In detail

| Action | Code |
|---|---|
| Create / set | `session["username"] = "Ravi"` |
| Read | `session.get("username")` |
| Remove one key | `session.pop("username", None)` |
| Clear all | `session.clear()` |

`session.pop("username", None)` — second argument `None` means: if the key is missing, do not crash; just return `None`.

Without `secret_key`, Flask raises: “session is unavailable”.

### Practice program 9 — Login session + pop logout

```python
from flask import Flask, session, redirect, url_for, request, render_template

app = Flask(__name__)
app.secret_key = "exam-secret-key"

@app.route("/login", methods=["GET", "POST"])
def login():
    if request.method == "POST":
        session["username"] = request.form["username"]
        return redirect(url_for("dashboard"))
    return render_template("login.html")

@app.route("/dashboard")
def dashboard():
    if "username" in session:
        return f"Welcome {session['username']}"
    return redirect(url_for("login"))

@app.route("/logout")
def logout():
    session.pop("username", None)
    return redirect(url_for("login"))
```

**templates/login.html**

```html
<form method="post">
  Username: <input name="username">
  <button type="submit">Login</button>
</form>
```

Flow: login → dashboard shows name → `/logout` pops the key → back to login.

---

# 11. File Uploading

### In simple words

The form sends a file. Flask reads it with **`request.files["fieldname"]`**. **`save(path)`** stores it in a folder you choose (for example `uploads/`).

### In detail

Musts:

1. Form: `enctype="multipart/form-data"`  
2. `f = request.files["myfile"]`  
3. `secure_filename(f.filename)` — strips `../` from names  
4. `os.path.join(folder, filename)` then `f.save(path)`  

`request.files` is a dictionary-like object of **FileStorage** objects. Each has `.filename`, `.save()`, `.content_type`.

### Practice program 10 — Upload to a folder

```python
import os
from flask import Flask, request, render_template
from werkzeug.utils import secure_filename

app = Flask(__name__)
UPLOAD_FOLDER = "uploads"
os.makedirs(UPLOAD_FOLDER, exist_ok=True)
app.config["UPLOAD_FOLDER"] = UPLOAD_FOLDER

@app.route("/upload", methods=["GET", "POST"])
def upload():
    if request.method == "POST":
        f = request.files["myfile"]
        if f and f.filename:
            filename = secure_filename(f.filename)
            path = os.path.join(app.config["UPLOAD_FOLDER"], filename)
            f.save(path)
            return f"Saved to {path}"
    return render_template("upload.html")
```

**templates/upload.html**

```html
<form method="post" enctype="multipart/form-data">
  <input type="file" name="myfile">
  <button type="submit">Upload</button>
</form>
```

---

# 12. Redirecting

### In simple words

**`redirect(location)`** tells the browser: “go to this other URL”. After a successful POST (login, upload) we redirect so refresh does not submit the form twice.

### In detail

```python
from flask import redirect, url_for
return redirect(url_for("home"))
return redirect("/new-page", code=302)
```

| Piece | Meaning |
|---|---|
| `location` | Path, full URL, or `url_for(...)` |
| `code=302` | Temporary redirect (default) |
| `code=301` | Permanent “moved forever” |
| Response | An HTTP redirect **response** object, not the new page HTML |

**301 vs 302 (exam):** 301 = resource moved permanently (bookmarks update). 302 = temporary (login → dashboard).

### Practice program 11 — redirect after POST

```python
@app.route("/old")
def old():
    return redirect(url_for("home"), code=302)

@app.route("/submit", methods=["POST"])
def submit():
    # save form ...
    return redirect(url_for("thankyou"))

@app.route("/thankyou")
def thankyou():
    return "Thank you. Status 200 page after redirect."
```

---

# 13. Complete Mini App

One file that uses routing, GET/POST, session, upload, and redirect. Use this as **Lab Practical 10** revision.

```python
import os
from flask import (
    Flask, request, render_template, session,
    redirect, url_for
)
from werkzeug.utils import secure_filename

app = Flask(__name__)
app.secret_key = "lab-key"
app.config["UPLOAD_FOLDER"] = "uploads"
os.makedirs("uploads", exist_ok=True)

@app.route("/")
def home():
    user = session.get("username", "Guest")
    return render_template("home.html", user=user)

@app.route("/login", methods=["GET", "POST"])
def login():
    if request.method == "POST":
        session["username"] = request.form.get("username", "Student")
        return redirect(url_for("home"))
    return render_template("login.html")

@app.route("/logout")
def logout():
    session.pop("username", None)
    return redirect(url_for("login"))

@app.route("/upload", methods=["GET", "POST"])
def upload():
    if request.method == "POST":
        f = request.files.get("myfile")
        if f and f.filename:
            name = secure_filename(f.filename)
            f.save(os.path.join(app.config["UPLOAD_FOLDER"], name))
            return redirect(url_for("home"))
    return render_template("upload.html")

if __name__ == "__main__":
    app.run(debug=True)
```

---

# 14. Unit Summary Cheat Sheet

| Topic | Key API |
|---|---|
| Install | `python -m venv venv` then `pip install flask` |
| App object | `app = Flask(__name__)` |
| WSGI | Server ↔ Python app standard |
| Jinja2 | `{{ }}` `{% %}` `{# #}` |
| Route | `@app.route`, `add_url_rule`, `app.run()` |
| URLs | `url_for('function_name')` |
| HTTP | GET, POST, HEAD, PUT, DELETE |
| Request | `form`, `args`, `files` |
| Template | `render_template('x.html', ...)` |
| Session | `session[key]`, `session.pop()`, `secret_key` |
| Upload | `request.files[]`, `save()` |
| Redirect | `redirect(location, code)` |

---

# 15. Exam Practice

## Short answers

1. What is Flask?  
2. What is WSGI?  
3. What is Jinja2? List three delimiters.  
4. Four advantages of `url_for()`.  
5. `request.form` vs `request.args` vs `request.files`.  
6. Why is `app.secret_key` needed?  
7. What does `session.pop("user", None)` do?  
8. Difference between 301 and 302 redirect.  
9. Why `enctype="multipart/form-data"`?  

## Programs

1. App with `/`, `/about`, `/user/<name>`.  
2. Template: loop students; show Pass/Fail with Jinja `if`.  
3. Login POST + session + logout with `session.pop()`.  
4. File upload saved into `uploads/`.  
5. After form submit, `redirect` to a thank-you page.  
6. Register the same view with `add_url_rule` instead of `@app.route`.  

---

**Prev:** [Unit 4](./Unit4-PHP-Python-Integration.md) · **Lab:** [Lab Practicals Manual](./Lab-Practicals-Manual.md)
