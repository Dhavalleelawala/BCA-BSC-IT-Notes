# Unit 3: Classification of Data Structures (Primitive & Non-Primitive)

**Course:** BCA / B.Sc. (Computer Science / IT) — Semester 3  
**Subject:** Data Structures  
**Purpose:** Complete teaching notes with definitions, diagrams, comparison tables, and exam questions

---

## Learning Outcomes

- Classify data structures into Primitive and Non-Primitive  
- Explain Linear and Non-Linear structures with examples  
- Draw classification diagrams for exams  
- Compare Array, Linked List, Stack, Queue, Tree, Graph at overview level  

---

# 1. Classification Overview

## 1.1 What is Classification?

Classification means grouping data structures based on:

- Nature of data  
- Organization in memory  
- Relationship among elements  

## 1.2 Master Diagram (Must Draw in Exams)

```
                         DATA STRUCTURES
                                |
              --------------------------------------
              |                                    |
        PRIMITIVE                          NON-PRIMITIVE
     (Built-in / Basic)                 (Derived / User-organized)
              |                                    |
     ---------------------           -----------------------------
     |     |      |      |           |                           |
    int  float  char  boolean /    Linear                    Non-Linear
         double   void             |                           |
                         ---------------------         -----------------
                         |     |      |      |         |               |
                      Array  List  Stack  Queue      Tree           Graph
                            (Linked)
```

> **One-line exam line:**  
> Data structures are mainly classified into **Primitive** and **Non-Primitive** data structures.

---

# 2. Primitive Data Structures

## 2.1 Definition

> **Exam definition:**  
> *Primitive data structures are the basic data types directly supported by the programming language and can store only single values.*

They are also called **basic** or **built-in** data types.

## 2.2 Common Primitive Types

| Type | Meaning | Typical Example (C) | Sample Values |
|---|---|---|---|
| Integer | Whole numbers | `int`, `short`, `long` | 25, -10 |
| Floating point | Decimal numbers | `float`, `double` | 3.14, -0.5 |
| Character | Single character | `char` | `'A'`, `'7'` |
| Boolean | True / False | `_Bool` / `bool` | true, false |
| Void | No type / empty | `void` | used in functions |

## 2.3 Features of Primitive Data Structures

1. Provided by language itself  
2. Store **single** value  
3. Simple operations (+, -, *, /, comparison)  
4. Occupies fixed memory based on type  
5. Building blocks of non-primitive structures  

## 2.4 Operations on Primitive Data

- Assignment: `a = 10;`  
- Arithmetic: `a + b`  
- Relational: `a > b`  
- Logical: `a && b`  
- Input / Output  

## 2.5 Memory Size Examples (typical; machine dependent)

| Type | Typical Size |
|---|---|
| `char` | 1 byte |
| `int` | 2 or 4 bytes |
| `float` | 4 bytes |
| `double` | 8 bytes |

Use `sizeof()` in lab to verify on your system.

---

# 3. Non-Primitive Data Structures

## 3.1 Definition

> **Exam definition:**  
> *Non-primitive data structures are derived data structures formed using primitive data types to store a collection of values and support complex operations.*

They are also called **complex / user-defined / derived** data structures.

## 3.2 Features

1. Built from primitive types  
2. Can store **multiple** values  
3. Support advanced operations (insert, delete, traverse, search)  
4. May be linear or non-linear  
5. Essential for efficient algorithm design  

## 3.3 Linear Data Structures

Elements arranged in a **sequence**. Each element has at most one predecessor and one successor (except ends).

| Structure | Key Idea | Access Rule |
|---|---|---|
| **Array** | Contiguous same-type elements | Random access by index |
| **Linked List** | Nodes linked by pointers | Sequential access |
| **Stack** | LIFO | Only top end |
| **Queue** | FIFO | Front & rear ends |

```
Array:   [10 | 20 | 30 | 40 | 50]
List:    [10|*] → [20|*] → [30|*] → NULL
Stack:   TOP → 30,20,10
Queue:   Front → 10 20 30 ← Rear
```

