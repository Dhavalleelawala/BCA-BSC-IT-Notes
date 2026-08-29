# Unit 2: Introduction to File System and File Management

**Course:** Operating System (006301507) — Semester 5  
**Hours:** 12 | **Weightage:** 20%  
**Level:** Beginner–Intermediate  

---

## Table of Contents

1. [File Concept](#1-file-concept)
2. [Operations on File](#2-operations-on-file)
3. [File Access Methods](#3-file-access-methods)
4. [Directory Systems & File Management Functions](#4-directory-systems--file-management-functions)
5. [File System & Directory Structure Organization](#5-file-system--directory-structure-organization)
6. [File Protection](#6-file-protection)
7. [Summary Cheat Sheet](#7-summary-cheat-sheet)
8. [Exam Practice Questions](#8-exam-practice-questions)

---

## Learning Outcomes

- Define file and its attributes  
- List file operations  
- Compare sequential and direct access  
- Explain directory structures  
- Describe file protection mechanisms  

---

# 1. File Concept

A **file** is a named collection of related information stored on secondary storage (HDD/SSD/USB).

### Why files?
- Persist data after program ends  
- Share information between users/programs  
- Organize large amounts of data  

### File attributes (common)

| Attribute | Meaning |
|---|---|
| Name | Human-readable identifier |
| Type | `.txt`, `.exe`, `.jpg`, etc. |
| Location | Device + path / disk address |
| Size | Bytes / blocks used |
| Protection | Read / write / execute rights |
| Time & date | Created, modified, accessed |
| Owner | User/group who owns file |
| Identifier | Unique system id (inode number, etc.) |

### File types (examples)

| Type | Example |
|---|---|
| Text | `.txt`, `.c`, `.md` |
| Binary / executable | `.exe`, ELF binaries |
| Image / audio / video | `.png`, `.mp3`, `.mp4` |
| Directory | Special file listing others |
| Device file (Unix) | `/dev/sda` |

---

# 2. Operations on File

OS provides system calls for file operations:

| Operation | Description |
|---|---|
| **Create** | Allocate space; make directory entry |
| **Open** | Find file; bring control info to memory |
| **Read** | Transfer data from file to memory |
| **Write** | Transfer data from memory to file |
| **Seek / Reposition** | Move file pointer (especially direct access) |
| **Delete** | Remove directory entry; free space |
| **Truncate** | Keep name; reset length to zero / smaller |
| **Close** | Release open-file entry; write back metadata |
| **Append** | Write at end of file |
| **Rename** | Change file name |

### Open-file concept
When a file is opened, OS keeps an **open-file table** entry with:
- File pointer  
- Access rights  
- Location on disk  
- Open count  

---

# 3. File Access Methods

## 3.1 Sequential Access

- Data read/written **in order**, one after another  
- File pointer moves forward  
- Like magnetic tape model  

```
start → read next → read next → ... → end
```

**Operations:** read next, write next, reset to beginning  

**Advantages:** Simple; good for reports, logs, media streams  
**Disadvantages:** Slow to reach middle/end randomly  

## 3.2 Direct Access (Random Access)

- Can read/write **any block** by block number  
- Essential for databases, editors  

```
read(n) / write(n)  where n = block number
```

**Advantages:** Fast random retrieval  
**Disadvantages:** More complex management  

### Comparison

| Point | Sequential | Direct |
|---|---|---|
| Access order | Fixed order | Any block |
| Speed to middle | Slow | Fast |
| Typical use | Logs, batch files | DB, OS files |
| Implementation | Simpler | Needs indexing/mapping |

> Indexed access is sometimes taught as a third method: index + data blocks.

---

# 4. Directory Systems & File Management Functions

A **directory** is a special file that stores information about other files (name → location mapping).

### File management functions of OS
1. Create / delete files and directories  
2. Support open, close, read, write  
3. Map logical file to physical disk blocks  
4. Keep track of free space  
5. Provide protection and sharing  
6. Backup / recovery support  

### Directory operations
- Search for file  
- Create / delete file entry  
- List directory  
- Rename file  
- Traverse file system  

---

# 5. File System & Directory Structure Organization

## 5.1 Single-level directory

```
Root
 ├── a.txt
 ├── b.txt
 └── c.exe
```

- All files in one directory  
- **Problem:** Name collisions; not scalable  

## 5.2 Two-level directory

```
Root
 ├── UserA
 │    ├── a.txt
 │    └── prog.c
 └── UserB
      ├── a.txt
      └── notes.txt
```

- Separate folder per user  
- Same file names allowed for different users  

## 5.3 Tree-structured directory

```
/
├── home
│   ├── asha
│   │   ├── docs
│   │   └── photos
│   └── ravi
└── etc
```

- Hierarchical; most common (Windows folders, Linux `/`)  
- Pathname: absolute (`/home/asha/docs`) or relative (`../photos`)  

## 5.4 Acyclic-graph directory

- Allows **sharing** (links) without cycles  
- Same file appears in multiple directories via links  

## 5.5 General graph directory

- May contain cycles; needs garbage collection / careful traversal  

### Windows vs Linux structure (quick)

| Windows | Linux |
|---|---|
| `C:\Users\Admin\Documents` | `/home/admin/Documents` |
| Drive letters | Single root `/` |
| Backslash `\` | Forward slash `/` |

### Common file systems
- Windows: FAT32, NTFS, exFAT  
- Linux: ext4, XFS, Btrfs  
- Cross: often exFAT/NTFS for USB  

---

# 6. File Protection

Protection controls **who can do what** on a file.

### Access types
- Read  
- Write  
- Execute  
- Append  
- Delete  
- List directory  

### Protection methods

#### A) Passwords
- Simple but hard to manage many files  

#### B) Access Control Lists (ACL)
- Per-file list: user → permissions  

#### C) Owner / Group / Others (Unix model)

```
rwxr-xr--
│││││││││
│││└└└└└└── others: r--
││└──────── group: r-x
└────────── owner: rwx
```

| Symbol | Meaning |
|---|---|
| `r` | read |
| `w` | write |
| `x` | execute |

Commands (Linux): `chmod`, `chown`, `ls -l`

#### D) Windows permissions
- NTFS ACLs via Properties → Security  
- Users/groups: Full control, Modify, Read, Write, etc.  

### Goals of protection
- Confidentiality (no unauthorized read)  
- Integrity (no unauthorized write)  
- Controlled sharing  

---

# 7. Summary Cheat Sheet

| Topic | Key point |
|---|---|
| File | Named persistent data collection |
| Operations | create, open, read, write, close, delete… |
| Sequential | Access in order |
| Direct | Access by block number |
| Directory | Maps names to files |
| Tree structure | Most common hierarchy |
| Protection | Permissions / ACL / owner-group-other |

---

# 8. Exam Practice Questions

## Short answers
1. Define file. List any five attributes.  
2. List file operations.  
3. Sequential vs Direct access.  
4. What is a directory?  
5. What is an absolute path?  
6. Explain `rwxr-xr--`.  

## Long answers / diagrams
1. Explain directory structures with diagrams.  
2. File management functions of OS.  
3. File protection mechanisms.  
4. Compare tree and two-level directory systems.  

---

**Prev:** [Unit 1](./Unit1-Operating-System-Concepts.md) · **Next:** [Unit 3 — Memory Management](./Unit3-Memory-Management.md)
