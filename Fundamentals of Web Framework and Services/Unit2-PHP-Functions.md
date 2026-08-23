# Unit 2: PHP Functions

**Course:** Fundamentals of Web Framework and Services (006301503) — Semester 5  
**Hours:** 6 | **Weightage:** 20%  
**Level:** Beginner–Intermediate  

---

## Table of Contents

1. [Math & Date-Time Functions](#1-math--date-time-functions)
2. [GET and POST Methods](#2-get-and-post-methods)
3. [Files, Include, Upload & Download](#3-files-include-upload--download)
4. [Cookies and Sessions](#4-cookies-and-sessions)
5. [Send Email](#5-send-email)
6. [Forms: Create, Handle, Validate](#6-forms-create-handle-validate)
7. [PHP Filters](#7-php-filters)
8. [JSON Parsing](#8-json-parsing)
9. [Classes and Objects](#9-classes-and-objects)
10. [Regular Expressions & Exception Handling](#10-regular-expressions--exception-handling)
11. [Summary Cheat Sheet](#11-summary-cheat-sheet)
12. [Exam Practice Questions](#12-exam-practice-questions)

---

## Learning Outcomes

- Use built-in math and date/time functions  
- Handle form data with GET/POST and validate input  
- Work with files, include, upload, download  
- Implement cookies and sessions  
- Parse JSON; write simple classes/objects  
- Apply regex and try-catch exception handling  

---

# 1. Math & Date-Time Functions

## 1.1 Math functions

```php
<?php
echo abs(-15);        // 15
echo ceil(4.2);       // 5
echo floor(4.8);      // 4
echo round(4.56, 1);  // 4.6
echo max(10, 25, 7);  // 25
echo min(10, 25, 7);  // 7
echo pow(2, 3);       // 8
echo sqrt(49);        // 7
echo rand(1, 100);    // random 1–100
?>
```

## 1.2 Date and Time

```php
<?php
date_default_timezone_set("Asia/Kolkata");

echo date("Y-m-d");           // 2026-08-16
echo date("d/m/Y H:i:s");     // 16/08/2026 15:30:00
echo date("l");               // Sunday
echo time();                  // Unix timestamp

$tomorrow = strtotime("+1 day");
echo date("Y-m-d", $tomorrow);

$diff = date_diff(date_create("2026-01-01"), date_create("2026-08-16"));
echo $diff->days; // days between
?>
```

| Format | Meaning |
|---|---|
| `Y` | Year (4 digit) |
| `m` | Month (01–12) |
| `d` | Day |
| `H` `i` `s` | Hour, minute, second |
| `l` | Full weekday name |

---

# 2. GET and POST Methods

| Point | GET | POST |
|---|---|---|
| Data location | URL query string | Request body |
| Visible in URL | Yes | No |
| Bookmarkable | Yes | No |
| Data size | Limited | Larger |
| Best for | Search, filters | Login, forms with sensitive data |

### HTML form

```html
<form action="process.php" method="get">
  <input type="text" name="q">
  <button type="submit">Search</button>
</form>

<form action="process.php" method="post">
  <input type="text" name="username">
  <input type="password" name="password">
  <button type="submit">Login</button>
</form>
```

### process.php

```php
<?php
// GET
if (isset($_GET["q"])) {
  echo "Search: " . htmlspecialchars($_GET["q"]);
}

// POST
if ($_SERVER["REQUEST_METHOD"] == "POST") {
  $user = $_POST["username"] ?? "";
  echo "Welcome " . htmlspecialchars($user);
}
?>
```

> Always sanitize output with `htmlspecialchars()` to reduce XSS risk.

---

# 3. Files, Include, Upload & Download

## 3.1 include / require

```php
<?php
include "header.php";     // warning if missing, script continues
require "config.php";     // fatal error if missing
include_once "menu.php";  // include only once
require_once "db.php";
?>
```

## 3.2 File parsing / I/O

```php
<?php
// write
file_put_contents("data.txt", "Hello PHP\n", FILE_APPEND);

// read all
echo file_get_contents("data.txt");

$lines = file("data.txt"); // array of lines
foreach ($lines as $line) {
  echo $line . "<br>";
}

$fp = fopen("data.txt", "r");
while (!feof($fp)) {
  echo fgets($fp) . "<br>";
}
fclose($fp);
?>
```

| Mode | Meaning |
|---|---|
| `r` | Read |
| `w` | Write (truncate) |
| `a` | Append |
| `r+` | Read/write |

## 3.3 Directories

```php
<?php
mkdir("uploads");
if (is_dir("uploads")) {
  $files = scandir("uploads");
  print_r($files);
}
?>
```

## 3.4 File upload

**form.html**
```html
<form action="upload.php" method="post" enctype="multipart/form-data">
  <input type="file" name="myfile" required>
  <button type="submit">Upload</button>
</form>
```

**upload.php**
```php
<?php
if (isset($_FILES["myfile"])) {
  $name = basename($_FILES["myfile"]["name"]);
  $tmp  = $_FILES["myfile"]["tmp_name"];
  $dest = "uploads/" . $name;

  if (move_uploaded_file($tmp, $dest)) {
    echo "Uploaded successfully";
  } else {
    echo "Upload failed";
  }
}
?>
```

## 3.5 File download

```php
<?php
$file = "uploads/notes.pdf";
if (file_exists($file)) {
  header("Content-Description: File Transfer");
  header("Content-Type: application/octet-stream");
  header("Content-Disposition: attachment; filename=" . basename($file));
  header("Content-Length: " . filesize($file));
  readfile($file);
  exit;
}
?>
```

---

# 4. Cookies and Sessions

## 4.1 Cookies (stored in browser)

```php
<?php
setcookie("user", "Asha", time() + 3600, "/"); // 1 hour

if (isset($_COOKIE["user"])) {
  echo "Hello " . $_COOKIE["user"];
}

// delete
setcookie("user", "", time() - 3600, "/");
?>
```

## 4.2 Sessions (stored on server)

```php
<?php
session_start(); // must be before output

$_SESSION["username"] = "Ravi";
$_SESSION["role"] = "student";

echo $_SESSION["username"];

// remove one key
unset($_SESSION["role"]);

// destroy all
session_unset();
session_destroy();
?>
```

| Feature | Cookie | Session |
|---|---|---|
| Storage | Client | Server |
| Security | Less secure | More secure |
| Size | Limited (~4KB) | Larger |
| Expiry | Set by you | Until browser closes / timeout |

---

# 5. Send Email

```php
<?php
$to = "student@example.com";
$subject = "Lab Result";
$message = "Your practical marks are updated.";
$headers = "From: admin@college.edu\r\n";
$headers .= "Content-Type: text/plain; charset=UTF-8\r\n";

if (mail($to, $subject, $message, $headers)) {
  echo "Mail sent";
} else {
  echo "Mail failed";
}
?>
```

> On local XAMPP, `mail()` often needs SMTP configuration (or use PHPMailer in real projects).

---

# 6. Forms: Create, Handle, Validate

```php
<?php
$name = $email = $err = "";

if ($_SERVER["REQUEST_METHOD"] == "POST") {
  $name  = trim($_POST["name"] ?? "");
  $email = trim($_POST["email"] ?? "");

  if ($name === "") {
    $err = "Name is required";
  } elseif (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
    $err = "Invalid email";
  } else {
    echo "Form OK: $name / $email";
  }
}
?>
<!DOCTYPE html>
<html>
<body>
  <?php if ($err) echo "<p style='color:red'>$err</p>"; ?>
  <form method="post">
    Name: <input type="text" name="name" value="<?php echo htmlspecialchars($name); ?>"><br>
    Email: <input type="text" name="email" value="<?php echo htmlspecialchars($email); ?>"><br>
    <button type="submit">Submit</button>
  </form>
</body>
</html>
```

---

# 7. PHP Filters

```php
<?php
$email = "test@college.edu";
$age = "20";
$url = "https://example.com";

if (filter_var($email, FILTER_VALIDATE_EMAIL)) echo "Valid email<br>";
if (filter_var($age, FILTER_VALIDATE_INT)) echo "Valid int<br>";
if (filter_var($url, FILTER_VALIDATE_URL)) echo "Valid URL<br>";

$dirty = "<b>Hello</b> <script>alert(1)</script>";
echo filter_var($dirty, FILTER_SANITIZE_STRING); // older; prefer htmlspecialchars
echo htmlspecialchars($dirty);
?>
```

| Filter | Use |
|---|---|
| `FILTER_VALIDATE_EMAIL` | Email check |
| `FILTER_VALIDATE_INT` | Integer |
| `FILTER_VALIDATE_URL` | URL |
| `FILTER_VALIDATE_IP` | IP address |
| `FILTER_SANITIZE_EMAIL` | Clean email chars |

---

# 8. JSON Parsing

```php
<?php
$student = ["name" => "Neha", "marks" => 88, "city" => "Surat"];

// array/object → JSON string
$json = json_encode($student);
echo $json;
// {"name":"Neha","marks":88,"city":"Surat"}

// JSON string → PHP array
$data = json_decode($json, true);
echo $data["name"]; // Neha

// JSON string → PHP object
$obj = json_decode($json);
echo $obj->city; // Surat
?>
```

---

# 9. Classes and Objects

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
echo $s1->name . " - " . $s1->result();
?>
```

| Term | Meaning |
|---|---|
| Class | Blueprint |
| Object | Instance of class |
| `$this` | Current object |
| `__construct` | Constructor |

---

# 10. Regular Expressions & Exception Handling

## 10.1 Regex (preg_*)

```php
<?php
$mobile = "9876543210";
if (preg_match("/^[6-9][0-9]{9}$/", $mobile)) {
  echo "Valid mobile";
}

$text = "Roll: BCA101 and BCA102";
preg_match_all("/BCA[0-9]+/", $text, $matches);
print_r($matches[0]);

$clean = preg_replace("/[^0-9]/", "", "Ph: 98-76-543210");
echo $clean; // 9876543210
?>
```

| Pattern bit | Meaning |
|---|---|
| `^` `$` | Start / end |
| `[0-9]` | Digit |
| `{9}` | Exactly 9 |
| `+` | One or more |
| `*` | Zero or more |

## 10.2 Exception handling

```php
<?php
function divide($a, $b) {
  if ($b == 0) {
    throw new Exception("Division by zero");
  }
  return $a / $b;
}

try {
  echo divide(10, 0);
} catch (Exception $e) {
  echo "Error: " . $e->getMessage();
} finally {
  echo "<br>Done";
}
?>
```

---

# 11. Summary Cheat Sheet

| Topic | Key API / Idea |
|---|---|
| Math | `abs`, `ceil`, `floor`, `round`, `rand` |
| Date | `date()`, `strtotime()`, timezone |
| Forms | `$_GET`, `$_POST`, `$_SERVER["REQUEST_METHOD"]` |
| Files | `include`, `fopen`, `move_uploaded_file` |
| Cookie | `setcookie`, `$_COOKIE` |
| Session | `session_start`, `$_SESSION` |
| Filter | `filter_var` |
| JSON | `json_encode`, `json_decode` |
| OOP | `class`, `new`, `__construct` |
| Regex | `preg_match`, `preg_replace` |
| Errors | `try` / `catch` / `finally` |

---

# 12. Exam Practice Questions

## Short answers
1. Difference between GET and POST.  
2. Difference between cookie and session.  
3. Difference between `include` and `require`.  
4. What is `enctype="multipart/form-data"` used for?  
5. What do `json_encode` and `json_decode` do?  
6. Why use `filter_var`?  

## Programs
1. Registration form with name, email, password validation.  
2. Upload an image and display its name/size.  
3. Login page using session; logout destroys session.  
4. Class `BankAccount` with deposit/withdraw methods.  
5. Validate Indian mobile number using regex.  

---

**Prev:** [Unit 1](./Unit1-PHP-Fundamentals.md) · **Next:** [Unit 3 — PHP Database](./Unit3-PHP-Database.md)
