# Unit 1: Algorithms, Flowcharts & Introduction to Data Structures

**Course:** BCA / B.Sc. (Computer Science) — Semester 3  
**Subject:** Data Structures  
**Level:** Beginner to Intermediate  
**Purpose:** Complete teaching notes with definitions, examples, diagrams, and exam-oriented questions

---

## Table of Contents

1. [Algorithms](#1-algorithms)
2. [Flowcharts](#2-flowcharts)
3. [Basic Analysis of Algorithms](#3-basic-analysis-of-algorithms)
4. [Complexity of Algorithms](#4-complexity-of-algorithms)
5. [Introduction and Definition of Data Structure](#5-introduction-and-definition-of-data-structure)
6. [Classification of Data](#6-classification-of-data)
7. [Arrays](#7-arrays)
8. [Various Types of Data Structures](#8-various-types-of-data-structures)
9. [Static and Dynamic Memory Allocation](#9-static-and-dynamic-memory-allocation)
10. [Functions](#10-functions)
11. [Recursion](#11-recursion)
12. [Summary Cheat Sheet](#12-summary-cheat-sheet)
13. [Exam Practice Questions](#13-exam-practice-questions)

---

## Learning Outcomes

After studying this unit, students will be able to:

- Define an algorithm and list its characteristics  
- Draw flowcharts for simple problems  
- Analyze time and space complexity of basic algorithms  
- Explain what a data structure is and why it is needed  
- Classify data and data structures  
- Work with arrays (1-D and 2-D) conceptually  
- Differentiate static and dynamic memory allocation  
- Write and explain functions and recursive programs  

---

# 1. Algorithms

## 1.1 What is an Algorithm?

An **algorithm** is a finite set of well-defined, step-by-step instructions used to solve a problem or perform a specific task.

> **Simple definition for exams:**  
> *An algorithm is a step-by-step procedure to solve a given problem in a finite number of steps.*

### Everyday example

**Making tea:**

1. Boil water  
2. Add tea leaves  
3. Add sugar and milk  
4. Strain and serve  

This is an algorithm for making tea — clear steps, finite, and produces a result.

### Computer example

**Find the largest of three numbers A, B, C:**

1. Start  
2. Read A, B, C  
3. If A ≥ B and A ≥ C, then Largest = A  
4. Else if B ≥ A and B ≥ C, then Largest = B  
5. Else Largest = C  
6. Print Largest  
7. Stop  

---

## 1.2 Characteristics (Properties) of an Algorithm

| Characteristic | Meaning | Example |
|---|---|---|
| **Input** | Zero or more inputs | Numbers to be sorted |
| **Output** | At least one output | Sorted list |
| **Definiteness** | Each step must be clear and unambiguous | “Add 5 to x” — clear |
| **Finiteness** | Must end after finite steps | Loop must terminate |
| **Effectiveness** | Steps must be basic and doable | No vague “solve somehow” |
| **Generality** | Should work for a class of problems | Sort any list of integers |

### Remember (mnemonic): **I O D F E G**

**I**nput → **O**utput → **D**efiniteness → **F**initeness → **E**ffectiveness → **G**enerality

---

## 1.3 Need / Importance of Algorithms

1. Provides a clear plan before writing code  
2. Helps in choosing the most efficient solution  
3. Makes debugging and understanding easier  
4. Independent of programming language  
5. Useful for analyzing performance (time & space)  

---

## 1.4 How to Write an Algorithm (Pseudo-code Style)

**Problem:** Find sum of first N natural numbers

```
Algorithm: SumOfN
Input: N (positive integer)
Output: Sum

Step 1: Start
Step 2: Read N
Step 3: Set Sum = 0, i = 1
Step 4: While i ≤ N, repeat steps 5–6
Step 5:     Sum = Sum + i
Step 6:     i = i + 1
Step 7: Print Sum
Step 8: Stop
```

**Alternative (formula method — more efficient):**

```
Algorithm: SumOfN_Formula
Step 1: Read N
Step 2: Sum = N * (N + 1) / 2
Step 3: Print Sum
Step 4: Stop
```

> Teaching tip: Same problem, different algorithms → different efficiency. This leads to complexity analysis.

---

## 1.5 Types of Algorithms (Overview)

| Type | Description | Example |
|---|---|---|
| **Simple / Sequential** | Steps one after another | Calculate area of rectangle |
| **Conditional / Branching** | Uses if-else decisions | Find max of two numbers |
| **Iterative / Looping** | Repeats steps | Sum of N numbers using loop |
| **Recursive** | Function calls itself | Factorial, Fibonacci |
| **Searching** | Find an element | Linear search, Binary search |
| **Sorting** | Arrange in order | Bubble sort, Selection sort |
| **Divide and Conquer** | Break into subproblems | Merge sort, Quick sort |

---

## 1.6 Algorithm vs Program vs Pseudo-code

| Aspect | Algorithm | Pseudo-code | Program |
|---|---|---|---|
| Language | Natural / English | English-like structured | C / Java / Python |
| Machine executable? | No | No | Yes |
| Detail level | Logical steps | Semi-formal | Exact syntax |
| Purpose | Design solution | Bridge to coding | Actual execution |

---

# 2. Flowcharts

## 2.1 What is a Flowchart?

A **flowchart** is a graphical representation of an algorithm using standard symbols connected by arrows (flow lines).

> **Exam definition:**  
> *A flowchart is a diagrammatic representation of the sequence of steps of an algorithm.*

---

## 2.2 Standard Flowchart Symbols

| Symbol | Name | Purpose |
|---|---|---|
| Oval / Rounded rectangle | **Terminator** | Start / Stop |
| Parallelogram | **Input / Output** | Read / Print |
| Rectangle | **Process** | Calculation / Assignment |
| Diamond | **Decision** | Yes/No or True/False condition |
| Circle / Small circle | **Connector** | Join flow from different places |
| Arrow | **Flow line** | Direction of control |
| Rectangle with double bars | **Predefined process** | Function / Subroutine call |

### ASCII representation (for notes)

```
        [ Start ]          ← Oval
            |
            v
      /  Read N  /         ← Parallelogram
            |
            v
      [ Sum = 0 ]          ← Rectangle (Process)
            |
            v
      < i <= N ? >         ← Diamond (Decision)
       /         \
     Yes          No
      |            |
      v            v
 [Sum=Sum+i]    / Print Sum /
      |            |
      v            v
  [ i = i+1 ]   [ Stop ]
      |
      +----(loop back)
```

---

## 2.3 Rules for Drawing Flowcharts

1. Always begin with **Start** and end with **Stop**  
2. Flow generally goes **top to bottom** or **left to right**  
3. Use standard symbols only  
4. Decision boxes must have two exits (Yes/No or True/False)  
5. Avoid crossing flow lines when possible  
6. Keep it neat, clear, and readable  
7. Use connectors for complex charts  

---

## 2.4 Advantages of Flowcharts

- Easy to understand visually  
- Helps in program planning  
- Useful for documentation  
- Makes logic errors easier to spot  
- Language independent  

## 2.5 Disadvantages / Limitations

- Difficult for very large / complex programs  
- Time-consuming to draw and update  
- Modification is hard once drawn  
- No standard “depth” — different people may draw differently  

---

## 2.6 Worked Examples

### Example 1: Add two numbers

```
[Start] → /Read A, B/ → [C = A + B] → /Print C/ → [Stop]
```

### Example 2: Check even or odd

```
[Start]
   ↓
/Read N/
   ↓
< N % 2 == 0 ? >
  Yes/     \No
   ↓        ↓
/Even/    /Odd/
   ↓        ↓
[Stop] ←───┘
```

### Example 3: Find largest of three numbers

```
[Start] → /Read A,B,C/
   ↓
< A ≥ B and A ≥ C ? > --Yes→ /Print A/ → [Stop]
   No
   ↓
< B ≥ C ? > --Yes→ /Print B/ → [Stop]
   No
   ↓
/Print C/ → [Stop]
```

### Example 4: Factorial of N (iterative)

```
[Start] → /Read N/ → [F=1, i=1]
   ↓
< i ≤ N ? > --No→ /Print F/ → [Stop]
   Yes
   ↓
[F = F * i]
   ↓
[i = i + 1] → (back to decision)
```

---

## 2.6 Algorithm vs Flowchart

| Point | Algorithm | Flowchart |
|---|---|---|
| Form | Textual steps | Graphical symbols |
| Easy to draw? | Yes (write) | Needs drawing tools/care |
| Modification | Easier | Harder |
| Clarity for beginners | Good | Very good (visual) |
| Space for complex logic | Better | Becomes messy |

---

# 3. Basic Analysis of Algorithms

## 3.1 What is Algorithm Analysis?

**Algorithm analysis** means studying an algorithm to determine:

1. How much **time** it takes (Time Complexity)  
2. How much **memory** it uses (Space Complexity)  
3. Whether it is **correct** and efficient  

> Goal: Choose the best algorithm among alternatives for the same problem.

---

## 3.2 Why Analyze Algorithms?

- Same problem can have many solutions  
- Some solutions are slow for large input  
- Helps compare algorithms objectively  
- Important for exams, interviews, and real software  

### Classic comparison

| Method to sum 1 to N | Operations (approx) |
|---|---|
| Loop adding each number | About **N** additions |
| Formula `N(N+1)/2` | About **1** calculation |

For N = 1,000,000 → loop does ~1 million steps; formula does 1 step.

---

## 3.3 Criteria for Analyzing Algorithms

| Criterion | Question asked |
|---|---|
| **Correctness** | Does it give right output for all valid inputs? |
| **Time** | How long does it take as input grows? |
| **Space** | How much extra memory does it need? |
| **Simplicity** | Is it easy to understand and implement? |
| **Optimality** | Is there a known better solution? |

---

## 3.4 Priori Analysis vs Posteriori Analysis

| Type | Meaning | When |
|---|---|---|
| **A Priori Analysis** | Theoretical analysis using math (independent of machine/language) | Before / without running code |
| **A Posteriori Analysis** | Experimental analysis by running program and measuring time | After implementation |

**For syllabus:** Focus mainly on **a priori analysis** using Big-O notation.

---

## 3.5 Operations Count (Simple Idea)

Count how many basic operations (comparisons, assignments, arithmetic) happen.

**Example:** Linear search in array of size n

```
for i = 0 to n-1:
    if A[i] == key:   ← comparison
        return i
return -1
```

- Best case: key at first position → **1** comparison  
- Worst case: key absent / at end → **n** comparisons  
- Average case: about **n/2** comparisons  

---

## 3.6 Best, Worst, and Average Case

| Case | Meaning | Example (Linear Search) |
|---|---|---|
| **Best Case** | Minimum time for any input of size n | Element found at index 0 |
| **Worst Case** | Maximum time for any input of size n | Element not found |
| **Average Case** | Expected time over typical inputs | Element around middle |

> In exams, **worst case** is most commonly asked because it gives an upper bound guarantee.

---

# 4. Complexity of Algorithms

## 4.1 What is Complexity?

**Complexity** of an algorithm is a measure of the amount of time and/or space required by the algorithm as a function of input size **n**.

There are two main types:

1. **Time Complexity**  
2. **Space Complexity**

---

## 4.2 Time Complexity

**Time complexity** is the amount of time taken by an algorithm to run as a function of input size.

It is usually expressed using **Asymptotic Notations**:

- Big-O → O (Upper bound / Worst case)  
- Omega → Ω (Lower bound / Best case)  
- Theta → Θ (Tight bound / Average or exact order)

### Focus for Sem 3: **Big-O Notation**

> **Big-O** describes the **upper bound** of growth rate of running time.

### Common Big-O classes (must memorize)

| Complexity | Name | Growth | Example |
|---|---|---|---|
| O(1) | Constant | No growth with n | Access array element by index |
| O(log n) | Logarithmic | Very slow growth | Binary search |
| O(n) | Linear | Grows with n | Linear search, single loop |
| O(n log n) | Linearithmic | Slightly more than linear | Merge sort, Heap sort |
| O(n²) | Quadratic | Fast growth | Nested loops, Bubble sort |
| O(n³) | Cubic | Faster growth | Triple nested loops |
| O(2ⁿ) | Exponential | Extremely fast growth | Naive recursive Fibonacci |
| O(n!) | Factorial | Worst practical growth | Brute-force permutations |

### Growth order (slowest → fastest growth)

```
O(1) < O(log n) < O(n) < O(n log n) < O(n²) < O(n³) < O(2ⁿ) < O(n!)
```

---

## 4.3 How to Find Time Complexity (Rules)

### Rule 1: Simple statements

```c
x = x + 1;     // O(1)
```

### Rule 2: Sequence of statements

Take the **maximum** (dominant term).

```c
x = x + 1;     // O(1)
y = y + 2;     // O(1)
// Total: O(1)
```

### Rule 3: Single loop of n iterations

```c
for(i = 1; i <= n; i++) {
    // O(1) work
}
// Total: O(n)
```

### Rule 4: Nested loops

```c
for(i = 1; i <= n; i++) {
    for(j = 1; j <= n; j++) {
        // O(1)
    }
}
// Total: O(n * n) = O(n²)
```

### Rule 5: Consecutive loops

```c
for(i = 1; i <= n; i++) { ... }   // O(n)
for(j = 1; j <= n; j++) { ... }   // O(n)
// Total: O(n) + O(n) = O(n)
```

### Rule 6: Logarithmic loop

```c
for(i = n; i >= 1; i = i / 2) {
    // O(1)
}
// Total: O(log n)
```

---

## 4.4 Worked Complexity Examples

### Example A

```c
for(i = 1; i <= n; i++)
    for(j = 1; j <= i; j++)
        x = x + 1;
```

Number of times inner runs ≈ 1 + 2 + ... + n = n(n+1)/2 = **O(n²)**

### Example B

```c
i = 1;
while(i < n) {
    i = i * 2;
}
```

i becomes 1, 2, 4, 8, ... until ≥ n → about **log₂ n** steps → **O(log n)**

### Example C: Bubble sort (basic)

Outer loop n times, inner loop up to n times → **O(n²)**

---

## 4.5 Space Complexity

**Space complexity** is the amount of memory an algorithm needs relative to input size.

### Components of space

1. **Fixed part:** code size, constants, simple variables  
2. **Variable part:** depends on input — arrays, recursion stack, dynamic memory  

### Examples

| Algorithm | Extra Space (approx) |
|---|---|
| Find max in array (iterative) | O(1) |
| Recursion for factorial | O(n) stack frames |
| Merge sort | O(n) auxiliary array |
| Copying array into new array | O(n) |

---

## 4.6 Time vs Space Trade-off

Sometimes we use **more memory** to make program **faster**, or use **less memory** accepting slower speed.

Example:

- Precomputing results in a table (more space, less time)  
- Computing on the fly every time (less space, more time)

---

# 5. Introduction and Definition of Data Structure

## 5.1 What is Data?

**Data** means raw facts and figures — numbers, characters, images, etc. — that can be processed by a computer.

Examples: 25, "Ram", 98.6, true/false

## 5.2 What is Information?

Processed, meaningful data is called **information**.

Example: Marks 85 → Information: “Student passed with distinction”

---

## 5.3 What is a Data Structure?

A **Data Structure** is a specialized way of organizing, storing, and managing data in computer memory so that it can be used efficiently.

> **Exam-ready definition:**  
> *A data structure is a systematic way of organizing and storing data in memory so that operations like insertion, deletion, searching, and sorting can be performed efficiently.*

### Another definition

> Data Structure = **Organized Data + Operations** allowed on that data

---

## 5.4 Need for Data Structures

1. Efficient storage of large data  
2. Fast access, search, insert, delete  
3. Better use of memory  
4. Foundation for algorithms (graphs, trees, sorting, etc.)  
5. Real applications: databases, OS, compilers, networks, games  

---

## 5.5 Basic Operations on Data Structures

| Operation | Meaning |
|---|---|
| **Traversal** | Visit each element exactly once |
| **Searching** | Find location of an element |
| **Insertion** | Add a new element |
| **Deletion** | Remove an existing element |
| **Sorting** | Arrange in ascending/descending order |
| **Merging** | Combine two structures into one |
| **Copying** | Duplicate structure |

---

## 5.6 Abstract Data Type (ADT) — Brief

An **ADT** defines:

- What data is stored  
- What operations are allowed  
- **Not** how it is implemented internally  

Example: Stack ADT → operations push, pop, peek — can be implemented using array or linked list.

---

# 6. Classification of Data

## 6.1 Classification of Data (Simple View)

```
                        DATA
                         |
         ---------------------------------
         |                               |
   Primitive Data                  Non-Primitive Data
   (Basic types)                   (Derived / Structured)
         |                               |
   int, float,                   -------------------
   char, boolean,                |                 |
   double                    Linear            Non-Linear
                              |                    |
                    Array, Stack,            Tree, Graph
                    Queue, Linked List
```

---

## 6.2 Primitive Data Types

Built-in basic types provided by language:

| Type | Typical Meaning | Example |
|---|---|---|
| Integer | Whole numbers | 10, -5 |
| Float / Double | Decimal numbers | 3.14 |
| Character | Single symbol | 'A' |
| Boolean | True / False | true |
| Void (in C) | No value | used for functions |

---

## 6.3 Non-Primitive Data Types

Derived from primitive types; used to store collection of values:

- Arrays  
- Structures / Records  
- Linked Lists  
- Stacks  
- Queues  
- Trees  
- Graphs  
- Files  

---

## 6.4 Linear vs Non-Linear Data

| Linear | Non-Linear |
|---|---|
| Data arranged in sequence | Data arranged hierarchically / network |
| One predecessor & one successor (generally) | Multiple relationships |
| Examples: Array, Stack, Queue, Linked List | Examples: Tree, Graph |

---

## 6.5 Homogeneous vs Heterogeneous Data

| Homogeneous | Heterogeneous |
|---|---|
| All elements same type | Elements of different types |
| Example: Array of integers | Example: Structure with int + char + float |

---

# 7. Arrays

## 7.1 Definition

An **array** is a linear data structure that stores a fixed-size collection of elements of the **same data type** in **contiguous** memory locations.

> Exam definition:  
> *An array is a collection of homogeneous data elements stored in consecutive memory locations and referred by a common name.*

---

## 7.2 Characteristics of Arrays

1. Elements are of same type (homogeneous)  
2. Stored in continuous memory  
3. Accessed using **index** (usually starting from 0 in C)  
4. Size is fixed at declaration (static arrays)  
5. Random access is possible in O(1) time  

---

## 7.3 Declaration and Representation (C style)

### One-Dimensional Array

```c
int A[5];           // can store 5 integers
int B[5] = {10, 20, 30, 40, 50};
```

Memory view (assume int takes 2 bytes, base address 1000):

| Index | Value | Address |
|---|---|---|
| A[0] | 10 | 1000 |
| A[1] | 20 | 1002 |
| A[2] | 30 | 1004 |
| A[3] | 40 | 1006 |
| A[4] | 50 | 1008 |

### Address calculation (1-D)

```
Address of A[i] = Base Address + i * Size_of_each_element
```

---

## 7.4 Two-Dimensional Arrays (Matrices)

```c
int M[3][4];   // 3 rows, 4 columns
```

Conceptually:

```
        Col0  Col1  Col2  Col3
Row0    a00   a01   a02   a03
Row1    a10   a11   a12   a13
Row2    a20   a21   a22   a23
```

### Storage methods

1. **Row-major order** (C language default): row by row  
2. **Column-major order** (Fortran style): column by column  

### Address in row-major (0-based)

```
Address(M[i][j]) = Base + (i * number_of_columns + j) * size
```

---

## 7.5 Types of Arrays

| Type | Description |
|---|---|
| **1-D Array** | Single row of elements |
| **2-D Array** | Table / matrix |
| **Multi-dimensional** | 3-D and higher |
| **Static Array** | Size fixed at compile time |
| **Dynamic Array** | Size decided at runtime (malloc / new) |

---

## 7.6 Operations on Arrays

| Operation | Time (typical) | Notes |
|---|---|---|
| Access by index | O(1) | Fastest feature of arrays |
| Search (unsorted) | O(n) | Linear search |
| Search (sorted) | O(log n) | Binary search |
| Insert at end (if space) | O(1) | Easy |
| Insert at middle/beginning | O(n) | Needs shifting |
| Delete at middle | O(n) | Needs shifting |
| Traversal | O(n) | Visit all |

---

## 7.7 Advantages of Arrays

- Simple and easy to use  
- Fast random access  
- Less memory overhead than linked structures  
- Cache-friendly (contiguous memory)  

## 7.8 Disadvantages of Arrays

- Fixed size (static arrays)  
- Insertion / deletion costly in middle  
- Wastage if allocated size not fully used  
- Cannot easily grow/shrink  

---

## 7.9 Applications of Arrays

1. Storing lists of marks, salaries, temperatures  
2. Implementing matrices and tables  
3. Implementing other DS: stacks, queues, heaps  
4. Image processing (2-D pixel grids)  
5. Lookup tables  

---

## 7.10 Simple Programs (for lab / teaching)

### Program idea 1: Sum of array elements

```c
int sum = 0;
for(i = 0; i < n; i++)
    sum = sum + A[i];
```

Complexity: **O(n)** time, **O(1)** extra space

### Program idea 2: Find maximum

```c
max = A[0];
for(i = 1; i < n; i++)
    if(A[i] > max)
        max = A[i];
```

Complexity: **O(n)**

### Program idea 3: Linear search

```c
for(i = 0; i < n; i++)
    if(A[i] == key)
        return i;   // found
return -1;          // not found
```

---

# 8. Various Types of Data Structures

## 8.1 Broad Classification

```
                 DATA STRUCTURES
                        |
        ---------------------------------
        |                               |
   Primitive                      Non-Primitive
        |                               |
  int, float, char...     -------------------------
                          |                       |
                       Linear                 Non-Linear
                          |                       |
            --------------------------      -------------
            |        |        |             |           |
         Array    Linked   Stack/Queue     Tree       Graph
                   List
```

---

## 8.2 Linear Data Structures

Elements form a sequence.

### (A) Array
Already covered — contiguous, fixed-size (usually), random access.

### (B) Linked List
Collection of nodes where each node has:

- **Data**  
- **Pointer/link** to next node  

```
[Data|Next] → [Data|Next] → [Data|Next] → NULL
```

- Dynamic size  
- Insertion/deletion easy (no shifting)  
- No random access (must traverse)  

Types: Singly, Doubly, Circular

### (C) Stack
LIFO — **Last In First Out**

```
Push → [ 30 ]
       [ 20 ]
       [ 10 ] ← bottom
```

Operations: push, pop, peek/top, isEmpty  
Applications: undo, recursion, expression evaluation, function calls

### (D) Queue
FIFO — **First In First Out**

```
Front → [10] [20] [30] ← Rear
```

Operations: enqueue, dequeue, front, isEmpty  
Applications: printing queue, CPU scheduling, BFS

---

## 8.3 Non-Linear Data Structures

### (A) Tree
Hierarchical structure with root and children.

```
        [Root]
       /      \
    [A]        [B]
   /  \       /
 [C]  [D]   [E]
```

Special tree: **Binary Tree** (max 2 children)  
Applications: file systems, expression trees, databases (BST, B-trees)

### (B) Graph
Set of vertices connected by edges.

```
(A)—(B)
 |  / |
(C)—(D)
```

Applications: maps, social networks, networks routing

---

## 8.4 Comparison Table (Very Important for Exams)

| DS | Access | Insert/Delete | Memory | Structure |
|---|---|---|---|---|
| Array | Fast O(1) | Slow in middle | Contiguous | Linear |
| Linked List | Slow O(n) | Fast (given pointer) | Dynamic nodes | Linear |
| Stack | Top only | Top only | Array/List | Linear (LIFO) |
| Queue | Ends only | Ends only | Array/List | Linear (FIFO) |
| Tree | Hierarchical | Depends | Dynamic | Non-linear |
| Graph | Network | Depends | Dynamic | Non-linear |

---

# 9. Static and Dynamic Memory Allocation

## 9.1 What is Memory Allocation?

**Memory allocation** is the process of reserving memory space for variables and data structures during program execution.

Two main types:

1. **Static Memory Allocation**  
2. **Dynamic Memory Allocation**

---

## 9.2 Static Memory Allocation

Memory is allocated **at compile time**. Size is fixed before program runs.

### Features

- Size known in advance  
- Allocation done by compiler  
- Fast access  
- Memory remains till end of program/scope  
- Cannot grow/shrink during execution  

### Example (C)

```c
int a;           // static allocation for one int
int arr[100];    // 100 integers reserved at compile time
```

### Advantages

- Simple  
- Fast  
- No overhead of allocation functions  

### Disadvantages

- Size must be known beforehand  
- Memory may be wasted  
- Cannot handle variable amount of data well  

---

## 9.3 Dynamic Memory Allocation

Memory is allocated **at run time** as per need, from the **heap**.

### Features

- Size can be decided during execution  
- Uses special functions / operators  
- Can grow and free memory when not needed  
- More flexible, slightly more complex  

### In C language (important for BCA/BSc)

| Function | Purpose |
|---|---|
| `malloc()` | Allocate memory block (uninitialized) |
| `calloc()` | Allocate and initialize to zero |
| `realloc()` | Resize previously allocated block |
| `free()` | Release allocated memory |

### Example (C)

```c
int *p;
int n;
scanf("%d", &n);
p = (int*) malloc(n * sizeof(int));   // allocate for n integers

if(p == NULL) {
    // allocation failed
}

// use p[0] ... p[n-1]

free(p);   // release memory
```

### In C++

```cpp
int *p = new int[n];
delete[] p;
```

---

## 9.4 Static vs Dynamic — Comparison Table

| Point | Static | Dynamic |
|---|---|---|
| When allocated | Compile time | Run time |
| Size | Fixed | Variable |
| Memory area | Stack / Data segment | Heap |
| Flexibility | Low | High |
| Speed | Generally faster | Slightly slower |
| Wastage | Possible unused space | Can allocate exact need |
| Manual free? | Automatic (scope based) | Programmer must free (`free`) |
| Example | `int a[50];` | `malloc`, `new` |

---

## 9.5 Memory Leak (Teaching Point)

If dynamic memory is allocated but never freed, it causes **memory leak** — memory remains occupied until program ends / system reclaims it.

**Rule:** Every `malloc`/`calloc`/`new` should eventually have matching `free`/`delete`.

---

## 9.6 Stack Memory vs Heap Memory (Quick View)

| Stack | Heap |
|---|---|
| Automatic variables, function calls | Dynamic allocation |
| Managed automatically | Managed by programmer |
| Limited size | Larger (generally) |
| Fast allocation | Slower allocation |

---

# 10. Functions

## 10.1 What is a Function?

A **function** is a named, reusable block of code that performs a specific task.

> Exam definition:  
> *A function is a self-contained block of statements that performs a particular task and can be called from other parts of the program.*

---

## 10.2 Why Use Functions?

1. **Modularity** — break large problem into small parts  
2. **Reusability** — write once, use many times  
3. **Readability** — program becomes clearer  
4. **Easy debugging / testing**  
5. **Avoid code duplication**  

---

## 10.3 Types of Functions

### Based on origin

| Type | Meaning |
|---|---|
| **Library / Built-in** | Already available (`printf`, `scanf`, `sqrt`) |
| **User-defined** | Created by programmer |

### Based on arguments and return value (C)

1. No argument, no return value  
2. With argument, no return value  
3. No argument, with return value  
4. With argument, with return value  

---

## 10.4 General Form (C)

```c
return_type function_name(parameter_list)
{
    // body
    return value;   // if return_type is not void
}
```

### Example: Sum of two numbers

```c
int add(int a, int b)
{
    int s;
    s = a + b;
    return s;
}

// Calling:
result = add(5, 7);   // result becomes 12
```

---

## 10.5 Function Prototype / Declaration

Tells compiler about function name, return type, and parameters before use.

```c
int add(int, int);   // prototype
```

---

## 10.6 Actual vs Formal Parameters

| Actual Parameters | Formal Parameters |
|---|---|
| Values passed at call | Variables in function definition |
| Example: `add(5, 7)` | Example: `int add(int a, int b)` |

---

## 10.7 Call by Value vs Call by Reference

| Call by Value | Call by Reference |
|---|---|
| Copy of data is passed | Address / reference is passed |
| Original not changed | Original can be changed |
| Default in C for simple types | Using pointers in C |

### Call by value example

```c
void modify(int x) {
    x = x + 10;     // local copy changes
}
```

### Call by reference (using pointer)

```c
void modify(int *x) {
    *x = *x + 10;   // original changes
}
```

---

## 10.8 Scope and Lifetime (Brief)

- **Local variables:** inside function; exist only during function execution  
- **Global variables:** declared outside; accessible throughout program  

---

## 10.9 Functions and Data Structures

Functions are used to implement DS operations cleanly:

- `push()`, `pop()` for stack  
- `enqueue()`, `dequeue()` for queue  
- `insert()`, `delete()`, `search()` for lists/arrays  

This keeps code modular and exam-friendly.

---

# 11. Recursion

## 11.1 What is Recursion?

**Recursion** is a process in which a function calls **itself** directly or indirectly to solve a problem.

> Exam definition:  
> *Recursion is a technique where a function solves a problem by calling itself with a smaller input until a base condition is reached.*

---

## 11.2 Requirements of Recursion

Every recursive function needs:

1. **Base case (terminating condition)** — when to stop  
2. **Recursive case** — function calls itself with smaller/simpler input  

Without base case → **infinite recursion** → stack overflow.

---

## 11.3 How Recursion Works (Stack Concept)

Each recursive call creates a new **activation record / stack frame** storing:

- Parameters  
- Local variables  
- Return address  

When base case is reached, frames return one by one (**unwinding**).

---

## 11.4 Classic Example 1: Factorial

Mathematical definition:

```
n! = 1                 if n = 0 or n = 1     (base)
n! = n * (n-1)!        if n > 1              (recursive)
```

### Recursive C function

```c
int fact(int n)
{
    if(n == 0 || n == 1)
        return 1;              // base case
    else
        return n * fact(n-1);  // recursive case
}
```

### Trace for fact(4)

```
fact(4)
= 4 * fact(3)
= 4 * 3 * fact(2)
= 4 * 3 * 2 * fact(1)
= 4 * 3 * 2 * 1
= 24
```

**Time:** O(n)  
**Space (stack):** O(n)

---

## 11.5 Classic Example 2: Fibonacci

```
Fib(0) = 0
Fib(1) = 1
Fib(n) = Fib(n-1) + Fib(n-2)
```

```c
int fib(int n)
{
    if(n == 0) return 0;
    if(n == 1) return 1;
    return fib(n-1) + fib(n-2);
}
```

> Note: Naive recursive Fibonacci is **O(2ⁿ)** — inefficient but pedagogically important.

---

## 11.6 Classic Example 3: Sum of digits / Sum 1 to N

```c
int sumN(int n)
{
    if(n == 0)
        return 0;
    return n + sumN(n-1);
}
```

---

## 11.7 Direct vs Indirect Recursion

| Direct | Indirect |
|---|---|
| Function calls itself | A calls B, B calls A |
| `f() { ... f(); }` | `A(){ B(); }` and `B(){ A(); }` |

---

## 11.8 Recursion vs Iteration

| Point | Recursion | Iteration |
|---|---|---|
| Approach | Function calls itself | Uses loops |
| Code elegance | Often shorter/clearer for trees | Usually straightforward |
| Memory | Uses call stack | Generally less memory |
| Speed | May be slower (overhead) | Often faster |
| Risk | Stack overflow if too deep | Loop control errors |
| Best for | Trees, divide-conquer, backtracking | Simple repetitive tasks |

---

## 11.9 Advantages of Recursion

- Clean solution for naturally recursive problems  
- Reduces complex logic into elegant code  
- Ideal for trees, graphs (DFS), Towers of Hanoi, etc.  

## 11.10 Disadvantages of Recursion

- Extra memory for stack  
- Can be slower  
- Harder to debug for beginners  
- Risk of infinite recursion  

---

## 11.11 When to Prefer Recursion

Prefer recursion when:

- Problem definition is recursive (factorial, tree traversal)  
- Divide and conquer algorithms  
- Backtracking problems  

Prefer iteration when:

- Simple loops are enough  
- Performance and memory are critical  

---

# 12. Summary Cheat Sheet

| Topic | One-line key point |
|---|---|
| Algorithm | Finite step-by-step solution method |
| Flowchart | Pictorial form of algorithm |
| Analysis | Study of time/space behavior |
| Complexity | Growth rate vs input size n |
| Big-O | Upper bound of time/space |
| Data Structure | Organized storage + operations |
| Array | Homogeneous contiguous collection |
| Linear DS | Array, List, Stack, Queue |
| Non-linear DS | Tree, Graph |
| Static allocation | Compile-time fixed memory |
| Dynamic allocation | Runtime heap memory (`malloc`) |
| Function | Reusable named code block |
| Recursion | Function calling itself with base case |

### Must-remember complexities

| Algorithm / Pattern | Complexity |
|---|---|
| Single loop | O(n) |
| Nested loop (n×n) | O(n²) |
| Divide by 2 each time | O(log n) |
| Binary search | O(log n) |
| Bubble/Selection/Insertion sort | O(n²) |
| Merge sort | O(n log n) |
| Naive recursive Fibonacci | O(2ⁿ) |

---

# 13. Exam Practice Questions

## 13.1 Short Answer (2–5 marks)

1. Define algorithm. List any four characteristics.  
2. What is a flowchart? Draw symbols for Start, Process, Decision, I/O.  
3. Differentiate algorithm and flowchart.  
4. What is time complexity? Explain Big-O notation with example.  
5. Define data structure. Give two examples of linear and non-linear DS.  
6. What is an array? State any three advantages.  
7. Differentiate static and dynamic memory allocation.  
8. What is recursion? Write recursive definition of factorial.  
9. Explain best, worst, and average case with linear search.  
10. What is a function? Why are functions used?  

## 13.2 Long Answer (8–12 marks)

1. Explain characteristics of algorithm with suitable example. Draw flowchart to find largest of three numbers.  
2. What is complexity of an algorithm? Explain common asymptotic complexities with examples.  
3. Explain classification of data structures with neat diagram. Compare array and linked list.  
4. Explain static and dynamic memory allocation in detail with C examples.  
5. What is recursion? Explain with factorial example and compare recursion with iteration.  

## 13.3 Write Algorithms / Draw Flowcharts

1. Check whether a number is prime.  
2. Find factorial of a number (iterative).  
3. Find sum and average of n numbers stored in an array.  
4. Search an element using linear search.  
5. Swap two numbers using a function.  

## 13.4 Find Time Complexity

1. Single `for` loop from 1 to n → ?  
2. Two nested loops each 1 to n → ?  
3. `i = n; while(i >= 1){ i = i/2; }` → ?  
4. Bubble sort → ?  

**Answers:** 1) O(n)  2) O(n²)  3) O(log n)  4) O(n²)

---

# Teaching Guide for Faculty

## Suggested Lecture Plan (8–10 hours)

| Lecture | Topics | Hours |
|---|---|---|
| L1 | Algorithms: definition, characteristics, examples | 1 |
| L2 | Flowcharts: symbols, rules, practice problems | 1 |
| L3 | Algorithm analysis + Best/Worst/Average case | 1 |
| L4 | Complexity, Big-O, worked examples | 1–2 |
| L5 | Data structure intro + classification of data | 1 |
| L6 | Arrays: 1-D, 2-D, operations, address calculation | 1 |
| L7 | Types of DS overview + static vs dynamic memory | 1 |
| L8 | Functions + Recursion with traces | 1–2 |

## Classroom Activities

1. Students convert word problems → algorithm → flowchart  
2. Count operations for small code snippets  
3. Trace recursion on board for `fact(5)` and `fib(5)`  
4. Compare `int a[100]` vs `malloc` for variable n  
5. Quick quiz on Big-O ordering  

## Lab Suggestions

1. Write programs for array sum, max, linear search  
2. Implement factorial both iteratively and recursively  
3. Demonstrate `malloc`, `calloc`, `free`  
4. Write user-defined functions for swap and largest-of-three  

---

# End of Unit 1 Notes

**Prepared for:** BCA / B.Sc. Computer Science — Semester 3  
**Unit focus:** Algorithms, Flowcharts, Complexity, Data Structures Basics, Arrays, Memory Allocation, Functions & Recursion  

Students should revise definitions, comparison tables, Big-O list, array address formula, and recursion traces before exams.
