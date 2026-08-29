# Unit 3: Shell Programming

**Course:** Unix and Shell Programming (006301501) — Semester 5  
**Hours:** 10 | **Weightage:** 30% | **CO:** CO1, CO2, CO3, CO4  
**Textbook:** Kochan & Wood — *Unix Shell Programming*, 3rd Edition

---

## How to read this unit

This is the **main coding unit**. Every idea has a **tiny script** you can save as `name.sh`, then:

```bash
chmod u+x name.sh
./name.sh
```

Or: `bash name.sh`

**First line of every script in this course:**

```bash
#!/bin/bash
```

**Need this first — quoting and metacharacters (CO3)**

| Symbol | Meaning |
|---|---|
| `*` | Any string in a filename (`*.c`) |
| `?` | One character (`lab?`) |
| `[abc]` | One of a, b, c |
| `>` `>>` `<` | Redirection |
| `\|` | Pipe |
| `&` | Background |
| `$` | Variable / substitution |
| `#` | Comment |
| `'` `"` `\` | Quoting (turn off special meaning) |

```bash
echo '*'          # prints *
echo "$HOME"      # expands variable
echo '$HOME'      # prints $HOME as text
echo `date`       # old command substitution
echo $(date)      # modern command substitution
```

---

## Table of Contents

1. [Environmental and user-defined variables](#1-environmental-and-user-defined-variables)
2. [Conditional execution](#2-conditional-execution)
3. [Arithmetic expression evaluation](#3-arithmetic-expression-evaluation)
4. [Control structures](#4-control-structures)
5. [Redirection](#5-redirection)
6. [Background processes and priorities](#6-background-processes-and-priorities)
7. [Batch process](#7-batch-process)
8. [Argument processing and shell interpretation](#8-argument-processing-and-shell-interpretation)
9. [Splitting, comparing, sorting, merging and ordering files](#9-splitting-comparing-sorting-merging-and-ordering-files)
10. [Unit Summary Cheat Sheet](#10-unit-summary-cheat-sheet)
11. [Exam Practice](#11-exam-practice)

---

## Learning Outcomes

- Set and use environment and local variables  
- Write `if`, `case`, `for`, `while` scripts  
- Redirect stdin/stdout/stderr; use pipes  
- Run jobs in background; explain `nice`  
- Use `$1`, `$#`, `$*`, `shift`  
- Use `split`, `cmp`/`diff`, `sort`, `uniq`, `join`/`paste`/`cat`  

---

# 1. Environmental and user-defined variables

### In simple words

A **variable** is a **named box** that holds text (or a number as text).  
**Environment variables** are boxes the **whole session** inherits (like `PATH`).  
**User-defined variables** are boxes **you** create in a script (`name=Asha`).

### Hard words

| Term | Meaning |
|---|---|
| **Variable** | Name = value |
| **Environment variable** | Exported; child programs can see it |
| **`export`** | Put a variable into the environment |
| **`PATH`** | List of folders where the shell searches for commands |
| **`HOME`** | Your home directory |
| **`PS1`** | Prompt string |
| **`USER` / `LOGNAME`** | Your login name |
| **Local / shell variable** | Only this shell, unless exported |
| **Command substitution** | Run a command, use its output as text |

### In detail

**Rules for names:** letters, digits, underscore; do **not** start with a digit. **No spaces** around `=`.

```bash
# WRONG: name = Asha
# RIGHT:
name=Asha
echo $name
echo ${name}
```

**Read input from keyboard**

```bash
echo -n "Your course: "
read course
echo "You typed $course"
```

**Environment — see and set**

```bash
echo $HOME
echo $PATH
echo $SHELL
env                 # list environment
export COLLEGE=ABC
echo $COLLEGE
```

Child script **cannot** see `x=1` unless you `export x`.

**Command substitution (CO3)**

```bash
today=$(date +%F)
files=$(ls | wc -l)
echo "Date $today  files $files"
```

**Say it your way:**  
*“User variables are set as name=value and used as $name. Environment variables like PATH and HOME are exported so other programs can read them.”*

---

# 2. Conditional execution

### In simple words

**Conditional** means **if this is true, do that**. In the shell we also chain commands with `&&` (and) and `||` (or).

### Hard words

| Term | Meaning |
|---|---|
| **Exit status** | Number a command returns: **0 = success**, non-zero = fail |
| **`$?`** | Exit status of the **last** command |
| **`test` / `[ ]`** | Check a condition |
| **`[[ ]]`** | Bash extra test (safer in bash) |
| **`&&`** | Run next command only if previous succeeded |
| **`||`** | Run next only if previous **failed** |

