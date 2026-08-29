# Home Assignments — Fundamentals of Web Framework and Services

**Course Code:** 006302503  
**Course Name:** Fundamentals of Web Framework and Services  
**CA support:** Class Quiz / Self-Study / Seminar (PLE) + lab context programs  

---

## Instructions (students)

1. Submit handwritten theory plus printed/screenshot of **working programs** as your faculty asks.  
2. Write programs yourself. Paste from friends will lose marks.  
3. Cover page: Name, Roll No., Assignment No., Date.  
4. Late policy as per department.  

---

# Assignment 1 — Units 1 & 2 (PHP basics + functions)

**Marks:** 10 · **After Week 4** · **CO1**

### Q.1 (2)
What is PHP? Why is it called a **server-side** open-source scripting language?

### Q.2 (2)
Difference table (any four points each):
1. `echo` vs `print`  
2. `==` vs `===`  
3. GET vs POST  
4. Cookie vs Session  

### Q.3 (3) — Programs (submit code + output)

1. Grade program using if-else (Distinction / First Class / Pass / Fail).  
2. Associative array of 5 students’ marks; sort with `asort()` and print with `foreach`.  
3. Multiplication table of a number using `for`.  

### Q.4 (3) — Programs

1. Registration form: name + email; validate email with `filter_var`.  
2. File upload (`enctype="multipart/form-data"`) and show file name & size.  
3. Class `Student` with constructor and `result()` method.

**Learning focus:** PHP syntax, arrays, forms, files, OOP.

---

# Assignment 2 — Units 3 & 4 (Database + PHP–Python)

**Marks:** 10 · **After Week 9** · **CO2, CO3**

### Q.1 (2)
What is an open-source database? Compare **MySQL** and **MongoDB** (any four points).

### Q.2 (2)
Why must `UPDATE` and `DELETE` use a `WHERE` clause? What is a **prepared statement**?

### Q.3 (3) — PHP + MySQL programs

Using table `students (id, name, course, marks, city)`:

1. PHP script to **create** database and table.  
2. **Insert** 3 rows (prepared statement) and **SELECT** all in an HTML table, `ORDER BY marks DESC`.  
3. Short note + screenshot idea: Ajax search by name (`LIKE`).  

### Q.4 (3) — PHP ↔ Python programs

1. PHP page uses `shell_exec` + `escapeshellarg` to run `factorial.py`.  
2. Python uses `subprocess.check_output(["php", "add.php", "10", "20"])` and `.decode()`.  
3. Python `os` program: `makedirs`, `path.exists`, `listdir`, `walk` — write what each line does.

**Learning focus:** CRUD, Ajax, shell, subprocess, os module.

---

# Assignment 3 — Unit 5 (Flask)

**Marks:** 10 · **Before SEE** · **CO4**

### Q.1 (2)
What is Flask? What is **WSGI**? What is **Jinja2**?

### Q.2 (2)
List Jinja2 delimiters. Write four **advantages of `url_for()`**.

### Q.3 (3)
Explain with examples:
1. `request.form` vs `request.args` vs `request.files`  
2. `session["user"] = ...` and `session.pop("user", None)`  
3. `redirect(url_for("home"), code=302)` vs code `301`

### Q.4 (3) — Flask programs (run and screenshot)

1. App with `/`, `/about`, `/user/<name>` and one route registered with `add_url_rule`.  
2. Template: list of marks; Jinja `if` shows Pass/Fail; CSS from `static/`.  
3. Login (POST) → session → dashboard; logout pops session; optional file upload to `uploads/`.

**Learning focus:** install Flask, routing, templates, session, upload, redirect.

---

## Suggested seminar / self-study topics (CA 2c)

1. Why PHP is still used for dynamic websites  
2. MySQL vs MongoDB for a college portal  
3. Dangers of `shell_exec` with user input  
4. Flask vs writing raw PHP pages  

---

## Declaration

This is my own work.  
Signature: ______________  Date: ______________

**Related:** [Index](./00-INDEX-README.md) · [Lab Manual](./Lab-Practicals-Manual.md) · [Practice Exam](./Practice-Exam-Full-Paper.md)
