# Unit 3: Concepts of Database

**Course:** Database Management System (006301109) — Semester 1  
**Hours:** 6 | **Weightage:** 20%  
**Level:** Beginner to Intermediate  

---

## Table of Contents

1. [Database Characteristics & Data Independence](#1-database-characteristics--data-independence)
2. [Components of Database System](#2-components-of-database-system)
3. [Database Architecture — 1-Tier, 2-Tier, 3-Tier](#3-database-architecture--1-tier-2-tier-3-tier)
4. [Database Models](#4-database-models)
5. [E/R Model](#5-er-model)
6. [Strong and Weak Entity](#6-strong-and-weak-entity)
7. [Attributes and Types of Keys](#7-attributes-and-types-of-keys)
8. [Summary & Exercises](#8-summary--exercises)

---

## Learning Outcomes

- Explain DBMS characteristics and data independence  
- Compare 1-tier, 2-tier, 3-tier architecture  
- Describe hierarchical, network, ER, relational models  
- Draw ER diagrams with relationships and keys  

---

# 1. Database Characteristics & Data Independence

## 1.1 What is a Database?

A **database** is an organized collection of related data stored so that it can be easily accessed, managed, and updated.

A **DBMS (Database Management System)** is software that manages databases (e.g., MySQL, Oracle, PostgreSQL, SQLite, MS Access).

## 1.2 Database / DBMS characteristics

| Characteristic | Meaning |
|---|---|
| **Self-describing** | Metadata (schema) stored with data |
| **Insulation between programs and data** | Programs need not know physical storage details |
| **Multiple views** | Different users see different views of data |
| **Data sharing** | Many users/applications can share data |
| **Controlled redundancy** | Avoid unnecessary duplicate data |
| **Data integrity** | Rules keep data correct and consistent |
| **Security** | Access control / authorization |
| **Concurrent access** | Multiple users at once with control |
| **Backup & recovery** | Protect against failure |

## 1.3 Data Independence

Ability to change schema at one level without changing schema at the next higher level.

| Type | Meaning | Example |
|---|---|---|
| **Logical data independence** | Change conceptual schema without changing external views/apps | Add new column; old apps still work |
| **Physical data independence** | Change physical storage without changing conceptual schema | Move file, add index; logical structure same |

```
External Level (Views)
        ↑ logical independence
Conceptual Level (Logical schema)
        ↑ physical independence
Internal Level (Physical storage)
```

---

# 2. Components of Database System

| Component | Role |
|---|---|
| **User** | People who use the system (end users, DBAs, programmers) |
| **Application** | Programs that request data (forms, websites, reports) |
| **DBMS** | Software managing storage, queries, security, recovery |
| **Database** | Actual stored data + metadata |

```
User → Application → DBMS → Database
```

---

# 3. Database Architecture — 1-Tier, 2-Tier, 3-Tier

| Architecture | Structure | Pros | Cons |
|---|---|---|---|
| **1-Tier** | DB + app on same system (user directly on DBMS machine) | Simple, fast for local use | Not suitable for many remote users |
| **2-Tier** | Client ↔ Database server (client-server) | Better multi-user; clearer separation | Client can become heavy; scaling limits |
| **3-Tier** | Client ↔ Application server ↔ Database server | Scalable, secure, maintainable | More complex |

```
1-Tier:  [ User + App + DB on one machine ]

2-Tier:  [Client App] ←→ [DB Server]

3-Tier:  [Client] ←→ [App Server / Business Logic] ←→ [DB Server]
```

> Web apps commonly use **3-tier** (browser – web/app server – database).

---

# 4. Database Models

| Model | Idea |
|---|---|
| **Hierarchical** | Tree structure (parent–child); one parent per child typically |
| **Network** | Graph-like; records can have multiple parents (owner-member sets) |
| **E/R (Entity-Relationship)** | Conceptual design using entities, attributes, relationships |
| **Relational** | Data in tables (relations) with rows and columns; keys & SQL |

### Relational model (most important today)

- Table = Relation  
- Row = Tuple / Record  
- Column = Attribute / Field  

---

# 5. E/R Model

## 5.1 Basic concepts

| Term | Meaning | Example |
|---|---|---|
| **Entity** | Real-world object/thing | Student, Course |
| **Attribute** | Property of entity | Name, RollNo |
| **Relationship** | Association among entities | Student **enrolls in** Course |

## 5.2 Relationship cardinality

| Type | Meaning | Example |
|---|---|---|
| **One to One (1:1)** | One entity ↔ one entity | Person ↔ Passport |
| **One to Many (1:N)** | One ↔ many | Department → Employees |
| **Many to One (N:1)** | Many ↔ one | Many Students → one Department |
| **Many to Many (M:N)** | Many ↔ many | Students ↔ Courses |

> 1:N and N:1 are the same association viewed from opposite sides.

## 5.3 ER diagram symbols (common)

- Rectangle → Entity  
- Ellipse → Attribute  
- Diamond → Relationship  
- Underlined attribute → Key  
- Double ellipse → Multivalued  
- Dashed ellipse → Derived  

### Example ER (text form)

```
STUDENT (RollNo, Name, DOB)
COURSE  (CourseId, CourseName)
ENROLLS (M:N between STUDENT and COURSE)
```

---

# 6. Strong and Weak Entity

| Type | Meaning |
|---|---|
| **Strong entity** | Exists independently; has its own primary key |
| **Weak entity** | Depends on a strong entity; identification needs owner’s key + partial key |

Example:

- **Strong:** Customer (CustomerID)  
- **Weak:** OrderItem depends on Order — identified by (OrderID + ItemNo)  

Weak entity often shown with double rectangle; identifying relationship with double diamond.

---

# 7. Attributes and Types of Keys

## 7.1 Attribute types

| Attribute | Meaning | Example |
|---|---|---|
| **Key attribute** | Uniquely identifies entity | RollNo |
| **Derived attribute** | Calculated from other attributes | Age from DOB |
| **Multi-valued attribute** | Multiple values for one entity | Phone numbers |

Also useful: **Simple** vs **Composite** (Address = House + Street + City).

## 7.2 Types of keys

| Key | Definition |
|---|---|
| **Super key** | Any set of attributes that uniquely identifies a row |
| **Candidate key** | Minimal super key (no unnecessary attribute) |
| **Primary key** | Chosen candidate key for the table |
| **Composite key** | Key made of two or more attributes |
| **Foreign key** | Attribute(s) referencing primary key of another table |
| **Unique key** | Ensures uniqueness (may allow NULL depending on DBMS; unlike PK usually one PK only) |

### Example

`STUDENT(RollNo, Email, Name, DeptId)`

- Super keys: `{RollNo}`, `{Email}`, `{RollNo, Name}`, …  
- Candidate keys: `{RollNo}`, `{Email}`  
- Primary key: `RollNo`  
- Foreign key: `DeptId` → `DEPARTMENT(DeptId)`  
- Unique key: `Email`  

---

# 8. Summary & Exercises

### Cheat sheet

| Topic | Remember |
|---|---|
| DBMS | Software to manage databases |
| Logical independence | Change conceptual without changing views |
| Physical independence | Change storage without changing conceptual |
| 3-tier | Client – App server – DB server |
| Models | Hierarchical, Network, ER, Relational |
| Weak entity | Depends on strong entity |
| Primary key | Selected candidate key |

### Exercises

1. Draw ER diagram for Library: Book, Member, Issue.  
2. Identify keys for `EMPLOYEE(EmpId, Email, DeptId, Name)`.  
3. Give real-life examples of 1:1, 1:N, M:N.  
4. Compare 2-tier and 3-tier architecture.  

### Exam questions

1. Characteristics of database approach.  
2. Logical vs physical data independence.  
3. Explain database components.  
4. Explain ER model with relationship types.  
5. Strong vs weak entity.  
6. Explain all types of keys with examples.  

---

**Previous:** [Unit 2 — Formulas & Charts](Unit2-Formulas-Charts-and-Data.md)  
**Next:** [Unit 4 — Normalization and SQL](Unit4-Normalization-and-SQL.md)
