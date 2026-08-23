# Unit 5: Python Web Framework — Flask

**Course:** Fundamentals of Web Framework and Services (006301503) — Semester 5  
**Hours:** 6 | **Weightage:** 20%  
**Level:** Intermediate  

---

## Table of Contents

1. [Installation & Environment Setup](#1-installation--environment-setup)
2. [WSGI & Jinja2 Basics](#2-wsgi--jinja2-basics)
3. [First Flask App, Routes & URL Building](#3-first-flask-app-routes--url-building)
4. [HTTP Methods](#4-http-methods)
5. [Jinja2 Templates & Static Files](#5-jinja2-templates--static-files)
6. [Request Object, Forms & render_template](#6-request-object-forms--render_template)
7. [Sessions](#7-sessions)
8. [File Uploading](#8-file-uploading)
9. [Redirecting](#9-redirecting)
10. [Summary Cheat Sheet](#10-summary-cheat-sheet)
11. [Exam Practice Questions](#11-exam-practice-questions)

---

## Learning Outcomes

- Install Flask and create a virtual environment  
- Build routes with `route()`, `add_url_rule()`, `url_for()`  
- Use Jinja2 for dynamic HTML  
- Handle GET/POST forms, sessions, uploads, redirects  

---

# 1. Installation & Environment Setup

### Create project folder & virtual environment (Windows)

```bash
mkdir flask_lab
cd flask_lab
python -m venv venv
venv\Scripts\activate
pip install flask
```

### Linux / macOS

```bash
python3 -m venv venv
source venv/bin/activate
pip install flask
```

### Check install

```bash
python -c "import flask; print(flask.__version__)"
```

### Typical project layout

```
flask_lab/
  app.py
  templates/
    home.html
    form.html
  static/
    style.css
    logo.png
  uploads/
  venv/
```

---

# 2. WSGI & Jinja2 Basics

## 2.1 WSGI — Web Server Gateway Interface

- Standard interface between **web server** and **Python web app**  
- Flask (and Django) speak WSGI  
- Allows the same app to run behind different servers (Werkzeug dev server, Gunicorn, etc.)

Simple idea: **Server ↔ WSGI ↔ Flask app**

## 2.2 Jinja2 — template engine

- Separates Python logic from HTML  
- Templates live in `templates/`  
- Supports variables, loops, conditions, filters  

---

# 3. First Flask App, Routes & URL Building

```python
from flask import Flask

app = Flask(__name__)  # Flask class object

@app.route("/")
def home():
    return "Hello Flask!"

@app.route("/about")
def about():
    return "About page"

if __name__ == "__main__":
    app.run(debug=True)  # http://127.0.0.1:5000
```

### `route()`, `run()`, `add_url_rule()`

```python
from flask import Flask
app = Flask(__name__)

def contact():
    return "Contact us"

# same as @app.route("/contact")
app.add_url_rule("/contact", "contact", contact)

app.run(host="127.0.0.1", port=5000, debug=True)
```

| Method | Role |
|---|---|
| `Flask(__name__)` | Create app object |
| `@app.route(path)` | Map URL → function |
| `app.add_url_rule(...)` | Same mapping without decorator |
| `app.run()` | Start development server |

### Dynamic routes

```python
@app.route("/user/<name>")
def user(name):
    return f"Hello, {name}"

@app.route("/post/<int:id>")
def post(id):
    return f"Post number {id}"
```

### `url_for()` — URL building

**Advantages:**  
- Change route path in one place; links still work  
- Avoid hard-coded URLs  
- Supports dynamic parameters  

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
    # builds /profile/Asha
    return redirect(url_for("profile", user="Asha"))
```

Inside templates:
```html
<a href="{{ url_for('home') }}">Home</a>
<a href="{{ url_for('profile', user='Ravi') }}">Ravi</a>
```

---

# 4. HTTP Methods

| Method | Typical use |
|---|---|
| **GET** | Fetch / display page or data |
| **POST** | Submit form / create data |
| **HEAD** | Like GET but headers only |
| **PUT** | Update/replace resource |
| **DELETE** | Remove resource |

```python
from flask import request

@app.route("/login", methods=["GET", "POST"])
def login():
    if request.method == "POST":
        return "Form submitted"
    return "Show login form"
```

---

# 5. Jinja2 Templates & Static Files

## 5.1 Delimiters

| Delimiter | Meaning |
|---|---|
| `{{ ... }}` | Output expression |
| `{% ... %}` | Statement (if, for, block) |
| `{# ... #}` | Comment |

## 5.2 Embedding Python-like statements in HTML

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

  {% if marks >= 40 %}
    <p>Result: Pass</p>
  {% else %}
    <p>Result: Fail</p>
  {% endif %}

  <ul>
  {% for sub in subjects %}
    <li>{{ sub }}</li>
  {% endfor %}
  </ul>
</body>
</html>
```

**app.py**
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

## 5.3 Static files

Put CSS/JS/images in `static/`.

```html
<img src="{{ url_for('static', filename='logo.png') }}" alt="Logo">
<script src="{{ url_for('static', filename='app.js') }}"></script>
```

---

# 6. Request Object, Forms & render_template

Flask `request` object common attributes:

| Attribute | Meaning |
|---|---|
| `request.form` | POST form fields |
| `request.args` | GET query string |
| `request.files` | Uploaded files |
| `request.method` | GET/POST/... |

### Form handling example

**templates/form.html**
```html
<form method="post">
  Name: <input type="text" name="name">
  Course: <input type="text" name="course">
  <button type="submit">Save</button>
</form>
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

### GET args example

URL: `/search?q=flask`

```python
@app.route("/search")
def search():
    q = request.args.get("q", "")
    return f"You searched: {q}"
```

---

# 7. Sessions

Sessions store per-user data on the server (cookie stores session id).

```python
from flask import Flask, session, redirect, url_for, request, render_template

app = Flask(__name__)
app.secret_key = "exam-secret-key"  # required for sessions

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

| Action | Code |
|---|---|
| Create / set | `session["key"] = value` |
| Read | `session.get("key")` |
| Remove one | `session.pop("key", None)` |

---

# 8. File Uploading

```python
import os
from flask import Flask, request, redirect, url_for, render_template
from werkzeug.utils import secure_filename

app = Flask(__name__)
UPLOAD_FOLDER = "uploads"
os.makedirs(UPLOAD_FOLDER, exist_ok=True)
app.config["UPLOAD_FOLDER"] = UPLOAD_FOLDER

@app.route("/upload", methods=["GET", "POST"])
def upload():
    if request.method == "POST":
        f = request.files["myfile"]  # request.files[] object
        if f and f.filename:
            filename = secure_filename(f.filename)
            path = os.path.join(app.config["UPLOAD_FOLDER"], filename)
            f.save(path)  # save() to specific folder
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

# 9. Redirecting

```python
from flask import redirect, url_for

@app.route("/old")
def old():
    # redirect to location with status code
    return redirect(url_for("home"), code=302)

@app.route("/gone")
def gone():
    return redirect("/new-page", code=301)  # permanent
```

| Piece | Meaning |
|---|---|
| `redirect(location)` | Send client to new URL |
| `location` | Path or full URL / `url_for(...)` |
| `code=302` | Temporary (default) |
| `code=301` | Permanent |
| Response | HTTP redirect response object |

---

# 10. Summary Cheat Sheet

| Topic | Key API |
|---|---|
| App | `Flask(__name__)`, `app.run()` |
| Routing | `@app.route`, `add_url_rule`, `url_for` |
| Templates | `render_template`, Jinja2 `{{ }}` `{% %}` |
| Static | `url_for('static', filename=...)` |
| Request | `request.form`, `args`, `files`, `method` |
| Session | `session`, `session.pop()`, `secret_key` |
| Upload | `request.files[]`, `save()` |
| Redirect | `redirect(location, code)` |
| HTTP | GET, POST, HEAD, PUT, DELETE |

---

# 11. Exam Practice Questions

## Short answers
1. What is Flask?  
2. What is WSGI?  
3. What is Jinja2? List delimiters.  
4. Advantages of `url_for()`.  
5. Difference between `request.form` and `request.args`.  
6. Why is `app.secret_key` needed?  
7. What does `session.pop()` do?  
8. Difference between 301 and 302 redirect.  

## Programs
1. Flask app with `/`, `/about`, `/user/<name>` routes.  
2. Template that loops over a list of students and shows pass/fail.  
3. Login form using POST + session + logout.  
4. File upload saved into `uploads/` folder.  
5. After successful form submit, redirect to thank-you page.  

---

**Prev:** [Unit 4](./Unit4-PHP-Python-Integration.md) · **Lab Manual:** [Lab-Practicals-Manual.md](./Lab-Practicals-Manual.md)
