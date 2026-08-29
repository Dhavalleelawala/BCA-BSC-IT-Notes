# Unit 4: Advance Shell Programming — grep, sed, awk

**Course:** Unix and Shell Programming (006301501) — Semester 5  
**Hours:** 10 | **Weightage:** 30% | **CO:** CO2, CO3  
**Textbook:** Dougherty & Robbins — *sed & awk*, 2nd Edition · Kochan & Wood — *Unix Shell Programming*

---

## How to read this unit

**Filters** read **text in**, write **text out**. You can type:

```bash
command file
command < file
othercmd | command
```

Make a practice file once:

```bash
cat > students.txt << EOF
1:Asha:BCA:78
2:Ravi:BCA:45
3:Neha:IT:91
4:Amit:BCA:33
5:Riya:IT:66
EOF
```

---

## Table of Contents

1. [What is a filter?](#1-what-is-a-filter)
2. [grep](#2-grep)
3. [sed](#3-sed)
4. [awk](#4-awk)
5. [Putting filters together in scripts](#5-putting-filters-together-in-scripts)
6. [Unit Summary Cheat Sheet](#6-unit-summary-cheat-sheet)
7. [Exam Practice](#7-exam-practice)

---

## Learning Outcomes

- Search with `grep` / `egrep` / `fgrep`  
- Edit streams with `sed` (substitute, delete, print)  
- Write `awk` reports (fields, BEGIN/END, calculations)  
- Combine grep, sed, awk with pipes in a Bash script  

---

# 1. What is a filter?

### In simple words

A **filter** is a program that **takes text**, **changes or selects** some of it, and **prints text**. `grep`, `sed`, and `awk` are the three famous UNIX filters in this unit.

### Hard words

| Term | Meaning |
|---|---|
| **Filter** | stdin → process → stdout |
| **Stream** | Flow of text (not a random-access editor like Notepad) |
| **Pattern / regular expression** | A rule that matches text (`^A`, `[0-9]`) |
| **Field** | One column in a line (awk) |

**Say it your way:**  
*“Filters sit in a pipeline. grep selects lines, sed edits lines, awk can calculate and print columns.”*

---

# 2. grep

### In simple words

**`grep`** means **Global Regular Expression Print**. It **prints only the lines** that match a pattern.

### Hard words

| Term | Meaning |
|---|---|
| **`grep`** | Basic regular expressions |
| **`egrep` / `grep -E`** | **Extended** regex (`+ ? \| ( )`) |
| **`fgrep` / `grep -F`** | **Fixed** string — no regex (faster, safer for `*`) |
| **Regex** | Pattern language |
| **`^` `$`** | Start / end of line |
| **`.`** | One any character |
| **`.*`** | Any length |
| **`[]`** | One character from a set |

### In detail — useful options

| Option | Meaning |
|---|---|
| `-i` | Ignore case |
| `-v` | Lines that do **not** match |
| `-n` | Show line numbers |
| `-c` | Count matching lines |
| `-l` | Only file **names** that match |
| `-w` | Whole word |
| `-r` | Recursive in folders (GNU grep) |
| `-e` | Pattern (useful with several patterns) |

### Practical examples

```bash
grep BCA students.txt
grep -n BCA students.txt
grep -v BCA students.txt          # not BCA
grep -i it students.txt           # IT or it
grep '^1' students.txt            # line starts with 1
grep '91$' students.txt           # ends with 91
grep -E 'BCA|IT' students.txt     # egrep style
grep -F 'BCA' students.txt        # plain text BCA
```

**In a script**

```bash
#!/bin/bash
# fail.sh — list students with marks below 40 (last field)
# marks are the 4th colon field — grep alone is weak here; see awk.
grep BCA students.txt > bca_only.txt
echo "BCA rows saved."
```

**Regular expression mini-list for exams**

| Pattern | Matches |
|---|---|
| `unix` | the letters unix |
| `^unix` | unix at **start** of line |
| `unix$` | unix at **end** of line |
| `c.t` | cat, cot, cxt |
| `[abc]` | a or b or c |
| `[0-9]` | a digit |
| `[^0-9]` | not a digit |

**Say it your way:**  
*“grep prints matching lines. -v inverts, -i ignores case, -n numbers lines. egrep allows extra regex. fgrep treats the pattern as plain text.”*

---

# 3. sed

### In simple words

**`sed`** is the **Stream Editor**. It reads line by line, can **change**, **delete**, or **print** lines, and writes the result. It does **not** open a full-screen editor.

### Hard words

| Term | Meaning |
|---|---|
| **sed** | Stream editor |
| **Address** | Which lines: number, `$` last, `/pattern/` |
| **`s/old/new/`** | Substitute |
| **`g`** | Global — every match on the line, not only the first |
| **`p`** | Print |
| **`d`** | Delete (do not print that line) |
| **`-n`** | Do not print every line automatically |
| **`-i`** | Edit file in place (GNU sed; backup with `-i.bak`) |
| **Script file** | `-f commands.sed` |

### In detail — substitute (most used)

```bash
sed 's/BCA/B.C.A./' students.txt           # first BCA on each line
sed 's/BCA/B.C.A./g' students.txt          # all BCA on the line
sed 's/:/ /g' students.txt                 # colons to spaces
sed -n 's/Ravi/RAVI/p' students.txt        # print only changed lines
```

**Addresses**

```bash
sed '2d' students.txt                      # delete line 2
sed '1,3d' students.txt                    # delete lines 1–3
sed '$d' students.txt                      # delete last line
sed -n '1,2p' students.txt                 # print lines 1–2 only
sed -n '/BCA/p' students.txt               # print BCA lines (like grep)
sed '/^4/d' students.txt                   # delete lines starting with 4
```

**Several commands**

```bash
sed -e 's/Asha/ASHA/' -e 's/Ravi/RAVI/' students.txt
```

**Script file `fix.sed`**

```
s/BCA/BCA-Major/
s/IT/B.Sc-IT/
```

```bash
sed -f fix.sed students.txt
```

**Insert / append (exam)**

```bash
sed '1i\HEADER' students.txt               # insert before line 1
sed '$a\END' students.txt                  # append after last line
```

**Important:** by default `sed` **prints the whole stream** after edits. Use `-n` + `p` when you want **only** selected lines.

**Say it your way:**  
*“sed is a stream editor. s/old/new/g replaces text. Addresses pick lines. d deletes, p prints, -n stops default printing.”*

---

# 4. awk

### In simple words

**`awk`** (named after Aho, Weinberger, Kernighan) is a **small programming language** for **columns of text**. Each line is a **record**. Pieces of the line are **fields** (`$1`, `$2`, …).

### Hard words

| Term | Meaning |
|---|---|
| **Record** | Usually one line |
| **Field** | Column; default split on spaces |
| **`$0`** | Whole line |
| **`$1` `$2`** | Field 1, 2 |
| **`NF`** | Number of fields on this line |
| **`NR`** | Number of records read so far (line number) |
| **`FS`** | Field separator (input) |
| **`OFS`** | Output field separator |
| **`BEGIN`** | Run **before** any line |
| **`END`** | Run **after** all lines |
| **Pattern** | Only run the action if the pattern matches |

### In detail — basic form

```
awk 'pattern { action }' file
```

If pattern is missing, action runs for **every** line.  
If action is missing, the line is **printed**.

### Practical examples

**Print columns (colon file)**

```bash
awk -F: '{ print $2 }' students.txt           # names
awk -F: '{ print $2, $4 }' students.txt       # name and marks
awk -F: '{ print NR, $2 }' students.txt       # line no and name
```

**Pattern**

```bash
awk -F: '$3 == "BCA" { print $2 }' students.txt
awk -F: '$4 + 0 < 40 { print $2, "FAIL" }' students.txt
awk -F: '/Asha/ { print $0 }' students.txt
```

**BEGIN and END — report**

```bash
awk -F: 'BEGIN { print "NAME\tMARKS"; tot=0; n=0 }
{ print $2 "\t" $4; tot+=$4; n++ }
END { print "Average =", tot/n }' students.txt
```

**Built-in useful bits**

```bash
awk -F: '{ print NF }' students.txt           # should be 4
awk 'BEGIN { print "hello" }'                 # no input file needed
```

**If inside awk (looks a bit like C — you know C)**

```bash
awk -F: '{
  if ($4 >= 40) print $2, "Pass"
  else print $2, "Fail"
}' students.txt
```

**Change OFS**

```bash
awk -F: 'BEGIN { OFS="," } { print $2,$3,$4 }' students.txt
```

**Awk in a script file `report.awk`**

```awk
BEGIN { FS=":"; print "BCA students" }
$3 == "BCA" { print $2, $4 }
END { print "Done" }
```

```bash
awk -f report.awk students.txt
```

**Say it your way:**  
*“awk splits each line into fields. $1 is column 1. BEGIN runs first, END last. We use it for reports, totals and conditions on columns.”*

---

# 5. Putting filters together in scripts

### In simple words

Real UNIX work is **pipes**: grep selects, sed cleans, awk reports (CO3: pipes and filters).

```bash
#!/bin/bash
# bca_avg.sh
awk -F: '$3=="BCA" { s+=$4; n++ } END { if(n) print "BCA avg", s/n }' students.txt
```

```bash
grep ':BCA:' students.txt | awk -F: '{ print $2 }' | sort
```

```bash
sed 's/:/ /g' students.txt | awk '$4 < 40 { print $2 }'
```

**Choose the right tool**

| Need | Tool |
|---|---|
| Find lines with a word | `grep` |
| Replace a word in a stream | `sed` |
| Add marks, print columns | `awk` |
| Sort names after extract | `... \| sort` |

---

# 6. Unit Summary Cheat Sheet

| Tool | One job |
|---|---|
| grep | Select lines by pattern |
| egrep | Extended regex |
| fgrep | Fixed string |
| sed `s///g` | Replace |
| sed `d` / `p` | Delete / print lines |
| awk `$1` | Fields |
| awk BEGIN/END | Header and totals |

**Regex:** `^` start `$` end `.` one char `*` many `[0-9]` digit.

---

# 7. Exam Practice

### 2 marks
1. What is grep?  
2. What is sed?  
3. What is awk?  
4. What is `$0` in awk?  
5. What does `grep -v` do?  
6. What does `sed 's/a/b/g'` do?  
7. What is BEGIN in awk?  
8. What is a filter?

### 3–4 marks
1. grep vs egrep vs fgrep.  
2. Explain sed addresses with two examples.  
3. awk `NR` vs `NF`.  
4. Write grep to print lines ending with `33`.

### 5–7 marks
1. From `students.txt` (`roll:name:course:marks`), write awk to print names of failures (marks &lt; 40) and the class average in END.  
2. Write sed to delete the first line and replace `IT` with `BScIT` globally.  
3. Pipeline: extract BCA names, sort, save to `bca_names.txt`.  
4. Compare grep, sed, awk — when to use each.

---

**Prev:** [Unit 3](./Unit3-Shell-Programming.md) · **Lab:** [Practicals 8–10](./Lab-Practicals-Manual.md) · **Index:** [00-INDEX-README.md](./00-INDEX-README.md)
