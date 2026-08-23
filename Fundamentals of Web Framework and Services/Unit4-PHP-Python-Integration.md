# Unit 4: PHP–Python Integration

**Course:** Fundamentals of Web Framework and Services (006302503) — Semester 5  
**Hours:** 6 | **Weightage:** 20% | **CO:** CO3  
**Related reading:** Michael Driscoll — *Python 101* (OS and subprocess ideas)

---

## How to read this unit

Each syllabus method has **simple words**, **full explanation**, and a **practice program**.  
Save PHP files in `htdocs/unit4/`. Keep `.py` files in the **same folder**. Python must be on the system PATH (`python` or `python3`).

---

## Table of Contents

1. [Why Integrate PHP and Python?](#1-why-integrate-php-and-python)
2. [Executing a Python Script from PHP](#2-executing-a-python-script-from-php)
3. [Executing a PHP Script from Python (subprocess)](#3-executing-a-php-script-from-python-subprocess)
4. [Python OS Module](#4-python-os-module)
5. [Security Notes](#5-security-notes)
6. [Unit Summary Cheat Sheet](#6-unit-summary-cheat-sheet)
7. [Exam Practice](#7-exam-practice)

---

## Learning Outcomes

- Call Python from PHP using echo, `escapeshellcmd()`, and `shell_exec()`  
- Call PHP from Python using `check_call()`, `check_output()`, `decode()`, `Popen()`, `communicate()`, `split()`  
- Use OS module methods listed in the syllabus  
- Explain why raw user input must never be sent to the shell  

---

# 1. Why Integrate PHP and Python?

### In simple words

**PHP** is strong at websites (forms, sessions, MySQL). **Python** is strong at data work, maths, and automation. Sometimes one page needs **both**: PHP collects a number, Python calculates, PHP shows the answer.

### In detail

They do not share memory. They talk by:

1. **Running each other as a program** (this unit)  
2. Sharing a **file** or a **database**

```
Browser → PHP page → shell_exec("python script.py") → Python prints result
                   → PHP echoes that text to HTML
```

The reverse:

```
Python program → subprocess → php add.php 10 20 → reads printed output
```

| Language | Typical job |
|---|---|
| PHP | Web forms, cookies, MySQL pages |
| Python | Factorial, reports, CSV, later AI/ML |

---

# 2. Executing a Python Script from PHP

Put these two files in the same folder.

**hello.py**

```python
print("Hello from Python")
```

**greet.py**

```python
import sys
name = sys.argv[1] if len(sys.argv) > 1 else "Guest"
print("Welcome, " + name)
```

**factorial.py**

```python
import sys
n = int(sys.argv[1])
f = 1
for i in range(1, n + 1):
    f *= i
print(f)
```

> On some PCs use `python3` instead of `python`. In PHP you can write:  
> `$py = strtoupper(substr(PHP_OS, 0, 3)) === "WIN" ? "python" : "python3";`

## 2.1 Calling Python using echo

### In simple words

**Echo** prints the command and/or the result on the web page so you can see what ran.

### In detail

The syllabus line “Calling Python script using echo” means: from PHP, **display** the command and the Python output using `echo`. The actual run is still `shell_exec` / `exec`.

### Practice program 1 — echo + Python

**File:** `echo_python.php`

```php
<?php
$cmd = "python hello.py";
echo "Running command: $cmd<br>";
$output = shell_exec($cmd);
echo "Python says: " . htmlspecialchars($output);
?>
```

**Output:**

```
Running command: python hello.py
Python says: Hello from Python
```

## 2.2 `escapeshellcmd()`

### In simple words

`escapeshellcmd()` **escapes dangerous characters** in a **whole command** so `&`, `|`, `;` cannot start a second command.

### In detail

| Function | Applied to |
|---|---|
| `escapeshellcmd()` | The **full** command string |
| `escapeshellarg()` | **One** argument (recommended for user data) |

If the user types `Asha & del *`, an unescaped command could be harmful. Escaping turns special characters into harmless text.

### Practice program 2 — escapeshellcmd

**File:** `escape_cmd.php`

```php
<?php
$cmd = "python greet.py Asha";
$safe = escapeshellcmd($cmd);
echo "Safe command: $safe<br>";
echo shell_exec($safe);
?>
```

### Practice program 3 — escapeshellarg (better for form data)

**File:** `escape_arg.php`

```php
<?php
$name = $_GET["name"] ?? "Guest";
$cmd = "python greet.py " . escapeshellarg($name);
echo "Command: $cmd<br>";
echo htmlspecialchars(shell_exec($cmd));
?>
```

Open: `escape_arg.php?name=Neha`  
**Output:** `Welcome, Neha`

## 2.3 `shell_exec()` method

### In simple words

`shell_exec($cmd)` runs a command on the server and **returns all output as one string**. PHP then prints that string.

### In detail

| PHP function | What you get |
|---|---|
| `shell_exec($cmd)` | Full output as string (or `null` on error) |
| `exec($cmd, $lines, $status)` | Array of lines + exit code |
| `system($cmd)` | Prints output immediately |
| `passthru($cmd)` | Raw output (good for binary) |

Apache must be allowed to run `python`. If output is empty, check: Python PATH, file path, and that `shell_exec` is not disabled in `php.ini`.

### Practice program 4 — shell_exec factorial

**File:** `factorial.php`

```php
<?php
$n = (int)($_GET["n"] ?? 5);
$cmd = "python factorial.py " . escapeshellarg($n);
$out = shell_exec($cmd);
echo "Factorial of $n = " . htmlspecialchars(trim($out));
?>
```

Open: `factorial.php?n=6`  
**Output:** `Factorial of 6 = 720`

### Practice program 5 — exec() with status

**File:** `exec_demo.php`

```php
<?php
exec("python hello.py", $lines, $status);
echo "<pre>";
print_r($lines);
echo "</pre>";
echo "Exit code: $status"; // 0 usually means success
?>
```

---

# 3. Executing a PHP Script from Python (subprocess)

### In simple words

Python’s **`subprocess`** module starts another program. Here that program is the **PHP CLI**: `php file.php`.

Install PHP CLI (XAMPP has `C:\xampp\php\php.exe`). Add it to PATH or write the full path.

**info.php**

```php
<?php
echo "PHP version: " . PHP_VERSION;
?>
```

**add.php**

```php
<?php
$a = $argv[1] ?? 0;
$b = $argv[2] ?? 0;
echo $a + $b;
?>
```

## 3.1 `check_call()`

### In simple words

Runs the command. If PHP fails (exit code not 0), Python **raises an error**. On success it returns `0`.

### In detail

Syllabus spelling is **check-call()**; the real name is **`subprocess.check_call()`**.

It does **not** give you the printed text — only success/failure. Use it when you only care that the script ran.

### Practice program 6 — check_call

**File:** `py_check_call.py`

```python
import subprocess

code = subprocess.check_call(["php", "info.php"])
print("check_call returned:", code)
```

Run: `python py_check_call.py`  
**Output:** PHP version prints, then `check_call returned: 0`

## 3.2 `check_output()`

### In simple words

Runs the command and **returns the output** (as bytes). This is what you use when Python must **read** what PHP printed.

### Practice program 7 — check_output

**File:** `py_check_output.py`

```python
import subprocess

out = subprocess.check_output(["php", "info.php"])
print(out)            # b'PHP version: ...'
print(out.decode())   # normal string
```

## 3.3 `decode()`  *(syllabus sometimes prints “declode()”)*

### In simple words

PHP/Python pipes give **bytes**. **`decode()`** turns bytes into a normal **string** (usually UTF-8).

### In detail

The syllabus typing **declode()** is a misprint. The method is **`decode()`**.  
There is also PHP `explode()` / Python `split()` for breaking strings — do not confuse them.

```python
text = out.decode("utf-8")
```

### Practice program 8 — decode

```python
import subprocess
raw = subprocess.check_output(["php", "add.php", "10", "25"])
print(raw.decode("utf-8").strip())  # 35
```

## 3.4 `Popen()` and `communicate()`

### In simple words

**`Popen`** starts the process and lets you control **pipes**. **`communicate()`** waits until it finishes and gives you `(stdout, stderr)`.

### In detail

Use `Popen` when you need:

- Separate error output  
- To send data into PHP’s stdin  
- More control than `check_output`

```python
proc = subprocess.Popen(
    ["php", "add.php", "10", "25"],
    stdout=subprocess.PIPE,
    stderr=subprocess.PIPE,
    text=True   # strings instead of bytes
)
stdout, stderr = proc.communicate()
```

### Practice program 9 — Popen + communicate

**File:** `py_popen.py`

```python
import subprocess

proc = subprocess.Popen(
    ["php", "add.php", "10", "25"],
    stdout=subprocess.PIPE,
    stderr=subprocess.PIPE,
    text=True
)
stdout, stderr = proc.communicate()
print("Output:", stdout.strip())
print("Errors:", stderr)
print("Code:", proc.returncode)
```

**Output:**

```
Output: 35
Errors:
Code: 0
```

## 3.5 `split()`

### In simple words

`split()` breaks a sentence into a **list of words**. Useful to turn `"php add.php 7 8"` into `["php", "add.php", "7", "8"]` for subprocess.

### Practice program 10 — split

**File:** `py_split.py`

```python
import subprocess

cmd = "php add.php 7 8"
parts = cmd.split()
print("Parts:", parts)
out = subprocess.check_output(parts).decode()
print("Sum:", out.strip())
```

**Output:**

```
Parts: ['php', 'add.php', '7', '8']
Sum: 15
```

> Prefer a **list** `["php", "add.php", "7", "8"]` over `shell=True` with one string (safer).

### Practice program 11 — helper function

```python
import subprocess

def run_php(script, *args):
    cmd = ["php", script, *[str(a) for a in args]]
    return subprocess.check_output(cmd).decode().strip()

print(run_php("add.php", 12, 8))  # 20
```

---

# 4. Python OS Module

### In simple words

The **`os`** module talks to the operating system: create folders, check if a file exists, list files, change directory, read/write using file **descriptors**.

### In detail

```python
import os
```

Syllabus methods (learn the table by heart):

| Method | Purpose |
|---|---|
| `os.write(fd, bytes)` | Write bytes to an open file descriptor |
| `os.read(fd, n)` | Read up to n bytes |
| `os.close(fd)` | Close the descriptor |
| `os.mkdir(path)` | Create **one** folder (parent must exist) |
| `os.makedirs(path)` | Create **nested** folders |
| `os.path.exists(p)` | Path exists? |
| `os.path.isfile(p)` | Is it a file? |
| `os.path.isdir(p)` | Is it a folder? |
| `os.path.join(a, b)` | Join parts with correct `\` or `/` |
| `os.listdir(path)` | Names inside a folder |
| `os.walk(path)` | Visit folder tree (root, dirs, files) |
| `os.chdir(path)` | Change working directory |

**mkdir vs makedirs:** `mkdir("a/b")` fails if `a` does not exist. `makedirs("a/b", exist_ok=True)` creates both.

Low-level `os.open` / `write` / `read` use **bytes** (`b"..."`), not normal strings. For class demos, `open()` is easier; exams may still ask `os.write`.

### Practice program 12 — write, read, close

**File:** `os_file.py`

```python
import os

fd = os.open("demo.txt", os.O_RDWR | os.O_CREAT)
os.write(fd, b"Hello from OS module")
os.lseek(fd, 0, os.SEEK_SET)
data = os.read(fd, 100)
print(data.decode())
os.close(fd)
```

**Output:** `Hello from OS module`

### Practice program 13 — mkdir, makedirs, path, listdir

**File:** `os_dirs.py`

```python
import os

os.makedirs("data/2026/aug", exist_ok=True)
os.mkdir("reports") if not os.path.exists("reports") else None

print("reports exists?", os.path.exists("reports"))
print("demo.txt is file?", os.path.isfile("demo.txt"))
print("reports is dir?", os.path.isdir("reports"))
print("join:", os.path.join("data", "file.csv"))
print("listdir . :", os.listdir("."))

os.chdir("reports")
print("cwd:", os.getcwd())
```

### Practice program 14 — walk()

**File:** `os_walk.py`

```python
import os

for root, dirs, files in os.walk("data"):
    print("Folder:", root)
    print("  Subdirs:", dirs)
    print("  Files:", files)
```

If you created `data/2026/aug`, walk prints that tree.

### Practice program 15 — Full mini lab (PHP + Python + os)

**report.py**

```python
import os, sys

folder = "reports"
os.makedirs(folder, exist_ok=True)
name = sys.argv[1] if len(sys.argv) > 1 else "student"
path = os.path.join(folder, name + ".txt")
with open(path, "w") as f:
    f.write("Report for " + name)
print(path)
```

**make_report.php**

```php
<?php
$name = $_GET["name"] ?? "Asha";
$cmd = "python report.py " . escapeshellarg($name);
echo "Created: " . htmlspecialchars(trim(shell_exec($cmd)));
?>
```

---

# 5. Security Notes

### In simple words

If you put form data straight into `shell_exec`, a visitor can run **any command** on your server. Always **validate** and **escape**.

### In detail

**Do**

- Use a **fixed** script name (`factorial.py`), not a name from the user  
- Cast numbers: `(int)$_GET["n"]`  
- Use `escapeshellarg()` on strings  
- Check `check_call` / exit codes  

**Don’t**

```php
shell_exec($_GET["cmd"]); // NEVER
```

### Practice program 16 — safe vs unsafe (study only)

```php
<?php
// BAD: shell_exec($_GET["cmd"]);

$n = (int)($_GET["n"] ?? 0); // only an integer can pass
echo shell_exec("python factorial.py " . escapeshellarg($n));
?>
```

---

# 6. Unit Summary Cheat Sheet

| Direction | Tool |
|---|---|
| PHP → Python | `echo` the command, `escapeshellcmd()`, `shell_exec()` |
| Python → PHP | `subprocess.check_call`, `check_output`, `Popen`, `communicate` |
| Bytes → text | `.decode()` (not “declode”) |
| Split command | `"php add.php 1 2".split()` |
| Files/folders | `os.mkdir`, `makedirs`, `path.exists`, `isfile`, `isdir`, `join`, `listdir`, `walk`, `chdir`, `write`, `read`, `close` |

---

# 7. Exam Practice

## Short answers

1. Why integrate PHP with Python?  
2. What does `shell_exec()` return?  
3. `escapeshellcmd()` vs `escapeshellarg()`.  
4. `check_call()` vs `check_output()`.  
5. What does `Popen().communicate()` return?  
6. `os.mkdir()` vs `os.makedirs()`.  
7. Risk of running shell commands from a web page?  
8. Syllabus writes `declode()` — what is the correct method?  

## Programs

1. PHP page that runs `hello.py` and shows output.  
2. PHP form sends a number; Python returns factorial.  
3. Python: `check_output(["php", "info.php"])` and print decoded text.  
4. `Popen` to run `php add.php 5 9` and print the sum.  
5. Create folders with `makedirs`, write a file with `os.write`, list with `walk()`.  

---

**Prev:** [Unit 3](./Unit3-PHP-Database.md) · **Next:** [Unit 5 — Flask](./Unit5-Flask-Framework.md)
