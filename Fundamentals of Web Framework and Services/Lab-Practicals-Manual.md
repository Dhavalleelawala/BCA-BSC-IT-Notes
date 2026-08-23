# Lab Practicals Manual — Fundamentals of Web Framework and Services

**Course Code:** 006301503  
**Course Name:** Fundamentals of Web Framework and Services  
**Practical Hours:** 4 hrs/week × 15 = **60 hrs**  
**Assessment:** Laboratory Assessment + Context problems/programs  

---

## Practical Index

| No. | Practical | Unit | Duration (hrs) |
|---|---|---|---|
| 1 | PHP fundamentals — variables, conditions, arrays, loops | 1 | 6 |
| 2 | Forms with GET/POST, math/date functions, validation & filters | 2 | 6 |
| 3 | Files, cookies, sessions, JSON, class, regex, exceptions | 2 | 6 |
| 4 | MySQL create DB/table + insert/update/delete/select | 3 | 6 |
| 5 | Mini CRUD web app (Student/Product) | 3 | 6 |
| 6 | Ajax live search with PHP + MySQL | 3 | 6 |
| 7 | Execute Python from PHP (`shell_exec`, escapeshell*) | 4 | 6 |
| 8 | Execute PHP from Python (`subprocess`) + `os` module | 4 | 6 |
| 9 | Flask setup, routes, Jinja2, static files | 5 | 6 |
| 10 | Flask forms, session, upload, redirect | 5 | 6 |
| | **Total** | | **60** |

---

# Practical 1: PHP Fundamentals

## Objective
Write PHP programs using variables, constants, operators, if-else, switch, arrays, sorting, and loops.

## Setup
1. Install XAMPP and start Apache.  
2. Create folder `C:\xampp\htdocs\fwfs_lab1\`  
3. Open `http://localhost/fwfs_lab1/prog1.php`

## Programs

### A) Variables, constants, echo
```php
<?php
define("COLLEGE", "ABC Institute");
$name = "Asha";
$sem = 5;
echo "Student: $name<br>";
echo "Semester: $sem<br>";
echo "College: " . COLLEGE;
?>
```

### B) Largest of three numbers
```php
<?php
$a = 45; $b = 72; $c = 60;
if ($a >= $b && $a >= $c) echo "Largest = $a";
elseif ($b >= $a && $b >= $c) echo "Largest = $b";
else echo "Largest = $c";
?>
```

### C) Switch — day name
```php
<?php
$d = 3;
switch ($d) {
  case 1: echo "Monday"; break;
  case 2: echo "Tuesday"; break;
  case 3: echo "Wednesday"; break;
  default: echo "Invalid";
}
?>
```

### D) Arrays + sort + foreach
```php
<?php
$marks = ["Asha" => 78, "Ravi" => 66, "Neha" => 88];
asort($marks);
foreach ($marks as $n => $m) {
  echo "$n : $m<br>";
}
?>
```

### E) Loops — table of 5
```php
<?php
for ($i = 1; $i <= 10; $i++) {
  echo "5 x $i = " . (5 * $i) . "<br>";
}
?>
```

## Viva
- `==` vs `===`?  
- Indexed vs associative array?  
- `while` vs `do-while`?  

---

# Practical 2: Forms, GET/POST, Validation

## Objective
Use math/date functions; create forms with GET and POST; validate with PHP filters.

## Code — `form.php`
```php
<?php
$msg = "";
if ($_SERVER["REQUEST_METHOD"] == "POST") {
  $name  = trim($_POST["name"] ?? "");
  $email = trim($_POST["email"] ?? "");
  $age   = $_POST["age"] ?? "";

  if ($name === "") {
    $msg = "Name required";
  } elseif (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
    $msg = "Invalid email";
  } elseif (!filter_var($age, FILTER_VALIDATE_INT) || $age < 16) {
    $msg = "Age must be integer >= 16";
  } else {
    $msg = "OK — $name / $email / age $age";
  }
}
date_default_timezone_set("Asia/Kolkata");
?>
<!DOCTYPE html>
<html>
<body>
  <h2>Registration</h2>
  <p>Today: <?php echo date("d-m-Y H:i"); ?> | Random code: <?php echo rand(1000,9999); ?></p>
  <p style="color:red"><?php echo htmlspecialchars($msg); ?></p>
  <form method="post">
    Name: <input type="text" name="name"><br>
    Email: <input type="text" name="email"><br>
    Age: <input type="text" name="age"><br>
    <button type="submit">Submit (POST)</button>
  </form>
  <hr>
  <form method="get" action="search_get.php">
    Search: <input type="text" name="q">
    <button type="submit">Search (GET)</button>
  </form>
</body>
</html>
```

