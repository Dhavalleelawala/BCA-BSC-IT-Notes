# Unit 1: Operating System Concepts

**Course:** Operating System (006301507) — Semester 5  
**Hours:** 12 | **Weightage:** 20%  
**Level:** Beginner  

---

## Table of Contents

1. [Evolution & History of OS](#1-evolution--history-of-os)
2. [Need of an Operating System](#2-need-of-an-operating-system)
3. [Single User & Multi User OS](#3-single-user--multi-user-os)
4. [Types of OS — Advantages & Disadvantages](#4-types-of-os--advantages--disadvantages)
5. [Batch OS & Distributed OS](#5-batch-os--distributed-os)
6. [Multi-Tasking OS](#6-multi-tasking-os)
7. [Real-Time OS & Mobile OS](#7-real-time-os--mobile-os)
8. [Elements of an Operating System](#8-elements-of-an-operating-system)
9. [Windows vs Linux (CO3 support)](#9-windows-vs-linux-co3-support)
10. [Summary Cheat Sheet](#10-summary-cheat-sheet)
11. [Exam Practice Questions](#11-exam-practice-questions)

---

## Learning Outcomes

- Explain evolution and need of OS  
- Compare single-user vs multi-user systems  
- Classify OS types with pros/cons  
- List main elements/services of an OS  
- Differentiate Windows and Linux at a basic level  

---

# 1. Evolution & History of OS

An **Operating System (OS)** is system software that manages hardware and software resources and provides services to programs and users.

### Generations (brief history)

| Era | Approx. period | Key idea | Examples |
|---|---|---|---|
| 0 / Early | 1940s–1950s | No OS; manual machine operation | ENIAC-era machines |
| 1 | 1950s–1960s | Batch processing | IBM early batch systems |
| 2 | 1960s–1970s | Multiprogramming, time-sharing | MULTICS, UNIX beginnings |
| 3 | 1970s–1980s | Personal computers, GUIs emerge | MS-DOS, early Windows, Mac OS |
| 4 | 1990s–2000s | Networked / distributed / GUI mature | Windows NT/XP, Linux, macOS |
| 5 | 2000s–now | Mobile, cloud, virtualization, RTOS growth | Android, iOS, Linux servers, cloud OS services |

### Evolution path (simple)

```
No OS → Batch → Multiprogramming → Time-sharing
     → Personal / GUI → Networked / Distributed
     → Mobile / Cloud / Real-time
```

---

# 2. Need of an Operating System

Without an OS, every program would need to:
- Talk directly to hardware  
- Manage memory itself  
- Handle I/O devices  
- Avoid conflicts with other programs  

### Why OS is needed

| Need | Explanation |
|---|---|
| Hardware abstraction | Hide complex hardware details from users/apps |
| Resource management | CPU, memory, disk, devices shared fairly |
| Convenience | Easy interface (GUI/CLI) |
| Efficiency | Better utilization of hardware |
| Security & protection | Users/files/processes protected |
| Multitasking support | Run many programs “together” |

**Role of OS:**  
**User ↔ Application ↔ Operating System ↔ Hardware**

---

# 3. Single User & Multi User OS

| Point | Single User OS | Multi User OS |
|---|---|---|
| Users at a time | One | Many (concurrent/logins) |
| Resource sharing | Limited | Strong sharing & protection |
| Security needs | Basic | User accounts, permissions |
| Examples | MS-DOS, early Windows (home use feel) | Linux, UNIX, Windows Server |
| Cost / complexity | Lower | Higher |

> Modern desktop Windows is multi-tasking and can support multiple accounts; true multi-user systems emphasize concurrent remote/local sessions with strong isolation (Linux/UNIX/Server).

---

# 4. Types of OS — Advantages & Disadvantages

Common classification:

1. Batch OS  
2. Multiprogramming / Multitasking OS  
3. Time-sharing OS  
4. Distributed OS  
5. Network OS  
6. Real-time OS  
7. Mobile OS  
8. Embedded OS  

### Quick comparison table

| Type | Advantage | Disadvantage |
|---|---|---|
| Batch | Good for large jobs, less idle CPU | No interaction; long turnaround |
| Multitasking | User productivity; better CPU use | Complexity; possible slowdown if overloaded |
| Time-sharing | Interactive; many users | Needs fast switching; security issues |
| Distributed | Resource sharing; reliability | Network dependency; complex design |
| Real-time | Predictable response | Costly; limited general features |
| Mobile | Portable; app ecosystem | Battery/resource limits |
| Network OS | Share printers/files over LAN | Server dependency |

---

# 5. Batch OS & Distributed OS

## 5.1 Batch Operating System

- Jobs with similar needs collected into a **batch**  
- Operator submits batch to computer  
- No direct user interaction while job runs  
- Output produced later  

**Advantages:** Efficient for repetitive jobs; reduces setup time  
**Disadvantages:** Debugging hard; no interactivity; long wait  

**Example use:** Payroll processing, large scientific calculations (classical model)

## 5.2 Distributed Operating System

- Multiple computers connected by network act as **one system**  
- Resources (CPU, memory, files) shared  
- User may not know which machine runs the job  

**Advantages:** Scalability, resource sharing, fault tolerance  
**Disadvantages:** Complex OS design, network delays, security  

**Related:** Network OS focuses more on sharing over network; Distributed OS aims for a single-system image.

---

# 6. Multi-Tasking OS

**Multitasking** = OS can keep more than one process in memory and switch CPU among them.

### Types

| Type | Meaning |
|---|---|
| Cooperative | Process yields CPU voluntarily |
| Preemptive | OS forcibly switches (time slice / priority) |

### Benefits
- Run browser + editor + music together  
- Better CPU utilization  
- Faster perceived response  

### Challenges
- Context switching overhead  
- Synchronization between processes  
- Fair scheduling needed  

**Examples:** Windows, Linux, macOS, Android  

---

# 7. Real-Time OS & Mobile OS

## 7.1 Real-Time OS (RTOS)

Must respond within a **strict time limit**.

| Type | Requirement |
|---|---|
| Hard RTOS | Missed deadline = system failure (airbags, pacemakers) |
| Soft RTOS | Missed deadline = degraded quality (multimedia streaming) |

**Advantages:** Predictability, reliability for critical tasks  
**Disadvantages:** Limited multitasking freedom; specialized; cost  

**Examples:** FreeRTOS, VxWorks, QNX  

## 7.2 Mobile OS

Designed for smartphones/tablets with touch UI, power saving, app stores.

| Feature | Importance |
|---|---|
| Battery management | Critical |
| Touch / sensors | Camera, GPS, accelerometer |
| App sandboxing | Security |
| Connectivity | 4G/5G, Wi-Fi, Bluetooth |

**Examples:** Android, iOS  
**Advantages:** Portability, rich apps  
**Disadvantages:** Limited resources, security threats via apps  

---

# 8. Elements of an Operating System

Main components / elements:

### 8.1 Kernel
- Core of OS  
- Process, memory, device, file management  
- System call interface  

### 8.2 Shell / User Interface
- CLI (Command Line) — e.g., Bash, PowerShell, CMD  
- GUI — windows, icons, menus  

### 8.3 System programs / utilities
- File managers, editors, installers, device tools  

### 8.4 File system
- Organizes data on storage  

### Typical OS services
1. Program execution  
2. I/O operations  
3. File system manipulation  
4. Communication  
5. Error detection  
6. Resource allocation  
7. Accounting  
8. Protection & security  

```
+---------------------------+
|   User Applications       |
+---------------------------+
|   System Utilities/UI     |
+---------------------------+
|   Kernel (core services)  |
+---------------------------+
|   Hardware                |
+---------------------------+
```

---

# 9. Windows vs Linux (CO3 support)

| Feature | Windows | Linux |
|---|---|---|
| License | Mostly proprietary | Mostly open source |
| Cost | License often paid | Distros often free |
| UI | Strong GUI focus | GUI + powerful CLI |
| Kernel | Windows NT kernel | Monolithic Linux kernel |
| File structure | Drives `C:\`, `D:\` | Single tree `/` |
| Users | GUI account mgmt | `useradd`, `passwd`, groups |
| Software install | `.exe` / Microsoft Store | `apt`, `yum`, packages |
| Popular use | Desktop, office | Servers, developers, embedded |
| Customization | Moderate | Very high |
| Stability (servers) | Good | Excellent reputation |

### Linux workstation basics (CO4 intro)
- Download distro (Ubuntu/Fedora) → create bootable USB → install  
- Create admin user during setup  
- Manage users: `sudo adduser name`, `passwd`, `usermod`, `userdel`  
- Update system: `sudo apt update && sudo apt upgrade`  

---

# 10. Summary Cheat Sheet

| Topic | One-line |
|---|---|
| OS | Manager of hardware + provider of services |
| Need | Convenience, efficiency, protection, sharing |
| Batch | Jobs grouped; no interaction |
| Distributed | Many machines, one system feel |
| Multitasking | Multiple processes share CPU |
| RTOS | Deadline-driven |
| Mobile OS | Portable, power-aware |
| Kernel | Heart of OS |
| Shell | User command interface |

---

# 11. Exam Practice Questions

## Short answers
1. Define Operating System.  
2. Need of an OS (any four points).  
3. Single-user vs multi-user OS.  
4. Hard RTOS vs Soft RTOS.  
5. What is a kernel?  
6. Any four OS services.  
7. Any four differences: Windows vs Linux.  

## Long answers
1. Explain evolution/history of operating systems.  
2. Types of OS with advantages and disadvantages.  
3. Batch vs Distributed OS.  
4. Elements of an operating system with diagram.  
5. Multitasking OS — types, advantages, challenges.  

---

**Next:** [Unit 2 — File System](./Unit2-File-System-and-File-Management.md)
