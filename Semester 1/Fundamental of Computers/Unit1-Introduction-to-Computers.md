# Unit 1: Introduction to Computers

**Course:** Fundamental of Computers (006301111) — Semester 1  
**Hours:** 10 | **Weightage:** 20%  
**Level:** Beginner  

---

## Table of Contents

1. [Basics of Computers](#1-basics-of-computers)
2. [What is a Computer?](#2-what-is-a-computer)
3. [Characteristics of Computer](#3-characteristics-of-computer)
4. [Data Processing Cycle](#4-data-processing-cycle)
5. [History and Generations of Computers](#5-history-and-generations-of-computers)
6. [Functional Units — ALU, CU, Memory & Secondary Storage](#6-functional-units--alu-cu-memory--secondary-storage)
7. [Summary Cheat Sheet](#7-summary-cheat-sheet)
8. [Exam Practice Questions](#8-exam-practice-questions)

---

## Learning Outcomes

- Define a computer and list its characteristics  
- Explain the data processing cycle  
- Describe five generations of computers  
- Explain ALU, Control Unit, internal memory, and secondary storage  

---

# 1. Basics of Computers

We live in a **digital world** where computers process data into useful information for education, business, banking, healthcare, entertainment, and communication.

### Basic terms

| Term | Meaning |
|---|---|
| **Data** | Raw facts and figures (e.g., 85, “Asha”, 12-01-2005) |
| **Information** | Processed, meaningful data (e.g., “Asha scored 85 — Pass”) |
| **Hardware** | Physical parts (keyboard, CPU, monitor) |
| **Software** | Programs and instructions |
| **Firmware** | Software embedded in hardware (BIOS/UEFI) |

---

# 2. What is a Computer?

> **Definition (exam-ready):**  
> A **computer** is an electronic device that accepts data (input), processes it according to instructions (program), and produces useful information (output). It can also store data for future use.

### Simple block diagram

```
    INPUT  --->  PROCESS (CPU)  --->  OUTPUT
                     ↑
                  MEMORY / STORAGE
```

### Examples of computers

- Desktop PC, Laptop  
- Smartphone, Tablet  
- Supercomputer, Server  
- Embedded computers (washing machine, car ECU)  

---

# 3. Characteristics of Computer

| Characteristic | Meaning |
|---|---|
| **Speed** | Performs millions/billions of operations per second |
| **Accuracy** | Results are highly accurate if input & program are correct (GIGO) |
| **Diligence** | Does not get tired; same accuracy for long hours |
| **Storage** | Can store huge amounts of data |
| **Versatility** | Same computer can do many different tasks |
| **Automation** | Once programmed, can run with little human intervention |
| **No IQ / No feelings** | Cannot think creatively on its own (traditional view) |

> **GIGO:** Garbage In → Garbage Out — wrong input gives wrong output.

### Limitations

1. Cannot think / decide like humans (without AI systems)  
2. Needs instructions (programs)  
3. Dependent on electricity  
4. Can fail due to hardware/software faults  
5. Security risks (viruses, hacking)  

---

# 4. Data Processing Cycle

**Data Processing Cycle** = steps to convert data into information.

```
DATA  →  INPUT  →  PROCESS  →  OUTPUT (INFORMATION)
                      ↕
                   STORAGE
```

| Stage | Description | Example |
|---|---|---|
| **Input** | Enter raw data | Type student marks |
| **Process** | CPU calculates / compares | Compute percentage |
| **Output** | Show result | Display “Pass – 78%” |
| **Storage** | Save for later | Save result in file/DB |

### IPO cycle (Input–Process–Output)

Also called **IPO cycle**. Storage may occur at input, during process, or after output.

---

# 5. History and Generations of Computers

Computers evolved through **five generations** based mainly on technology used.

## Generation comparison table

| Generation | Period (approx.) | Technology | Examples / Notes |
|---|---|---|---|
| **1st** | 1940–1956 | Vacuum tubes | ENIAC, UNIVAC; huge, hot, slow, machine language |
| **2nd** | 1956–1963 | Transistors | Smaller, faster, more reliable; assembly language |
| **3rd** | 1964–1971 | Integrated Circuits (ICs) | Still smaller; keyboards, monitors; high-level languages |
| **4th** | 1971–Present | Microprocessors (VLSI) | PCs, laptops; GUI; networks; C, Java, Python |
| **5th** | Present & beyond | ULSI, AI, parallel processing | AI, ML, NLP, robotics, quantum research |

### First Generation

- Vacuum tubes for circuitry  
- Magnetic drums for memory  
- Very large rooms, high power, lots of heat  
- Punched cards / paper tape input  

### Second Generation

- Transistors replaced vacuum tubes  
- Magnetic core memory  
- Assembly language & early high-level languages (FORTRAN, COBOL)  

### Third Generation

- ICs (many transistors on one chip)  
- Keyboards and monitors common  
- Operating systems started becoming important  

### Fourth Generation

- Microprocessor = entire CPU on one chip  
- Personal computers (PC)  
- GUI, mouse, internet era  

### Fifth Generation

- Based on **Artificial Intelligence** concepts  
- Voice recognition, expert systems, robotics  
- Parallel processing, advanced networking  
- Focus: make computers learn and help decisions  

> **Exam tip:** Remember technology keyword for each generation: Tube → Transistor → IC → Microprocessor → AI/ULSI.

---

# 6. Functional Units — ALU, CU, Memory & Secondary Storage

A computer system has:

1. **Input Unit**  
2. **Central Processing Unit (CPU)**  
3. **Output Unit**  
4. **Memory / Storage**

```
┌─────────────────────────────────────┐
│                 CPU                 │
│  ┌─────────┐        ┌────────────┐  │
│  │   ALU   │        │ Control    │  │
│  │         │        │ Unit (CU)  │  │
│  └─────────┘        └────────────┘  │
│           Internal Memory (Registers/Cache/RAM interface) │
└─────────────────────────────────────┘
        ↑                         ↓
   Input Devices            Output Devices
        ↕
 Secondary Storage (HDD, SSD, USB, Optical...)
```

## 6.1 Arithmetic & Logic Unit (ALU)

**ALU** performs:

- **Arithmetic operations:** +, −, ×, ÷  
- **Logic operations:** AND, OR, NOT, comparisons (`=`, `>`, `<`)  

Example: calculating total marks, checking if marks ≥ 40.

## 6.2 Control Unit (CU)

**Control Unit** is the “manager” of the computer.

Functions:

1. Fetches instructions from memory  
2. Decodes instructions  
3. Controls and coordinates ALU, memory, I/O  
4. Does **not** process data itself — only directs the process  

## 6.3 Internal Memory (Primary / Main Memory)

| Type | Nature | Role |
|---|---|---|
| **RAM** | Volatile | Temporary working memory; programs currently running |
| **ROM** | Non-volatile | Permanent instructions (boot/firmware) |
| **Cache** | Very fast | Stores frequently used data/instructions near CPU |
| **Registers** | Fastest | Tiny storage inside CPU |

> **Volatile** = contents lost when power is off (RAM).  
> **Non-volatile** = contents remain (ROM, HDD, SSD).

## 6.4 Secondary Storage Devices (overview)

Used for **permanent / long-term** storage of large data.

Examples:

- Hard Disk Drive (HDD)  
- Solid State Drive (SSD)  
- USB flash drive  
- Optical discs (CD/DVD/Blu-ray)  
- Memory cards  
- Magnetic tape (backup)  

*(Detailed storage is also covered with Unit 2 syllabus storage topics.)*

### CPU = ALU + CU (+ registers)

> **Exam definition:**  
> *CPU is the brain of the computer. It consists mainly of ALU and Control Unit. ALU processes data; CU controls the operations.*

---

# 7. Summary Cheat Sheet

| Topic | Key point |
|---|---|
| Computer | Electronic device: Input → Process → Output + Store |
| Characteristics | Speed, Accuracy, Diligence, Storage, Versatility, Automation |
| Data cycle | Data → Process → Information |
| Gen 1–5 | Tube, Transistor, IC, Microprocessor, AI |
| ALU | Arithmetic + Logic |
| CU | Controls & coordinates |
| Internal memory | RAM, ROM, Cache, Registers |
| Secondary storage | HDD, SSD, USB, Optical, Tape |

---

# 8. Exam Practice Questions

## A. Short Answer (2–3 marks)

1. Define computer.  
2. List any five characteristics of computers.  
3. What is GIGO?  
4. Explain data processing cycle.  
5. Difference between data and information.  
6. What is ALU? What is CU?  
7. Differentiate RAM and ROM.  
8. Name five generations with their main technology.  

## B. Long Answer (5–8 marks)

1. Explain characteristics and limitations of computers.  
2. Describe all five generations of computers in detail.  
3. Explain functional units of a computer with a neat diagram.  
4. Explain IPO / data processing cycle with example.  

## C. Differentiate

1. Hardware vs Software  
2. Primary memory vs Secondary storage  
3. ALU vs CU  
4. 1st generation vs 4th generation computers  

---

**Next:** [Unit 2 — Input Devices and Storage](Unit2-Input-Devices-and-Storage.md)