## 3.4 Non-Linear Data Structures

Elements arranged in **hierarchical** or **network** form.

| Structure | Key Idea | Example Use |
|---|---|---|
| **Tree** | Hierarchical parent–child | File system, BST |
| **Graph** | Vertices + edges | Maps, social network |

```
Tree:          50
             /    \
           30      70

Graph:   A — B
         | / |
         C — D
```

## 3.5 Homogeneous vs Heterogeneous

| Homogeneous | Heterogeneous |
|---|---|
| All elements same type | Different types together |
| Example: Array of `int` | Example: `struct` with int + char + float |

## 3.6 Static vs Dynamic

| Static | Dynamic |
|---|---|
| Size fixed at compile time | Size can grow/shrink at runtime |
| Example: static array | Example: linked list, malloc |

---

# 4. Comparison Tables (High Scoring)

## 4.1 Primitive vs Non-Primitive

| Point | Primitive | Non-Primitive |
|---|---|---|
| Definition | Basic built-in types | Derived / complex structures |
| Values stored | Single value | Collection of values |
| Examples | int, float, char | Array, Stack, Tree, Graph |
| Provided by | Programming language | Language + programmer logic |
| Operations | Simple arithmetic/logic | Insert, delete, traverse, search |

## 4.2 Linear vs Non-Linear

| Point | Linear | Non-Linear |
|---|---|---|
| Arrangement | Sequential | Hierarchical / network |
| Relationship | One-to-one (mostly) | One-to-many / many-to-many |
| Examples | Array, List, Stack, Queue | Tree, Graph |
| Traversal | Simple | Multiple paths |

## 4.3 Array vs Linked List

| Point | Array | Linked List |
|---|---|---|
| Memory | Contiguous | Non-contiguous nodes |
| Size | Fixed (static) | Dynamic |
| Access | Random O(1) | Sequential O(n) |
| Insert/Delete middle | Costly | Efficient (relink) |
| Extra memory | No pointer field | Pointer field per node |

## 4.4 When to Use What

| Need | Prefer |
|---|---|
| Fast index access, fixed size | Array |
| Frequent insert/delete, variable size | Linked List |
| Undo / reverse processing | Stack |
| First-come-first-serve | Queue |
| Hierarchical data | Tree |
| Network / connections | Graph |

---

# 5. Summary Cheat Sheet

| Topic | Key point |
|---|---|
| Primitive DS | int, float, char, boolean |
| Non-Primitive DS | Array, List, Stack, Queue, Tree, Graph |
| Linear | Sequence (one after another) |
| Non-linear | Hierarchy / network |
| Homogeneous | Same type elements |
| Heterogeneous | Mixed types (struct) |
| Stack | LIFO |
| Queue | FIFO |

---

# 6. Exam Practice Questions — Unit 3

## Short Answers (2–5 marks)

1. What are primitive data structures? Give examples.  
2. What are non-primitive data structures? Classify them.  
3. Differentiate linear and non-linear data structures.  
4. Differentiate primitive and non-primitive data structures.  
5. Draw classification diagram of data structures.  
6. Differentiate array and linked list.  
7. What is homogeneous and heterogeneous data?  

## Long Answers (8–12 marks)

1. Classify data structures into primitive and non-primitive. Explain each with examples and neat diagram.  
2. Explain linear and non-linear data structures with examples and comparison.  
3. Compare Array, Stack, Queue, Tree, and Graph (operations and use-cases).  

## Fill in the Blanks

1. Stack follows __________ principle. → **LIFO**  
2. Queue follows __________ principle. → **FIFO**  
3. Tree and Graph are __________ data structures. → **non-linear**  
4. int/float/char are __________ data structures. → **primitive**  

---

# Teaching Guide

| Lecture | Topics | Hours |
|---|---|---|
| L1 | Primitive vs Non-Primitive + diagram | 1 |
| L2 | Linear vs Non-linear + comparison tables | 1 |

**Activity:** Students draw full DS classification tree from memory.

---

**End of Unit 3**