## Code — `search_get.php`
```php
<?php
echo "You searched: " . htmlspecialchars($_GET["q"] ?? "");
?>
```

## Viva
- GET vs POST?  
- Why `filter_var`?  
- Name two date format characters.  

---

# Practical 3: Files, Cookies, Sessions, OOP, Regex

## Objective
File include/upload, cookies & sessions, JSON, class/object, regex, exception handling.

## A) Session login demo — `login.php`
```php
<?php
session_start();
if ($_SERVER["REQUEST_METHOD"] == "POST") {
  $user = $_POST["user"] ?? "";
  $pass = $_POST["pass"] ?? "";
  if ($user === "admin" && $pass === "123") {
    $_SESSION["user"] = $user;
    setcookie("last_login", date("H:i:s"), time() + 3600, "/");
    header("Location: dashboard.php");
    exit;
  }
  $err = "Invalid login";
}
?>
<form method="post">
  User: <input name="user"><br>
  Pass: <input type="password" name="pass"><br>
  <button>Login</button>
</form>
<?php if (!empty($err)) echo $err; ?>
```

## B) `dashboard.php` + logout
```php
<?php
session_start();
if (!isset($_SESSION["user"])) {
  header("Location: login.php");
  exit;
}
echo "Welcome " . $_SESSION["user"];
echo "<br>Cookie last login: " . ($_COOKIE["last_login"] ?? "-");
echo "<br><a href='logout.php'>Logout</a>";
?>
```

```php
<?php
session_start();
session_unset();
session_destroy();
header("Location: login.php");
?>
```

## C) Upload
```html
<form action="upload.php" method="post" enctype="multipart/form-data">
  <input type="file" name="f">
  <button>Upload</button>
</form>
```

```php
<?php
mkdir("uploads", 0777, true);
if (isset($_FILES["f"])) {
  $dest = "uploads/" . basename($_FILES["f"]["name"]);
  if (move_uploaded_file($_FILES["f"]["tmp_name"], $dest)) {
    echo "Saved $dest";
  }
}
?>
```

## D) JSON + Class + Regex + Exception
```php
<?php
class Student {
  public $name, $marks;
  function __construct($n, $m) { $this->name = $n; $this->marks = $m; }
  function toJson() { return json_encode(["name"=>$this->name, "marks"=>$this->marks]); }
}

function divide($a, $b) {
  if ($b == 0) throw new Exception("Division by zero");
  return $a / $b;
}

$s = new Student("Neha", 88);
echo $s->toJson() . "<br>";

$mobile = "9876543210";
echo preg_match("/^[6-9][0-9]{9}$/", $mobile) ? "Valid mobile<br>" : "Invalid<br>";

try { echo divide(10, 0); }
catch (Exception $e) { echo "Error: " . $e->getMessage(); }
?>
```

## Viva
- Cookie vs session?  
- Why `enctype="multipart/form-data"`?  
- What is `json_encode`?  

---

# Practical 4: PHP + MySQL Basics

## Objective
Create database/table; perform insert, update, delete, select with WHERE and ORDER BY.

## Setup SQL
```sql
CREATE DATABASE college_db;
USE college_db;
CREATE TABLE students (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(50),
  course VARCHAR(30),
  marks INT,
  city VARCHAR(40)
);
```

## `config.php`
```php
<?php
$conn = new mysqli("localhost", "root", "", "college_db");
if ($conn->connect_error) die($conn->connect_error);
?>
```

## Tasks script — `crud_basic.php`
```php
<?php
include "config.php";

// INSERT
$conn->query("INSERT INTO students (name, course, marks, city) VALUES ('Asha','BCA',78,'Surat')");

// UPDATE
$conn->query("UPDATE students SET marks=85 WHERE name='Asha'");

// SELECT
$res = $conn->query("SELECT * FROM students WHERE course='BCA' ORDER BY marks DESC");
while ($row = $res->fetch_assoc()) {
  echo "{$row['id']} {$row['name']} {$row['marks']}<br>";
}

// DELETE (demo carefully)
// $conn->query("DELETE FROM students WHERE id=1");
?>
```

## Viva
- What is primary key?  
- Why WHERE in DELETE?  
- What does `ORDER BY marks DESC` do?  

---

# Practical 5: Mini CRUD App

## Objective
Build Student CRUD: list, add, edit, delete with validation.

