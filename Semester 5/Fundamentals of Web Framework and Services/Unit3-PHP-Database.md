# Unit 3: PHP Interaction with Database

**Course:** Fundamentals of Web Framework and Services (006302503) — Semester 5  
**Hours:** 6 | **Weightage:** 20% | **CO:** CO2, CO3  
**Syllabus note:** MySQL, MongoDB, or any other database may be used. These notes use **MySQL + mysqli** as the main path, plus a short **MongoDB** section.

---

## How to read this unit

Every topic has **simple words**, **full explanation**, and a **practice program**.  
**Lab:** XAMPP → start **Apache** and **MySQL** → phpMyAdmin: `http://localhost/phpmyadmin`

---

## Table of Contents

1. [Open-Source Database — Ideas](#1-open-source-database--ideas)
2. [Create Database](#2-create-database)
3. [Create Table](#3-create-table)
4. [Insert, Update, Delete](#4-insert-update-delete)
5. [Querying with PHP: SELECT, WHERE, ORDER BY](#5-querying-with-php-select-where-order-by)
6. [PHP–MySQL Connection Pattern and Mini CRUD](#6-phpmysql-connection-pattern-and-mini-crud)
7. [Ajax Search in the Backend](#7-ajax-search-in-the-backend)
8. [MongoDB Overview](#8-mongodb-overview)
9. [Unit Summary Cheat Sheet](#9-unit-summary-cheat-sheet)
10. [Exam Practice](#10-exam-practice)

---

## Learning Outcomes

- Explain an open-source database (MySQL / MongoDB)  
- Create a database and table from SQL and from PHP  
- Perform INSERT, UPDATE, DELETE, SELECT with WHERE and ORDER BY  
- Connect PHP to MySQL safely (prepared statements)  
- Process a live search using Ajax + PHP  

---

# 1. Open-Source Database — Ideas

### In simple words

A **database** is an organised store of data. A **table** is like an Excel sheet: **rows** (records) and **columns** (fields). **MySQL** is a free (open-source) database used with PHP on almost every shared host. **MongoDB** stores JSON-like documents instead of tables.

### In detail

**Why a database instead of a text file?**

| Text file | Database |
|---|---|
| Hard to search thousands of rows | Fast queries (`WHERE`, `ORDER BY`) |
| Many users can corrupt the file | Locks and transactions |
| No data types | INT, VARCHAR, DATE, … |
| No relations | Primary key, foreign key |

**XAMPP stack (remember this diagram)**

```
Browser → Apache → PHP → MySQL (port 3306)
                      ↘ phpMyAdmin (web GUI)
```

Default XAMPP login: host `localhost`, user `root`, password **empty**.

**mysqli vs PDO (one exam line)**  
`mysqli` talks to MySQL only. **PDO** can talk to MySQL, SQLite, and others. This course uses **mysqli**.

---

# 2. Create Database

### In simple words

`CREATE DATABASE` makes an empty container. You then put tables inside it. You can do this in **phpMyAdmin** or from **PHP**.

### In detail

SQL:

```sql
CREATE DATABASE college_db;
```

Useful options:

```sql
CREATE DATABASE IF NOT EXISTS college_db;
```

`IF NOT EXISTS` avoids an error if the database is already there.

In PHP you first connect **without** selecting a database, run `CREATE DATABASE`, then `select_db()`.

### Practice program 1 — Create database (SQL)

In phpMyAdmin → SQL tab:

```sql
CREATE DATABASE IF NOT EXISTS college_db;
SHOW DATABASES;
```

You should see `college_db` in the list.

### Practice program 2 — Create database from PHP

**File:** `create_db.php`

```php
<?php
$conn = new mysqli("localhost", "root", "");

if ($conn->connect_error) {
  die("Connection failed: " . $conn->connect_error);
}

$sql = "CREATE DATABASE IF NOT EXISTS college_db";
if ($conn->query($sql) === TRUE) {
  echo "Database college_db is ready.";
} else {
  echo "Error: " . $conn->error;
}

$conn->close();
?>
```

**Output:** `Database college_db is ready.`

---

# 3. Create Table

### In simple words

A **table** defines columns: name, type, and rules (NOT NULL, PRIMARY KEY). Each student will be one **row**.

### In detail

| Column idea | Typical SQL type |
|---|---|
| Auto id | `INT AUTO_INCREMENT PRIMARY KEY` |
| Short text | `VARCHAR(50)` |
| Long text | `TEXT` |
| Whole number | `INT` |
| Decimal | `DECIMAL(10,2)` |
| Date | `DATE` / `DATETIME` |

**PRIMARY KEY** uniquely identifies a row. **AUTO_INCREMENT** gives 1, 2, 3… automatically.

### Practice program 3 — Create table (SQL)

```sql
USE college_db;

CREATE TABLE IF NOT EXISTS students (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(50) NOT NULL,
  course VARCHAR(30),
  marks INT,
  city VARCHAR(40)
);
```

### Practice program 4 — Create table from PHP

**File:** `create_table.php`

```php
<?php
$conn = new mysqli("localhost", "root", "", "college_db");
if ($conn->connect_error) {
  die("Connection failed: " . $conn->connect_error);
}

$sql = "CREATE TABLE IF NOT EXISTS students (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(50) NOT NULL,
  course VARCHAR(30),
  marks INT,
  city VARCHAR(40)
)";

if ($conn->query($sql) === TRUE) {
  echo "Table students is ready.";
} else {
  echo "Error: " . $conn->error;
}

$conn->close();
?>
```

---

# 4. Insert, Update, Delete

### In simple words

These three change data:

- **INSERT** — add a new row  
- **UPDATE** — change an existing row  
- **DELETE** — remove a row  

**Always use WHERE** with UPDATE and DELETE, or you may change/delete **every** row.

### In detail

**INSERT**

```sql
INSERT INTO students (name, course, marks, city)
VALUES ('Asha', 'BCA', 78, 'Surat');
```

**UPDATE**

```sql
UPDATE students SET marks = 85, city = 'Vadodara' WHERE id = 1;
```

**DELETE**

```sql
DELETE FROM students WHERE id = 3;
```

**SQL injection:** If you put `$_POST` values directly into SQL, a hacker can type `' OR 1=1 --` and damage data. **Prepared statements** (`?` placeholders) are the exam-and-lab standard.

`bind_param` type letters: `s` string, `i` integer, `d` double, `b` blob.

### Practice program 5 — Shared connection file

**File:** `config.php`

```php
<?php
$conn = new mysqli("localhost", "root", "", "college_db");
if ($conn->connect_error) {
  die("DB Error: " . $conn->connect_error);
}
$conn->set_charset("utf8mb4");
?>
```

### Practice program 6 — INSERT (prepared)

**File:** `insert.php`

```php
<?php
include "config.php";

$stmt = $conn->prepare(
  "INSERT INTO students (name, course, marks, city) VALUES (?, ?, ?, ?)"
);
$stmt->bind_param("ssis", $name, $course, $marks, $city);

$name = "Asha";
$course = "BCA";
$marks = 78;
$city = "Surat";
$stmt->execute();

$name = "Ravi";
$course = "BCA";
$marks = 66;
$city = "Ahmedabad";
$stmt->execute();

echo "Records inserted. Last ID = " . $conn->insert_id;
$stmt->close();
$conn->close();
?>
```

### Practice program 7 — UPDATE

**File:** `update.php`

```php
<?php
include "config.php";

$id = 1;
$marks = 85;
$city = "Vadodara";

$stmt = $conn->prepare("UPDATE students SET marks = ?, city = ? WHERE id = ?");
$stmt->bind_param("isi", $marks, $city, $id);
$stmt->execute();

echo "Updated rows: " . $stmt->affected_rows;
$stmt->close();
$conn->close();
?>
```

### Practice program 8 — DELETE

**File:** `delete.php`

```php
<?php
include "config.php";

$id = (int)($_GET["id"] ?? 0);

$stmt = $conn->prepare("DELETE FROM students WHERE id = ?");
$stmt->bind_param("i", $id);
$stmt->execute();

echo "Deleted rows: " . $stmt->affected_rows;
$stmt->close();
$conn->close();
?>
```

Open: `http://localhost/unit3/delete.php?id=2`

> **Unsafe demo (do not use in projects):**  
> `"DELETE FROM students WHERE id = $id"` with raw GET data.

---

# 5. Querying with PHP: SELECT, WHERE, ORDER BY

### In simple words

**SELECT** reads rows. **WHERE** filters (only BCA, only marks ≥ 70). **ORDER BY** sorts (highest marks first). PHP then **loops** through the result and prints an HTML table.

### In detail

```sql
SELECT column1, column2 FROM table
WHERE condition
ORDER BY column ASC|DESC;
```

| Clause | Job |
|---|---|
| `SELECT *` | All columns |
| `WHERE marks >= 70` | Filter rows |
| `AND` / `OR` | Combine conditions |
| `LIKE 'A%'` | Name starts with A |
| `ORDER BY marks DESC` | Highest first |
| `LIMIT 5` | Only 5 rows (extra, useful) |

PHP result methods:

- `$result->num_rows` — how many rows  
- `$result->fetch_assoc()` — one row as associative array  

### Practice program 9 — SELECT all

**File:** `select_all.php`

```php
<?php
include "config.php";

$result = $conn->query("SELECT * FROM students");

if ($result->num_rows > 0) {
  echo "<table border='1' cellpadding='6'>";
  echo "<tr><th>ID</th><th>Name</th><th>Course</th><th>Marks</th><th>City</th></tr>";
  while ($row = $result->fetch_assoc()) {
    echo "<tr>";
    echo "<td>{$row['id']}</td>";
    echo "<td>" . htmlspecialchars($row['name']) . "</td>";
    echo "<td>" . htmlspecialchars($row['course']) . "</td>";
    echo "<td>{$row['marks']}</td>";
    echo "<td>" . htmlspecialchars($row['city']) . "</td>";
    echo "</tr>";
  }
  echo "</table>";
} else {
  echo "No records. Run insert.php first.";
}

$conn->close();
?>
```

### Practice program 10 — WHERE + ORDER BY

**File:** `select_where.php`

```php
<?php
include "config.php";

$sql = "SELECT name, marks FROM students
        WHERE course = 'BCA' AND marks >= 70
        ORDER BY marks DESC";

$res = $conn->query($sql);

echo "<h3>BCA students with marks ≥ 70</h3>";
while ($row = $res->fetch_assoc()) {
  echo htmlspecialchars($row["name"]) . ": " . $row["marks"] . "<br>";
}

$conn->close();
?>
```

**Example SQL you should be able to write in the exam**

```sql
SELECT * FROM students WHERE marks BETWEEN 60 AND 80 ORDER BY name;
SELECT * FROM students WHERE name LIKE 'A%';
SELECT * FROM students ORDER BY marks DESC;
```

---

# 6. PHP–MySQL Connection Pattern and Mini CRUD

### In simple words

**CRUD** = Create, Read, Update, Delete. A small student portal uses four pages that all `include config.php`.

### In detail

| Page | Action |
|---|---|
| `list.php` | SELECT + HTML table + links |
| `add.php` | Form → INSERT |
| `edit.php` | Load one row → UPDATE |
| `delete.php` | DELETE by id → go back to list |

### Practice program 11 — add.php (form + insert)

**File:** `add.php`

```php
<?php
include "config.php";
$msg = "";

if ($_SERVER["REQUEST_METHOD"] == "POST") {
  $name   = trim($_POST["name"] ?? "");
  $course = trim($_POST["course"] ?? "");
  $marks  = (int)($_POST["marks"] ?? 0);
  $city   = trim($_POST["city"] ?? "");

  if ($name === "") {
    $msg = "Name is required.";
  } else {
    $stmt = $conn->prepare(
      "INSERT INTO students (name, course, marks, city) VALUES (?, ?, ?, ?)"
    );
    $stmt->bind_param("ssis", $name, $course, $marks, $city);
    $stmt->execute();
    $msg = "Student added. ID = " . $conn->insert_id;
    $stmt->close();
  }
}
?>
<!DOCTYPE html>
<html>
<body>
<h2>Add Student</h2>
<p><?php echo htmlspecialchars($msg); ?></p>
<form method="post">
  Name: <input name="name" required><br><br>
  Course: <input name="course" value="BCA"><br><br>
  Marks: <input name="marks" type="number"><br><br>
  City: <input name="city"><br><br>
  <button type="submit">Save</button>
</form>
<p><a href="select_all.php">View all</a></p>
</body>
</html>
```

This is the same pattern used in **Lab Practical 5** (mini CRUD app).

---

# 7. Ajax Search in the Backend

### In simple words

**Ajax** lets JavaScript ask PHP for data **without refreshing** the whole page. You type a name; matching students appear under the box.

### In detail

Flow (draw this in the exam):

```
1. User types in the search box (onkeyup)
2. JavaScript sends GET search.php?q=ash   (XMLHttpRequest or fetch)
3. PHP runs SELECT ... WHERE name LIKE '%ash%'
4. PHP returns HTML (or JSON)
5. JavaScript puts that HTML into a <div>
```

**Advantage:** faster search, no full reload, better user experience.

Backend is still normal PHP + SQL. Ajax is only the **way the browser talks** to PHP.

### Practice program 12 — Ajax live search

**File:** `search.html`

```html
<!DOCTYPE html>
<html>
<head><title>Ajax Student Search</title></head>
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

**File:** `search.php`

```php
<?php
include "config.php";
$q = trim($_GET["q"] ?? "");

if ($q === "") {
  echo "Type to search...";
  exit;
}

$stmt = $conn->prepare(
  "SELECT id, name, course, marks FROM students WHERE name LIKE ? ORDER BY name"
);
$like = "%" . $q . "%";
$stmt->bind_param("s", $like);
$stmt->execute();
$res = $stmt->get_result();

if ($res->num_rows === 0) {
  echo "No matches";
  exit;
}

echo "<table border='1' cellpadding='6'><tr>
<th>ID</th><th>Name</th><th>Course</th><th>Marks</th></tr>";
while ($row = $res->fetch_assoc()) {
  echo "<tr>";
  echo "<td>{$row['id']}</td>";
  echo "<td>" . htmlspecialchars($row["name"]) . "</td>";
  echo "<td>" . htmlspecialchars($row["course"]) . "</td>";
  echo "<td>{$row['marks']}</td>";
  echo "</tr>";
}
echo "</table>";
?>
```

**Same idea with fetch() (modern, extra)**

```javascript
fetch("search.php?q=" + encodeURIComponent(q))
  .then(r => r.text())
  .then(html => document.getElementById("result").innerHTML = html);
```

---

# 8. MongoDB Overview

### In simple words

**MongoDB** is a **NoSQL** database. Instead of tables and rows it stores **documents** (JSON-like) in **collections**. The syllabus allows MySQL **or** MongoDB.

### In detail

| MySQL | MongoDB |
|---|---|
| Database → Table → Row | Database → Collection → Document |
| Fixed columns | Flexible fields |
| SQL | Query API / JSON filters |
| `INSERT INTO` | `insertOne` / `insertMany` |
| `SELECT ... WHERE` | `find({ course: "BCA" })` |

Use MySQL for this lab unless the faculty specifically asks for MongoDB.

### Practice program 13 — MongoDB sketch (optional)

```php
<?php
// Needs MongoDB server + PHP MongoDB extension
require "vendor/autoload.php";

$client = new MongoDB\Client("mongodb://localhost:27017");
$collection = $client->college_db->students;

$collection->insertOne(["name" => "Asha", "course" => "BCA", "marks" => 78]);

$cursor = $collection->find(["course" => "BCA"]);
foreach ($cursor as $doc) {
  echo $doc["name"] . "<br>";
}
?>
```

---

# 9. Unit Summary Cheat Sheet

| Task | SQL / PHP |
|---|---|
| Connect | `new mysqli("localhost", "root", "", "college_db")` |
| Create DB | `CREATE DATABASE college_db` |
| Create table | `CREATE TABLE students (...)` |
| Insert | `INSERT INTO ... VALUES` |
| Update | `UPDATE ... SET ... WHERE id=?` |
| Delete | `DELETE FROM ... WHERE id=?` |
| Select | `SELECT ... FROM ...` |
| Filter | `WHERE` |
| Sort | `ORDER BY marks DESC` |
| Safe query | Prepared statement `?` + `bind_param` |
| Live search | Ajax → PHP → `LIKE` |

---

# 10. Exam Practice

## Short answers

1. Database vs table.  
2. Why is `WHERE` required in UPDATE/DELETE?  
3. What is `AUTO_INCREMENT`?  
4. What is Ajax? One advantage in search.  
5. mysqli vs PDO (one line each).  
6. MySQL vs MongoDB (any three points).  
7. What is a prepared statement? Why use it?  

## Programs / tasks

1. PHP script to create database + `students` table.  
2. Insert 5 records; display in an HTML table.  
3. Update marks of a student by id.  
4. Delete a student by id using a GET parameter.  
5. Ajax search by student name (HTML + PHP).  
6. SQL: students with marks between 60 and 80, ordered by name.  

---

**Prev:** [Unit 2](./Unit2-PHP-Functions.md) · **Next:** [Unit 4 — PHP–Python Integration](./Unit4-PHP-Python-Integration.md)
