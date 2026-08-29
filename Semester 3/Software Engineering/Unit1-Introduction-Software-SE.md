# Unit 1: Introduction to Software & Software Engineering

**Course:** Software Engineering (006302305)  
**Hours:** 12 | **Weightage:** 20%  
**COs:** CO-1, CO-2, CO-3  

---

## Learning Outcomes

- Define software and list its characteristics  
- Define Software Engineering  
- Classify types of software with examples  
- Explain why SE is needed  

---

# 1.1 Concepts of Software

## Definition

> **Software** is a collection of programs, procedures, data, and associated documentation that instruct a computer to perform specific tasks.

Software = **Programs + Data + Documentation**

### Examples

- MS Word, Chrome, Android OS, College ERP, Mobile banking app  

### Program vs Software

| Program | Software |
|---|---|
| Single set of instructions | Complete product including many programs |
| May lack docs/support | Includes documentation, configs, support files |
| Smaller scope | Larger, maintainable product |

### Software Product Components

1. **Source / executable code**  
2. **Data structures / databases**  
3. **Documentation** (user + technical)  
4. **Operating procedures**  

---

# 1.2 Software Characteristics

Unlike hardware, software has special properties (Pressman-style points are exam favorites).

## 1) Software is developed or engineered — not manufactured

Hardware is manufactured; software is **designed and coded**. Quality depends on engineering process.

## 2) Software does not “wear out”

Hardware fails due to physical wear.  
Software does not wear out, but it **deteriorates** due to changes, bugs introduced during maintenance, and changing requirements.

```text
Hardware failure curve: bathtub curve (wear out increases)
Software: failures may rise after changes (deterioration)
```

## 3) Most software is custom-built (traditionally)

Though reusable components/libraries exist today, many systems are still built for specific needs. Reuse is increasing (APIs, packages, frameworks).

## 4) Software is flexible / easy to change (logically)

Changes are possible, but uncontrolled changes cause complexity and bugs.

## 5) Software is complex

Even small apps can have many interacting modules, states, and edge cases.

## 6) Software has no spare parts

You cannot replace a “failed chip”; you must fix defects by modifying code.

## 7) High quality depends on process

Requirements, design, coding, testing, and maintenance quality decide product quality.

### Additional useful characteristics

- Portability  
- Reliability  
- Efficiency  
- Usability  
- Maintainability  
- Reusability  
- Interoperability  

---

# 1.3 Software Engineering: Definition

## Definition (IEEE-style)

> **Software Engineering** is the application of a systematic, disciplined, quantifiable approach to the development, operation, and maintenance of software; that is, the application of engineering to software.

### Simple exam definition

> Software Engineering is a structured process of designing, developing, testing, and maintaining software using principles, methods, and tools to produce high-quality, reliable, and cost-effective software.

### Goals of Software Engineering

1. Produce **reliable** software  
2. Deliver within **time and budget**  
3. Meet **user requirements**  
4. Ensure **maintainability**  
5. Improve **productivity** and quality  
6. Manage complexity of large projects  

### Need for Software Engineering

Without SE:

- Unclear requirements  
- Frequent delays and cost overrun  
- Poor quality / many bugs  
- Difficult maintenance  
- Project failure risk  

With SE:

- Clear process models  
- Better planning & documentation  
- Systematic testing  
- Controlled changes  

### Software Crisis (brief)

In earlier decades, projects failed due to:

- Late delivery  
- Over budget  
- Unreliable software  
- Hard to maintain  

Software Engineering evolved as a solution to this crisis.

### Layered Technology View (Pressman)

```text
     Quality Focus
-------------------------
     Process
-------------------------
     Methods
-------------------------
     Tools
```

- **Process:** framework/activities (what steps)  
- **Methods:** how to do RE, design, test  
- **Tools:** CASE tools, IDEs, testing tools  

---

# 1.4 Types of Software

Software can be classified in multiple ways. Learn all common classifications for exams.

---

## A) Based on Application / Function

### 1) System Software

Controls hardware and provides platform for other software.

Examples: Operating Systems (Windows, Linux, Android), Device drivers, Compilers, Utilities

### 2) Application Software

Solves end-user tasks.

Examples: MS Office, Tally, Browser, College management system

### 3) Programming Software / Development Tools

Helps developers create software.

Examples: Compilers, Debuggers, IDEs (Android Studio, VS Code), Editors

### 4) Embedded Software

Runs inside hardware devices with dedicated functions.

Examples: Washing machine controller, car ECU software, microwave firmware

### 5) Web / Internet Software

Runs on browsers/servers over network.

Examples: Gmail web app, e-commerce websites, online banking

### 6) Artificial Intelligence Software

Uses AI techniques (search, ML, expert systems).

Examples: Chatbots, recommendation engines, speech recognition

### 7) Scientific / Engineering Software

Used for calculations, simulation, CAD/CAM.

Examples: MATLAB, AutoCAD, simulation tools

### 8) Business / Enterprise Software

Supports organization processes.

Examples: ERP, CRM, Payroll, Inventory systems

---

## B) Based on Distribution / User Base (Pressman)

### 1) System Software
(as above)

### 2) Application Software
(as above)

### 3) Engineering/Scientific Software

### 4) Embedded Software

### 5) Product-line Software

Reusable family of products with common architecture (e.g., MS Office suite variants)

### 6) Web Applications

### 7) Artificial Intelligence Software

---

## C) Based on Availability / Licensing

| Type | Meaning | Example |
|---|---|---|
| Proprietary | Closed source, paid/licensed | MS Windows, Adobe Photoshop |
| Open Source | Source available, community | Linux, Mozilla Firefox |
| Freeware | Free to use, source may be closed | Many utility apps |
| Shareware | Try before buy | Older trial software model |

---

## D) Based on Development Mode

| Type | Meaning |
|---|---|
| Bespoke / Custom | Built for one client |
| Generic / Packaged | Built for many customers (COTS) |
| Hybrid | Configurable product for many clients |

---

## E) Based on Architecture (useful modern view)

- Standalone desktop software  
- Client–Server software  
- Mobile apps  
- Cloud / SaaS software  

---

# Software Process Overview (Bridge to later units)

Typical high-level activities:

1. Communication / Requirement gathering  
2. Planning  
3. Modeling (Analysis & Design)  
4. Construction (Code + Test)  
5. Deployment / Maintenance  

Models (studied more in Agile unit and general SE): Waterfall, Incremental, Spiral, Agile/Scrum, etc.

---

# Exam Practice Questions — Unit 1

## Short (2–5 marks)

1. Define software. How is it different from a program?  
2. List and explain any four software characteristics.  
3. Why software does not wear out but deteriorates?  
4. Define Software Engineering.  
5. State any five goals/need of Software Engineering.  
6. What is software crisis?  
7. Differentiate system software and application software.  
8. What is embedded software? Give examples.  
9. Explain open source vs proprietary software.  
10. Write Pressman’s layered technology view.  

## Long (8–12 marks)

1. Explain software characteristics in detail with suitable explanation.  
2. Define Software Engineering. Explain need, goals, and layered technology.  
3. Explain various types of software with examples.  
4. Differentiate hardware and software characteristics.  

## Assignment Ideas

1. Collect 10 apps you use daily and classify their software type.  
2. Write one page on “Why student projects fail without SE process.”  

---

# Quick Revision Box

- Software = programs + data + docs  
- Key traits: engineered not manufactured; no wear-out; deteriorates; complex  
- SE = systematic engineering approach to software  
- Types: system, application, embedded, web, AI, scientific, business...  

---

**End of Unit 1**
