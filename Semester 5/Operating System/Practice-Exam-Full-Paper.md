# Practice Exam — Operating System

**Course Code:** 006301507  
**Course Name:** Operating System  
**Semester:** 5th Sem | Minor Course  
**Practice Paper for:** MSE / SEE  

**Time:** 3 Hours  
**Max Marks:** 100 (SEE pattern; converted to 50 in scheme)

---

## Instructions

1. Attempt all sections as instructed.  
2. Draw neat diagrams.  
3. Show steps for numerical problems.  
4. Figures to the right indicate marks.  

---

# SECTION A — Remember & Understand  
**(Attempt any TEN)** — 2 marks each = **20**

1. Define Operating System.  
2. What is a kernel?  
3. Single-user vs multi-user OS (two points).  
4. What is batch processing?  
5. Hard RTOS vs Soft RTOS.  
6. List any four file attributes.  
7. Sequential vs direct access (two points).  
8. What is a directory?  
9. Logical address vs physical address.  
10. What is thrashing?  
11. Process vs program.  
12. What is PCB?  
13. What is a semaphore?  
14. List four necessary conditions for deadlock.  
15. What is spooling?  
16. Character device vs block device.  

---

# SECTION B — Understand / Apply  
**(Attempt any SIX)** — 5 marks each = **30**

1. Explain need of an operating system.  
2. Types of OS with advantages and disadvantages (any four types).  
3. Explain file operations supported by OS.  
4. Directory structures: single-level, two-level, tree (diagrams).  
5. Static vs dynamic partitioning.  
6. Explain paging with neat diagram.  
7. Process state transition diagram with explanation.  
8. Explain FCFS and Round Robin scheduling.  
9. Contiguous, linked, and indexed file allocation.  
10. Windows vs Linux comparison (any six points).  

---

# SECTION C — Apply / Analyse  
**(Attempt any FOUR)** — 8 marks each = **32**

1. **Scheduling numerical:**  
   Processes arrive at time 0 with bursts: P1=5, P2=3, P3=8, P4=6.  
   Find average waiting and turnaround time for **SJF** and **RR (q=2)**. Draw Gantt charts.

2. **Page replacement:**  
   Reference string: `7, 0, 1, 2, 0, 3, 0, 4, 2, 3` with **3 frames**.  
   Find number of page faults for **FIFO** and **LRU**.

3. Explain semaphores. How do `wait` and `signal` ensure mutual exclusion?

4. Explain deadlock avoidance using the idea of Banker's Algorithm / safe state.

5. **Disk scheduling:**  
   Requests: `98, 183, 37, 122, 14, 124, 65, 67`; head = `53`.  
   Compute total head movement for **FCFS**, **SSTF**, and **SCAN** (up first).

6. Explain demand paging and steps in handling a page fault.

---

# SECTION D — Evaluate / Create  
**(Attempt any TWO)** — 9 marks each = **18**

1. “SSTF is always better than SCAN.” Justify whether you agree or disagree with examples/criteria (average seek, starvation, fairness).

2. Design a protection scheme for a shared college server file system (students, faculty, admin). Explain permissions/ACL ideas for directories like `/home`, `/exams`, `/public`.

3. A hospital needs an OS style for (a) patient database server, (b) MRI machine controller, (c) reception desktops. Recommend OS type for each with reasons.

---

# Quick Viva Set

1. What is context switching?  
2. Belady’s anomaly?  
3. What is aging in priority scheduling?  
4. Mutex vs counting semaphore?  
5. Why DMA is faster for bulk transfer?  
6. Absolute path vs relative path?  
7. What is external fragmentation?  
8. C-SCAN vs SCAN?  
9. Name two Linux commands for user management.  
10. What is multiprogramming?  

---

# Answer Pointers (brief)

| Area | Remember |
|---|---|
| OS types | Batch, distributed, multitasking, RTOS, mobile — pros/cons |
| Files | Attributes, ops, seq/direct, tree dirs, protection bits |
| Memory | Fragmentation, partitions, paging, demand paging, FIFO/LRU/OPT |
| Process | PCB, states, FCFS/SJF/RR/Priority, semaphores, 4 deadlock conditions |
| Devices | Drivers, spooling, allocation methods, FCFS/SSTF/SCAN/C-SCAN |

---

**Study path:** [Syllabus](./00-Course-Syllabus.md) · [Units](./00-INDEX-README.md) · [Assignments](./Home-Assignments.md)
