# Unit 1: Concepts of Mobile Computing & Introduction to Android

**Course:** Mobile Application Development – 1 (006302301)  
**Semester:** 3rd Sem — BCA / B.Sc. IT  
**Hours:** 6 | **Weightage:** 20%  
**COs covered:** CO1, CO2  

---

## Learning Outcomes

- Explain mobile computing and wireless network basics  
- Understand multiplexing, modulation, spectrum, Bluetooth, WAP, mobile agents  
- Explain Android history, features, API framework  
- Draw and describe Android Software Stack / Architecture  

---

# 1.1 Fundamentals of Mobile Computing

## Definition

> **Mobile Computing** is the ability to use computing devices (phones, tablets, laptops) to access data and services while moving, using wireless communication.

### Characteristics

1. **Portability** — device can be carried anywhere  
2. **Wireless connectivity** — Wi-Fi, mobile data, Bluetooth  
3. **Mobility** — user can move during use  
4. **Location awareness** — GPS / network-based location  
5. **Limited resources** — battery, screen size, memory  

### Applications

- Mobile banking / UPI  
- WhatsApp, Maps, food delivery apps  
- Online learning apps  
- IoT and smart devices  

### Mobile Computing vs Desktop Computing

| Point | Mobile | Desktop |
|---|---|---|
| Power | Battery limited | Continuous power |
| Screen | Small | Large |
| Network | Often wireless / changing | Usually stable wired/Wi-Fi |
| Input | Touch / voice | Keyboard / mouse |
| Context | Location & mobility matter | Mostly stationary |

---

# 1.2 Fixed and Wireless Networks

## Fixed (Wired) Network

Devices connected using physical cables (fiber, Ethernet).

**Examples:** LAN in computer lab, wired broadband  

**Advantages:** High speed, stable, secure  
**Disadvantages:** No mobility, costly cabling  

## Wireless Network

Data transmitted through air using radio waves / IR — no physical cable between devices.

**Examples:** Wi-Fi, Mobile 4G/5G, Bluetooth, Infrared (old)

| Type | Range | Example |
|---|---|---|
| WPAN | Very short | Bluetooth |
| WLAN | Short (home/office) | Wi-Fi |
| WMAN | City area | WiMAX |
| WWAN | Large / national | Mobile networks |

### Comparison

| Point | Fixed | Wireless |
|---|---|---|
| Mobility | No | Yes |
| Installation | Cables needed | Easier |
| Interference | Low | Possible |
| Security | Generally stronger | Needs encryption |

---

# 1.3 Multiplexing and Modulation

## Multiplexing

> Technique of combining multiple signals and sending them over a **shared** communication channel.

### Types (basic)

1. **FDM (Frequency Division Multiplexing)** — different frequencies  
2. **TDM (Time Division Multiplexing)** — different time slots  
3. **CDM (Code Division Multiplexing)** — different codes  

**Why needed?** Efficient use of limited channel capacity.

## Modulation

> Process of varying a carrier signal to carry information (voice/data).

### Common types

1. **AM** — Amplitude Modulation  
2. **FM** — Frequency Modulation  
3. **PM** — Phase Modulation  
4. Digital: ASK, FSK, PSK (intro level)

**Why needed?** To transmit baseband signal over long distance / wireless medium effectively.

---

# 1.4 Spectrum and Bluetooth Technology

## Spectrum

> **Radio Spectrum** is the range of electromagnetic frequencies used for wireless communication.

- Managed by government authorities  
- Different bands for FM radio, Wi-Fi, mobile, Bluetooth  
- Spectrum is a **limited resource**  

## Bluetooth

> Short-range wireless technology for exchanging data between devices (WPAN).

| Point | Detail |
|---|---|
| Typical range | ~10 meters (class dependent) |
| Use cases | Headsets, file share, IoT, car audio |
| Power | Low power consumption |
| Pairing | Devices connect after authentication |

### Bluetooth features (exam points)

1. Cable replacement technology  
2. Low cost and low power  
3. Ad-hoc connectivity  
4. Supports voice and data  

---

# 1.5 Wireless Application Protocol (WAP)

> **WAP** is a protocol suite that allows mobile devices to access internet services (especially older mobile web).

### Goals of WAP

- Bring web content to mobile phones  
- Work with limited bandwidth and small screens  
- Provide standard for mobile internet apps (historically)

### WAP Architecture layers (overview)

1. Application Layer (WML / WAE)  
2. Session Layer  
3. Transaction Layer  
4. Security Layer (WTLS)  
5. Transport Layer  

> Today apps use HTTP/HTTPS heavily; WAP is important historically and for exams.

---

# 1.6 Mobile Agents

> A **Mobile Agent** is a software program that can move from one computer/network node to another and execute tasks autonomously on behalf of a user.

### Features

1. Autonomy  
2. Mobility  
3. Ability to carry code + state  
4. Reduces continuous network connection need  

### Examples / Uses

- Distributed information search  
- Network management  
- E-commerce tasks  
- Load sharing  

---

# 1.7 Introduction to Android

> **Android** is a Linux-based open-source mobile operating system developed mainly for smartphones and tablets, now also used in TVs, wearables, and cars.

Owned/led by **Google** (Open Handset Alliance originally).

### Why Android is popular

1. Open source  
2. Large app ecosystem (Play Store)  
3. Wide device support  
4. Strong developer tools (Android Studio)  
5. Java/Kotlin based app development  

---

# 1.8 History, Concepts and Features of Android

## Brief History

