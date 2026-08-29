# Unit 2: PHP Functions

**Course:** Fundamentals of Web Framework and Services (006302503) — Semester 5  
**Hours:** 6 | **Weightage:** 20% | **CO:** CO1, CO2  
**Textbooks:** Leon Atkinson — *Core PHP Programming* · Steven Holzner — *The Complete Reference PHP*

---

## How to read this unit

Each topic has **simple words**, **full explanation**, and a **practice program** you can run in XAMPP (`htdocs/unit2/`).

---

## Table of Contents

1. [Math Functions](#1-math-functions)
2. [Date and Time Functions](#2-date-and-time-functions)
3. [GET and POST Methods](#3-get-and-post-methods)
4. [Files: include, Parsing, Directories, Upload, Download](#4-files-include-parsing-directories-upload-download)
5. [Cookies and Sessions](#5-cookies-and-sessions)
6. [Send Email](#6-send-email)
7. [Forms: Create, Handle, Validate](#7-forms-create-handle-validate)
8. [PHP Filters](#8-php-filters)
9. [JSON Parsing](#9-json-parsing)
10. [Classes and Objects](#10-classes-and-objects)
11. [Regular Expressions](#11-regular-expressions)
12. [Exception Handling](#12-exception-handling)
13. [Unit Summary Cheat Sheet](#13-unit-summary-cheat-sheet)
14. [Exam Practice](#14-exam-practice)

---

## Learning Outcomes

- Use math and date/time functions  
- Handle GET/POST forms with validation and filters  
- Work with files, include, upload, and download  
- Use cookies and sessions; send email  
- Parse JSON; write a simple class  
- Apply regex and try-catch  

---

# 1. Math Functions

### In simple words

PHP has ready-made **math functions**. You pass a number; PHP returns the answer (absolute value, square root, random number, and so on). You do not write the formula yourself.

### In detail

These functions live in the PHP core (no extra library).

| Function | Meaning | Example |
|---|---|---|
| `abs(x)` | Positive value | `abs(-15)` → 15 |
| `ceil(x)` | Round **up** | `ceil(4.2)` → 5 |
| `floor(x)` | Round **down** | `floor(4.8)` → 4 |
| `round(x, n)` | Normal rounding | `round(4.56, 1)` → 4.6 |
| `max(...)` | Largest | `max(10, 25, 7)` → 25 |
| `min(...)` | Smallest | `min(10, 25, 7)` → 7 |
| `pow(a, b)` | a to the power b | `pow(2, 3)` → 8 |
| `sqrt(x)` | Square root | `sqrt(49)` → 7 |
| `rand(a, b)` | Random integer from a to b | `rand(1, 6)` |
| `pi()` | Value of π | about 3.14159 |

**Exam tip:** `ceil` always goes **towards +∞** for positive numbers (4.1 becomes 5). `floor` goes **towards −∞** (4.9 becomes 4).

### Practice program 1 — Math functions

**File:** `math.php`

```php
<?php
echo "abs(-15) = " . abs(-15) . "<br>";
echo "ceil(4.2) = " . ceil(4.2) . "<br>";
echo "floor(4.8) = " . floor(4.8) . "<br>";
echo "round(4.56, 1) = " . round(4.56, 1) . "<br>";
echo "max(10, 25, 7) = " . max(10, 25, 7) . "<br>";
echo "min(10, 25, 7) = " . min(10, 25, 7) . "<br>";
echo "pow(2, 3) = " . pow(2, 3) . "<br>";
echo "sqrt(49) = " . sqrt(49) . "<br>";
echo "Random (1 to 100) = " . rand(1, 100) . "<br>";
echo "pi = " . pi();
?>
```

**Sample output:**

```
abs(-15) = 15
ceil(4.2) = 5
floor(4.8) = 4
round(4.56, 1) = 4.6
max(10, 25, 7) = 25
min(10, 25, 7) = 7
pow(2, 3) = 8
sqrt(49) = 7
Random (1 to 100) = 47
pi = 3.1415926535898
```

---

# 2. Date and Time Functions

### In simple words

PHP can print **today’s date**, the **current time**, a weekday name, or a date after adding days. Always set the timezone (India: `Asia/Kolkata`) so the clock is correct.

### In detail

The most used function is `date("format")`.

| Format letter | Meaning | Example |
|---|---|---|
| `Y` | Year, 4 digits | 2026 |
| `y` | Year, 2 digits | 26 |
| `m` | Month 01–12 | 08 |
| `d` | Day 01–31 | 23 |
| `H` | Hour 00–23 | 15 |
| `i` | Minutes | 30 |
| `s` | Seconds | 45 |
| `l` | Full weekday | Sunday |
| `F` | Full month name | August |

Other useful functions:

- `time()` — Unix timestamp (seconds since 1 Jan 1970)  
- `strtotime("+1 day")` — convert English date text to timestamp  
- `date_default_timezone_set("Asia/Kolkata")` — IST  
- `date_diff()` — difference between two dates  

### Practice program 2 — Date and time

**File:** `datetime.php`

```php
<?php
date_default_timezone_set("Asia/Kolkata");

echo "Date (Y-m-d): " . date("Y-m-d") . "<br>";
echo "Date-time: " . date("d/m/Y H:i:s") . "<br>";
echo "Today is: " . date("l") . "<br>";
echo "Unix time(): " . time() . "<br>";

$tomorrow = strtotime("+1 day");
echo "Tomorrow: " . date("Y-m-d", $tomorrow) . "<br>";

$d1 = date_create("2026-01-01");
$d2 = date_create("2026-08-23");
$diff = date_diff($d1, $d2);
echo "Days from 1 Jan 2026 to 23 Aug 2026: " . $diff->days;
?>
```

**Sample output:**

```
Date (Y-m-d): 2026-08-23
Date-time: 23/08/2026 15:30:00
Today is: Sunday
Unix time(): 1787460000
Tomorrow: 2026-08-24
Days from 1 Jan 2026 to 23 Aug 2026: 234
```

---

# 3. GET and POST Methods

### In simple words

HTML forms send data to PHP in two ways:

- **GET** — data sits in the **URL** (`page.php?q=php`)  
- **POST** — data sits in the **request body** (not shown in the address bar)

### In detail

| Point | GET | POST |
|---|---|---|
| Where data goes | URL query string | HTTP body |
| Visible in URL | Yes | No |
| Can bookmark | Yes | No |
| Size limit | Small (URL length) | Large |
| Browser history | Data saved in URL | Not in URL |
| Best for | Search, filters, links | Login, register, upload |
| PHP array | `$_GET` | `$_POST` |

**Always check** `isset()` or `$_SERVER["REQUEST_METHOD"]` before using the values.

**Security:** Never print raw user input. Use `htmlspecialchars()` so `<script>` cannot run (XSS). Never use GET for passwords.

### Practice program 3 — GET search

**File:** `search_form.html`

```html
<form action="search.php" method="get">
  Search: <input type="text" name="q">
  <button type="submit">Go</button>
</form>
```

**File:** `search.php`

```php
<?php
if (isset($_GET["q"])) {
  $q = htmlspecialchars($_GET["q"]);
  echo "You searched for: " . $q;
} else {
  echo "No search text.";
}
?>
```

If you type `PHP`, the URL becomes `search.php?q=PHP`.

### Practice program 4 — POST login fields

**File:** `login_form.html`

```html
<form action="login.php" method="post">
  Username: <input type="text" name="username"><br>
  Password: <input type="password" name="password"><br>
  <button type="submit">Login</button>
</form>
```

**File:** `login.php`

```php
<?php
if ($_SERVER["REQUEST_METHOD"] == "POST") {
  $user = htmlspecialchars($_POST["username"] ?? "");
  echo "Welcome, " . $user;
} else {
  echo "Please submit the form.";
}
?>
```

---

# 4. Files: include, Parsing, Directories, Upload, Download

## 4.1 include / require

### In simple words

`include` copies another PHP file into this file (header, footer, database config). You write the menu once and reuse it on every page.

### In detail

| Function | If file is missing |
|---|---|
| `include` | Warning; script **continues** |
| `require` | Fatal error; script **stops** |
| `include_once` / `require_once` | Same, but file is loaded **only once** |

Use **require** for files that **must** exist (`config.php`, `db.php`). Use **include** for optional pieces (ads, extra menu).

### Practice program 5 — include

**File:** `header.php`

```php
<?php
echo "<h2>ABC College Portal</h2><hr>";
?>
```

**File:** `home.php`

```php
<?php
include "header.php";
echo "<p>This is the home page.</p>";
?>
```

**Output:** heading from header, then the paragraph.

## 4.2 File parsing (read / write)

### In simple words

**File parsing** means reading a file line by line or writing text into a file from PHP.

### In detail

| Function / mode | Use |
|---|---|
| `file_put_contents()` | Write whole string (easy) |
| `file_get_contents()` | Read whole file as string |
| `file()` | Read as **array of lines** |
| `fopen` + `fgets` + `fclose` | Classic parse loop |
| `"r"` | Read |
| `"w"` | Write (erase old content) |
| `"a"` | Append |
| `"r+"` | Read and write |

Always `fclose()` after `fopen()`.

### Practice program 6 — Write and read a text file

**File:** `file_io.php`

```php
<?php
file_put_contents("data.txt", "Hello PHP\nSecond line\n");

echo "<b>Using file_get_contents:</b><br>";
echo nl2br(file_get_contents("data.txt"));

echo "<br><b>Parsing line by line:</b><br>";
$fp = fopen("data.txt", "r");
while (!feof($fp)) {
  $line = fgets($fp);
  if ($line !== false) {
    echo htmlspecialchars($line) . "<br>";
  }
}
fclose($fp);
?>
```

## 4.3 Directories

### In simple words

PHP can **create folders** and **list files** inside a folder (like File Explorer).

### Practice program 7 — Directories

**File:** `folders.php`

```php
<?php
if (!is_dir("uploads")) {
  mkdir("uploads");
  echo "Folder uploads created.<br>";
}

if (is_dir("uploads")) {
  echo "Contents of uploads:<br>";
  $files = scandir("uploads");
  foreach ($files as $f) {
    echo htmlspecialchars($f) . "<br>";
  }
}
?>
```

## 4.4 File upload

### In simple words

The user chooses a file in a form. PHP moves it from a **temporary** folder to your `uploads` folder.

### In detail

Musts:

1. Form `method="post"`  
2. `enctype="multipart/form-data"` (without this, files do not arrive)  
3. `$_FILES["fieldname"]` has `name`, `tmp_name`, `size`, `type`, `error`  
4. `move_uploaded_file($tmp, $destination)`  

In real projects also check size, extension (jpg/pdf), and use `basename()` so users cannot upload paths like `../../evil.php`.

### Practice program 8 — Upload

**File:** `upload_form.html`

```html
<form action="upload.php" method="post" enctype="multipart/form-data">
  <input type="file" name="myfile" required>
  <button type="submit">Upload</button>
</form>
```

**File:** `upload.php`

```php
<?php
if (!is_dir("uploads")) {
  mkdir("uploads");
}

if (isset($_FILES["myfile"]) && $_FILES["myfile"]["error"] === 0) {
  $name = basename($_FILES["myfile"]["name"]);
  $tmp  = $_FILES["myfile"]["tmp_name"];
  $dest = "uploads/" . $name;

  if (move_uploaded_file($tmp, $dest)) {
    echo "Uploaded: " . htmlspecialchars($name);
    echo "<br>Size: " . $_FILES["myfile"]["size"] . " bytes";
  } else {
    echo "Upload failed.";
  }
} else {
  echo "No file or upload error.";
}
?>
```

## 4.5 File download

### In simple words

PHP sends **headers** that tell the browser: “this is a file to save”, then outputs the file bytes.

### Practice program 9 — Download

**File:** `download.php`

```php
<?php
$file = "uploads/notes.txt";

if (file_exists($file)) {
  header("Content-Type: application/octet-stream");
  header("Content-Disposition: attachment; filename=" . basename($file));
  header("Content-Length: " . filesize($file));
  readfile($file);
  exit;
} else {
  echo "File not found. Create uploads/notes.txt first.";
}
?>
```

---

# 5. Cookies and Sessions

### In simple words

A **cookie** is a small note stored in the **browser**. A **session** is data stored on the **server**; the browser only keeps a session ID. Use sessions for **login**. Use cookies for “remember my name” style preferences.

### In detail

| Feature | Cookie | Session |
|---|---|---|
| Stored where | Client (browser) | Server |
| Size | About 4 KB | Larger |
| Security | User can edit cookies | Safer for passwords/role |
| Lifetime | You set expiry | Until timeout / browser close |
| PHP | `setcookie`, `$_COOKIE` | `session_start`, `$_SESSION` |

**Cookie rules:** `setcookie()` must run **before** any HTML output.

**Session rules:** `session_start()` must be the **first** PHP line (before echo/HTML).

Logout: `session_unset(); session_destroy();`

### Practice program 10 — Cookie

**File:** `cookie_set.php`

```php
<?php
setcookie("user", "Asha", time() + 3600, "/"); // 1 hour
echo "Cookie 'user' set. Open cookie_read.php next.";
?>
```

**File:** `cookie_read.php`

```php
<?php
if (isset($_COOKIE["user"])) {
  echo "Hello " . htmlspecialchars($_COOKIE["user"]);
} else {
  echo "Cookie not set.";
}
?>
```

**File:** `cookie_delete.php`

```php
<?php
setcookie("user", "", time() - 3600, "/");
echo "Cookie deleted.";
?>
```

### Practice program 11 — Session login / logout

**File:** `session_login.php`

```php
<?php
session_start();
$_SESSION["username"] = "Ravi";
$_SESSION["role"] = "student";
echo "Logged in as " . $_SESSION["username"];
echo "<br><a href='session_dashboard.php'>Dashboard</a>";
?>
```

**File:** `session_dashboard.php`

```php
<?php
session_start();
if (!isset($_SESSION["username"])) {
  echo "Please login first.";
  exit;
}
echo "Welcome " . $_SESSION["username"] . " (" . $_SESSION["role"] . ")";
echo "<br><a href='session_logout.php'>Logout</a>";
?>
```

**File:** `session_logout.php`

```php
<?php
session_start();
session_unset();
session_destroy();
echo "You have logged out.";
?>
```

---

# 6. Send Email

### In simple words

`mail()` asks the server to send an email. You give **to**, **subject**, **message**, and **headers** (From address).

### In detail

```php
mail($to, $subject, $message, $headers);
```

On **local XAMPP** this often **fails** until SMTP is configured. In exams, write the function correctly and mention that a live server or **PHPMailer** is used in real projects.

### Practice program 12 — mail()

**File:** `sendmail.php`

```php
<?php
$to = "student@example.com";
$subject = "Lab Result";
$message = "Your practical marks are updated.";
$headers = "From: admin@college.edu\r\n";
$headers .= "Content-Type: text/plain; charset=UTF-8\r\n";

if (mail($to, $subject, $message, $headers)) {
  echo "Mail sent.";
} else {
  echo "Mail failed. Configure SMTP on XAMPP, or test on a hosting server.";
}
?>
```

---

# 7. Forms: Create, Handle, Validate

### In simple words

**Create** the HTML form. **Handle** means PHP reads `$_POST`. **Validate** means check: name not empty, email looks like an email, and so on. If invalid, show an error and show the form again.

### In detail

Typical steps:

1. User opens the page (GET) → show empty form  
2. User submits (POST) → PHP checks each field  
3. If error → show message, keep old values with `value="<?php echo htmlspecialchars($name); ?>"`  
4. If OK → save / display success  

Trim spaces with `trim()`. Never trust the client: validate **on the server**.

### Practice program 13 — Registration form with validation

**File:** `register.php`

```php
<?php
$name = $email = "";
$err = "";

if ($_SERVER["REQUEST_METHOD"] == "POST") {
  $name  = trim($_POST["name"] ?? "");
  $email = trim($_POST["email"] ?? "");

  if ($name === "") {
    $err = "Name is required.";
  } elseif (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
    $err = "Enter a valid email.";
  } else {
    echo "<p>Form OK. Name: " . htmlspecialchars($name)
         . " / Email: " . htmlspecialchars($email) . "</p>";
  }
}
?>
<!DOCTYPE html>
<html>
<body>
<?php if ($err) echo "<p style='color:red'>$err</p>"; ?>
<form method="post">
  Name: <input type="text" name="name" value="<?php echo htmlspecialchars($name); ?>"><br><br>
  Email: <input type="text" name="email" value="<?php echo htmlspecialchars($email); ?>"><br><br>
  <button type="submit">Submit</button>
</form>
</body>
</html>
```

---

# 8. PHP Filters

### In simple words

**Filters** are official PHP tools to **check** (validate) or **clean** (sanitize) data: email, integer, URL, IP.

### In detail

```php
filter_var($value, FILTER_VALIDATE_EMAIL);
```

| Filter | Purpose |
|---|---|
| `FILTER_VALIDATE_EMAIL` | Valid email? |
| `FILTER_VALIDATE_INT` | Integer? |
| `FILTER_VALIDATE_URL` | URL? |
| `FILTER_VALIDATE_IP` | IP address? |
| `FILTER_SANITIZE_EMAIL` | Remove illegal email characters |

`FILTER_SANITIZE_STRING` is old. For HTML output, prefer `htmlspecialchars()`.

### Practice program 14 — Filters

**File:** `filters.php`

```php
<?php
$email = "test@college.edu";
$age = "20";
$url = "https://example.com";
$ip = "192.168.1.1";

if (filter_var($email, FILTER_VALIDATE_EMAIL)) echo "Valid email<br>";
if (filter_var($age, FILTER_VALIDATE_INT)) echo "Valid integer<br>";
if (filter_var($url, FILTER_VALIDATE_URL)) echo "Valid URL<br>";
if (filter_var($ip, FILTER_VALIDATE_IP)) echo "Valid IP<br>";

$dirty = "<b>Hello</b> <script>alert(1)</script>";
echo "Safe HTML: " . htmlspecialchars($dirty);
?>
```

**Output:**

```
Valid email
Valid integer
Valid URL
Valid IP
Safe HTML: &lt;b&gt;Hello&lt;/b&gt; &lt;script&gt;alert(1)&lt;/script&gt;
```

---

# 9. JSON Parsing

### In simple words

**JSON** is a text format for data, used by APIs and Ajax. **Parsing** means converting JSON text ↔ PHP array/object.

### In detail

- `json_encode($array)` → JSON **string**  
- `json_decode($json, true)` → PHP **associative array**  
- `json_decode($json)` → PHP **object** (`$obj->name`)

JSON looks like: `{"name":"Neha","marks":88}`

### Practice program 15 — JSON

**File:** `json.php`

```php
<?php
$student = ["name" => "Neha", "marks" => 88, "city" => "Surat"];

$json = json_encode($student);
echo "JSON string: $json<br><br>";

$data = json_decode($json, true);
echo "Array name: " . $data["name"] . "<br>";

$obj = json_decode($json);
echo "Object city: " . $obj->city;
?>
```

**Output:**

```
JSON string: {"name":"Neha","marks":88,"city":"Surat"}

Array name: Neha
Object city: Surat
```

---

# 10. Classes and Objects

### In simple words

A **class** is a blueprint (like “Student”). An **object** is a real student made from that blueprint (`$s1 = new Student(...)`).

### In detail

| Term | Meaning |
|---|---|
| Class | Template with properties (data) and methods (functions) |
| Object | One instance created with `new` |
| `$this` | The current object |
| `__construct` | Constructor — runs when object is created |
| `public` | Accessible from outside the class |

This is the start of **OOP** (Object-Oriented Programming). Unit 2 only needs a simple class, constructor, and one method.

### Practice program 16 — Student class

**File:** `class_student.php`

```php
<?php
class Student {
  public $name;
  public $marks;

  public function __construct($name, $marks) {
    $this->name = $name;
    $this->marks = $marks;
  }

  public function result() {
    return ($this->marks >= 40) ? "Pass" : "Fail";
  }
}

$s1 = new Student("Asha", 72);
echo $s1->name . " — " . $s1->result();
?>
```

**Output:** `Asha — Pass`

### Practice program 17 — BankAccount class

**File:** `bank.php`

```php
<?php
class BankAccount {
  public $holder;
  public $balance;

  public function __construct($holder, $balance = 0) {
    $this->holder = $holder;
    $this->balance = $balance;
  }

  public function deposit($amt) {
    $this->balance += $amt;
  }

  public function withdraw($amt) {
    if ($amt > $this->balance) {
      return "Insufficient balance";
    }
    $this->balance -= $amt;
    return "Withdrawn $amt";
  }
}

$a = new BankAccount("Ravi", 1000);
$a->deposit(500);
echo $a->withdraw(200) . "<br>";
echo "Balance: " . $a->balance;
?>
```

**Output:**

```
Withdrawn 200
Balance: 1300
```

---

# 11. Regular Expressions

### In simple words

A **regular expression (regex)** is a pattern that checks text: “is this a 10-digit Indian mobile number?” PHP uses `preg_match`, `preg_match_all`, `preg_replace`.

### In detail

| Pattern bit | Meaning |
|---|---|
| `^` | Start of string |
| `$` | End of string |
| `[0-9]` | One digit |
| `[6-9]` | Digit 6, 7, 8, or 9 |
| `{9}` | Exactly 9 times |
| `+` | One or more |
| `*` | Zero or more |
| `[^0-9]` | **Not** a digit |

- `preg_match($pattern, $text)` — does it match? (returns 1 or 0)  
- `preg_match_all` — find all matches  
- `preg_replace` — replace matching parts  

### Practice program 18 — Regex

**File:** `regex.php`

```php
<?php
$mobile = "9876543210";
if (preg_match("/^[6-9][0-9]{9}$/", $mobile)) {
  echo "Valid Indian mobile<br>";
} else {
  echo "Invalid mobile<br>";
}

$text = "Roll: BCA101 and BCA102";
preg_match_all("/BCA[0-9]+/", $text, $matches);
echo "Found: " . implode(", ", $matches[0]) . "<br>";

$clean = preg_replace("/[^0-9]/", "", "Ph: 98-76-543210");
echo "Digits only: $clean";
?>
```

**Output:**

```
Valid Indian mobile
Found: BCA101, BCA102
Digits only: 9876543210
```

---

# 12. Exception Handling

### In simple words

When something goes wrong (divide by zero, file missing), PHP can **throw** an error object. You **catch** it and show a friendly message instead of crashing.

### In detail

```
try {
  // risky code
} catch (Exception $e) {
  // handle error
} finally {
  // always runs
}
```

- `throw new Exception("message")`  
- `$e->getMessage()` — the text  
- `finally` runs whether there was an error or not (close files, etc.)

### Practice program 19 — try / catch / finally

**File:** `exception.php`

```php
<?php
function divide($a, $b) {
  if ($b == 0) {
    throw new Exception("Division by zero is not allowed");
  }
  return $a / $b;
}

try {
  echo divide(10, 0);
} catch (Exception $e) {
  echo "Error: " . $e->getMessage();
} finally {
  echo "<br>Finished.";
}
?>
```

**Output:**

```
Error: Division by zero is not allowed
Finished.
```

---

# 13. Unit Summary Cheat Sheet

| Topic | Key point |
|---|---|
| Math | `abs`, `ceil`, `floor`, `round`, `rand`, `pow`, `sqrt` |
| Date | `date()`, `strtotime()`, `Asia/Kolkata` |
| GET / POST | URL vs body; `$_GET` / `$_POST` |
| include vs require | Warning vs fatal error |
| Upload | `enctype="multipart/form-data"` + `move_uploaded_file` |
| Cookie vs session | Browser vs server |
| Email | `mail($to, $subject, $message, $headers)` |
| Filters | `filter_var` + `FILTER_VALIDATE_EMAIL` |
| JSON | `json_encode` / `json_decode($j, true)` |
| OOP | `class`, `new`, `__construct`, `$this` |
| Regex | `preg_match("/pattern/", $text)` |
| Errors | `try` / `catch` / `finally` |

---

# 14. Exam Practice

## Short answers

1. Difference between GET and POST (any four points).  
2. Cookie vs session.  
3. `include` vs `require`.  
4. Why is `enctype="multipart/form-data"` needed?  
5. What do `json_encode` and `json_decode` do?  
6. Why use `filter_var`?  
7. What is `$this` in a class?  
8. What does `preg_match` return?  

## Programs

1. Registration form: name, email, password — validate with filters.  
2. Upload an image; display name and size.  
3. Login using session; logout destroys session.  
4. Class `BankAccount` with deposit and withdraw.  
5. Validate Indian mobile number with regex.  
6. Date program: print today, tomorrow, and day of week.  

---

**Prev:** [Unit 1](./Unit1-PHP-Fundamentals.md) · **Next:** [Unit 3 — PHP Database](./Unit3-PHP-Database.md)
