# Unit 3: PHP Interaction with Database

**Course:** Fundamentals of Web Framework and Services (006301503) — Semester 5  
**Hours:** 6 | **Weightage:** 20%  
**Level:** Intermediate  

**Note:** Syllabus allows MySQL / MongoDB / any DB. These notes use **MySQL (mysqli)** as the primary path, with a short MongoDB overview.

---

## Table of Contents

1. [Database Basics & Setup](#1-database-basics--setup)
2. [Create Database & Table](#2-create-database--table)
3. [Insert, Update, Delete](#3-insert-update-delete)
4. [Select, WHERE, ORDER BY](#4-select-where-order-by)
5. [PHP + MySQL Connectivity Pattern](#5-php--mysql-connectivity-pattern)
6. [Ajax Search in Backend](#6-ajax-search-in-backend)
7. [MongoDB Overview (Optional)](#7-mongodb-overview-optional)
8. [Summary Cheat Sheet](#8-summary-cheat-sheet)
9. [Exam Practice Questions](#9-exam-practice-questions)

---

## Learning Outcomes

- Create databases and tables from PHP/MySQL  
- Perform CRUD: insert, update, delete, select  
- Filter and sort with WHERE / ORDER BY  
- Build a small PHP CRUD app  
- Process live search using Ajax + PHP  

---

# 1. Database Basics & Setup

A **database** stores structured data.  
A **table** holds rows (records) and columns (fields).

### Tools
- **XAMPP:** Apache + MySQL + PHP + phpMyAdmin  
- Start Apache & MySQL  
- Open `http://localhost/phpmyadmin`

### Connection checklist
1. Host: usually `localhost`  
2. User: `root`  
3. Password: blank (default XAMPP) or your password  
4. Database name: e.g. `college_db`

---

# 2. Create Database & Table

## 2.1 Using SQL (phpMyAdmin / MySQL client)

```sql
CREATE DATABASE college_db;
USE college_db;

CREATE TABLE students (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(50) NOT NULL,
  course VARCHAR(30),
  marks INT,
  city VARCHAR(40)
);
```

## 2.2 Using PHP (mysqli)

**db.php**
```php
<?php
$host = "localhost";
$user = "root";
$pass = "";
$conn = new mysqli($host, $user, $pass);

if ($conn->connect_error) {
  die("Connection failed: " . $conn->connect_error);
}

$conn->query("CREATE DATABASE IF NOT EXISTS college_db");
$conn->select_db("college_db");

$conn->query("CREATE TABLE IF NOT EXISTS students (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(50) NOT NULL,
  course VARCHAR(30),
  marks INT,
  city VARCHAR(40)
)");

echo "Database and table ready";
$conn->close();
?>
```

---

# 3. Insert, Update, Delete

## 3.1 Insert

```php
<?php
include "config.php"; // provides $conn to college_db

$name = "Asha";
$course = "BCA";
$marks = 78;
$city = "Surat";

$sql = "INSERT INTO students (name, course, marks, city)
        VALUES ('$name', '$course', $marks, '$city')";

if ($conn->query($sql) === TRUE) {
  echo "Record inserted. ID = " . $conn->insert_id;
} else {
  echo "Error: " . $conn->error;
}
?>
```

### Safer: Prepared statements (recommended)

```php
<?php
$stmt = $conn->prepare("INSERT INTO students (name, course, marks, city) VALUES (?, ?, ?, ?)");
$stmt->bind_param("ssis", $name, $course, $marks, $city);
$name = "Ravi"; $course = "BCA"; $marks = 66; $city = "Ahmedabad";
$stmt->execute();
echo "Inserted";
$stmt->close();
?>
```

`bind_param` types: `s` string, `i` integer, `d` double, `b` blob.

## 3.2 Update

```php
<?php
$sql = "UPDATE students SET marks = 85, city = 'Vadodara' WHERE id = 1";
$conn->query($sql);
echo "Updated rows: " . $conn->affected_rows;
?>
```

## 3.3 Delete

```php
<?php
$sql = "DELETE FROM students WHERE id = 3";
$conn->query($sql);
echo "Deleted rows: " . $conn->affected_rows;
?>
```

> Always use `WHERE` with UPDATE/DELETE, or you may change/remove all rows.

---

# 4. Select, WHERE, ORDER BY

```php
<?php
include "config.php";

$result = $conn->query("SELECT * FROM students");

if ($result->num_rows > 0) {
  while ($row = $result->fetch_assoc()) {
    echo $row["id"] . " - " . $row["name"] . " - " . $row["marks"] . "<br>";
  }
} else {
  echo "No records";
}
?>
```

### WHERE

```sql
SELECT * FROM students WHERE marks >= 70;
SELECT * FROM students WHERE course = 'BCA' AND city = 'Surat';
SELECT * FROM students WHERE name LIKE 'A%';
```

### ORDER BY

```sql
SELECT * FROM students ORDER BY marks DESC;
SELECT * FROM students ORDER BY name ASC;
```

### Combined example in PHP

```php
<?php
$sql = "SELECT name, marks FROM students
        WHERE course = 'BCA'
        ORDER BY marks DESC";
$res = $conn->query($sql);
while ($row = $res->fetch_assoc()) {
  echo $row["name"] . ": " . $row["marks"] . "<br>";
}
?>
```

---

# 5. PHP + MySQL Connectivity Pattern

**config.php**
```php
<?php
$conn = new mysqli("localhost", "root", "", "college_db");
if ($conn->connect_error) {
  die("DB Error: " . $conn->connect_error);
}
$conn->set_charset("utf8mb4");
?>
```

### Mini CRUD flow

| Page | Action |
|---|---|
| `list.php` | SELECT all + table display |
| `add.php` | Form → INSERT |
| `edit.php` | Load row → UPDATE |
| `delete.php` | DELETE by id |

**delete.php (example)**
```php
<?php
include "config.php";
$id = (int)($_GET["id"] ?? 0);
$stmt = $conn->prepare("DELETE FROM students WHERE id = ?");
$stmt->bind_param("i", $id);
$stmt->execute();
header("Location: list.php");
exit;
?>
```

---

# 6. Ajax Search in Backend

**Goal:** Type in a search box → PHP queries DB → returns matching rows without full page reload.

### search.html
```html
<!DOCTYPE html>
<html>
<head>
  <title>Ajax Student Search</title>
</head>
<body>
  <h2>Search Students</h2>
  <input type="text" id="q" placeholder="Type name..." onkeyup="liveSearch()">
  <div id="result"></div>

  <script>
  function liveSearch() {
    const q = document.getElementById("q").value;
    const xhr = new XMLHttpRequest();
    xhr.open("GET", "search.php?q=" + encodeURIComponent(q), true);
    xhr.onload = function () {
      if (xhr.status === 200) {
        document.getElementById("result").innerHTML = xhr.responseText;
      }
    };
    xhr.send();
  }
  </script>
</body>
</html>
```

### search.php
```php
<?php
include "config.php";
$q = trim($_GET["q"] ?? "");

if ($q === "") {
  echo "Type to search...";
  exit;
}

$stmt = $conn->prepare("SELECT id, name, course, marks FROM students WHERE name LIKE ? ORDER BY name");
$like = "%" . $q . "%";
$stmt->bind_param("s", $like);
$stmt->execute();
$res = $stmt->get_result();

if ($res->num_rows === 0) {
  echo "No matches";
  exit;
}

echo "<table border='1' cellpadding='6'><tr><th>ID</th><th>Name</th><th>Course</th><th>Marks</th></tr>";
while ($row = $res->fetch_assoc()) {
  echo "<tr>";
  echo "<td>" . $row["id"] . "</td>";
  echo "<td>" . htmlspecialchars($row["name"]) . "</td>";
  echo "<td>" . htmlspecialchars($row["course"]) . "</td>";
  echo "<td>" . $row["marks"] . "</td>";
  echo "</tr>";
}
echo "</table>";
?>
```

### Ajax idea (exam point)
- Browser sends request using JavaScript (`XMLHttpRequest` or `fetch`)  
- PHP runs SQL and returns HTML/JSON  
- JavaScript updates only a part of the page  

---

# 7. MongoDB Overview (Optional)

MongoDB is a **NoSQL** document database (JSON-like BSON documents).

```php
<?php
// Needs mongodb PHP extension + Composer library typically
require 'vendor/autoload.php';
$client = new MongoDB\Client("mongodb://localhost:27017");
$collection = $client->college_db->students;

$collection->insertOne(["name" => "Asha", "course" => "BCA", "marks" => 78]);
$cursor = $collection->find(["course" => "BCA"]);
foreach ($cursor as $doc) {
  echo $doc["name"] . "<br>";
}
?>
```

| MySQL | MongoDB |
|---|---|
| Tables / rows | Collections / documents |
| SQL | Query API / JSON filters |
| Fixed schema | Flexible schema |

---

# 8. Summary Cheat Sheet

| Task | SQL / PHP |
|---|---|
| Connect | `new mysqli(...)` |
| Create DB | `CREATE DATABASE` |
| Create table | `CREATE TABLE` |
| Insert | `INSERT INTO ... VALUES` |
| Update | `UPDATE ... SET ... WHERE` |
| Delete | `DELETE FROM ... WHERE` |
| Select | `SELECT ... FROM ...` |
| Filter | `WHERE` |
| Sort | `ORDER BY` |
| Safe query | Prepared statements `?` |
| Live search | Ajax → PHP → SQL LIKE |

---

# 9. Exam Practice Questions

## Short answers
1. Difference between database and table.  
2. Why use `WHERE` in UPDATE/DELETE?  
3. What is `AUTO_INCREMENT`?  
4. What is Ajax? Advantage in search?  
5. mysqli vs PDO (one line each).  
6. MySQL vs MongoDB (any 3 points).  

## Programs / tasks
1. PHP script to create DB + students table.  
2. Insert 5 records and display in HTML table.  
3. Update marks of a student by id.  
4. Delete student by id using GET parameter.  
5. Ajax search by student name.  

---

**Prev:** [Unit 2](./Unit2-PHP-Functions.md) · **Next:** [Unit 4 — PHP–Python Integration](./Unit4-PHP-Python-Integration.md)
