# Unit 4: System Design (UML, DFD & Modular Design)

**Course:** Software Engineering (006302305)  
**Hours:** 12 | **Weightage:** 20%  
**COs:** CO-1, CO-4  

---

## Learning Outcomes

- Draw Use Case and Class diagrams (UML)  
- Draw DFDs and prepare Data Dictionary & Process Specifications  
- Explain design model, principles/concepts  
- Explain functional independence and modular design effectiveness  

---

# 4.1 UML (Class Diagram, Use Case)

## What is UML?

> **UML (Unified Modeling Language)** is a standard visual language for modeling structure and behavior of software systems.

Used mainly in object-oriented analysis and design.

---

## A) Use Case Diagram

> Shows **interactions between actors and the system** to achieve goals.

### Components

| Element | Meaning |
|---|---|
| Actor | External user/system role (stick figure) |
| Use Case | Functionality (oval) |
| System boundary | Box around use cases |
| Associations | Lines connecting actors and use cases |
| Include | Mandatory reusable behavior (`<<include>>`) |
| Extend | Optional/conditional behavior (`<<extend>>`) |
| Generalization | Inheritance between actors/use cases |

### Example: Library System

Actors: Student, Librarian, Admin  

Use cases:

- Login  
- Search Book  
- Issue Book  
- Return Book  
- Add Book  
- Generate Report  

```text
                 [Library Management System]
Student ---- (Search Book)
   |--------- (Issue Book)
   |--------- (Return Book)
   |--------- (Login)
Librarian --- (Issue Book)
   |--------- (Return Book)
   |--------- (Add Book)
Admin ------- (Generate Report)
```

### When to use

Requirement analysis / communication with stakeholders.

---

## B) Class Diagram

> Shows **static structure**: classes, attributes, methods, and relationships.

### Class box

```text
+------------------+
|   Student        |
+------------------+
| -roll: int       |
| -name: String    |
+------------------+
| +register()      |
| +viewMarks()     |
+------------------+
```

Visibility: `+` public, `-` private, `#` protected

### Relationships

| Relationship | Meaning | Notation idea |
|---|---|---|
| Association | Uses / connected | Line |
| Aggregation | Has-a (weak ownership) | Hollow diamond |
| Composition | Strong ownership | Filled diamond |
| Inheritance/Generalization | Is-a | Triangle arrow |
| Dependency | Depends on | Dashed arrow |
| Multiplicity | How many | 1, 0..1, 1..*, * |

### Example relations

- `Library` has many `Book` (aggregation/composition style)  
- `Student` borrows `Book` (association with multiplicity)  
- `Admin` inherits `User` (generalization)  

---

# 4.2 DFD, Data Dictionary and Process Specification

## DFD (Data Flow Diagram)

> **DFD** shows how data moves through the system: processes transform data, stores hold data, external entities send/receive data.

DFD focuses on **data flow**, not control flow/UI details.

### DFD Symbols (Yourdon/DeMarco style commonly taught)

| Symbol | Meaning |
|---|---|
| Circle / Rounded process | Process (transform) |
| Rectangle | External entity |
| Open/closed rectangle | Data store |
| Arrow | Data flow |

### Levels of DFD

1. **Context Diagram (Level 0)** — whole system as one process + external entities  
2. **Level 1 DFD** — major processes  
3. **Level 2+** — explode complex processes further  

### Rules / Guidelines

1. Every process must have input and output  
2. Data flows labeled with meaningful names  
3. Process names = verbs (Verify Login, Calculate Fees)  
4. Data stores = nouns (Student File)  
5. No direct data flow between external entities without process (generally)  
6. Maintain balancing between levels (inputs/outputs conserved)

### Example Context Diagram idea (College Admission)

External entities: Applicant, Admin, Bank  
Central process: Admission System  
Data flows: Application form, payment status, admission confirmation

---

## Data Dictionary

> A **Data Dictionary** is a structured repository that defines data items, data flows, data stores, and processes used in analysis models (especially DFD).

It removes ambiguity about data meaning/format.

### Sample entries

**Data element: Student_Name**

| Field | Description |
|---|---|
| Name | Student_Name |
| Type | Text / String |
| Length | 50 |
| Description | Full name of student |
| Example | Riya Sharma |

**Data flow: Login_Request = Student_ID + Password**

**Data store: D1 Student_Master** stores Student_ID, Name, Course, Year...

Aliases, units, allowed values, and validation rules may also be recorded.

---

## Process Specification (PSPEC)

> A **Process Specification** describes the logic of a primitive (lowest-level) DFD process.

Methods to specify:

1. Structured English / Pseudocode  
2. Decision table  
3. Decision tree  
4. Flowchart (sometimes)

### Example Structured English

