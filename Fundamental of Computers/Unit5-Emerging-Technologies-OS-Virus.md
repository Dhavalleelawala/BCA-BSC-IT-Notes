# Unit 5: Emerging Technologies, Operating System & Virus / Online Safety

**Course:** Fundamental of Computers (006301111) — Semester 1  
**Hours:** 15 | **Weightage:** 20%  
**Level:** Beginner  

---

## Table of Contents

1. [Communication Methods & Devices](#1-communication-methods--devices)
2. [Introduction to Operating System](#2-introduction-to-operating-system)
3. [Types of Operating System](#3-types-of-operating-system)
4. [Functions of Operating System](#4-functions-of-operating-system)
5. [Computer Virus & Online Safety](#5-computer-virus--online-safety)
6. [Summary Cheat Sheet](#6-summary-cheat-sheet)
7. [Exam Practice Questions](#7-exam-practice-questions)

---

## Learning Outcomes

- Explain GIS, GPS, CDMA, GSM and common communication devices  
- Describe WiFi, LiFi, Bluetooth, Infrared, Modem, SLM  
- Define OS, list types and functions  
- Understand viruses and safe online practices (CO-3)  

---

# 1. Communication Methods & Devices

Modern computers share data using wired and wireless communication technologies.

## 1.1 GIS — Geographic Information System

- System that captures, stores, analyzes, and displays **geographic/spatial data**  
- Combines maps + data (roads, population, weather, land use)  
- Used in urban planning, disaster management, agriculture, navigation apps  

## 1.2 GPS — Global Positioning System

- Satellite-based system that provides **location, time, and navigation**  
- Receiver calculates position using signals from multiple satellites  
- Used in phones, vehicles, maps, tracking, surveying  

| GIS | GPS |
|---|---|
| Analyzes geographic data / maps | Finds exact location coordinates |
| Software + spatial databases | Satellite navigation system |
| “What is where & why” | “Where am I?” |

## 1.3 GSM and CDMA (syllabus “coma” → CDMA)

### GSM — Global System for Mobile Communications

- Widely used mobile network standard  
- SIM-based identity  
- Supports voice, SMS, mobile data (with generations 2G/3G/… evolving)  

### CDMA — Code Division Multiple Access

- Mobile communication method where multiple users share frequency using unique codes  
- Used by some cellular networks historically  
- Different technical approach from GSM for channel access  

## 1.4 Communication devices / technologies

### Cell phones

- Portable devices for voice, SMS, internet, apps  
- Use cellular networks (GSM/CDMA and modern LTE/5G)  

### Modem

- **Modulator–Demodulator**  
- Converts digital computer signals ↔ analog signals for transmission (classic telephone/cable use)  
- Enables internet connectivity over different media  

### Infrared (IR)

- Short-range wireless using infrared light  
- Older remote controls, old laptop file transfer (IrDA)  
- Needs line-of-sight; short distance  

### Bluetooth

- Short-range wireless radio communication  
- Connects headphones, keyboards, speakers, file transfer, IoT devices  
- Typical range: about 10 meters (varies by class)  

### WiFi

- Wireless LAN technology based on IEEE 802.11 standards  
- Connects devices to router/internet without cables  
- Used in homes, colleges, offices, public hotspots  

### LiFi

- **Light Fidelity** — wireless communication using **light** (LED)  
- Very high speed potential; confined to illuminated area  
- More secure from outside walls; needs light medium  

### SLM — Spatial Light Modulator

- Device that modulates (controls) light in space — amplitude/phase/intensity patterns  
- Used in optics, holography, projectors, advanced optical communication / computing research  
- Related to controlling light for information processing/display  

### Quick comparison: Bluetooth vs WiFi vs LiFi vs IR

| Tech | Medium | Typical use | Range |
|---|---|---|---|
| Infrared | IR light | Remotes, old transfer | Very short, line-of-sight |
| Bluetooth | Radio | Accessories pairing | Short |
| WiFi | Radio | Internet / LAN | Medium (rooms/building) |
| LiFi | Visible/LED light | High-speed optical wireless | Within light area |

---

# 2. Introduction to Operating System

An **Operating System (OS)** is system software that manages computer hardware and software resources and provides services for programs and users.

> **Exam definition:**  
> *An operating system is an interface between the user and computer hardware. It manages resources and controls execution of programs.*

### Examples

- Windows, macOS, Linux, Ubuntu  
- Android, iOS  
- Server OS: Windows Server, UNIX variants  

### Without OS?

User would need to control hardware with complex low-level instructions — impractical for normal use.

---

# 3. Types of Operating System

| Type | Description | Example idea |
|---|---|---|
| **Batch OS** | Jobs grouped and processed in batches without continuous user interaction | Early mainframe batch jobs |
| **Time-Sharing / Multitasking** | Multiple users/tasks share CPU time slices | Modern desktop OS |
| **Multiprogramming** | Multiple programs kept in memory; CPU switches for efficiency | Classic OS concept |
| **Multiprocessing** | Uses two or more CPUs/cores | Dual/quad core systems |
| **Real-Time OS (RTOS)** | Responds within strict time limits | Airbags, medical devices, robots |
| **Distributed OS** | Manages group of independent computers as one | Networked distributed systems |
| **Network OS** | Provides network services/sharing | Server network OS |
| **Mobile OS** | Designed for smartphones/tablets | Android, iOS |
| **Single-user / Multi-user** | One user vs many users | Home PC vs server |

### Single-tasking vs Multitasking

- **Single-tasking:** one program at a time (older systems)  
- **Multitasking:** multiple programs appear to run together  

---

# 4. Functions of Operating System

## 4.1 Process / Program management

- Starts, schedules, pauses, and stops processes  
- CPU scheduling among tasks  

## 4.2 Memory management

- Allocates and frees RAM for programs  
- Keeps track of free/used memory  

## 4.3 File management

- Create, delete, read, write files and folders  
- Organizes data on storage devices  

## 4.4 Device / I/O management

- Controls printers, disks, keyboards via drivers  
- Coordinates input/output requests  

## 4.5 Security and access control

- User authentication (passwords, PINs, biometrics)  
- Permissions and protection of files/resources  

## 4.6 User interface

- **CLI:** Command Line Interface (text commands)  
- **GUI:** Graphical User Interface (windows, icons, mouse)  

## 4.7 Error detection and handling

- Detects hardware/software errors and responds safely  

## 4.8 Networking support (modern OS)

- Manages network connections and sharing protocols  

> **Short exam list:** Process, Memory, File, Device, Security, UI, Job scheduling, Error handling.

---

# 5. Computer Virus & Online Safety

*(Unit title includes Virus; CO-3 emphasizes keeping safe online.)*

## 5.1 What is a Computer Virus?

A **virus** is malicious software that attaches to files/programs and can replicate, spreading to other files or systems, often harming data or performance.

### Related malware (useful awareness)

| Type | Behaviour |
|---|---|
| Virus | Attaches & replicates with host files |
| Worm | Spreads over networks independently |
| Trojan | Disguises as useful software |
| Ransomware | Encrypts files and demands payment |
| Spyware | Secretly steals information |

## 5.2 Symptoms of virus infection

- Sudden slowness  
- Unexpected pop-ups  
- Files missing/corrupted  
- High network/disk activity  
- Programs starting automatically  

## 5.3 Protection measures

1. Install and update **antivirus** software  
2. Keep OS and apps updated  
3. Do not open unknown email attachments  
4. Download only from trusted sources  
5. Use strong passwords + avoid reuse  
6. Take regular backups  
7. Enable firewall  

## 5.4 Keeping safe online (CO-3)

| Practice | Why |
|---|---|
| Strong unique passwords | Prevent account takeover |
| Avoid public WiFi for banking (or use VPN) | Reduce snooping risk |
| Check HTTPS / site authenticity | Avoid phishing sites |
| Think before clicking links | Phishing & malware |
| Limit personal info sharing | Privacy |
| Two-factor authentication (2FA) | Extra login security |
| Update apps/OS | Patch security holes |

### Phishing (short note)

Fraudulent messages/websites trick users into revealing passwords, OTPs, or bank details.

---

# 6. Summary Cheat Sheet

| Topic | Key point |
|---|---|
| GIS | Geographic data system |
| GPS | Satellite positioning |
| GSM / CDMA | Mobile communication standards/methods |
| Modem | Digital ↔ analog conversion for communication |
| Bluetooth | Short-range radio accessory links |
| WiFi | Wireless LAN / internet access |
| LiFi | Data through light |
| IR | Line-of-sight short wireless |
| SLM | Spatial Light Modulator |
| OS | Interface + resource manager |
| OS functions | Process, memory, file, device, security, UI |
| Virus | Malicious self-replicating program |
| Online safety | Updates, antivirus, strong passwords, anti-phishing |

---

# 7. Exam Practice Questions

## A. Short Answer (2–3 marks)

1. What is GPS? What is GIS?  
2. Difference between Bluetooth and WiFi.  
3. What is a modem?  
4. What is LiFi?  
5. Define Operating System. Give examples.  
6. List any four functions of OS.  
7. What is a real-time operating system?  
8. What is a computer virus?  
9. List methods to keep safe online.  
10. Short note on Google-era mobile communication: GSM.  

## B. Long Answer (5–8 marks)

1. Explain different communication methods/devices: GPS, GIS, GSM/CDMA, modem, Bluetooth, WiFi, LiFi, infrared.  
2. Explain types of operating systems.  
3. Explain functions of an operating system in detail.  
4. What is a computer virus? Explain prevention and online safety practices.  

## C. Differentiate

1. GIS vs GPS  
2. WiFi vs LiFi  
3. Bluetooth vs Infrared  
4. GUI vs CLI  
5. Batch OS vs Real-time OS  

---

**Previous:** [Unit 4 — Number Systems](Unit4-Numbering-System-and-Codes.md)  
**Next:** [Practice Exam](Practice-Exam-Full-Paper.md) · [Home Assignments](Home-Assignments.md)
