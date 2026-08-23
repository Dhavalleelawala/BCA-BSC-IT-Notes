# Unit 1: PHP Fundamentals

**Course:** Fundamentals of Web Framework and Services (006301503) — Semester 5  
**Hours:** 6 | **Weightage:** 20%  
**Level:** Beginner  

---

## Table of Contents

1. [Introduction to PHP](#1-introduction-to-php)
2. [PHP Syntax, Variables & Constants](#2-php-syntax-variables--constants)
3. [echo and print](#3-echo-and-print)
4. [Data Types](#4-data-types)
5. [Operators](#5-operators)
6. [Conditional Statements](#6-conditional-statements)
7. [Arrays & Sorting](#7-arrays--sorting)
8. [Loops](#8-loops)
9. [Summary Cheat Sheet](#9-summary-cheat-sheet)
10. [Exam Practice Questions](#10-exam-practice-questions)

---

## Learning Outcomes

- Explain what PHP is and where it runs  
- Declare variables and constants; use echo/print  
- Use PHP data types and operators correctly  
- Write if-else and switch programs  
- Create, access, and sort arrays  
- Use for, while, do-while, and foreach loops  

---

# 1. Introduction to PHP

**PHP** = **Hypertext Preprocessor** (originally Personal Home Page).

- Open-source server-side scripting language  
- Used to build dynamic websites  
- Code runs on the **server**; browser receives HTML output  
- Files usually end with `.php`  
- Can embed PHP inside HTML  

### Why PHP?

| Feature | Benefit |
|---|---|
| Free & open source | No license cost |
| Easy syntax | Fast to learn after HTML |
| Database support | Works with MySQL, MongoDB, etc. |
| Cross platform | Windows, Linux, macOS |
| Large community | Tutorials, forums, libraries |

### Basic PHP page

```php
<!DOCTYPE html>
<html>
<head>
  <title>First PHP Page</title>
</head>
<body>
  <h1>Welcome</h1>
  <?php
    echo "Hello from PHP!";
  ?>
</body>
</html>
```

### How PHP works (simple flow)

1. Browser requests `page.php`  
2. Web server (Apache/Nginx) sends file to PHP engine  
3. PHP executes code and produces HTML  
4. HTML is sent back to browser  

> Setup tip: Use **XAMPP / WAMP / Laragon**. Put files in `htdocs` and open via `http://localhost/...`

---

# 2. PHP Syntax, Variables & Constants

## 2.1 PHP tags

```php
<?php
  // PHP code here
?>
```

- Statements end with semicolon `;`  
- Comments: `//` single line, `/* ... */` multi-line, `#` also single line  

## 2.2 Variables

- Start with `$`  
- Name starts with letter or underscore  
- Case-sensitive (`$Name` ≠ `$name`)  
- No need to declare type explicitly  

```php
<?php
$name = "Asha";
$age = 20;
$marks = 78.5;
$isPass = true;

echo $name;   // Asha
echo $age;    // 20
?>
```

## 2.3 Variable scope (intro)

| Scope | Meaning |
|---|---|
| Local | Inside a function |
| Global | Outside functions; use `global` or `$GLOBALS` inside function |
| Static | Keeps value between function calls |

```php
<?php
$x = 10; // global

function show() {
  global $x;
  echo $x;
}
show();
?>
```

## 2.4 Constants

Constants do **not** change once defined.

```php
<?php
define("COLLEGE", "ABC Institute");
const YEAR = 2026;

echo COLLEGE;
echo YEAR;
?>
```

| Point | Variable | Constant |
|---|---|---|
| Starts with `$` | Yes | No |
| Can change | Yes | No |
| Case | Usually lower/camel | Often UPPERCASE |

---

# 3. echo and print

Both output text. Small differences:

| Feature | echo | print |
|---|---|---|
| Returns value | No | Returns 1 |
| Multiple args | Yes (`echo a, b`) | No |
| Speed | Slightly faster | Slightly slower |

```php
<?php
echo "Hello World";
echo "Hello", " ", "PHP";
print "Welcome";

$name = "Ravi";
echo "Name is $name";     // string interpolation with double quotes
echo 'Name is $name';     // prints literally $name
?>
```

---

# 4. Data Types

| Type | Example | Description |
|---|---|---|
| String | `"Hello"` | Text |
| Integer | `25` | Whole number |
| Float / Double | `12.5` | Decimal |
| Boolean | `true` / `false` | Logical |
| Array | `array(1,2,3)` | Collection |
| Object | class instance | OOP |
| NULL | `null` | No value |
| Resource | DB connection | External resource handle |

```php
<?php
$a = "PHP";
$b = 10;
$c = 10.5;
$d = true;
$e = null;

var_dump($a); // string(3) "PHP"
var_dump($b); // int(10)
echo gettype($c); // double
?>
```

### Type casting

```php
<?php
$x = "15";
$y = (int)$x;      // 15
$z = (float)"3.2"; // 3.2
$s = (string)100;  // "100"
?>
```

---

# 5. Operators

## 5.1 Arithmetic

| Operator | Meaning | Example |
|---|---|---|
| `+` | Add | `5+2 → 7` |
| `-` | Subtract | `5-2 → 3` |
| `*` | Multiply | `5*2 → 10` |
| `/` | Divide | `5/2 → 2.5` |
| `%` | Modulus | `5%2 → 1` |
| `**` | Exponent | `2**3 → 8` |

## 5.2 Assignment

`$a = 10;` · `$a += 5;` · `$a -= 2;` · `$a *= 3;` · `$a /= 2;` · `$a %= 3;`

## 5.3 Comparison

| Operator | Meaning |
|---|---|
| `==` | Equal value |
| `===` | Equal value **and** type |
| `!=` / `<>` | Not equal |
| `!==` | Not identical |
| `>` `<` `>=` `<=` | Relational |
| `<=>` | Spaceship (−1, 0, 1) |

```php
<?php
var_dump(5 == "5");   // true
var_dump(5 === "5");  // false
?>
```

## 5.4 Logical

| Operator | Meaning |
|---|---|
| `and` / `&&` | Both true |
| `or` / `\|\|` | At least one true |
| `xor` | One true, not both |
| `!` | NOT |

## 5.5 String & Increment

```php
<?php
$a = "Hello";
$b = "PHP";
echo $a . " " . $b; // concatenation
$a .= "!";          // Hello!

$i = 5;
echo ++$i; // 6 pre-increment
echo $i++; // 6 then becomes 7
?>
```

---

# 6. Conditional Statements

## 6.1 if / else / elseif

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

## 6.2 Ternary operator

```php
<?php
$age = 18;
$status = ($age >= 18) ? "Adult" : "Minor";
echo $status;
?>
```

## 6.3 switch-case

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
  default:
    echo "Invalid day";
}
?>
```

> Always use `break;` unless you want fall-through.

---

# 7. Arrays & Sorting

## 7.1 Indexed array

```php
<?php
$fruits = array("Apple", "Mango", "Banana");
// or
$fruits = ["Apple", "Mango", "Banana"];

echo $fruits[0]; // Apple
$fruits[3] = "Orange";
echo count($fruits); // 4
?>
```

## 7.2 Associative array

```php
<?php
$student = [
  "name" => "Neha",
  "course" => "BCA",
  "marks" => 88
];

echo $student["name"]; // Neha
?>
```

## 7.3 Multidimensional array

```php
<?php
$marks = [
  ["Asha", 78],
  ["Ravi", 66],
  ["Neha", 88]
];

echo $marks[2][0]; // Neha
?>
```

## 7.4 Sorting arrays

| Function | Purpose |
|---|---|
| `sort()` | Ascending (indexed) |
| `rsort()` | Descending (indexed) |
| `asort()` | Ascending by **value** (keeps keys) |
| `arsort()` | Descending by value |
| `ksort()` | Ascending by **key** |
| `krsort()` | Descending by key |

```php
<?php
$nums = [30, 10, 20];
sort($nums);   // 10, 20, 30
rsort($nums);  // 30, 20, 10

$age = ["Asha" => 20, "Ravi" => 22, "Neha" => 19];
asort($age);   // Neha, Asha, Ravi
ksort($age);   // Asha, Neha, Ravi
?>
```

---

# 8. Loops

## 8.1 while

```php
<?php
$i = 1;
while ($i <= 5) {
  echo $i . " ";
  $i++;
}
?>
```

## 8.2 do-while

```php
<?php
$i = 1;
do {
  echo $i . " ";
  $i++;
} while ($i <= 5);
?>
```

> `do-while` runs **at least once**.

## 8.3 for

```php
<?php
for ($i = 1; $i <= 5; $i++) {
  echo $i . " ";
}
?>
```

## 8.4 foreach (best for arrays)

```php
<?php
$colors = ["Red", "Green", "Blue"];
foreach ($colors as $c) {
  echo $c . "<br>";
}

$student = ["name" => "Amit", "city" => "Surat"];
foreach ($student as $key => $value) {
  echo "$key : $value<br>";
}
?>
```

## 8.5 break and continue

```php
<?php
for ($i = 1; $i <= 10; $i++) {
  if ($i == 3) continue; // skip 3
  if ($i == 8) break;    // stop at 8
  echo $i . " ";
}
?>
```

---

# 9. Summary Cheat Sheet

| Topic | Key Point |
|---|---|
| PHP tags | `<?php ... ?>` |
| Variable | `$name` |
| Constant | `define("X", 1)` or `const X = 1` |
| Output | `echo` / `print` |
| Equal vs identical | `==` vs `===` |
| Conditions | `if`, `elseif`, `else`, `switch` |
| Arrays | Indexed, Associative, Multi |
| Sort | `sort`, `rsort`, `asort`, `ksort` |
| Loops | `while`, `do-while`, `for`, `foreach` |

---

# 10. Exam Practice Questions

## Short answers
1. What is PHP? Is it client-side or server-side?  
2. Difference between `echo` and `print`.  
3. Difference between `==` and `===`.  
4. Difference between variable and constant.  
5. List PHP data types.  
6. Difference between `while` and `do-while`.  
7. What is an associative array?  

## Programs
1. Find largest of three numbers using if-else.  
2. Print multiplication table of a number using for loop.  
3. Store 5 student names in an array and display using foreach.  
4. Sort an associative array of marks ascending by value.  
5. Use switch to print day name from number 1–7.  

## Predict output
```php
<?php
$a = "5";
$b = 5;
var_dump($a == $b);
var_dump($a === $b);
?>
```

---

**Next:** [Unit 2 — PHP Functions](./Unit2-PHP-Functions.md)
