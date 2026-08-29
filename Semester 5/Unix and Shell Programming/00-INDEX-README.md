# Unix and Shell Programming — Sem 5 Teaching Pack

**Course Code:** 006301501  
**Course Type:** Major Course  
**Semester:** 5th Sem  
**Course Name:** Unix and Shell Programming  
**Prerequisites:** Fundamental knowledge of C Programming and DOS  

**Teaching Scheme:** Theory 2 hrs/week | Practical 4 hrs/week | **Credits:** 4  
**Total Theory Hours:** 30 · **Total Practical Hours:** 60  

---

## For students (quick start)

1. Read the [full syllabus](./00-Course-Syllabus.md) once  
2. Open a **Unix / Linux terminal** (college lab, Ubuntu, or WSL) — see Unit 1 lab setup  
3. Study units in order (Unit 1 → Unit 4)  
4. Type every command and script yourself  
5. Complete [Lab Practicals Manual](./Lab-Practicals-Manual.md)  
6. Complete [Home Assignments](./Home-Assignments.md)  
7. Attempt the [Practice Exam](./Practice-Exam-Full-Paper.md) before MSE/SEE  

Also read: [Student Guide](../../STUDENT-GUIDE.md) · [All Subjects](../../README.md)

## How these notes are written

Every topic uses the same student-friendly pattern:

| Block | What you get |
|---|---|
| **In simple words** | Easy meaning you can write in the exam |
| **Hard words** | Technical word **(meaning in brackets)** |
| **In detail** | Full classroom explanation with why + how |
| **Practical example** | Commands / Bash scripts with expected output |
| **Say it your way** | Hint so you can rewrite the answer in **your own words** |

These notes follow the **UGC / university unit list** exactly. They are a teaching book, not a copy of any published textbook.

You already know **C** and **DOS**. UNIX is like a stronger DOS: same idea of commands typed in a black screen, but with a much richer **shell** (the program that reads your commands).

## Repository path

```
Semester 5/Unix and Shell Programming/
```

## Syllabus & Unit Index

| Document | File | Hours | Weight |
|---|---|---|---|
| **Full Syllabus** | [`00-Course-Syllabus.md`](./00-Course-Syllabus.md) | — | — |
| Unit 1 — Introduction | [`Unit1-Introduction.md`](./Unit1-Introduction.md) | 5 | 20% |
| Unit 2 — Overview | [`Unit2-Overview.md`](./Unit2-Overview.md) | 5 | 20% |
| Unit 3 — Shell Programming | [`Unit3-Shell-Programming.md`](./Unit3-Shell-Programming.md) | 10 | 30% |
| Unit 4 — Advance Shell Programming | [`Unit4-Advance-Shell-Programming.md`](./Unit4-Advance-Shell-Programming.md) | 10 | 30% |
| Lab Manual | [`Lab-Practicals-Manual.md`](./Lab-Practicals-Manual.md) | 60 | — |
| Home Assignments | [`Home-Assignments.md`](./Home-Assignments.md) | — | CA / PLE |
| Practice Exam | [`Practice-Exam-Full-Paper.md`](./Practice-Exam-Full-Paper.md) | — | Full exam |

## Course Outcomes (official)

| CO | Outcome |
|---|---|
| CO1 | Practical introduction to commonly used Linux / UNIX shell commands and basics of Bash shell scripting to automate tasks. |
| CO2 | General purpose, directory, file, access control, and text-processing commands with shell scripts. |
| CO3 | Simple to advanced shell scripts: metacharacters, quoting, variables, command substitution, I/O redirection, pipes & filters, command-line arguments. |
| CO4 | (Same skill as CO1 on the paper.) Practical Bash scripting to automate a variety of tasks. |
| CO5 | Understand the concept of operating system structure. |

### CO–Unit map

| CO | Units |
|---|---|
| CO1, CO4 | Units 2–4 (commands + scripts) |
| CO2 | Unit 2 (permissions, files), Unit 3 (file tools), Unit 4 (grep/sed/awk) |
| CO3 | Unit 3 (core), Unit 4 (filters) |
| CO5 | Unit 1 (kernel, shell, architecture), Unit 2 (boot, init, inode) |

## Software you need

| Tool | Why |
|---|---|
| Linux / UNIX terminal | Real `bash` (Bourne Again Shell) |
| Ubuntu in WSL (Windows) **or** college Linux lab | Same commands at home |
| `nano` / `vim` / VS Code | Write `.sh` scripts |
| Optional: Git Bash | Limited UNIX-like commands on Windows (not 100% UNIX) |

## Recommended Books

**Textbooks**
- Stephen G. Kochan & Patrick Wood — *Unix Shell Programming*, 3rd Edition (Sams)
- Dale Dougherty & Arnold Robbins — *sed & awk*, 2nd Edition (O’Reilly)

**References**
- Kernighan & Pike — *The UNIX Programming Environment* (PHI)
- M. J. Bach — *The Design of the UNIX Operating System* (Prentice Hall)
- A. S. Godbole — *Operating Systems* (Tata McGraw Hill)
- Vijay Mukhi — *UNIX Shells* (BPB)
- Sumitabha Das — *UNIX System Concepts & Applications* (Tata McGraw Hill)
- Yashwant Kanetkar — *UNIX & Shell Programming* (BPB)
- Kenneth H. Rosen et al. — *UNIX: The Complete Reference*, 2nd Edition (McGraw-Hill)

## Web References

- [GeeksforGeeks — Introduction to UNIX](https://www.geeksforgeeks.org/introduction-to-unix-system/)
- [JavaTpoint UNIX](https://www.javatpoint.com/unix-operating-system)
- [TutorialsPoint UNIX](https://www.tutorialspoint.com/unix/index.htm)
- [FSL UNIX intro](https://fsl.fmrib.ox.ac.uk/fslcourse/unix_intro/index.html)
