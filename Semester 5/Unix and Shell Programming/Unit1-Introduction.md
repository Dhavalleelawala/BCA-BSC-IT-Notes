# Unit 1: Introduction to UNIX

**Course:** Unix and Shell Programming (006301501) — Semester 5  
**Hours:** 5 | **Weightage:** 20% | **CO:** CO5  
**Textbooks:** Kochan & Wood — *Unix Shell Programming* · Kernighan & Pike — *The UNIX Programming Environment*

---

## How to read this unit

| Block | What it is |
|---|---|
| **In simple words** | Easy meaning (2-mark / 3-mark style) |
| **Hard words** | Technical term **(plain meaning in brackets)** |
| **In detail** | Full explanation you can rewrite in your own words |
| **Practical example** | Type this in a Linux/UNIX terminal |
| **Say it your way** | Starter sentence so you practise **your** words |

**Lab setup (do this once)**

| Where you are | What to open |
|---|---|
| College UNIX/Linux lab | The terminal (black/white command window) |
| Windows 10/11 at home | Install **WSL** + Ubuntu, or use a Linux virtual machine |
| Quick practice | Git Bash (some commands only — prefer real Linux for this course) |

You already know **DOS** (`DIR`, `CD`, `COPY`). UNIX uses similar ideas with different names (`ls`, `cd`, `cp`).

**Prompt you will see:** `user@machine:~$`  
Type commands after `$` and press **Enter**.

---

## Table of Contents