## Suggested files
- `config.php`  
- `list.php`  
- `add.php`  
- `edit.php`  
- `delete.php`  

## `list.php`
```php
<?php
include "config.php";
$res = $conn->query("SELECT * FROM students ORDER BY id");
echo "<a href='add.php'>Add Student</a><br><br>";
echo "<table border='1' cellpadding='6'><tr><th>ID</th><th>Name</th><th>Course</th><th>Marks</th><th>City</th><th>Action</th></tr>";
while ($r = $res->fetch_assoc()) {
  echo "<tr>
    <td>{$r['id']}</td>
    <td>".htmlspecialchars($r['name'])."</td>
    <td>{$r['course']}</td>
    <td>{$r['marks']}</td>
    <td>{$r['city']}</td>
    <td>
      <a href='edit.php?id={$r['id']}'>Edit</a> |
      <a href='delete.php?id={$r['id']}' onclick='return confirm(\"Delete?\")'>Delete</a>
    </td>
  </tr>";
}
echo "</table>";
?>
```

## `add.php` (core)
```php
<?php
include "config.php";
if ($_SERVER["REQUEST_METHOD"] == "POST") {
  $stmt = $conn->prepare("INSERT INTO students (name, course, marks, city) VALUES (?,?,?,?)");
  $stmt->bind_param("ssis", $_POST["name"], $_POST["course"], $_POST["marks"], $_POST["city"]);
  $stmt->execute();
  header("Location: list.php");
  exit;
}
?>
<form method="post">
  Name <input name="name" required><br>
  Course <input name="course" required><br>
  Marks <input name="marks" type="number" required><br>
  City <input name="city"><br>
  <button>Save</button>
</form>
```

## `delete.php`
```php
<?php
include "config.php";
$id = (int)$_GET["id"];
$stmt = $conn->prepare("DELETE FROM students WHERE id=?");
$stmt->bind_param("i", $id);
$stmt->execute();
header("Location: list.php");
?>
```

> Complete `edit.php` similarly: SELECT by id → show form → UPDATE.

## Viva
- What is CRUD?  
- Why prepared statements?  
- How does edit page know which record?  

---

# Practical 6: Ajax Live Search

## Objective
Search students by name without page reload using Ajax + PHP.

## `search.html`
```html
<!DOCTYPE html>
<html>
<body>
  <h2>Live Search</h2>
  <input id="q" onkeyup="go()" placeholder="Type name">
  <div id="out"></div>
  <script>
  function go() {
    const x = new XMLHttpRequest();
    x.open("GET", "search.php?q=" + encodeURIComponent(document.getElementById("q").value));
    x.onload = () => document.getElementById("out").innerHTML = x.responseText;
    x.send();
  }
  </script>
</body>
</html>
```

## `search.php`
```php
<?php
include "config.php";
$q = trim($_GET["q"] ?? "");
if ($q === "") { echo "Type to search"; exit; }

$stmt = $conn->prepare("SELECT id,name,course,marks FROM students WHERE name LIKE ?");
$like = "%$q%";
$stmt->bind_param("s", $like);
$stmt->execute();
$res = $stmt->get_result();

if ($res->num_rows == 0) { echo "No match"; exit; }
while ($r = $res->fetch_assoc()) {
  echo htmlspecialchars($r["name"]) . " ({$r["course"]}) — {$r["marks"]}<br>";
}
?>
```

## Viva
- What is Ajax?  
- Does Ajax refresh the whole page?  
- Role of `LIKE '%text%'`?  

---

# Practical 7: Python from PHP

## Objective
Call Python scripts from PHP using `shell_exec`, `escapeshellcmd`, `escapeshellarg`.

## `square.py`
```python
import sys
n = int(sys.argv[1])
print(n * n)
```

## `run_python.php`
```php
<?php
echo "<h3>Python from PHP</h3>";

// 1) simple
echo "<pre>" . shell_exec("python square.py 5") . "</pre>";

// 2) with escapeshellarg
$n = isset($_GET["n"]) ? (int)$_GET["n"] : 7;
$cmd = "python square.py " . escapeshellarg($n);
echo "CMD: " . htmlspecialchars($cmd) . "<br>";
echo "Output: " . shell_exec(escapeshellcmd($cmd));
?>
<form method="get">
  Number: <input name="n" value="<?php echo $n; ?>">
  <button>Run</button>
</form>
```

> On some systems use `python3` instead of `python`. Ensure PHP `shell_exec` is not disabled.

## Viva
- What does `shell_exec` return?  
- Why escape shell arguments?  
- Security risk of passing raw user input to shell?  

---