| Version / Milestone | Note |
|---|---|
| 2003 | Android Inc. founded |
| 2005 | Google acquires Android |
| 2008 | First Android phone (T-Mobile G1) / Android 1.0 |
| Later | Cupcake, Donut, Eclair... to modern versions (Pie, 10, 11, 12...) |
| Naming | Early versions used dessert names |

## Features of Android

1. Beautiful / customizable UI  
2. Connectivity: Wi-Fi, Bluetooth, Cellular, NFC  
3. Storage: SQLite, files, shared preferences  
4. Multi-tasking  
5. Notifications  
6. Google services integration  
7. Endless apps via Play Store  
8. Open-source flexibility for OEMs  

---

# 1.9 Concepts of API Framework

> **API (Application Programming Interface)** allows apps to use OS features without knowing low-level details.

### Android API Level

Each Android version has an **API level** number.

Example idea:

- App declares `minSdkVersion`, `targetSdkVersion`  
- Ensures compatibility with devices  

### Application Framework APIs provide

- Activity Manager  
- Window Manager  
- Content Providers  
- View System  
- Notification Manager  
- Package Manager  
- Resource Manager  
- Telephony / Location managers (as applicable)

Developers call these APIs from Java/Kotlin code.

---

# 1.10 Android Architecture (Software Stack)

Android is layered. **Draw this in exams.**

```
+--------------------------------------+
|     Applications (Apps)              |  ← Camera, Home, Your App
+--------------------------------------+
|     Application Framework            |  ← Activity Manager, Views...
+--------------------------------------+
|  Native Libraries  |  Android Runtime |  ← libc, WebKit, OpenGL | ART/DVM
+--------------------------------------+
|     Linux Kernel                     |  ← Drivers, Power, Process mgmt
+--------------------------------------+
```

---

# 1.11 Linux Kernel

Bottom layer of Android.

### Responsibilities

1. Hardware drivers (display, camera, keypad, Wi-Fi, flash memory, binder IPC, audio, power)  
2. Process management  
3. Memory management  
4. Security / permissions foundation  
5. Power management  

Apps do **not** talk to kernel directly; they use frameworks/libraries.

---

# 1.12 Native Libraries and Android Runtime (Dalvik VM)

## Native Libraries

Written mostly in C/C++. Examples:

| Library | Use |
|---|---|
| Surface Manager | Display composition |
| Media Framework | Audio/video codecs |
| SQLite | Database |
| FreeType | Font rendering |
| WebKit | Browser engine (historically) |
| OpenGL ES | Graphics |
| libc | Standard C library |

## Android Runtime

Executes application code.

### Dalvik Virtual Machine (DVM) — exam focus

> Dalvik was Android’s process virtual machine that executed `.dex` (Dalvik Executable) files.

Points:

1. Designed for low memory/CPU mobile devices  
2. Uses DEX bytecode (not standard JVM class packing the same way)  
3. Every app ran in its own process/VM instance  
4. Later replaced/upgraded path → **ART (Android Runtime)** on modern Android  

> For this syllabus: understand DVM concept + that apps run in runtime environment on top of libraries/kernel.

---

# 1.13 Application Framework

Layer that provides high-level services to apps.

### Major components

1. **Activity Manager** — lifecycle of activities/apps  
2. **Window Manager** — windows and surfaces  
3. **Content Providers** — share data between apps  
4. **View System** — UI building blocks (buttons, lists, etc.)  
5. **Notification Manager** — status bar notifications  
6. **Package Manager** — installed apps info  
7. **Resource Manager** — access layouts, strings, images  
8. **Telephony Manager** — call/network info  

---

# 1.14 Applications Layer

Top layer: preinstalled + user-installed apps.

Examples: Home, Contacts, Dialer, Browser, Settings, WhatsApp, your “Hello World” app.

Apps are built using Application Framework APIs and run on Android Runtime.

---

# Lab Link (from practical list)

Practical related to Unit 1 themes:

1. Install Android Studio / environment and create Hello World  
2. App showing current date and time  

(Detailed steps in `Lab-Practicals-Manual.md`)

---

# Exam Practice Questions — Unit 1

## Short (2–5 marks)

1. Define Mobile Computing. List four characteristics.  
2. Differentiate fixed and wireless networks.  
3. What is multiplexing? Name its types.  
4. What is modulation? Why is it needed?  
5. Explain Bluetooth technology features.  
6. What is WAP?  
7. What are Mobile Agents?  
8. Define Android. List five features.  
9. What is API level in Android?  
10. Explain Dalvik Virtual Machine.  
11. Write any four native libraries of Android.  
12. List layers of Android architecture.  

## Long (8–12 marks)

1. Explain Mobile Computing with fixed vs wireless networks, multiplexing, and modulation.  
2. Explain Bluetooth, Spectrum, WAP, and Mobile Agents.  
3. Explain Android history, features, and API framework concepts.  
4. Explain Android Architecture (Software Stack) with neat diagram: Kernel, Libraries, Runtime, Framework, Applications.  

## Viva

1. Why is spectrum limited?  
2. Is Dalvik still used on newest phones? (ART is modern; DVM is syllabus history/concept)  
3. Which layer provides Activity Manager?  

---

# Quick Revision Box

- Mobile Computing = computing + wireless + mobility  
- Multiplexing = share channel; Modulation = prepare signal for transmission  
- Bluetooth = short-range WPAN  
- Android stack = Apps → Framework → Libraries + Runtime → Linux Kernel  
- DVM executes DEX for apps (classic Android runtime concept)  

---

**End of Unit 1**
