# Unit 4: PHP–Python Integration

**Course:** Fundamentals of Web Framework and Services (006301503) — Semester 5  
**Hours:** 6 | **Weightage:** 20%  
**Level:** Intermediate  

---

## Table of Contents

1. [Why Integrate PHP and Python?](#1-why-integrate-php-and-python)
2. [Executing Python from PHP](#2-executing-python-from-php)
3. [Executing PHP from Python (subprocess)](#3-executing-php-from-python-subprocess)
4. [Python OS Module](#4-python-os-module)
5. [Security Notes](#5-security-notes)
6. [Summary Cheat Sheet](#6-summary-cheat-sheet)
7. [Exam Practice Questions](#7-exam-practice-questions)

---

## Learning Outcomes

- Call Python scripts from PHP using echo patterns, `escapeshellcmd()`, and `shell_exec()`  
- Run PHP scripts from Python using `subprocess` methods  
- Use Python `os` module for files, folders, and path operations  
- Explain risks of shell execution and basic safe practices  

---

# 1. Why Integrate PHP and Python?

| Language | Strength |
|---|---|
| PHP | Web forms, sessions, quick server pages |
| Python | Data processing, AI/ML, scripting, automation |

Integration ideas:
- PHP website collects form data → Python analyzes / generates report  
- Python batch job → PHP displays results on web  
- Share files between both languages  

> Both languages communicate mainly by **running each other as external processes** or by sharing files/DB.

---

# 2. Executing Python from PHP

Assume Python is installed and available as `python` (Windows) or `python3` (Linux).

### Sample Python script — `hello.py`
```python
print("Hello from Python")
```

### Sample with argument — `greet.py`
```python
import sys
name = sys.argv[1] if len(sys.argv) > 1 else "Guest"
print(f"Welcome, {name}")
```

## 2.1 Calling Python using echo (display command / simple demo)

```php
<?php
$cmd = "python hello.py";
echo "Running: $cmd<br>";
echo shell_exec($cmd);
?>
```

Syllabus mentions “Calling Python script using echo” — typically means printing/executing the command line from PHP and showing output.

## 2.2 `escapeshellcmd()`

Escapes dangerous characters in a **full command string**.

```php
<?php
$cmd = "python greet.py " . "Asha";
$safe = escapeshellcmd($cmd);
$output = shell_exec($safe);
echo $output;
?>
```

### Related: `escapeshellarg()` (for one argument)

```php
<?php
$name = $_GET["name"] ?? "Guest";
$cmd = "python greet.py " . escapeshellarg($name);
echo shell_exec($cmd);
?>
```

| Function | Use on |
|---|---|
| `escapeshellcmd()` | Whole command |
| `escapeshellarg()` | Single argument |

## 2.3 `shell_exec()` method

```php
<?php
$output = shell_exec("python hello.py");
echo "<pre>$output</pre>";

// with args
$city = "Surat";
$out = shell_exec("python greet.py " . escapeshellarg($city));
echo $out;
?>
```

### Other PHP process functions (extra useful)

| Function | Notes |
|---|---|
| `shell_exec($cmd)` | Returns full output as string |
| `exec($cmd, $lines, $status)` | Fills array of lines + exit status |
| `system($cmd)` | Prints output directly |
| `passthru($cmd)` | Raw output (binary-friendly) |

```php
<?php
exec("python hello.py", $lines, $status);
print_r($lines);
echo "Exit code: $status";
?>
```

### Practical pattern: PHP → Python → result file

**analyze.py**
```python
import sys
n = int(sys.argv[1])
print(n * n)
```

**square.php**
```php
<?php
$n = (int)($_GET["n"] ?? 5);
$out = shell_exec("python analyze.py " . escapeshellarg($n));
echo "Square = " . trim($out);
?>
```

---

# 3. Executing PHP from Python (subprocess)

Python’s **`subprocess`** module runs external programs (including `php`).

### Sample PHP — `info.php`
```php
<?php
echo "PHP version: " . PHP_VERSION;
?>
```

### Sample PHP with STDIN/args — `add.php`
```php
<?php
$a = $argv[1] ?? 0;
$b = $argv[2] ?? 0;
echo $a + $b;
?>
```

## 3.1 `check_call()`

Runs command; raises error if exit code ≠ 0. Returns 0 on success.

```python
import subprocess
subprocess.check_call(["php", "info.php"])
```

## 3.2 `check_output()`

Runs command and **returns output** as bytes.

```python
import subprocess
out = subprocess.check_output(["php", "info.php"])
print(out)            # b'PHP version: ...'
print(out.decode())   # string
```

## 3.3 `decode()`

Converts bytes → string (often UTF-8).

```python
text = out.decode("utf-8")
print(text)
```

## 3.4 `Popen()`, `communicate()`, `split()`

`Popen` gives more control (pipes, async-style handling).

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

### `split()` for building command lists from strings

```python
cmd = "php add.php 7 8"
parts = cmd.split()          # ['php', 'add.php', '7', '8']
out = subprocess.check_output(parts).decode()
print(out)
```

> Prefer list form `["php", "file.php", arg]` over a single shell string when possible.

### Full example: Python orchestrates PHP

```python
import subprocess

def run_php(script, *args):
    cmd = ["php", script, *map(str, args)]
    return subprocess.check_output(cmd).decode().strip()

print(run_php("add.php", 12, 8))  # 20
```

---

# 4. Python OS Module

`os` interacts with the operating system: files, folders, paths, working directory.

```python
import os
```

## 4.1 File write / read / close

```python
f = os.open("demo.txt", os.O_RDWR | os.O_CREAT)
os.write(f, b"Hello from OS module")
os.lseek(f, 0, os.SEEK_SET)
data = os.read(f, 100)
print(data.decode())
os.close(f)
```

> For normal text files, students often use built-in `open()`; syllabus asks OS module methods too.

## 4.2 Directories

```python
import os

os.mkdir("reports")                 # one folder
os.makedirs("data/2026/aug", exist_ok=True)  # nested

print(os.path.exists("reports"))    # True/False
print(os.path.isfile("demo.txt"))
print(os.path.isdir("reports"))

print(os.path.join("data", "file.csv"))

print(os.listdir("."))              # files/folders in cwd

os.chdir("reports")                 # change directory
print(os.getcwd())
```

## 4.3 `walk()` — recursive listing

```python
import os

for root, dirs, files in os.walk("data"):
    print("Folder:", root)
    print(" Subdirs:", dirs)
    print(" Files:", files)
```

### Syllabus method map

| Method | Purpose |
|---|---|
| `os.write()` | Write bytes to fd |
| `os.read()` | Read bytes from fd |
| `os.close()` | Close file descriptor |
| `os.mkdir()` | Create directory |
| `os.makedirs()` | Create nested directories |
| `os.path.exists()` | Path exists? |
| `os.path.isfile()` | Is file? |
| `os.path.isdir()` | Is directory? |
| `os.path.join()` | Join path parts safely |
| `os.listdir()` | List directory |
| `os.walk()` | Walk tree |
| `os.chdir()` | Change working directory |

---

# 5. Security Notes

Shell execution is powerful and dangerous if user input is passed unchecked.

**Do:**
- Validate/whitelist inputs  
- Use `escapeshellarg()` / `escapeshellcmd()`  
- Prefer fixed script names, not user-chosen commands  

**Don’t:**
- Pass raw `$_GET`/`$_POST` into shell commands  
- Allow users to choose arbitrary executables  

```php
<?php
// BAD
// shell_exec($_GET["cmd"]);

// BETTER
$n = (int)$_GET["n"]; // force integer
echo shell_exec("python analyze.py " . escapeshellarg($n));
?>
```

---

# 6. Summary Cheat Sheet

| Direction | Tool |
|---|---|
| PHP → Python | `shell_exec`, `escapeshellcmd`, `escapeshellarg` |
| Python → PHP | `subprocess.check_call`, `check_output`, `Popen`, `communicate` |
| Bytes → text | `.decode()` |
| Split command | `str.split()` |
| Files/folders | `os` module (`mkdir`, `path`, `listdir`, `walk`, …) |

---

# 7. Exam Practice Questions

## Short answers
1. Why integrate PHP with Python?  
2. What does `shell_exec()` return?  
3. Difference between `escapeshellcmd()` and `escapeshellarg()`.  
4. Difference between `check_call()` and `check_output()`.  
5. What does `Popen().communicate()` do?  
6. Difference between `os.mkdir()` and `os.makedirs()`.  
7. What is the risk of executing shell commands from a web page?  

## Programs
1. PHP page that runs `hello.py` and shows output.  
2. PHP form sends a number to Python; Python returns factorial.  
3. Python script that calls `php info.php` using `check_output`.  
4. Use `Popen` to run `php add.php 5 9` and print sum.  
5. Python program: create folder structure, write a file using `os`, list with `walk()`.  

---

**Prev:** [Unit 3](./Unit3-PHP-Database.md) · **Next:** [Unit 5 — Flask](./Unit5-Flask-Framework.md)