1. [Need-to-know first: UNIX vs DOS vs Windows](#1-need-to-know-first-unix-vs-dos-vs-windows)
2. [Features of UNIX](#2-features-of-unix)
3. [System Structure and Architecture of UNIX OS](#3-system-structure-and-architecture-of-unix-os)
4. [Kernel and its Structure](#4-kernel-and-its-structure)
5. [Shell and its Features](#5-shell-and-its-features)
6. [Essential first commands (CO1/CO2 support)](#6-essential-first-commands-co1co2-support)
7. [Unit Summary Cheat Sheet](#7-unit-summary-cheat-sheet)
8. [Exam Practice](#8-exam-practice)

---

## Learning Outcomes

- List UNIX features in simple language  
- Draw UNIX architecture (hardware → kernel → shell → tools → user)  
- Explain kernel vs shell  
- Name common shells (sh, bash, csh, ksh)  
- Run basic commands: `pwd`, `ls`, `cd`, `man`, `who`, `date`, `uname`  

---

# 1. Need-to-know first: UNIX vs DOS vs Windows

### In simple words

**UNIX** is an **operating system** (the main software that runs the computer). It is famous for servers, labs, and programming. **Linux** is a UNIX-like system you will use in most colleges today. Commands are almost the same.

### Hard words

| Term | Meaning |
|---|---|
| **OS** (Operating System) | Software that manages CPU, memory, disk, and users |
| **UNIX** | Family of OS started at Bell Labs (1970s) |
| **Linux** | Free UNIX-like OS (kernel by Linus Torvalds) |
| **POSIX** | Rules so UNIX-like systems feel the same |
| **CLI** (Command Line Interface) | Type commands, not only click icons |
| **GUI** (Graphical User Interface) | Windows, icons, mouse |
| **Multi-user** | Many people can use one machine (often at once) |
| **Multi-tasking** | Many programs run “at the same time” |

### In detail

**DOS** (what you studied) is mainly **one user**, **one task** at a time, and uses `C:\` drives.  
**UNIX** uses a **tree of folders** starting from `/` (root). There is no `C:` drive.

| Point | DOS | UNIX / Linux |
|---|---|---|
| Prompt idea | `C:\>` | `$` (normal user) or `#` (admin / root) |
| List files | `DIR` | `ls` |
| Change folder | `CD` | `cd` |
| Copy | `COPY` | `cp` |
| Names | Often not case-sensitive | **Case-sensitive**: `File` ≠ `file` |
| Users | Weak | Strong user accounts and passwords |

**Say it your way:**  
*“UNIX is a multi-user, multi-tasking OS. We talk to it by typing commands in a shell. Linux is the UNIX-like system used in most labs.”*

---

# 2. Features of UNIX

### In simple words

**Features** are the **good points** that made UNIX popular. Learn 8–10 for a 5-mark answer.

### Hard words

| Term | Meaning |
|---|---|
| **Portable** (can move to many machines) | Written largely in C, so it was copied to many CPUs |
| **Time-sharing** | CPU time is shared among users/programs in slices |
| **Pipe** | Send output of one command as input of the next |
| **Filter** | A small program that reads text, changes it, writes text |
| **Hierarchical file system** | Folders inside folders, like a tree |
| **Security** | Passwords, file permissions (Unit 2) |
| **Tools philosophy** | Many small tools that do one job well |

### In detail — exam list

1. **Multi-user** — many logins (students in a lab, or remote `ssh`).  
2. **Multi-tasking** — editor + compiler + browser together.  
3. **Portable** — same ideas on laptop, server, phone (Android is Linux-based).  
4. **Hierarchical file system** — everything hangs under `/`.  
5. **Security** — users, groups, `rwx` permissions.  
6. **Pipes and filters** — `ls \| sort` connects tools.  
7. **Powerful shell** — not only commands; you can write **scripts** (Unit 3).  
8. **Device as file** — printer/disk often look like files under `/dev`.  
9. **Open / documented tools** — `man` pages (manual).  
10. **Stable for servers** — websites and colleges still run UNIX/Linux.

**UNIX philosophy (one exam sentence):**  
Write programs that do **one thing well**. Connect them with **pipes**. Use **text** as the common language.

### Practical example

```bash
who
date
uname -a
```

**Sample idea of output:** your login name, today’s date, OS name and kernel version.

**Say it your way:**  
*“UNIX is portable, multi-user, multi-tasking, has a tree file system, strong security, and a shell that can join small tools with pipes.”*

---

# 3. System Structure and Architecture of UNIX OS

### In simple words

**Architecture** means **how the OS is stacked**, like floors of a building. Users do not talk to the hardware directly. They talk to the **shell**. The shell asks the **kernel**. The kernel talks to the **hardware**.

### Hard words

| Term | Meaning |
|---|---|
| **Hardware** | CPU, RAM, disk, keyboard, network card |
| **Kernel** | Heart of the OS — the only part that talks to hardware |
| **System calls** | Official “doors” from programs to the kernel (`read`, `write`, `fork`) |
| **Shell** | Program that reads your typed command and starts other programs |
| **Utilities / tools** | Ready commands: `ls`, `cp`, `grep` |
| **Application** | Bigger programs: compiler, browser, your script |
| **User space** | Where shells and apps run (protected) |
| **Kernel space** | Privileged kernel code |

### In detail

**Layer picture (draw this in the exam)**

```
 +-----------------------------------------------+
 |  User: you (student)                           |
 +-----------------------------------------------+
 |  Applications & Utilities  (ls, gcc, scripts)  |
 +-----------------------------------------------+
 |  Shell  (bash / sh / ksh)                      |
 +-----------------------------------------------+
 |  System-call interface                         |
 +-----------------------------------------------+
 |  KERNEL  (process, memory, file, device, IPC)  |
 +-----------------------------------------------+
 |  Hardware  (CPU, memory, disks, terminals)     |
 +-----------------------------------------------+
```

**How a command runs**

1. You type `ls` and press Enter.  
2. The **shell** finds the `ls` program (often `/bin/ls`).  
3. The shell asks the kernel to **start a new process**.  
4. `ls` uses **system calls** to read the directory.  
5. The kernel talks to the disk and returns names.  
6. Text appears on your screen.

**Two-part OS view (CO5)**

| Part | Lives | Job |
|---|---|---|
| Kernel | Always in memory while OS runs | Control hardware and resources |
| System programs (shell, commands) | Started when needed | Give a usable face to the user |

This is the same “OS structure” idea as in Operating System class: **layered / kernel + utilities**.

**Say it your way:**  
*“UNIX architecture is layers: hardware, then kernel, then system calls, then shell and tools, then the user. The kernel is the core; the shell is the user’s command program.”*

---

# 4. Kernel and its Structure

### In simple words

The **kernel** is the **core program** of UNIX. It never “takes a holiday” while the machine is on. It schedules programs, manages memory, files, and devices.

### Hard words

| Term | Meaning |
|---|---|
| **Kernel** | Core of the OS |
| **Process management** | Create, pause, stop programs |
| **Memory management** | Share RAM fairly; virtual memory |
| **File system** | Files, folders, inodes (Unit 2) |
| **Device drivers** | Small kernel pieces for disk, keyboard, NIC |
| **IPC** (Inter-Process Communication) | How two programs talk (pipe, signal) |
| **Monolithic kernel** | Traditional UNIX: most services inside one kernel |
| **Microkernel** | Tiny kernel; extra services outside (idea for viva, not the main UNIX design) |
| **System call** | Request from a program: “please read this file” |

### In detail — parts of a UNIX kernel (structure)

Think of departments in a college office:

| Kernel part | Simple job |
|---|---|
| Process scheduler | Who gets the CPU next |
| Memory manager | Who gets RAM; swap to disk if needed |
| File subsystem | Open/read/write files; inodes |
| I/O / device | Talk to disks, terminals, printers |
| Network stack | TCP/IP (on modern UNIX/Linux) |
| IPC | Pipes, signals, sockets |

**Kernel vs shell (must not mix in exam)**

| | Kernel | Shell |
|---|---|---|
| What | Core OS | A **user program** |
| When loaded | At boot, stays | When you log in (or open terminal) |
| Talks to hardware? | Yes | No — only through system calls |
| You replace it? | Changing kernel is OS-level | You can choose `bash`, `sh`, `zsh` |

**Important:** the shell is **not** the kernel. If the shell crashes, you can often start another. If the kernel crashes, the machine panics / restarts.

### Practical example

```bash
uname -s          # OS name (Linux, Darwin, ...)
uname -r          # kernel release
ls /bin/bash      # a shell program — a file, not the kernel
```

**Say it your way:**  
*“The kernel manages processes, memory, files and devices. It is loaded at boot. The shell is only a program that sits above the kernel and accepts commands.”*

---

# 5. Shell and its Features

### In simple words

The **shell** is a **translator between you and the kernel**. You type English-like commands; the shell starts the right programs. **Bash** is the shell this course uses for scripts.

### Hard words

| Term | Meaning |
|---|---|
| **Shell** | Command interpreter (reads and runs your lines) |
| **sh** | Bourne shell (old standard, `/bin/sh`) |
| **bash** | Bourne Again Shell (common on Linux) |
| **csh / tcsh** | C shell (syntax closer to C in places) |
| **ksh** | Korn shell |
| **Interactive shell** | You type, it answers |
| **Non-interactive / script** | Runs a file of commands |
| **Metacharacter** | Special symbol: `* ? > \| &` (Unit 3) |
| **Script** | Text file of shell commands, often ending `.sh` |

### In detail

**Types of shell (exam list)**

| Shell | Notes |
|---|---|
| Bourne (`sh`) | Original; many scripts start with `#!/bin/sh` |
| Bash (`bash`) | Default on most Linux labs; this course |
| Korn (`ksh`) | Powerful, popular on some UNIX |
| C shell (`csh`) | Different syntax (`if` looks more like C) |
| zsh / fish | Modern extras (optional knowledge) |

**Features of the UNIX shell**

1. **Command execution** — runs programs.  
2. **Filename generation (wildcards)** — `ls *.c` lists C files.  
3. **I/O redirection** — `ls > files.txt` (Unit 3).  
4. **Pipes** — `who | wc -l`.  
5. **Environment** — variables like `PATH`, `HOME` (Unit 3).  
6. **Programming** — `if`, `for`, functions (Unit 3).  
7. **Job control** — background `&`, `fg`, `bg` (Unit 3).  
8. **History and editing** — arrow keys recall old commands (bash).  
9. **Substitution** — `` `date` `` or `$(date)` runs a command inside a line.

**Login shell vs current shell**

When you log in, UNIX starts your **login shell** (often listed in `/etc/passwd`). You can start another shell by typing `bash`.

**Shebang** (first line of a script):

```bash
#!/bin/bash
```

This tells the kernel: “run this file with bash.”

### Practical example — are we in bash?

```bash
echo $SHELL
echo $0
cat /etc/shells
```

**`$SHELL`** — your default login shell.  
**`$0`** — name of the current program (often `bash`).

**Say it your way:**  
*“The shell is a command interpreter. Bash is a popular UNIX shell. It runs commands, supports pipes, redirection, variables and scripts. It is a program, not the kernel.”*

---

# 6. Essential first commands (CO1/CO2 support)

These are **general purpose commands**. Unit 2–3 add more. Learn them now so later scripts make sense.

| Command | Like DOS | Meaning |
|---|---|---|
| `pwd` | `CD` with no args (shows path) | Print working directory (where am I?) |
| `ls` | `DIR` | List files |
| `ls -l` | | Long list (permissions, size) |
| `cd /tmp` | `CD \TMP` | Change directory |
| `cd` or `cd ~` | | Go to your home folder |
| `cd ..` | `CD ..` | Parent folder |
| `clear` | `CLS` | Clear screen |
| `date` | `DATE` | Date and time |
| `cal` | | Calendar |
| `who` | | Who is logged in |
| `whoami` | | Your username |
| `uname -a` | | System / kernel info |
| `man ls` | `HELP` | Manual page |
| `echo hello` | `ECHO` | Print text |
| `cat file` | `TYPE` | Show file |
| `mkdir d` | `MD` | Make directory |
| `rmdir d` | `RD` | Remove **empty** directory |
| `cp a b` | `COPY` | Copy |
| `mv a b` | `REN` / `MOVE` | Rename or move |
| `rm f` | `DEL` | Delete file (**no recycle bin**) |

```bash
pwd
ls -l
cd
pwd
man ls     # press q to quit the manual
```

**Warning:** `rm` does not send files to Recycle Bin. Be careful.

---

# 7. Unit Summary Cheat Sheet

| Topic | One line |
|---|---|
| UNIX | Multi-user, multi-tasking OS family |
| Linux | UNIX-like OS used in labs |
| Feature | Portable, pipes, tree files, security, shell |
| Architecture | User → tools → shell → system calls → kernel → hardware |
| Kernel | Core: process, memory, file, devices |
| Shell | Command interpreter (bash, sh, ksh, csh) |
| `$` vs `#` | Normal user vs root (admin) |

**Full forms:** OS, CLI, GUI, IPC, POSIX, bash (Bourne Again Shell).

---

# 8. Exam Practice

### 2 marks
1. What is UNIX?  
2. What is a kernel?  
3. What is a shell?  
4. Name any four features of UNIX.  
5. Name any four UNIX shells.  
6. What is Linux?  
7. What is a system call?  
8. What does `pwd` do?

### 3–4 marks
1. Kernel vs shell.  
2. UNIX vs DOS (any four points).  
3. Draw UNIX architecture and explain one sentence per layer.  
4. Features of the UNIX shell.

### 5–7 marks
1. Explain UNIX OS structure / architecture with a neat diagram (CO5).  
2. Explain kernel structure (process, memory, file, device).  
3. “UNIX is a collection of small tools.” Explain with pipes.

### Write in your own words
Close the notes. Tell a friend: what happens from typing `ls` until names appear.

---

**Next:** [Unit 2 — Overview](./Unit2-Overview.md) · **Lab:** [Practical 1](./Lab-Practicals-Manual.md)