```text
Process: Calculate Grade
GET total_marks
IF total_marks >= 90 THEN grade = "O"
ELSE IF total_marks >= 75 THEN grade = "A"
ELSE IF total_marks >= 60 THEN grade = "B"
ELSE IF total_marks >= 35 THEN grade = "C"
ELSE grade = "F"
RETURN grade
```

PSPEC ensures designers/developers understand exact process behavior.

---

# 4.3 Design Model

> The **Design Model** translates requirements into a blueprint for coding and testing.

It describes **HOW** the system will be built (architecture, modules, interfaces, data structures), while SRS describes **WHAT**.

### Typical design model views/dimensions

1. **Data design** — databases, data structures  
2. **Architectural design** — overall structure/subsystems  
3. **Interface design** — UI and external interfaces  
4. **Component-level design** — module/class details  

### Abstraction levels

- Architectural (high-level)  
- Detailed design (low-level)

---

# 4.4 Principles and Concepts of Design

## Important Design Principles / Concepts

### 1) Abstraction
Hide unnecessary details; focus on essential features.

### 2) Architecture
Overall organization of software components and connections.

### 3) Patterns
Reusable design solutions (e.g., MVC).

### 4) Modularity
Divide software into separate modules/components.

### 5) Information Hiding
Module hides internal details; other modules access via interface only.

### 6) Functional Independence
Modules with single purpose and low dependence on others (see 4.5).

### 7) Refinement
Stepwise elaboration from high-level to detailed design.

### 8) Refactoring
Improve internal structure without changing external behavior.

### 9) Separation of Concerns
Different concerns handled by different modules.

### Good design goals

- Correctness  
- Understandability  
- Maintainability  
- Efficiency  
- Reliability  
- Reusability  

---

# 4.5 Functional Independence

> **Functional Independence** means each module addresses a specific sub-function and has minimal interaction with other modules.

Measured mainly by:

1. **Cohesion** (high desired)  
2. **Coupling** (low desired)

## Cohesion

How strongly elements within a module belong together.

Best → **Functional cohesion** (module does one clear task)

Types (worst to best, exam list):

1. Coincidental  
2. Logical  
3. Temporal  
4. Procedural  
5. Communicational  
6. Sequential  
7. Functional  

## Coupling

How dependent one module is on another.

Best → **Data coupling** / loose coupling  
Worst → Content coupling  

Common types:

1. Content coupling (worst)  
2. Common coupling  
3. Control coupling  
4. Stamp coupling  
5. Data coupling (best among traditional list)

### Formula idea (conceptual)

```text
Functional Independence ↑ when Cohesion ↑ and Coupling ↓
```

---

# 4.6 Effectiveness of Modular Design

## What is Modular Design?

> Dividing a system into smaller, manageable, independent modules that can be developed, tested, and maintained separately.

## Advantages / Effectiveness

1. **Easier understanding** — smaller pieces  
2. **Parallel development** — teams work on different modules  
3. **Easier testing** — unit test each module  
4. **Better maintainability** — change localized  
5. **Reusability** — module reused in other projects  
6. **Improved reliability** — isolates faults  
7. **Better project management** — clear ownership  

## Guidelines for effective modularity

1. Keep modules moderately sized (not too big/small)  
2. Aim high cohesion, low coupling  
3. Clear interfaces  
4. Single Responsibility mindset  
5. Avoid unnecessary dependencies  
6. Design for change  

## Possible drawbacks if poorly done

- Too many tiny modules → complexity/overhead  
- Wrong interfaces → integration pain  
- Over-modularization without cohesion  

---

# Exam Practice Questions — Unit 4

## Short (2–5 marks)

1. What is UML?  
2. Explain Use Case diagram elements.  
3. What is Class diagram? List relationships.  
4. Define DFD. List symbols.  
5. Differentiate context diagram and Level-1 DFD.  
6. What is Data Dictionary?  
7. What is Process Specification?  
8. What is Design Model?  
9. Explain abstraction and information hiding.  
10. Define cohesion and coupling.  
11. What is functional independence?  
12. List advantages of modular design.  

## Long (8–12 marks)

1. Explain Use Case and Class diagrams with examples for a Library/Student system.  
2. Explain DFD levels, rules, Data Dictionary, and Process Specification with examples.  
3. Explain design principles/concepts and design model views.  
4. Explain functional independence with cohesion and coupling types. Discuss effectiveness of modular design.  

## Practice Drawing Tasks

1. Use case diagram: Online Food Ordering  
2. Class diagram: Student–Course–Teacher  
3. Context + Level-1 DFD: ATM system  
4. Data dictionary for Order_Form  

---

# Quick Revision Box

- Use Case = who uses what functionality  
- Class Diagram = static OO structure  
- DFD = data movement through processes  
- Data Dictionary = definitions of data  
- PSPEC = logic of leaf process  
- Good design = high cohesion + low coupling + modularity  

---

**End of Unit 4**
