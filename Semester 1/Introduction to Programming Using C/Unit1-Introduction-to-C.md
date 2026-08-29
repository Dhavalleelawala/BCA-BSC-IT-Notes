# Unit 1: Introduction to Programming and C Language

**Course:** Introduction to Programming Using C (006301107) — Semester 1  
**Hours:** 6 | **Weightage:** 20%  
**Level:** Beginner  

---

## Table of Contents

1. [Concepts of Programming Language](#1-concepts-of-programming-language)
2. [Source Code, Object Code, Executable Code](#2-source-code-object-code-executable-code)
3. [Algorithm and Flowchart](#3-algorithm-and-flowchart)
4. [Structured Programming](#4-structured-programming)
5. [Editor, Interpreter, Compiler](#5-editor-interpreter-compiler)
6. [C Program Structure](#6-c-program-structure)
7. [Character Set, Tokens, Variables, Constants](#7-character-set-tokens-variables-constants)
8. [Data Types](#8-data-types)
9. [Summary & Exercises](#9-summary--exercises)

---

## Learning Outcomes

- Explain programming language concepts and translation of code  
- Write algorithms and draw flowcharts  
- Differentiate compiler and interpreter  
- Write a basic C program using correct structure, variables, and datatypes  

---

# 1. Concepts of Programming Language

A **programming language** is a formal language used to write instructions for a computer.

| Type | Meaning | Examples |
|---|---|---|
| **Low-level** | Close to hardware | Machine language, Assembly |
| **High-level** | Closer to English | C, C++, Java, Python |
| **Procedural** | Step-by-step procedures/functions | C, Pascal |
| **Object-oriented** | Objects & classes | C++, Java |

> **C** is a high-level, procedural, compiled language — powerful, fast, and widely used for system programming.

---

# 2. Source Code, Object Code, Executable Code

| Stage | Meaning | Example |
|---|---|---|
| **Source code** | Human-written program in C | `hello.c` |
| **Object code** | Machine code produced by compiler (not always final linked form) | `hello.obj` / `.o` |
| **Executable code** | Runnable program after linking | `hello.exe` |

```
Source (.c)  --compile-->  Object (.obj/.o)  --link-->  Executable (.exe)
```

---

# 3. Algorithm and Flowchart

## Algorithm

Step-by-step procedure to solve a problem in a finite number of steps.

**Example: Check even or odd**

```
Step 1: Start
Step 2: Read N
Step 3: If N % 2 == 0 then print "Even" else print "Odd"
Step 4: Stop
```

### Characteristics

Input, Output, Definiteness, Finiteness, Effectiveness

## Flowchart

Diagrammatic representation of an algorithm using standard symbols.

| Symbol | Meaning |
|---|---|
| Oval | Start / Stop |
| Parallelogram | Input / Output |
| Rectangle | Process |
| Diamond | Decision |
| Arrow | Flow direction |

```
[Start] → [Read N] → <N%2==0?> —Yes→ [Print Even] → [Stop]
                         └No→ [Print Odd] → [Stop]
```

---

# 4. Structured Programming

**Structured programming** designs programs using:

1. **Sequence** — one after another  
2. **Selection** — if / switch  
3. **Iteration** — loops  

Avoids unreadable “spaghetti code” from excessive goto.

**Advantages:** easier to read, debug, maintain, and test.

---

# 5. Editor, Interpreter, Compiler

| Tool | Role |
|---|---|
| **Editor** | Software to type/edit source code (Notepad, Turbo C editor, VS Code) |
| **Compiler** | Translates **entire** program to machine code before running |
| **Interpreter** | Translates and executes **line by line** |

| Compiler | Interpreter |
|---|---|
| Whole program translation | Line by line |
| Faster execution after compile | Slower execution |
| Errors shown after compile | Errors shown during run |
| C, C++ | Python, older BASIC (classic) |

---

# 6. C Program Structure

```c
#include <stdio.h>   // preprocessor directive / header

int main()           // main function - execution starts here
{
    // declarations
    // statements
    printf("Hello World");
    return 0;        // successful end
}
```

### First program

```c
#include <stdio.h>
int main()
{
    printf("Hello World");
    return 0;
}
```

| Part | Purpose |
|---|---|
| `#include` | Include header file |
| `main()` | Entry point |
| `{ }` | Block of statements |
| `printf` | Output |
| `return 0` | Exit status |

---

# 7. Character Set, Tokens, Variables, Constants

## Character set

Letters (A–Z, a–z), digits (0–9), special characters (`+ - * / = ; { } ...`), white spaces.

## Tokens

Smallest units in C: Keywords, Identifiers, Constants/Literals, Operators, Special symbols.

### Keywords

Reserved words with special meaning: `int`, `float`, `char`, `if`, `else`, `while`, `return`, `void`, …

### Identifiers

Names of variables/functions.

Rules:

1. Start with letter or underscore  
2. Can contain letters, digits, underscore  
3. No spaces / special symbols  
4. Cannot be keyword  
5. Case-sensitive (`Age` ≠ `age`)  

Valid: `sum`, `marks1`, `_count`  
Invalid: `1sum`, `float`, `my marks`

### Variables

Named memory locations that can change during execution.

```c
int age;
float marks;
char grade;
```

### Constants / Literals

Values that do not change.

```c
const float PI = 3.14;
int x = 10;        // 10 is integer literal
char ch = 'A';     // character literal
printf("Hi");      // string literal
```

---

# 8. Data Types

## Numeric types (signed / unsigned)

| Type | Typical meaning |
|---|---|
| `int` | Integer |
| `short int` | Short integer |
| `long` / `long int` | Long integer |
| `float` | Single-precision real |
| `double` | Double-precision real |
| `unsigned int` | Non-negative integer only |
| `signed int` | Can be negative/positive (default for int) |

```c
int a = -5;
unsigned int b = 5;
float f = 3.14f;
double d = 3.1415926535;
```

## Character and string

| Type | Meaning |
|---|---|
| `char` | Single character | `'A'` |
| string | Array of characters ending with `'\0'` | `"Hello"` |

```c
char ch = 'A';
char name[20] = "Asha";
```

## void

- Means “no type” / empty  
- Used for functions that return nothing: `void show();`  
- Also used with pointers: `void *p;`  

---

# 9. Summary & Exercises

### Cheat sheet

```
Source → Compiler → Object → Linker → Executable
Algorithm = steps; Flowchart = diagram
Compiler = whole; Interpreter = line by line
Tokens = keywords, identifiers, constants, operators
```

### Exercises

1. Write algorithm + flowchart to find largest of two numbers.  
2. WAP to print Hello World.  
3. Declare variables of int, float, char, double and print them (after Unit 2 I/O).  
4. List 10 keywords and 5 invalid identifiers.  

### Exam questions

1. Source vs object vs executable code.  
2. Compiler vs interpreter.  
3. What is structured programming?  
4. Rules for identifiers.  
5. Signed vs unsigned.  
6. Explain basic structure of a C program.  

---

**Next:** [Unit 2 — I/O, Operators & Functions](Unit2-IO-Operators-and-Functions.md)