# Practical 8: PHP from Python + OS module

## Objective
Use `subprocess` to run PHP; practice `os` module methods.

## `add.php`
```php
<?php
echo ($argv[1] ?? 0) + ($argv[2] ?? 0);
?>
```

## `run_php.py`
```python
import subprocess
import os

print("=== subprocess demos ===")
subprocess.check_call(["php", "-v"])

out = subprocess.check_output(["php", "add.php", "10", "25"])
print("Sum:", out.decode().strip())

proc = subprocess.Popen(["php", "add.php", "7", "8"], stdout=subprocess.PIPE, text=True)
stdout, _ = proc.communicate()
print("Popen sum:", stdout.strip())

print("=== os module ===")
os.makedirs("py_out/logs", exist_ok=True)
path = os.path.join("py_out", "note.txt")
with open(path, "w") as f:
    f.write("Created by Python os/path demo\n")

print("exists:", os.path.exists(path))
print("isfile:", os.path.isfile(path))
print("listdir:", os.listdir("py_out"))

for root, dirs, files in os.walk("py_out"):
    print(root, dirs, files)
```

## Run
```bash
php -v
python run_php.py
```

## Viva
- `check_call` vs `check_output`?  
- What is `communicate()`?  
- `mkdir` vs `makedirs`?  

---

# Practical 9: Flask Basics + Jinja2

## Objective
Install Flask; create app with routes, `url_for`, Jinja2, static CSS.

## Setup
```bash
python -m venv venv
venv\Scripts\activate
pip install flask
```

## `app.py`
```python
from flask import Flask, render_template, url_for

app = Flask(__name__)

@app.route("/")
def home():
    return render_template("home.html", title="Flask Lab", name="Student", subjects=["PHP", "MySQL", "Flask"])

@app.route("/about")
def about():
    return "About FWFS Lab"

@app.route("/user/<name>")
def user(name):
    return f"Hello, {name}"

app.add_url_rule("/contact", "contact", lambda: "Contact page")

if __name__ == "__main__":
    app.run(debug=True)
```

## `templates/home.html`
```html
<!DOCTYPE html>
<html>
<head>
  <title>{{ title }}</title>
  <link rel="stylesheet" href="{{ url_for('static', filename='style.css') }}">
</head>
<body>
  <h1>Welcome {{ name }}</h1>
  <a href="{{ url_for('about') }}">About</a>
  <ul>
    {% for s in subjects %}
      <li>{{ s }}</li>
    {% endfor %}
  </ul>
</body>
</html>
```

## `static/style.css`
```css
body { font-family: Arial; margin: 30px; }
h1 { color: #0b3d5c; }
```

## Viva
- What is WSGI?  
- Jinja2 delimiters?  
- Advantage of `url_for`?  

---

# Practical 10: Flask Forms, Session, Upload, Redirect

## Objective
Handle POST forms, sessions, file upload, and redirects.

## `app.py`
```python
import os
from flask import Flask, request, render_template, redirect, url_for, session
from werkzeug.utils import secure_filename

app = Flask(__name__)
app.secret_key = "lab-secret"
UPLOAD = "uploads"
os.makedirs(UPLOAD, exist_ok=True)

@app.route("/login", methods=["GET", "POST"])
def login():
    if request.method == "POST":
        session["username"] = request.form.get("username", "Guest")
        return redirect(url_for("dashboard"))
    return render_template("login.html")

@app.route("/dashboard")
def dashboard():
    if "username" not in session:
        return redirect(url_for("login"))
    return render_template("dashboard.html", user=session["username"])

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
            f.save(os.path.join(UPLOAD, name))
            return redirect(url_for("dashboard"))
    return render_template("upload.html")

if __name__ == "__main__":
    app.run(debug=True)
```

## Templates (minimal)
**login.html** — form with `username` POST  
**dashboard.html** — show user + links to upload/logout  
**upload.html** — `enctype=multipart/form-data` file input  

## Viva
- `request.form` vs `request.args`?  
- Why `secret_key`?  
- What does `redirect` status 302 mean?  

---

## Submission Checklist (each practical)

1. Working code / screenshots of output  
2. Brief write-up (objective + steps)  
3. Viva readiness  
4. For DB labs: show table data in phpMyAdmin  
5. For Flask labs: show browser URL `http://127.0.0.1:5000/...`  

---

**Syllabus:** [00-Course-Syllabus.md](./00-Course-Syllabus.md) · **Units:** [Unit1](./Unit1-PHP-Fundamentals.md) → [Unit5](./Unit5-Flask-Framework.md)
