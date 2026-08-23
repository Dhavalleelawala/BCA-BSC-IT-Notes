# Practice Exam — Fundamentals of Web Framework and Services

**Course Code:** 006301503  
**Course Name:** Fundamentals of Web Framework and Services  
**Semester:** 5th Sem | Major Course  
**Practice Paper for:** MSE / SEE  

**Time:** 3 Hours  
**Max Marks:** 50 (practice pattern; SEE theory often scaled from 100→50)

---

## Instructions

1. Attempt questions as instructed.  
2. Write neat PHP / Python / Flask / SQL code.  
3. Numbers in brackets are marks.  

---

# SECTION A — Remember & Understand

### Q.1 Answer any FIVE: (2 marks each) = 10

1. What is PHP? Is it client-side or server-side?  
2. Difference between `echo` and `print`.  
3. Difference between `==` and `===` in PHP.  
4. GET vs POST (any four points).  
5. Cookie vs Session.  
6. What is Ajax? One advantage in search.  
7. What is Flask? What is WSGI?  
8. List Jinja2 delimiters.  

### Q.2 Answer any THREE: (3 marks each) = 9

1. Explain PHP data types with examples.  
2. Explain `include` vs `require`.  
3. Explain prepared statements and why they are used.  
4. Explain `shell_exec()` and `escapeshellarg()`.  
5. Explain `url_for()` advantages in Flask.  

---

# SECTION B — Apply

### Q.3 Write code for any FOUR: (3 marks each) = 12

1. PHP program: largest of three numbers using if-else.  
2. PHP associative array of 4 students’ marks; sort by value ascending and display.  
3. PHP form validation: email using `filter_var`.  
4. mysqli PHP snippet: connect + SELECT all rows from `students`.  
5. Python: `check_output` to run `php info.php` and print decoded output.  
6. Flask route `/hello/<name>` returning a greeting.  

### Q.4 Write programs (any TWO): (5 marks each) = 10

1. PHP login using session; logout destroys session.  
2. PHP file upload script using `move_uploaded_file`.  
3. Flask app: GET/POST `/login` storing username in session and redirecting to `/dashboard`.  

---

# SECTION C — Analyse & Evaluate

### Q.5 Answer any TWO: (5 marks each) = 10

1. Compare MySQL and MongoDB for a student management website.  
2. Analyse risks of calling shell commands from PHP with user input; suggest safe practices.  
3. Compare `request.form`, `request.args`, and `request.files` in Flask with use cases.  

### Q.6 Answer any ONE: (6 marks) = 6

1. Design Ajax + PHP + MySQL live search for products (name/category). Explain request flow.  
2. Design PHP↔Python integration for a web form that sends a number to Python to compute factorial and display result.  

---

# SECTION D — Create

### Q.7 Compulsory: (8 marks) = 8

Create a mini **Student Portal** design covering:

1. PHP page to insert student (name, course, marks) into MySQL  
2. Page to list students ordered by marks DESC  
3. Flask thank-you/status page concept OR PHP Ajax search box for students  

*(Write important code blocks + short explanation of file structure.)*

---

# Practical / Viva Spot Questions

1. Show output of `$a="5"; var_dump($a==5); var_dump($a===5);`  
2. Write SQL: students with marks between 60 and 80, ordered by name.  
3. Write Flask snippet for file upload to `uploads/`.  
4. Difference between `os.mkdir` and `os.makedirs`.  
5. What does `session.pop("user", None)` do?  
6. Why `enctype="multipart/form-data"`?  
7. `check_call` vs `check_output`.  
8. Jinja2: write if-else to show Pass/Fail from `marks`.  

---

# Answer Pointers (brief)

| Q area | Key points |
|---|---|
| PHP basics | Server-side, `$var`, arrays, loops, `==`/`===` |
| Forms | GET URL / POST body; validate + sanitize |
| Session | `session_start`, `$_SESSION`, destroy on logout |
| DB | CRUD + WHERE/ORDER BY; prepared statements |
| Ajax | JS request → PHP → partial HTML/JSON update |
| PHP→Python | `shell_exec` + escape args |
| Python→PHP | `subprocess` + `decode` |
| Flask | routes, Jinja2, request, session, upload, redirect |

---

**Study path:** [Syllabus](./00-Course-Syllabus.md) · [Units 1–5](./00-INDEX-README.md) · [Lab Manual](./Lab-Practicals-Manual.md)