### In detail

```bash
ls /tmp
echo $?            # 0 if ls worked

mkdir lab && echo "folder ready"
ls no_such_file || echo "that file is missing"
```

**`if` with `test`**

```bash
#!/bin/bash
if [ -f "$1" ]
then
  echo "$1 is a regular file"
elif [ -d "$1" ]
then
  echo "$1 is a directory"
else
  echo "$1 is missing or another type"
fi
```

**Common tests**

| Test | True when |
|---|---|
| `[ -f f ]` | f exists and is a file |
| `[ -d d ]` | d is a directory |
| `[ -e x ]` | x exists |
| `[ -r f ]` | readable |
| `[ -z "$s" ]` | string empty |
| `[ -n "$s" ]` | string not empty |
| `[ "$a" = "$b" ]` | strings equal |
| `[ "$n" -eq 5 ]` | numbers equal |
| `[ "$n" -gt 10 ]` | greater than |
| `[ "$n" -lt 10 ]` | less than |

**Spaces inside `[ ]` are required.** `[ $a -eq 5]` with missing spaces often fails.

**Say it your way:**  
*“The shell uses exit status 0 for success. if [ condition ] then ... fi checks tests. && and || chain commands.”*

---

# 3. Arithmetic expression evaluation

### In simple words

The shell treats `$x` as **text**. To **calculate**, we use `expr`, `$(( ))`, or `let`.

### Hard words

| Term | Meaning |
|---|---|
| **`expr`** | Old command-line calculator (spaces and `\` before `*`) |
| **`$((expression))`** | Bash arithmetic (preferred) |
| **`let`** | Another bash arithmetic form |
| **`bc`** | Calculator for decimals / floats |

### In detail

```bash
a=10
b=3
echo $((a + b))      # 13
echo $((a - b))
echo $((a * b))
echo $((a / b))      # 3  (integer only)
echo $((a % b))      # remainder 1

# expr (classic UNIX exam style)
echo `expr $a + $b`
echo `expr $a \* $b`    # star must be escaped
```

**Float example**

```bash
echo "scale=2; 10/3" | bc
```

**Script: largest of two numbers**

```bash
#!/bin/bash
read -p "A: " a
read -p "B: " b
if [ "$a" -gt "$b" ]
then echo "A is larger"
else echo "B is larger or equal"
fi
```

**Say it your way:**  
*“Use $((a+b)) in bash or expr a + b. Division is integer unless you use bc.”*

---

# 4. Control structures

### In simple words

**Control structures** decide **order**: choose (`if`/`case`), repeat (`for`/`while`/`until`).

### `case`

```bash
#!/bin/bash
read -p "Choice s/n: " c
case "$c" in
  s|S) echo "Yes" ;;
  n|N) echo "No" ;;
  *)   echo "Type s or n" ;;
esac
```

### `for`

```bash
#!/bin/bash
for name in Asha Ravi Neha
do
  echo "Hello $name"
done

for f in *.txt
do
  echo "file: $f"
done

for i in $(seq 1 5)
do
  echo $i
done
```

### `while`

```bash
#!/bin/bash
i=1
while [ $i -le 5 ]
do
  echo $i
  i=$((i + 1))
done
```

### `until` (repeat **until** true)

```bash
i=1
until [ $i -gt 3 ]
do
  echo $i
  i=$((i + 1))
