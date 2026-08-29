# Unit 2: Overview — Login, Files, Boot, Permissions

**Course:** Unix and Shell Programming (006301501) — Semester 5  
**Hours:** 5 | **Weightage:** 20% | **CO:** CO2, CO5  
**Textbooks:** Kochan & Wood — *Unix Shell Programming* · M. J. Bach — *The Design of the UNIX Operating System* (inode / boot ideas)

---

## How to read this unit

Same pattern as Unit 1. After this unit you can **log in**, **understand where a file lives on disk (inode)**, **explain boot**, and **set permissions** (`chmod`).

---

## Table of Contents

1. [Logging in and logging out](#1-logging-in-and-logging-out)
2. [I-node and File System Structure](#2-i-node-and-file-system-structure)
3. [Booting Sequence and the init process](#3-booting-sequence-and-the-init-process)
4. [File Access Permissions](#4-file-access-permissions)
5. [Directory and file commands you need (CO2)](#5-directory-and-file-commands-you-need-co2)
6. [Unit Summary Cheat Sheet](#6-unit-summary-cheat-sheet)
7. [Exam Practice](#7-exam-practice)

---

## Learning Outcomes

- Log in / log out and change password  
- Explain inode and the UNIX file-system tree  
- Describe boot sequence and the role of `init` / systemd  
- Read and change `rwx` permissions (symbolic and octal)  
- Use common directory and file commands  

---

# 1. Logging in and logging out

### In simple words

**Login** means: prove who you are (username + password) so UNIX gives you a **home directory** and a **shell**. **Logout** means: end that session.

### Hard words

| Term | Meaning |
|---|---|
| **Login** | Start a session as a user |
| **Logout / exit** | End the session |
| **Username** | Short name: `ashu`, `student1` |
| **Password** | Secret; UNIX stores a **hash** (scrambled form), not the real password in plain text |
| **Home directory** | Your folder, often `/home/ashu` |
| **Terminal / tty** | The screen+keyboard session |
| **`ssh`** | Secure login from another computer (Secure Shell) |
| **Root** | Superuser (admin); username often `root` |
| **`/etc/passwd`** | Text file of user accounts (password field is usually `x`) |
| **`/etc/shadow`** | Hidden hashed passwords (admin only) |

### In detail

**What happens at login (simple story)**

1. You see `login:` — type username.  
2. You see `Password:` — type password (**nothing is shown** — that is normal).  
3. UNIX checks `/etc/passwd` and `/etc/shadow`.  
4. It sets **HOME**, **SHELL**, **PATH**.  
5. It may run startup files: `.profile`, `.bash_profile`, `.bashrc`.  
6. You get a prompt `$`.

**Commands**

```bash
whoami              # my username
who                 # who is logged in
id                  # user id (UID) and groups
passwd              # change my password (asks old, then new twice)
exit                # logout from this shell
logout              # logout (works in a login shell)
```

On a **graphical** Linux you may click your name. In **this course**, think **text login**.

**Need this vs DOS:** DOS often had no real multi-user password. UNIX **always** cares who you are, because files belong to users.

**Bad practice:** sharing the `root` password. Use `sudo` (do one command as admin) on Linux if the lab allows it.

**Say it your way:**  
*“Login checks username and password, then starts a shell in my home directory. Logout or exit ends the session. passwd changes the password.”*

---

# 2. I-node and File System Structure

### In simple words

UNIX does **not** store a file as “name + data glued as one Windows-style record only.”  
The **name** lives in a **directory**. The **details and disk blocks** live in an **inode** (index node — a numbered record on disk).

### Hard words

| Term | Meaning |
|---|---|
| **File system** | How disk is organised into files and folders |
| **Inode** (index node) | Numbered structure: type, size, permissions, owner, timestamps, pointers to data blocks |
| **Inode number** | The ID of that inode (`ls -i`) |
| **Data blocks** | Actual bytes of the file |
| **Directory** | A special file that maps **names → inode numbers** |
| **Hard link** | Two names pointing to the **same inode** |
| **Soft / symbolic link** | A small file that stores a **path** to another file (`ln -s`) |
| **Superblock** | Header of the file system (size, free inodes, …) |
| **Mount** | Attach a disk/partition onto a folder (`/mnt`) |
| **Root `/`** | Top of the tree |

### In detail

**Tree (structure of the file system)**

```
/                    root
├── bin              essential commands
├── etc              configuration
├── home             users’ homes
│    └── ashu
├── tmp              temporary
├── usr              extra programs, manuals
├── var              logs, mail, changing data
└── dev              device files
```

**What is stored WHERE**

| In the directory | In the inode | In data blocks |
|---|---|---|
| File **name** | Type (file/dir/link) | The actual content |
| Inode **number** | Permissions, owner, group | |
| | Size, dates | |
| | Pointers to blocks | |

**The filename is NOT inside the inode.** That is why you can have two names (hard links) for one inode.

**Picture**

```
 Directory "notes"
   name "unit2.txt"  ----inode 14521---->  [mode, size, owner, ...]
                                              |
                                              v
                                         disk blocks with text
```

**Commands**

```bash
ls -li                    # inode number in first column
stat unit2.txt            # full inode-related info
df -h                     # disks / file systems
du -sh folder             # disk use of a folder
ln unit2.txt other.txt    # hard link (same inode)
ls -li unit2.txt other.txt
ln -s unit2.txt link.txt  # symbolic link (different inode)
```

**File types you see in `ls -l` first character**

| Char | Meaning |
|---|---|
| `-` | Regular file |
| `d` | Directory |
| `l` | Symbolic link |
| `c` | Character device |
| `b` | Block device |
| `p` | Named pipe |
| `s` | Socket |

**Say it your way:**  
*“A directory stores the file name and inode number. The inode stores permissions, size and where the data blocks are. Hard links share an inode; a symbolic link is a shortcut path.”*

---

# 3. Booting Sequence and the init process

### In simple words

**Booting** is the **start-up** of the computer from power-on until you can log in. UNIX loads the **kernel**, then a first process traditionally called **`init`** (initialize — start the rest of the system). On many Linux labs today that first manager is **`systemd`**, which still plays the **init role**.

### Hard words

| Term | Meaning |
|---|---|
| **BIOS / UEFI** | Tiny startup firmware in the PC |
| **Boot loader** | Program that loads the kernel (GRUB on Linux) |
| **Kernel image** | The kernel file on disk |
| **`init`** | First user-space process (PID 1) in classic UNIX |
| **PID** (Process ID) | Number of a running program |
| **Runlevel** | Classic SysV idea: mode 0 halt, 1 single user, 3 multi-user text, 5 graphical, 6 reboot |
| **systemd** | Modern Linux init system (targets instead of runlevels) |
| **Single-user mode** | Repair mode; few services; often root |

### In detail — typical sequence (exam story)

```
1. Power on
2. BIOS / UEFI  — checks hardware (POST)
3. Boot loader (GRUB)  — shows OS menu, loads kernel (+ initrd if needed)
4. Kernel starts  — memory, devices, mounts root file system
5. First process: init or systemd  (PID 1)
6. init starts services  — network, login program (getty), GUI
7. login: prompt  — you log in, shell starts
```

**Why init is special**

- It is **process 1**.  
- If it dies, the system cannot run normally.  
- It **adopts** orphan processes (parent died).  
- It starts **daemons** (background services: web server, cron).

**Classic SysV `init` (still asked in many papers)**

| Runlevel | Meaning |
|---|---|
| 0 | Halt (shutdown) |
| 1 / S | Single user |
| 2 | Multi-user, often no network (varies) |
| 3 | Full multi-user, text |
| 5 | Multi-user + GUI |
| 6 | Reboot |

Config used to live in `/etc/inittab`.

**Linux today**

```bash
ps -p 1 -o comm=      # often says systemd
ls /usr/lib/systemd/system/*.target | head
```

You can still **write in the exam:** “`init` is the first process; it starts all other services. Linux often uses systemd as init.”

**Say it your way:**  
*“Boot means firmware, then boot loader, then kernel, then init (PID 1), then login. init starts the rest of UNIX. systemd is the common Linux init.”*

---

# 4. File Access Permissions

### In simple words

Every file has **who may read, write, or run** it. Three people-groups: **owner** (u), **group** (g), **others** (o). Three letters: **r** read, **w** write, **x** execute (run).

### Hard words

| Term | Meaning |
|---|---|
| **Permission** | Allowed action |
| **Owner / user** | Who created (or was given) the file |
| **Group** | A team of users |
| **Others / world** | Everyone else |
| **`chmod`** | Change mode (permissions) |
| **`chown`** | Change owner (often needs admin) |
| **`chgrp`** | Change group |
| **`umask`** | Mask of permissions **not** given to new files |
| **Octal** | Base-8 numbers: r=4, w=2, x=1 |
| **Setuid / setgid / sticky** | Extra special bits (short viva) |

### In detail

**Reading `ls -l`**

```text
-rwxr-xr--  1 ashu students  120  Aug 25 10:00 script.sh
│││││││││
││││││││└ others: r--
││││││└── group: r-x
│││└───── owner: rwx
└──────── file type -
```

| Letter | File | Directory |
|---|---|---|
| `r` | Open and read content | List names (`ls`) |
| `w` | Change content | Create/delete names **inside** |
| `x` | Run as program / script | **Enter** (`cd`) the directory |

**Without `x` on a directory you cannot `cd` into it**, even if you have `r`.

**Symbolic `chmod` (easy to remember)**

```bash
chmod u+x script.sh      # owner add execute
chmod g-w notes.txt      # group remove write
chmod o+r file           # others add read
chmod a+r file           # all add read
chmod u=rwx,g=rx,o= script.sh
```

**Octal `chmod` (very common in exams)**

| Digit | rwx |
|---|---|
| 7 | 4+2+1 = rwx |
| 6 | 4+2 = rw- |
| 5 | 4+1 = r-x |
| 4 | r-- |
| 0 | --- |

```bash
chmod 755 script.sh     # rwx r-x r-x   typical program
chmod 644 notes.txt     # rw- r-- r--   typical file
chmod 700 secret        # only owner
```

**`umask`**

Default new file is often `666` minus umask; new directory `777` minus umask.

```bash
umask           # e.g. 0022 → files 644, dirs 755
```

**Special bits (short)**

| Bit | Octal | Idea |
|---|---|---|
| setuid | 4000 | Run as **file owner** (e.g. `passwd`) |
| setgid | 2000 | Run as **group** / new files inherit group |
| sticky | 1000 | On `/tmp`: only owner can delete own files |

```bash
ls -ld /tmp     # often drwxrwxrwt  (t = sticky)
```

### Practical example

```bash
echo hello > my.txt
ls -l my.txt
chmod 600 my.txt
ls -l my.txt
chmod u+x my.txt     # odd for a text file — just to see x appear
ls -l my.txt
```

**Say it your way:**  
*“Permissions are rwx for user, group and others. chmod 755 means owner all, group and others read+execute. For a folder, x means you can enter it.”*

---

# 5. Directory and file commands you need (CO2)

Practice these until they feel like DOS.

**Directory**

```bash
mkdir lab2
mkdir -p a/b/c        # make parents too
ls -ld lab2
cd lab2
cd ..
rmdir lab2            # only if empty
rm -r folder          # delete folder and contents (careful!)
```

**File**

```bash
touch f1              # create empty / update time
cat > f1              # type text, Ctrl+D to end
cat f1
more f1               # page by page (q quit)
less f1
head -n 5 f1
tail -n 5 f1
cp f1 f2
mv f2 f3
rm f3
wc -l -w -c f1        # lines, words, bytes
```

**Access control related**

```bash
ls -l
chmod 644 f1
id
groups
```

**Wildcards (metacharacters — more in Unit 3)**

```bash
ls *.txt
ls lab?
```

---

# 6. Unit Summary Cheat Sheet

| Topic | Remember |
|---|---|
| Login | username + password → home + shell |
| `passwd` | change password |
| Inode | metadata + block pointers; name is in the directory |
| `ls -i` | show inode number |
| Hard link | same inode |
| Soft link | path shortcut |
| Boot | firmware → GRUB → kernel → init (PID 1) → login |
| `rwx` | 4 2 1 → octal 7 6 5 4 |
| Directory `x` | permission to `cd` |
| `chmod 755` | typical executable |

---

# 7. Exam Practice

### 2 marks
1. What is an inode?  
2. What is `chmod`?  
3. What is `init`?  
4. What does `ls -l` first column `-rwxr-xr--` mean for **others**?  
5. Difference: hard link vs soft link (one line each).  
6. What is a home directory?  
7. What is `umask`?  
8. Why is `x` needed on a directory?

### 3–4 marks
1. Explain UNIX file system structure (tree + inode).  
2. Explain boot sequence.  
3. `chmod 750` vs `chmod u=rwx,g=rx,o=`.  
4. What happens at login?

### 5–7 marks
1. Draw inode vs directory vs data blocks. Explain hard link.  
2. Booting + role of init/systemd.  
3. Permissions: meaning of 777, 644, 000; when is 777 dangerous?

---

**Prev:** [Unit 1](./Unit1-Introduction.md) · **Next:** [Unit 3 — Shell Programming](./Unit3-Shell-Programming.md)
