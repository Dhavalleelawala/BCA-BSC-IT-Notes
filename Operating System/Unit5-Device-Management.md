# Unit 5: Device Management

**Course:** Operating System (006301507) — Semester 5  
**Hours:** 12 | **Weightage:** 20%  
**Level:** Intermediate  

---

## Table of Contents

1. [Device Management Functions](#1-device-management-functions)
2. [Device Characteristics](#2-device-characteristics)
3. [Disk Space Management](#3-disk-space-management)
4. [Allocation Methods](#4-allocation-methods)
5. [Disk Scheduling Methods](#5-disk-scheduling-methods)
6. [Choosing a Scheduling Method (CO5)](#6-choosing-a-scheduling-method-co5)
7. [Summary Cheat Sheet](#7-summary-cheat-sheet)
8. [Exam Practice Questions](#8-exam-practice-questions)

---

## Learning Outcomes

- Explain device management roles of OS  
- Classify device characteristics  
- Describe disk free-space and allocation methods  
- Compute/compare disk scheduling algorithms  
- Decide suitable scheduling policy for a scenario  

---

# 1. Device Management Functions

**I/O devices:** keyboard, mouse, printer, disk, SSD, NIC, USB, etc.

### OS device management functions
1. **Track status** of all devices  
2. **Allocate / deallocate** devices to processes  
3. Enforce **protection** (who can access device)  
4. Provide **device-independent** interface to users/apps  
5. Handle **buffers, spooling, caching**  
6. Manage **interrupts** and errors  
7. Schedule I/O requests efficiently (especially disk)

### Device driver
- Software module that knows how to talk to a specific device  
- OS ↔ driver ↔ hardware controller  

### Spooling
- **Simultaneous Peripheral Operation On-Line**  
- Example: print jobs queued on disk; printer takes one by one  

---

# 2. Device Characteristics

Devices differ widely; OS must handle diversity.

| Characteristic | Examples / meaning |
|---|---|
| Speed | Keyboard slow; disk faster; RAM fastest |
| Transfer unit | Character (byte) vs block |
| Data direction | Read-only, write-only, read/write |
| Sharing | Dedicated (tape) vs sharable (disk) |
| Operation mode | Sequential vs random |
| Interface | Polled / interrupt-driven / DMA |

### Classification

#### By data transfer
- **Character devices:** byte stream (keyboard, serial)  
- **Block devices:** fixed-size blocks (HDD, SSD)  

#### By access
- Sequential access devices  
- Direct/random access devices  

#### By sharing
- Dedicated  
- Shared  
- Virtual (spooled)

### I/O techniques
1. **Programmed I/O** — CPU waits/polls  
2. **Interrupt-driven I/O** — CPU notified on completion  
3. **DMA (Direct Memory Access)** — device transfers to memory with minimal CPU  

---

# 3. Disk Space Management

Disk divided into **blocks/sectors**. OS must manage free and used space.

### Free-space management techniques

| Method | Idea |
|---|---|
| **Bit map / Bit vector** | 1 bit per block: free/used |
| **Free list** | Linked list of free blocks |
| **Grouping** | Store addresses of n free blocks in one block |
| **Counting** | Store start + count of consecutive free blocks |

### Disk structure (simple)
```
Platter → Track → Sector
Cylinder = same track on all platters
```

Modern SSDs have no rotating arms, but OS still schedules/queues I/O.

### Goals of disk space management
- Fast allocation  
- Low waste  
- Reliability  

---

# 4. Allocation Methods

How file blocks are assigned on disk:

## 4.1 Contiguous allocation
- File gets consecutive blocks  

**+** Fast sequential access; simple  
**−** External fragmentation; hard to grow file  

## 4.2 Linked allocation
- Each block stores pointer to next  

**+** No external fragmentation; easy grow  
**−** Slow random access; pointer overhead; reliability if pointer lost  

**File Allocation Table (FAT)** is a variation storing links in a table.

## 4.3 Indexed allocation
- Index block contains pointers to all data blocks  

**+** Good random access  
**−** Index block overhead; large files need multilevel index (Unix inodes)

### Comparison

| Method | Random access | Fragmentation | Growth |
|---|---|---|---|
| Contiguous | Excellent | External | Hard |
| Linked | Poor | None external | Easy |
| Indexed | Good | None external | Easy |

---

# 5. Disk Scheduling Methods

Disk arm movement is costly (HDD). Scheduler orders pending requests to reduce seek time.

Assume requests are cylinder numbers.

**Example queue:** `98, 183, 37, 122, 14, 124, 65, 67`  
**Head starts at:** `53`

## 5.1 FCFS (First Come First Served)
Serve in arrival order.  
Simple but may cause long seeks.

## 5.2 SSTF (Shortest Seek Time First)
Serve request closest to current head.  
**+** Better than FCFS average  
**−** Starvation possible for far requests  

## 5.3 SCAN (Elevator)
Head moves in one direction serving requests, then reverses.

## 5.4 C-SCAN (Circular SCAN)
Moves one way serving; on end, jumps to other end without serving on return.  
More uniform wait time.

## 5.5 LOOK / C-LOOK
Like SCAN/C-SCAN but only goes as far as last request (not to physical end).

### Illustration habit for exams
1. Sort requests  
2. Note head position & direction  
3. Draw movement path  
4. Sum |differences| = total head movement  

### Rough comparison

| Algorithm | Strength | Weakness |
|---|---|---|
| FCFS | Fair, simple | High movement |
| SSTF | Low average seek | Starvation |
| SCAN | Good throughput | End cylinders wait longer pattern |
| C-SCAN | More uniform service | Jump cost |
| LOOK | Practical SCAN | — |

---

# 6. Choosing a Scheduling Method (CO5)

| Scenario | Prefer |
|---|---|
| Light load / simplicity | FCFS |
| Minimize average seek | SSTF / LOOK |
| Avoid starvation; smoother service | SCAN / C-SCAN |
| Interactive fairness | C-LOOK / C-SCAN |
| SSD (no mechanical seek) | Scheduling less critical; focus on queue depth / fairness |

**Also consider:** request locality, real-time deadlines, system mix (batch vs interactive).

---

# 7. Summary Cheat Sheet

| Topic | Key |
|---|---|
| Device mgr | Allocate, control, protect, schedule I/O |
| Driver | Device-specific software |
| Spooling | Queue jobs for slow devices |
| Block vs char | Disk vs keyboard-like |
| DMA | Fast transfer without CPU byte-loop |
| Free space | Bitmap, free list |
| Allocation | Contiguous, linked, indexed |
| Disk sched | FCFS, SSTF, SCAN, C-SCAN, LOOK |

---

# 8. Exam Practice Questions

## Short answers
1. Functions of device management.  
2. What is a device driver?  
3. What is spooling?  
4. Character vs block device.  
5. Contiguous vs linked allocation.  
6. SSTF vs SCAN.  

## Numerical
1. Queue: `82, 170, 43, 140, 24, 16, 190` · Head = `50`  
   Compute total head movement for FCFS, SSTF, SCAN (up direction).  

## Long answers
1. Disk space management techniques.  
2. File allocation methods with diagrams.  
3. Disk scheduling algorithms with example.  
4. How would you choose the “best” disk scheduling method?  

---

**Prev:** [Unit 4](./Unit4-Process-Management.md) · **Assignments:** [Home-Assignments.md](./Home-Assignments.md)