done
```

### `break` / `continue`

Same idea as C: `break` leaves the loop; `continue` skips to the next round.

**Say it your way:**  
*“if/elif/else/fi chooses. case matches patterns. for lists items. while repeats while a test is true.”*

---

# 5. Redirection

### In simple words

**Redirection** sends a command’s **input or output** to a **file** instead of the screen/keyboard. A **pipe** sends output to **another command**.

### Hard words

| Term | Meaning |
|---|---|
| **stdin** (0) | Standard input — keyboard by default |
| **stdout** (1) | Standard output — screen |
| **stderr** (2) | Standard error — also screen |
| **`>`** | Write stdout to file (overwrite) |
| **`>>`** | Append stdout |
| **`<`** | Read stdin from file |
| **`2>`** | Send errors to file |
| **`2>&1`** | Errors go to the same place as stdout |
| **Pipe `\|`** | Connect stdout of left to stdin of right |
| **Filter** | Program in a pipeline that transforms text |
| **Here document** | `<< END` inline input |

### In detail

```bash
ls > listing.txt           # save file names
date >> listing.txt        # add at end
wc -l < listing.txt        # count lines from file
ls /nope 2> errors.txt     # save error message
ls > all.txt 2>&1          # both streams in one file
ls /tmp | wc -l            # pipe
who | sort | more
cat << EOF
line1
line2
EOF
```

**Diagram**

```
who  ----stdout---->  sort  ----stdout---->  screen
```

**Say it your way:**  
*“> writes output to a file, >> appends, < reads a file as input, 2> catches errors. A pipe joins two commands.”*

---

# 6. Background processes and priorities

### In simple words

A **foreground** job holds your terminal until it finishes. A **background** job runs **behind** (`&`) so you can type again. **Priority** says how “nice” a process is to others — higher niceness means **more polite** (less CPU hungry).

### Hard words

| Term | Meaning |
|---|---|
| **Process** | A running program |
| **PID** | Process ID number |
| **Foreground** | Occupies the terminal |
| **Background** | Runs with `&` |
| **`jobs`** | List jobs of this shell |
| **`fg` / `bg`** | Bring to foreground / continue in background |
| **`Ctrl+Z`** | Suspend (pause) |
| **`Ctrl+C`** | Interrupt (kill) many programs |
| **`ps`** | Process snapshot |
| **`kill`** | Send a signal (often stop) |
| **`nice` / `renice`** | Start / change niceness |
| **Niceness** | −20 (urgent) to +19 (low priority); default 0 |

### In detail

```bash
sleep 30 &                 # background
jobs
ps
ps -f
ps aux | head              # Linux style
```

```bash
nice -n 10 long_job &      # lower priority
renice 15 -p 1234          # change PID 1234 (if allowed)
```

**Priority sentence for exam:**  
“UNIX uses a **nice value**. A **higher** nice number means **lower** scheduling priority.”

```bash
kill 1234                  # SIGTERM — polite stop
kill -9 1234               # SIGKILL — force (last resort)
```

**Say it your way:**  
*“Add & to run in the background. ps shows processes. nice sets a lower CPU priority with a higher nice number. kill stops a process by PID.”*

---

# 7. Batch process

### In simple words

A **batch** job is a **list of work** that runs **without you sitting there** — at night, at a clock time, or in a queue. In UNIX this is **`at`**, **`batch`**, and **`cron`**.

### Hard words

| Term | Meaning |
|---|---|
| **Batch processing** | Jobs run from a list, not interactively |
| **`at`** | Run **once** at a given time |
| **`cron` / `crontab`** | Run **repeatedly** on a schedule |
| **`batch`** | Run when the system load is low (if installed) |
| **`nohup`** | Keep running after you logout |
| **Daemon** | Background service (`crond`) |

### In detail

**One-time (`at`) — if the lab has `atd` running**

```bash
at 23:00
at> /home/ashu/backup.sh
at> <Ctrl+D>
atq                    # queue
```

**Repeated (`crontab -e`)**

```
# minute hour day month weekday  command
0 18 * * 1-5  /home/ashu/lab/hello.sh
```

This runs at 18:00, Monday–Friday.

**Simple “batch” without cron (always works in lab)**

```bash
nohup bash bigjob.sh > bigjob.log 2>&1 &
```

You can log out; the job continues.

**Say it your way:**  
*“Batch means jobs run unattended. at is once, cron is a timetable, nohup keeps a job after logout.”*

---

# 8. Argument processing and shell interpretation

### In simple words

**Arguments** are extra words you type after the script name:  
`./marks.sh 75` → `75` is argument 1.  
**Shell interpretation** means the shell **first** expands wildcards, variables, and quotes, **then** runs the command.

### Hard words

| Term | Meaning |
|---|---|
| **Positional parameter** | `$1` `$2` … |
| **`$0`** | Script name |
| **`$#`** | How many arguments |
| **`$*` / `$@`** | All arguments |
| **`shift`** | Drop `$1`; `$2` becomes `$1` |
| **IFS** | Internal Field Separator (how words split) |
| **Parsing / interpretation** | The shell’s read-expand-run steps |

### In detail

```bash
#!/bin/bash
# save as args.sh
echo "Script name: $0"
echo "Count: $#"
echo "First: $1"
echo "Second: $2"
echo "All: $*"
```

```bash
bash args.sh apple mango
# Count: 2   First: apple   Second: mango
```

**`shift` loop**

```bash
#!/bin/bash
while [ $# -gt 0 ]
do
  echo "got $1"
  shift
done
```

**How the shell interprets a line (exam order, simplified)**

