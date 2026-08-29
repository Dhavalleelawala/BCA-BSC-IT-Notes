# Practice Exam — Unix and Shell Programming

**Course Code:** 006301501  
**Course Name:** Unix and Shell Programming  
**Semester:** 5th Sem | Major Course  
**Practice Paper for:** MSE / SEE  

**Time:** 3 Hours  
**Max Marks:** 50 (practice pattern; SEE theory often scaled from 100→50)

---

## Instructions

1. Attempt as instructed.  
2. Write commands and scripts neatly.  
3. Use **simple words**. Put **(meaning in brackets)** beside a hard term the first time.  
4. Marks are in brackets.

---

# SECTION A — Remember & Understand

### Q.1 Answer any FIVE: (2 marks each) = 10

1. What is a shell? Name any two UNIX shells.  
2. What is a kernel?  
3. What is an inode?  
4. What does `chmod 755` mean?  
5. What is `$1` in a shell script?  
6. What is a pipe?  
7. What is grep?  
8. Expand: bash, PID, FS (in awk).

### Q.2 Answer any THREE: (3 marks each) = 9

1. Kernel vs shell.  
2. Hard link vs symbolic link.  
3. Environment variable vs user-defined variable.  
4. `>` vs `>>` vs `2>`.  
5. grep vs egrep vs fgrep.

---

# SECTION B — Apply

### Q.3 Write commands/scripts for any FOUR: (3 marks each) = 12

1. Create `notes.txt`, list it with inode number, set permission `644`.  
2. Script: read `a` and `b`, print `$((a+b))`.  
3. Script: if `$1` is a directory, print “dir”, else if file print “file”.  
4. Save `ls` output in `out.txt`, then append `date`.  
5. `sort` a file and remove duplicate lines.  
6. `awk -F:` print second field of `students.txt`.

### Q.4 Write any TWO: (5 marks each) = 10

1. Script using `case` or `if` that prints Pass if argument marks ≥ 40.  
2. `sed` to replace `BCA` with `B.C.A.` globally and delete the first line.  
3. `awk` BEGIN header, print name and marks, END print average (`-F:`).

---

# SECTION C — Analyse & Evaluate

### Q.5 Answer any TWO: (5 marks each) = 10

1. A student runs `chmod 777` on the whole home folder. What is the risk? What would you set instead for private notes vs a shared script?  
2. Why is HTTP-style “one tool per job” + pipes better than one giant program for log analysis? Give a 3-command pipeline example.  
3. Why must `uniq` usually follow `sort`? When is `join` better than `cat`?

### Q.6 Extra practice (6 marks) — skip if your paper has no 6-mark slot

Draw boot sequence (firmware → boot loader → kernel → init → login). Role of PID 1.

---

# SECTION D — Create

### Q.7 Compulsory: (8 marks) = 8

**Student result helper** (write a design + main commands/scripts):

1. File `data.txt` with `roll:name:course:marks`  
2. Script `fail.sh` — awk prints names with marks &lt; 40  
3. Script `bca.sh` — grep/awk BCA names, sort, save `bca.txt`  
4. Mention permissions you would set on the scripts (`chmod`)  
5. One sentence: how a **cron** line could run `bca.sh` every Friday evening (even if not executed in lab)

---

# Practical / Viva Spot Questions

1. Why `name = Asha` fails.  
2. Meaning of `ls -l` string `drwxr-x---`.  
3. How to logout.  
4. `$*` vs `$@`.  
5. What is `umask`?  
6. `kill` vs `kill -9`.  
7. awk `$0` vs `$1`.  
8. What does `sed -n '1,5p'` do?  
9. What is `nohup`?  
10. Difference `pwd` and `HOME`.

---

# Answer Pointers (brief)

| Area | Key points |
|---|---|
| Structure | User → shell/tools → system calls → kernel → hardware |
| Inode | Metadata + block pointers; name in directory |
| Boot | GRUB → kernel → init/systemd (PID 1) → getty/login |
| Perms | r=4 w=2 x=1; dir `x` = cd |
| Scripts | `#!/bin/bash`  `[ ]`  `$(( ))`  `$1 $#` |
| Jobs | `&` background; higher nice = lower priority |
| Files | split, cmp/diff, sort/uniq, cat/paste/join |
| Filters | grep select; sed edit; awk fields + BEGIN/END |

Write **your own sentences** in the answer book.

---

**Study path:** [Syllabus](./00-Course-Syllabus.md) · [Units 1–4](./00-INDEX-README.md) · [Lab Manual](./Lab-Practicals-Manual.md)
