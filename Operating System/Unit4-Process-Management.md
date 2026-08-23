# Unit 4: Process Management

**Course:** Operating System (006301507) — Semester 5  
**Hours:** 12 | **Weightage:** 20%  
**Level:** Intermediate  

---

## Table of Contents

1. [Process Management Overview](#1-process-management-overview)
2. [Process Concept](#2-process-concept)
3. [Scheduling & Scheduling Algorithms](#3-scheduling--scheduling-algorithms)
4. [Process Coordination — Semaphores](#4-process-coordination--semaphores)
5. [Deadlocks](#5-deadlocks)
6. [Summary Cheat Sheet](#6-summary-cheat-sheet)
7. [Exam Practice Questions](#7-exam-practice-questions)

---

## Learning Outcomes

- Define process and process states  
- Explain scheduling criteria and algorithms (FCFS, SJF, Priority, Round Robin)  
- Describe semaphores for synchronization  
- Explain deadlock conditions, prevention, avoidance, detection  

---

# 1. Process Management Overview

**Process management** is the OS activity of:
- Creating and deleting processes  
- Scheduling CPU  
- Suspending/resuming processes  
- Providing mechanisms for synchronization and communication  
- Handling deadlocks  

A **process** = program in execution (code + data + stack + registers + PCB).

---

# 2. Process Concept

## 2.1 Process vs Program

| Program | Process |
|---|---|
| Passive file on disk | Active execution instance |
| Passive | Dynamic |
| One program → many processes | Each has own state |

## 2.2 Process Control Block (PCB)

OS stores process info in PCB:

- Process ID (PID)  
- Process state  
- Program counter  
- CPU registers  
- Memory limits / page tables  
- Open files  
- Accounting / priority  

## 2.3 Process states

```
New → Ready → Running → Terminated
              ↑   |
              |   ↓
            Waiting / Blocked
```

| State | Meaning |
|---|---|
| New | Being created |
| Ready | Waiting for CPU |
| Running | Executing on CPU |
| Waiting | Waiting for I/O or event |
| Terminated | Finished |

## 2.4 Context switch
- Save state of old process; load state of new process  
- Pure overhead — no useful work during switch  

## 2.5 Process creation / termination
- Parent creates child (`fork` in Unix)  
- Termination: normal exit, error, killed by parent/OS  

---

# 3. Scheduling & Scheduling Algorithms

**CPU Scheduler** selects process from ready queue.

### Scheduling levels
- Long-term (job scheduler) — which jobs enter system  
- Short-term (CPU scheduler) — which ready process runs next  
- Medium-term — swap in/out  

### Scheduling criteria
1. CPU utilization  
2. Throughput (jobs/time)  
3. Turnaround time  
4. Waiting time  
5. Response time  
6. Fairness  

### Preemptive vs Non-preemptive
- **Non-preemptive:** process runs until wait/finish  
- **Preemptive:** OS can interrupt and switch  

---

## 3.1 FCFS (First Come First Served)

- Non-preemptive  
- Queue order  

**Example**

| Process | Burst |
|---|---|
| P1 | 24 |
| P2 | 3 |
| P3 | 3 |

Arrival all at 0: Gantt `P1(24) | P2(3) | P3(3)`  
Waiting: P1=0, P2=24, P3=27 → Avg wait = 17  

**+** Simple  
**−** Convoy effect (short jobs wait behind long)

---

## 3.2 SJF (Shortest Job First)

- Select smallest burst next  
- Optimal average waiting time (known bursts)  
- Non-preemptive SJF / Preemptive SRTF (Shortest Remaining Time First)

**−** Starvation of long jobs; burst prediction hard  

---

## 3.3 Priority Scheduling

- Each process has priority; highest runs first  
- Can be preemptive or non-preemptive  
**−** Starvation → solved by **aging** (raise priority over time)

---

## 3.4 Round Robin (RR)

- Preemptive; each process gets **time quantum (q)**  
- After q, process goes to ready queue tail  

**+** Fair; good response for interactive  
**−** Context switches if q too small; FCFS-like if q too large  

### Tip for numericals
1. Draw Gantt chart  
2. Find completion time  
3. Turnaround = Completion − Arrival  
4. Waiting = Turnaround − Burst  

---

# 4. Process Coordination — Semaphores

Processes may share data → need **synchronization** to avoid race conditions.

### Critical section
Code segment accessing shared resource; only one process should execute it at a time (**mutual exclusion**).

## Semaphore
Integer variable accessed only via atomic operations:

| Operation | Meaning |
|---|---|
| `wait(S)` / `P(S)` | while S ≤ 0 wait; S = S − 1 |
| `signal(S)` / `V(S)` | S = S + 1 |

### Types
| Type | Use |
|---|---|
| Binary semaphore (mutex) | 0 or 1 — locking |
| Counting semaphore | Resource count (e.g., 5 printers) |

### Classic problems (names to know)
- Producer–Consumer (bounded buffer)  
- Readers–Writers  
- Dining Philosophers  

### Mutex vs Semaphore (exam)
- Mutex: locking; usually ownership  
- Semaphore: signaling + locking; counting possible  

---

# 5. Deadlocks

**Deadlock:** set of processes waiting forever for resources held by each other.

## 5.1 Four necessary conditions (Coffman)
1. **Mutual exclusion** — resource not shareable  
2. **Hold and wait** — hold one resource, wait for another  
3. **No preemption** — resource released voluntarily  
4. **Circular wait** — circular chain of waiting  

All four must hold for deadlock.

## 5.2 Resource allocation graph
- Processes & resources as nodes  
- Request / assignment edges  
- Cycle may indicate deadlock (with single instances)

## 5.3 Handling deadlocks

| Method | Idea |
|---|---|
| **Ignore** | Ostrich approach (used sometimes in practice) |
| **Prevention** | Break one of 4 conditions |
| **Avoidance** | Banker's Algorithm — safe state only |
| **Detection & recovery** | Detect cycle; kill/rollback processes |

### Prevention ideas
- No hold-and-wait: request all at once  
- Allow preemption  
- Impose ordering on resource types (break circular wait)

### Banker's Algorithm (avoidance idea)
- System grants request only if resulting state is **safe**  
- Needs max claim of each process in advance  

### Recovery
- Process termination  
- Resource preemption  

---

# 6. Summary Cheat Sheet

| Topic | Key |
|---|---|
| Process | Program in execution + PCB |
| States | New, Ready, Running, Waiting, Terminated |
| FCFS | First come; convoy effect |
| SJF | Shortest burst; optimal avg wait |
| Priority | Highest first; aging vs starvation |
| RR | Time quantum; fair |
| Semaphore | wait/signal for sync |
| Deadlock | 4 conditions; prevent/avoid/detect |

---

# 7. Exam Practice Questions

## Short answers
1. Process vs program.  
2. What is PCB?  
3. Draw process state diagram.  
4. Preemptive vs non-preemptive scheduling.  
5. What is a semaphore?  
6. Four conditions for deadlock.  

## Numerical
1. Processes bursts 5, 3, 8, 6 — compute avg waiting for FCFS and SJF (all arrive 0).  
2. RR with q=2 for bursts 5, 3, 1, 6 — draw Gantt and avg turnaround.  

## Long answers
1. Scheduling algorithms with examples.  
2. Semaphores and critical section.  
3. Deadlock prevention vs avoidance vs detection.  
4. Explain Banker's Algorithm concept.  

---

**Prev:** [Unit 3](./Unit3-Memory-Management.md) · **Next:** [Unit 5 — Device Management](./Unit5-Device-Management.md)