1. Read the line.  
2. Split into words (spaces; quotes change this).  
3. Expand aliases (interactive bash).  
4. Expand `{a,b}`, `~`, `$var`, `$(cmd)`, `* ? [ ]`.  
5. Redirection setup.  
6. Execute.

That is why `echo $HOME/*.txt` becomes a list of files **before** `echo` runs.

**`$*` vs `$@` (viva)**

With `"$@"` each argument stays separate. `"$*"` joins them into one string. Prefer `"$@"` in scripts.

**Say it your way:**  
*“$1 is the first argument. $# is the count. The shell expands variables and wildcards before the command runs.”*

---

# 9. Splitting, comparing, sorting, merging and ordering files

### In simple words

UNIX has **small file tools** (CO2 text/file commands): cut a big file into pieces, compare two files, sort lines, merge side by side, pick columns.

### Hard words

| Command | Meaning |
|---|---|
| **`split`** | Break one file into smaller files |
| **`csplit`** | Split on a pattern (optional extra) |
| **`cmp`** | Compare; silent, first difference |
| **`diff`** | Show line-by-line differences |
| **`comm`** | Compare **two sorted** files in three columns |
| **`sort`** | Order lines |
| **`uniq`** | Remove **adjacent** duplicates (sort first) |
| **`cat`** | Concatenate (join files one after another) |
| **`paste`** | Merge files **side by side** |
| **`join`** | Merge **sorted** files on a common field |
| **`cut`** | Pick columns/characters |
| **`order`** | Not a standard UNIX command; **ordering** is done with **`sort`** |
| **`wc`** | Word/line/byte count |

### Practical examples

Prepare files:

```bash
printf "banana\napple\ncherry\napple\n" > fruits.txt
printf "apple\ndate\n" > more.txt
```

**Split**

```bash
split -l 2 fruits.txt piece_
ls piece_*
```

Creates `piece_aa`, `piece_ab`, … with 2 lines each.

**Compare**

```bash
cmp fruits.txt more.txt          # first byte that differs
diff fruits.txt more.txt         # human-readable
```

**Sort and unique (ordering)**

```bash
sort fruits.txt                  # alphabetical
sort -r fruits.txt               # reverse
sort -n numbers.txt              # numeric
sort fruits.txt | uniq
sort fruits.txt | uniq -c        # count duplicates
```

**Merge**

```bash
cat fruits.txt more.txt > all.txt          # one after another
paste fruits.txt more.txt                  # columns
sort fruits.txt -o fsort.txt
sort more.txt -o msort.txt
join fsort.txt msort.txt                   # lines with common first field
```

**Columns (related ordering / selecting)**

```bash
cut -d: -f1 /etc/passwd | sort | head
```

**Say it your way:**  
*“split cuts a file into pieces. cmp/diff compare. sort orders lines. uniq drops duplicates after sort. cat appends files; paste and join merge columns.”*

---

# 10. Unit Summary Cheat Sheet

| Topic | Remember |
|---|---|
| Variable | `x=val`  `$x`  `export x` |
| Test | `[ -f f ]` `[ "$a" -eq 5 ]` |
| Arithmetic | `$((a+b))`  `expr` |
| Loops | `for` `while` `until` `case` |
| Redirect | `>` `>>` `<` `2>` `\|` |
| Background | `cmd &`  `jobs`  `ps`  `nice` |
| Batch | `at`  `cron`  `nohup` |
| Args | `$0 $1 $# $* shift` |
| Files | `split` `cmp` `diff` `sort` `uniq` `cat` `paste` `join` `cut` |

---

# 11. Exam Practice

### 2 marks
1. What is `PATH`?  
2. What is `$?`?  
3. What does `>` do?  
4. What is `$1`?  
5. What is a pipe?  
6. What does `sort` do?  
7. What is `export`?  
8. What is `nice`?

### 3–4 marks
1. Environment vs user variable.  
2. `$*` vs `$@`.  
3. `diff` vs `cmp`.  
4. Explain `chmod u+x script.sh` then `./script.sh`.  
5. `while` vs `until`.

### 5–7 marks
1. Write a script: read n, print factorial (loop).  
2. Write a script using `$1` that prints whether the argument is a file or directory.  
3. Explain redirection and pipes with a pipeline of three commands.  
4. Write commands to sort a file, remove duplicates, and split into 10-line pieces.

---

**Prev:** [Unit 2](./Unit2-Overview.md) · **Next:** [Unit 4 — grep, sed, awk](./Unit4-Advance-Shell-Programming.md)
