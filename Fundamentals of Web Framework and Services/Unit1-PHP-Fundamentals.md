# Unit 1: PHP Fundamentals

**Course:** Fundamentals of Web Framework and Services (006302503) — Semester 5  
**Hours:** 6 | **Weightage:** 20% | **CO:** CO1  
**Textbooks:** Leon Atkinson — *Core PHP Programming* · Steven Holzner — *The Complete Reference PHP*

---

## How to read this unit

For every topic you will find:

| Block | What it is |
|---|---|
| **In simple words** | Easy meaning (2-mark style) |
| **In detail** | Full classroom explanation |
| **Practice program** | Type this in XAMPP and see output |

**Lab setup:** Install **XAMPP** → start **Apache** → save files in `C:\xampp\htdocs\unit1\` → open `http://localhost/unit1/filename.php`

---

## Table of Contents

1. [Concepts of PHP and Introduction](#1-concepts-of-php-and-introduction)
2. [PHP Syntax: Variables and Constants](#2-php-syntax-variables-and-constants)
3. [echo and print](#3-echo-and-print)
4. [Data Types](#4-data-types)
5. [Operators](#5-operators)
6. [Conditional Statements (if-else, switch-case)](#6-conditional-statements)
7. [Arrays](#7-arrays)
8. [Sorting Arrays](#8-sorting-arrays)
9. [PHP Loops](#9-php-loops)
10. [Unit Summary Cheat Sheet](#10-unit-summary-cheat-sheet)
11. [Exam Practice](#11-exam-practice)

---

## Learning Outcomes

- Explain PHP as an open-source server-side scripting language  
- Declare variables and constants; output with echo/print  
- Use data types and operators correctly  
- Write if-else and switch programs  
- Create, access, and sort arrays  
- Use while, do-while, for, and foreach loops  

---

# 1. Concepts of PHP and Introduction

### In simple words

**PHP** means **Hypertext Preprocessor**. It is a **free, open-source, server-side** scripting language used to make **dynamic websites**. The PHP code runs on the **server**. The browser only receives **HTML**.

### In detail

PHP was first called *Personal Home Page*. Today the official expansion is **PHP: Hypertext Preprocessor** (a recursive name).

A **static** page never changes (plain HTML). A **dynamic** page can change: show today’s date, greet a logged-in user, or list records from a database. PHP is the language that creates that dynamic HTML.

**Where PHP runs**

```
User Browser  →  Apache (web server)  →  PHP Engine  →  HTML sent back to browser
```

1. You type `http://localhost/hello.php`  
2. Apache finds the file and sends it to the PHP interpreter  
3. PHP executes `<?php ... ?>` blocks  
4. Only the **result** (HTML/text) goes to the browser  
5. The visitor **cannot see** your PHP source in “View Source”

**Why PHP is important (exam list)**

| Feature | Meaning |
|---|---|
| Open source | Free; source code is public |
| Server-side | Runs on server, not in the browser |
| Embedded in HTML | Mix PHP and HTML in one file |
| Database support | MySQL, MongoDB, and others (Unit 3) |
| Cross-platform | Windows, Linux, macOS |
| Easy syntax | Similar to C / Java for beginners |

**File rule:** PHP files use the `.php` extension.

**PHP tags**

```php
<?php
  // PHP code here
?>
```

- Every statement ends with a **semicolon** `;`  
- Comments: `//` or `#` (one line), `/* ... */` (many lines)

### Practice program 1 — First PHP page

**File:** `hello.php`

```php
<!DOCTYPE html>
<html>
<head>
  <title>My First PHP Page</title>
</head>
<body>
  <h1>Welcome to PHP</h1>
  <?php
    echo "Hello from PHP!<br>";
    echo "Today is " . date("d-m-Y");
  ?>
</body>
</html>
```

**Expected output (in browser):**

```
Welcome to PHP
Hello from PHP!
Today is 23-08-2026
```

*(Date will be today’s date.)*

> **Exam 2 marks:** PHP is an open-source **server-side** scripting language used to build dynamic web pages. Files end with `.php`.

---

# 2. PHP Syntax: Variables and Constants

## 2.1 Variables

### In simple words

A **variable** is a named box that stores a value. In PHP every variable name starts with **`$`**.

### In detail

**Rules for variable names**

1. Must start with `$`  
2. Next character must be a **letter** or **underscore** `_` (not a digit)  
3. Rest can be letters, digits, underscore  
4. **Case-sensitive:** `$Name` and `$name` are two different variables  
5. You do **not** write the data type; PHP decides it from the value (loosely typed)

**Valid:** `$name` `$marks1` `$_temp`  
**Invalid:** `$1name` `$my-name` `name` (missing `$`)

**Variable scope (important)**

| Scope | Meaning |
|---|---|
| Local | Declared inside a function; lives only inside that function |
| Global | Declared outside functions. Inside a function use `global $x` or `$GLOBALS["x"]` |
| Static | Inside a function, keeps its last value between calls |

### Practice program 2 — Variables

**File:** `variables.php`

```php
<?php
$name = "Asha";
$age = 20;
$marks = 78.5;
$isPass = true;

echo "Name: $name<br>";
echo "Age: $age<br>";
echo "Marks: $marks<br>";
echo "Pass: ";
echo $isPass ? "Yes" : "No";
?>
```

**Output:**

```
Name: Asha
Age: 20
Marks: 78.5
Pass: Yes
```

### Practice program 3 — Global and static

**File:** `scope.php`

```php
<?php
$college = "ABC Institute"; // global

function showCollege() {
  global $college;
  echo "College: $college<br>";
}

function counter() {
  static $count = 0;
  $count++;
  echo "Count = $count<br>";
}

showCollege();
counter();
counter();
counter();
?>
```

**Output:**

```
College: ABC Institute
Count = 1
Count = 2
Count = 3
```

*(A normal local `$count` would restart at 0 every time. `static` remembers the value.)*

## 2.2 Constants

### In simple words

A **constant** is a name for a value that **never changes** after it is defined. Constants do **not** use `$`.

### In detail

Two common ways:

```php
define("COLLEGE", "ABC Institute");  // function style
const YEAR = 2026;                   // const keyword
```

| Point | Variable | Constant |
|---|---|---|
| Starts with `$` | Yes | No |
| Can change later | Yes | No |
| Naming | `$marks` | Often `UPPERCASE` |
| Scope | Local / global | Global (from the point it is defined) |

`define()` can be used inside conditions. `const` is usually at the top level of a file/class.

### Practice program 4 — Constants

**File:** `constants.php`

```php
<?php
define("COLLEGE", "ABC Institute");
const YEAR = 2026;

echo "Welcome to " . COLLEGE . "<br>";
echo "Academic Year: " . YEAR;

// COLLEGE = "XYZ";  // ERROR — cannot change a constant
?>
```

**Output:**

```
Welcome to ABC Institute
Academic Year: 2026
```

---

# 3. echo and print

### In simple words

Both **echo** and **print** send text to the browser. In exams they are treated as almost the same. Small differences exist.

### In detail

| Feature | echo | print |
|---|---|---|
| Purpose | Output text | Output text |
| Returns a value | No | Returns `1` |
| Multiple arguments | Yes: `echo $a, $b;` | No: only one argument |
| Speed | Slightly faster | Slightly slower |

**Quotes matter**

- **Double quotes** `"..."` → variables inside are replaced (`$name` becomes Asha)  
- **Single quotes** `'...'` → `$name` is printed as the characters `$name`

### Practice program 5 — echo vs print

**File:** `echo_print.php`

```php
<?php
$name = "Ravi";

echo "Hello World<br>";
echo "Hello", " ", "PHP", "<br>";
print "Welcome<br>";

echo "Name is $name<br>";     // Name is Ravi
echo 'Name is $name<br>';     // Name is $name

$x = print "OK<br>";
echo "print returned: $x";
?>
```

**Output:**

```
Hello World
Hello PHP
Welcome
Name is Ravi
Name is $name
OK
print returned: 1
```

> **Exam:** echo can take many parameters and is slightly faster. print always returns 1, so it can be used in expressions.

---

# 4. Data Types

### In simple words

A **data type** tells PHP what kind of value is stored: text, whole number, decimal, true/false, list, object, or empty.

### In detail

PHP is **loosely typed**: the type can change when you assign a new value.

| Type | Example | Meaning |
|---|---|---|
| String | `"Hello"` | Text |
| Integer | `25` | Whole number |
| Float / Double | `12.5` | Decimal number |
| Boolean | `true` / `false` | Yes / No |
| Array | `[1, 2, 3]` | Collection of values |
| Object | instance of a class | OOP (Unit 2) |
| NULL | `null` | No value |
| Resource | DB connection | Link to an external resource |

Useful functions:

- `var_dump($x)` — type **and** value (best for lab/debug)  
- `gettype($x)` — only the type name  
- `(int)`, `(float)`, `(string)`, `(bool)` — **type casting**

### Practice program 6 — Data types and casting

**File:** `datatypes.php`

```php
<?php
$a = "PHP";
$b = 10;
$c = 10.5;
$d = true;
$e = null;

echo "<pre>";
var_dump($a);
var_dump($b);
var_dump($c);
var_dump($d);
var_dump($e);
echo "</pre>";

echo "gettype of \$c = " . gettype($c) . "<br>";

$x = "15";
$y = (int)$x;
echo "Cast string '15' to int: ";
var_dump($y);
?>
```

**Output (shape):**

```
string(3) "PHP"
int(10)
float(10.5)
bool(true)
NULL
gettype of $c = double
Cast string '15' to int: int(15)
```

---

# 5. Operators

### In simple words

An **operator** is a symbol that performs an action: add numbers, compare values, join strings, or combine true/false conditions.

### In detail

## 5.1 Arithmetic

| Operator | Meaning | Example |
|---|---|---|
| `+` | Add | `5+2` → 7 |
| `-` | Subtract | `5-2` → 3 |
| `*` | Multiply | `5*2` → 10 |
| `/` | Divide | `5/2` → 2.5 |
| `%` | Remainder (modulus) | `5%2` → 1 |
| `**` | Power | `2**3` → 8 |

## 5.2 Assignment

`$a = 10;`  
`$a += 5;` same as `$a = $a + 5;`  
Also: `-=` `*=` `/=` `%=` `.=` (string append)

## 5.3 Comparison (very important for exams)

| Operator | Meaning |
|---|---|
| `==` | Equal **value** (type may differ) |
| `===` | Equal value **and** type (identical) |
| `!=` or `<>` | Not equal value |
| `!==` | Not identical |
| `>` `<` `>=` `<=` | Greater / less |
| `<=>` | Spaceship: −1, 0, or 1 |

**Classic trap:** `"5" == 5` is **true**, but `"5" === 5` is **false**.

## 5.4 Logical

| Operator | Meaning |
|---|---|
| `&&` / `and` | Both true |
| `\|\|` / `or` | At least one true |
| `xor` | One true, not both |
| `!` | NOT (reverse true/false) |

`&&` is evaluated before `and` (precedence). For exams, `&&` and `||` are enough.

## 5.5 String and increment

- `.` concatenates (joins) strings  
- `.=` appends to a string  
- `++$i` pre-increment (add 1 first, then use)  
- `$i++` post-increment (use first, then add 1)

### Practice program 7 — Operators

**File:** `operators.php`

```php
<?php
echo "5 + 2 = " . (5 + 2) . "<br>";
echo "5 % 2 = " . (5 % 2) . "<br>";
echo "2 ** 3 = " . (2 ** 3) . "<br>";

echo "<br>== vs ===<br>";
var_dump(5 == "5");   // true
echo "<br>";
var_dump(5 === "5");  // false

echo "<br><br>String join: ";
$a = "Hello";
$b = "PHP";
echo $a . " " . $b;

echo "<br>Increment:<br>";
$i = 5;
echo "++i first: " . (++$i) . "<br>"; // 6
echo "i++ next: " . ($i++) . "<br>";  // 6, then i becomes 7
echo "i now: $i";
?>
```

**Output:**

```
5 + 2 = 7
5 % 2 = 1
2 ** 3 = 8

== vs ===
bool(true)
bool(false)

String join: Hello PHP
Increment:
++i first: 6
i++ next: 6
i now: 7
```

---

# 6. Conditional Statements

### In simple words

Conditions let the program **choose a path**: if marks are high, print Distinction; otherwise print Fail. **switch** is used when one variable is compared with many fixed values.

### In detail

## 6.1 if / elseif / else

```
if (condition1)
    statements
elseif (condition2)
    statements
else
    statements
```

- The first true condition runs; the rest are skipped  
- Braces `{ }` are required when there is more than one statement (always use them in lab)

**Ternary (short if):**  
`$status = ($age >= 18) ? "Adult" : "Minor";`

## 6.2 switch-case

Use when you match **one expression** against many cases (day number, menu choice, grade letter).

- `break;` stops the switch. Without `break`, execution **falls through** to the next case  
- `default:` runs if no case matches

**if-else vs switch (exam)**

| Point | if-else | switch |
|---|---|---|
| Best for | Ranges (`marks >= 60`) | Exact values (`$day == 3`) |
| Conditions | Any true/false expression | Equality with cases |
| Fall-through | No | Yes, if `break` is missing |

### Practice program 8 — Grade using if-else

**File:** `grade.php`

```php
<?php
$marks = 72;

if ($marks >= 75) {
  echo "Distinction";
} elseif ($marks >= 60) {
  echo "First Class";
} elseif ($marks >= 40) {
  echo "Pass";
} else {
  echo "Fail";
}
?>
```

**Output:** `First Class`

### Practice program 9 — Day name using switch

**File:** `switch_day.php`

```php
<?php
$day = 3;

switch ($day) {
  case 1:
    echo "Monday";
    break;
  case 2:
    echo "Tuesday";
    break;
  case 3:
    echo "Wednesday";
    break;
  case 4:
    echo "Thursday";
    break;
  case 5:
    echo "Friday";
    break;
  case 6:
    echo "Saturday";
    break;
  case 7:
    echo "Sunday";
    break;
  default:
    echo "Invalid day (use 1 to 7)";
}
?>
```

**Output:** `Wednesday`

### Practice program 10 — Simple calculator (switch)

**File:** `calculator.php`

```php
<?php
$a = 20;
$b = 4;
$op = "/";

switch ($op) {
  case "+":
    echo "$a + $b = " . ($a + $b);
    break;
  case "-":
    echo "$a - $b = " . ($a - $b);
    break;
  case "*":
    echo "$a * $b = " . ($a * $b);
    break;
  case "/":
    if ($b == 0) {
      echo "Cannot divide by zero";
    } else {
      echo "$a / $b = " . ($a / $b);
    }
    break;
  default:
    echo "Unknown operator";
}
?>
```

**Output:** `20 / 4 = 5`

---

# 7. Arrays

### In simple words

An **array** stores **many values** in one variable. You can number them (0, 1, 2…) or name them (`"name" => "Neha"`).

### In detail

PHP has three common array styles:

## 7.1 Indexed array

Keys are numbers starting at **0**.

```php
$fruits = array("Apple", "Mango", "Banana");
$fruits = ["Apple", "Mango", "Banana"];  // short syntax
```

- `$fruits[0]` is Apple  
- `count($fruits)` gives the length  

## 7.2 Associative array

Keys are **names** (strings).

```php
$student = [
  "name" => "Neha",
  "course" => "BCA",
  "marks" => 88
];
echo $student["name"]; // Neha
```

This is like a small table: field → value. Very useful for student records, forms, and database rows.

## 7.3 Multidimensional array

An array **inside** an array (rows and columns).

```php
$marks = [
  ["Asha", 78],
  ["Ravi", 66],
  ["Neha", 88]
];
echo $marks[2][0]; // Neha
```

### Practice program 11 — Three types of arrays

**File:** `arrays.php`

```php
<?php
echo "<h3>Indexed</h3>";
$fruits = ["Apple", "Mango", "Banana"];
$fruits[3] = "Orange";
echo "First fruit: " . $fruits[0] . "<br>";
echo "Total: " . count($fruits) . "<br>";

echo "<h3>Associative</h3>";
$student = ["name" => "Neha", "course" => "BCA", "marks" => 88];
echo $student["name"] . " studies " . $student["course"]
     . " and scored " . $student["marks"] . "<br>";

echo "<h3>Multidimensional</h3>";
$class = [
  ["Asha", 78],
  ["Ravi", 66],
  ["Neha", 88]
];
echo $class[2][0] . " has marks " . $class[2][1];
?>
```

**Output:**

```
Indexed
First fruit: Apple
Total: 4

Associative
Neha studies BCA and scored 88

Multidimensional
Neha has marks 88
```

---

# 8. Sorting Arrays

### In simple words

**Sorting** means arranging values in order: small to big, or A to Z. PHP has built-in sort functions. Some keep the **keys**; some reset keys to 0, 1, 2…

### In detail

| Function | What it sorts | Keys |
|---|---|---|
| `sort()` | Values ascending (indexed style) | Keys re-numbered |
| `rsort()` | Values descending | Keys re-numbered |
| `asort()` | Values ascending | **Keys kept** (associative) |
| `arsort()` | Values descending | Keys kept |
| `ksort()` | **Keys** ascending | — |
| `krsort()` | **Keys** descending | — |

**Memory trick**

- `a` in `asort` → sort by **value**, keep association  
- `k` in `ksort` → sort by **key**

All of these sort **in place** (they change the original array). They return true/false, not a new array.

### Practice program 12 — Sorting

**File:** `sort_arrays.php`

```php
<?php
echo "<h3>sort / rsort on numbers</h3>";
$nums = [30, 10, 20];
sort($nums);
echo "Ascending: " . implode(", ", $nums) . "<br>";
rsort($nums);
echo "Descending: " . implode(", ", $nums) . "<br>";

echo "<h3>asort / ksort on student ages</h3>";
$age = ["Asha" => 20, "Ravi" => 22, "Neha" => 19];

asort($age);
echo "By age (value):<br>";
foreach ($age as $n => $a) {
  echo "$n = $a<br>";
}

ksort($age);
echo "<br>By name (key):<br>";
foreach ($age as $n => $a) {
  echo "$n = $a<br>";
}
?>
```

**Output:**

```
sort / rsort on numbers
Ascending: 10, 20, 30
Descending: 30, 20, 10

asort / ksort on student ages
By age (value):
Neha = 19
Asha = 20
Ravi = 22

By name (key):
Asha = 20
Neha = 19
Ravi = 22
```

---

# 9. PHP Loops

### In simple words

A **loop** repeats a block of code. Use **for** when you know how many times. Use **while** when you wait for a condition. Use **foreach** for arrays.

### In detail

## 9.1 while

Checks the condition **first**. If false at the start, the body **never** runs.

```
initialize
while (condition) {
  body
  update
}
```

## 9.2 do-while

Runs the body **at least once**, then checks the condition.

Exam line: **do-while executes at least once; while may execute zero times.**

## 9.3 for

Three parts in one line: start ; condition ; update.

```
for ($i = 1; $i <= 5; $i++) { ... }
```

## 9.4 foreach

Best loop for arrays.

```php
foreach ($arr as $value) { }
foreach ($arr as $key => $value) { }
```

## 9.5 break and continue

- `continue` — skip this round, go to the next  
- `break` — leave the loop completely  

### Practice program 13 — All four loops

**File:** `loops.php`

```php
<?php
echo "while: ";
$i = 1;
while ($i <= 5) {
  echo $i . " ";
  $i++;
}

echo "<br>do-while: ";
$i = 1;
do {
  echo $i . " ";
  $i++;
} while ($i <= 5);

echo "<br>for: ";
for ($i = 1; $i <= 5; $i++) {
  echo $i . " ";
}

echo "<br>foreach: ";
$colors = ["Red", "Green", "Blue"];
foreach ($colors as $c) {
  echo $c . " ";
}
?>
```

**Output:**

```
while: 1 2 3 4 5
do-while: 1 2 3 4 5
for: 1 2 3 4 5
foreach: Red Green Blue
```

### Practice program 14 — Multiplication table

**File:** `table.php`

```php
<?php
$n = 7;
echo "<h3>Table of $n</h3>";
for ($i = 1; $i <= 10; $i++) {
  echo "$n x $i = " . ($n * $i) . "<br>";
}
?>
```

**Output:**

```
Table of 7
7 x 1 = 7
7 x 2 = 14
...
7 x 10 = 70
```

### Practice program 15 — foreach on associative array + break/continue

**File:** `foreach_marks.php`

```php
<?php
$marks = ["Asha" => 78, "Ravi" => 35, "Neha" => 88, "Amit" => 55];

foreach ($marks as $name => $m) {
  if ($name == "Ravi") {
    continue; // skip Ravi
  }
  echo "$name : $m<br>";
  if ($m >= 85) {
    echo "(High scorer found — stop listing)<br>";
    break;
  }
}
?>
```

**Output:**

```
Asha : 78
Neha : 88
(High scorer found — stop listing)
```

---

# 10. Unit Summary Cheat Sheet

| Topic | Remember this |
|---|---|
| PHP | Open-source **server-side** scripting; `.php` |
| Tags | `<?php ... ?>` ; statements end with `;` |
| Variable | `$name` ; case-sensitive ; loosely typed |
| Constant | `define("X", 1)` or `const X = 1` ; no `$` |
| echo / print | Both output; print returns 1 |
| `==` vs `===` | Value vs value+type |
| if / switch | Ranges vs exact cases; use `break` in switch |
| Arrays | Indexed, Associative, Multi |
| Sort | `sort`, `rsort`, `asort`, `ksort` |
| Loops | while, do-while (at least once), for, foreach |

---

# 11. Exam Practice

## Short answers (2 marks)

1. What is PHP? Is it client-side or server-side?  
2. Difference between `echo` and `print`.  
3. Difference between `==` and `===`.  
4. Difference between variable and constant.  
5. List PHP data types.  
6. Difference between `while` and `do-while`.  
7. What is an associative array? Give one example.  
8. Difference between `sort()` and `asort()`.  

## Programs (write full code)

1. Largest of three numbers using if-else.  
2. Print multiplication table of a number using for.  
3. Store 5 student names in an array; display using foreach.  
4. Associative array of marks; sort ascending by value (`asort`) and display.  
5. switch: print day name for number 1–7.  
6. Simple calculator using switch (`+ − * /`).  

## Predict output

```php
<?php
$a = "5";
$b = 5;
var_dump($a == $b);
var_dump($a === $b);
?>
```

**Answer:** `bool(true)` then `bool(false)` — same value, different types.

---

**Next:** [Unit 2 — PHP Functions](./Unit2-PHP-Functions.md)
