# Home Assignments — Unix and Shell Programming

**Course Code:** 006301501  
**Course Name:** Unix and Shell Programming  
**CA support:** Class Quiz / Self-Study / Seminar (PLE) + lab programs  

---

## Instructions (students)

1. Handwritten theory + **print/screenshot of scripts that actually ran**.  
2. Write scripts yourself. Be ready to explain **every line in your own words**.  
3. Cover page: Name, Roll No., Assignment No., Date.  
4. Technical words: give **(meaning in brackets)** the first time.  
5. Late policy as per department.

---

# Assignment 1 — Units 1 & 2 (Introduction + Overview)

**Marks:** 10 · **After Week 5** · **CO5, CO2**

### Q.1 (2)
What is UNIX? List any **six features**. What is Linux?

### Q.2 (2)
Difference table (any four points each):
1. Kernel vs Shell  
2. Hard link vs Symbolic link  
3. UNIX vs DOS  

### Q.3 (3) — In your own words
Draw **UNIX architecture** (hardware → kernel → shell → tools → user). Explain **inode** (index node — file’s disk record) vs **directory** (name list). Explain **boot** up to **`init`** (first process, PID 1).

### Q.4 (3) — Terminal work
1. Commands: `pwd`, `ls -li`, `whoami`, `uname -r` — paste output.  
2. Create a file, `chmod 640`, show `ls -l`. Explain 640.  
3. Create a hard link and a soft link; show `ls -li`.

**Learning focus:** OS structure, inode, permissions.

---

# Assignment 2 — Unit 3 (Shell programming)

**Marks:** 10 · **After Week 10** · **CO1, CO3, CO4**

### Q.1 (2)
What is an **environment variable** (exported setting like `PATH`)? What is `$1`? What is `$?`?

### Q.2 (2)
1. `>` vs `>>` vs `|`  
2. Foreground vs background (`&`)  
3. Why `sort` before `uniq`?

### Q.3 (3) — Scripts
1. Read two numbers; print sum using `$(( ))` and using `expr`.  
2. If argument is a file / directory / missing — print a message (`[ -f ]`, `[ -d ]`).  
3. `for` loop 1 to 5 **or** `case` menu (date / pwd / who).

### Q.4 (3) — Files and jobs
1. Demo `split`, `diff`, `sort | uniq -c` on a small file.  
2. Run `sleep 10 &` and show `jobs` / `ps`.  
3. Explain `nohup` **or** write a sample `crontab` line (even if lab blocks cron).

**Learning focus:** scripts, redirection, arguments, file tools.

---

# Assignment 3 — Unit 4 (grep, sed, awk)

**Marks:** 10 · **Before SEE** · **CO2, CO3**

Use file `roll:name:course:marks`.

### Q.1 (2)
What is a **filter**? grep vs sed vs awk (one line each).

### Q.2 (2)
1. `grep -v` and `grep -n`  
2. `sed 's/old/new/g'`  
3. awk `$1`, `NR`, `BEGIN`

### Q.3 (3) — Commands
1. grep: all `BCA` lines; lines **not** BCA; lines starting with `1`.  
2. sed: replace `:` with space globally; delete line 2.  
3. awk: print names; print names with marks &lt; 40; print average in `END`.

### Q.4 (3) — Pipeline script
One `.sh` file that: selects BCA rows → prints names → `sort` → saves `bca_names.txt`. Submit code + output.

**Learning focus:** pipes and filters.

---

## Suggested seminar / self-study topics (CA 2c)

1. Why UNIX “small tools + pipes” is still used on servers  
2. systemd vs classic `init` (only the idea of PID 1)  
3. Why `chmod 777` is dangerous  
4. Regular expressions in daily log searching  
5. Bash vs DOS batch files (`.bat`)

---

## Declaration

This is my own work. I can explain every command in my own words.  
Signature: ______________  Date: ______________

**Related:** [Index](./00-INDEX-README.md) · [Lab Manual](./Lab-Practicals-Manual.md) · [Practice Exam](./Practice-Exam-Full-Paper.md)
