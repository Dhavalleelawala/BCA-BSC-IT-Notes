# Unit 4: Stacks and Queues

**Course:** BCA / B.Sc. (Computer Science) — Semester 3  
**Subject:** Data Structures  
**Weightage:** ~20% (typically 6 lectures)  
**Level:** Beginner to Intermediate  
**Purpose:** Complete teaching notes with definitions, diagrams, algorithms, C programs, and exam questions

---

## Table of Contents

### Part A — Stacks
1. [Introduction to Stack](#1-introduction-to-stack)
2. [Definition of Stack](#2-definition-of-stack)
3. [Stack Implementation](#3-stack-implementation)
4. [Operations of Stack](#4-operations-of-stack)
5. [Applications of Stack](#5-applications-of-stack)
6. [Multiple Stacks](#6-multiple-stacks)

### Part B — Queues
7. [Introduction to Queue](#7-introduction-to-queue)
8. [Definition of Queue](#8-definition-of-queue)
9. [Queue Implementation](#9-queue-implementation)
10. [Operations of Queue](#10-operations-of-queue)
11. [Circular Queue](#11-circular-queue)
12. [Dequeue (Double Ended Queue)](#12-dequeue-double-ended-queue)
13. [Priority Queue](#13-priority-queue)
14. [Multiple Stacks & Queues — Combined Notes](#14-multiple-stacks--queues--combined-notes)

15. [Programs (Lab Ready)](#15-programs-lab-ready)
16. [Summary Cheat Sheet](#16-summary-cheat-sheet)
17. [Exam Practice Questions](#17-exam-practice-questions)

---

## Learning Outcomes

After this unit, students will be able to:

- Define stack and explain LIFO principle  
- Implement stack using array (and conceptually using linked list)  
- Perform push, pop, peek, isEmpty, isFull  
- Explain applications of stack (expressions, recursion, undo, etc.)  
- Implement multiple stacks in one array  
- Define queue and explain FIFO principle  
- Implement linear queue, circular queue, dequeue, and priority queue  
- Compare stack vs queue and different queue variants  

---

# PART A — STACKS

---

# 1. Introduction to Stack

## 1.1 Real-life Examples

A **stack** works like:

1. **Stack of plates** — last plate kept is the first plate removed  
2. **Pile of books** — top book is taken first  
3. **Browser Back button** — last visited page comes first when you go back  
4. **Undo in editors** — last action is undone first  

```
        |  Plate 3 |  ← Top (removed first)
        |  Plate 2 |
        |  Plate 1 |  ← Bottom
        +----------+
```

## 1.2 Why Study Stack?

Stack is a fundamental linear data structure used in:

- Expression evaluation and conversion  
- Function calls / recursion  
- Undo-redo features  
- Syntax parsing in compilers  
- Memory management (call stack)  

---

# 2. Definition of Stack

> **Exam definition:**  
> *A stack is a linear data structure in which insertion and deletion of elements are performed only at one end called the **TOP**. It follows the **LIFO** (Last In First Out) principle.*

### Key terms

| Term | Meaning |
|---|---|
| **TOP** | Index/pointer to the uppermost element |
| **LIFO** | Last inserted element is removed first |
| **Push** | Insert element at TOP |
| **Pop** | Delete element from TOP |
| **Underflow** | Pop from empty stack |
| **Overflow** | Push into full stack |

### Visual model

```
PUSH 10, 20, 30

   Empty          After 10       After 20       After 30
   +---+          +----+         +----+         +----+
   |   |          |    |         |    |         | 30 | ← TOP
   |   |          |    |         | 20 | ← TOP   | 20 |
   |   |          | 10 | ← TOP   | 10 |         | 10 |
   +---+          +----+         +----+         +----+
   TOP = -1       TOP = 0        TOP = 1        TOP = 2
```

POP once → removes **30** (last inserted).

---

# 3. Stack Implementation

A stack can be implemented in two main ways:

1. **Using Array** (Static / Sequential)  
2. **Using Linked List** (Dynamic)

---

## 3.1 Array Implementation of Stack

### Idea

- Use a 1-D array `S[MAX]`  
- Maintain integer variable `TOP`  
- Initially `TOP = -1` (stack empty)  
- On push: `TOP++` then store value  
- On pop: take `S[TOP]` then `TOP--`

### Declaration

```c
#define MAX 50

int stack[MAX];
int TOP = -1;
```

### Memory view

```
Index:   0     1     2     3    ...   MAX-1
Array: [ 10 ][ 20 ][ 30 ][   ] .... [     ]
                         ↑
                        TOP = 2
```

### Advantages of Array Stack

- Simple to implement  
- Fast access  
- No pointer overhead  

### Disadvantages

- Fixed size → overflow possible  
- Memory may be wasted if size too large  

---

## 3.2 Linked List Implementation of Stack (Concept)

Each node:

```
[ Data | Next ]
```

`TOP` is a pointer to the first node.

```
TOP → [30|*] → [20|*] → [10|*] → NULL
```

- Push = insert at beginning  
- Pop = delete from beginning  

### Advantages

- Dynamic size (grows as needed)  
- No overflow until memory is full  

### Disadvantages

- Extra memory for pointers  
- Slightly more complex  

> For Sem 3 exams: **array implementation is most commonly asked with full programs**.

---

# 4. Operations of Stack

## 4.1 List of Basic Operations

| Operation | Description |
|---|---|
| `push(x)` | Insert element x at TOP |
| `pop()` | Remove and return TOP element |
| `peek()` / `top()` | Read TOP element without deleting |
| `isEmpty()` | Check if stack is empty |
| `isFull()` | Check if stack is full (array) |
| `display()` | Print all elements (optional) |

---

## 4.2 Algorithm: isEmpty

```
Algorithm isEmpty()
1. If TOP == -1 then
      return TRUE
   Else
      return FALSE
```

---

## 4.3 Algorithm: isFull

```
Algorithm isFull()
1. If TOP == MAX - 1 then
      return TRUE
   Else
      return FALSE
```

---

## 4.4 Algorithm: PUSH

```
Algorithm PUSH(ITEM)
1. If TOP == MAX - 1 then
      Print "Stack Overflow"
      Exit
2. TOP = TOP + 1
3. STACK[TOP] = ITEM
4. Exit
```

### Trace

```
MAX = 5, TOP = -1
PUSH 10 → TOP=0, STACK[0]=10
PUSH 20 → TOP=1, STACK[1]=20
PUSH 30 → TOP=2, STACK[2]=30
```

---

## 4.5 Algorithm: POP

```
Algorithm POP()
1. If TOP == -1 then
      Print "Stack Underflow"
      Exit
2. ITEM = STACK[TOP]
3. TOP = TOP - 1
4. Return ITEM
```

### Trace

```
STACK: 10 20 30 (TOP=2)
POP → ITEM=30, TOP=1
POP → ITEM=20, TOP=0
```

---

## 4.6 Algorithm: PEEK / TOP

```
Algorithm PEEK()
1. If TOP == -1 then
      Print "Stack is Empty"
      Exit
2. Return STACK[TOP]
```

Does **not** change TOP.

---

## 4.7 Time Complexity of Stack Operations

| Operation | Time |
|---|---|
| Push | O(1) |
| Pop | O(1) |
| Peek | O(1) |
| isEmpty / isFull | O(1) |
| Display all | O(n) |

All main operations are **constant time** — that is why stack is efficient.

---

# 5. Applications of Stack

## 5.1 Important Applications (Exam Favorite)

1. **Expression Conversion**
   - Infix → Postfix  
   - Infix → Prefix  

2. **Expression Evaluation**
   - Evaluate postfix / prefix expressions  

3. **Balanced Parentheses Checking**
   - Check whether `()`, `{}`, `[]` are correctly matched  

4. **Function Calls / Recursion**
   - System uses call stack to store return addresses and local variables  

5. **Undo / Redo operations**
   - Text editors, graphic tools  

6. **Backtracking**
   - Maze solving, puzzle games, syntax analysis  

7. **Browser History / Back button**  

8. **Reversing a string / list**  

9. **Tower of Hanoi** (conceptual)  

10. **Memory management** (runtime stack)

---

## 5.2 Application Deep Dive 1: Reversing a String

Push all characters, then pop all → reversed order.

```
Input:  H E L L O
Push → stack top = O
Pop  → O L L E H
```

---

## 5.3 Application Deep Dive 2: Balanced Parentheses

```
Algorithm:
1. Scan each character
2. If opening bracket → PUSH
3. If closing bracket →
      - if stack empty → NOT balanced
      - else POP and check matching type
4. At end, stack must be empty for balanced expression
```

Example:

```
( a + b )  → Balanced
( a + b    → Not balanced
( a + b ]  → Not balanced
```

---

## 5.4 Application Deep Dive 3: Infix to Postfix (Overview)

**Infix:** `A + B` (operator between operands)  
**Postfix:** `A B +` (operator after operands)  
**Prefix:** `+ A B` (operator before operands)

### Why convert?

Computers evaluate postfix/prefix easily using stack (no operator precedence scanning needed at runtime).

### High-level steps (Infix → Postfix)

1. Read symbols left to right  
2. Operand → output  
3. Operator → push/pop based on precedence  
4. `(` → push; `)` → pop until `(`  
5. At end pop remaining operators  

**Example:**

```
Infix:   A + B * C
Postfix: A B C * +
```

---

## 5.5 Application Deep Dive 4: Postfix Evaluation

```
Algorithm:
1. Scan postfix left to right
2. If operand → PUSH
3. If operator →
      POP two operands
      Apply operator
      PUSH result
4. Final value in stack is answer
```

**Example:** `5 3 + 2 *`

```
Push 5
Push 3
+ → pop 3,5 → 5+3=8 → push 8
Push 2
* → pop 2,8 → 8*2=16 → push 16
Answer = 16
```

---

# 6. Multiple Stacks

## 6.1 What are Multiple Stacks?

> **Exam definition:**  
> *Multiple stacks means implementing two or more stacks in a single array (or memory space) to utilize memory efficiently.*

Most common exam topic: **Two stacks in one array**.

---

## 6.2 Why Multiple Stacks?

In a single stack array, free space may remain unused at one end while another stack overflows.  
Multiple stacks share one array so free space can be used more flexibly.

---

## 6.3 Two Stacks in One Array

### Idea

- Array size = `MAX`  
- **Stack 1** grows from **left → right**  
- **Stack 2** grows from **right → left**  

```
Index:  0   1   2   3   4   5   6   7
       [A1][A2][  ][  ][  ][  ][B2][B1]
         ↑                       ↑
       TOP1                    TOP2

TOP1 starts at -1
TOP2 starts at MAX
```

### Overflow condition

```
Overflow when TOP1 + 1 == TOP2
(i.e., no empty slot between them)
```

---

## 6.4 Algorithms for Two Stacks

### Push in Stack 1

```
Algorithm PUSH1(ITEM)
1. If TOP1 + 1 == TOP2 then
      Print "Overflow"
      Exit
2. TOP1 = TOP1 + 1
3. A[TOP1] = ITEM
```

### Push in Stack 2

```
Algorithm PUSH2(ITEM)
1. If TOP1 + 1 == TOP2 then
      Print "Overflow"
      Exit
2. TOP2 = TOP2 - 1
3. A[TOP2] = ITEM
```

### Pop from Stack 1

```
Algorithm POP1()
1. If TOP1 == -1 then Underflow
2. ITEM = A[TOP1]
3. TOP1 = TOP1 - 1
4. Return ITEM
```

### Pop from Stack 2

```
Algorithm POP2()
1. If TOP2 == MAX then Underflow
2. ITEM = A[TOP2]
3. TOP2 = TOP2 + 1
4. Return ITEM
```

---

## 6.5 More than Two Stacks (Concept)

For **n stacks** in one array:

- Divide array into n equal parts, **or**  
- Use flexible boundary shifting (more advanced)

For Sem 3: focus on **two stacks in one array**.

---

## 6.6 Advantages & Disadvantages of Multiple Stacks

**Advantages**

- Better memory utilization  
- One array serves multiple stacks  

**Disadvantages**

- Slightly complex logic  
- One stack may still block another if boundaries meet  
- Harder to manage for many stacks  

---

# PART B — QUEUES

---

# 7. Introduction to Queue

## 7.1 Real-life Examples

A **queue** works like:

1. Ticket counter line — first person is served first  
2. Printer queue — first document printed first  
3. Call center waiting list  
4. Traffic at toll booth  

```
Front →  A   B   C   D  ← Rear
         (first)       (last joined)
```

Person A entered first → A leaves first (**FIFO**).

---

# 8. Definition of Queue

> **Exam definition:**  
> *A queue is a linear data structure in which insertion is done at one end called **REAR** and deletion is done at the other end called **FRONT**. It follows the **FIFO** (First In First Out) principle.*

### Key terms

| Term | Meaning |
|---|---|
| **FRONT** | End from where deletion (dequeue) happens |
| **REAR** | End where insertion (enqueue) happens |
| **FIFO** | First inserted element is removed first |
| **Enqueue** | Insert at REAR |
| **Dequeue** | Delete from FRONT |
| **Underflow** | Delete from empty queue |
| **Overflow** | Insert into full queue |

### Visual

```
Enqueue 10, 20, 30

Front                Rear
  ↓                   ↓
[ 10 ][ 20 ][ 30 ]
```

Dequeue → removes **10**.

---

# 9. Queue Implementation

## 9.1 Ways to Implement Queue

1. **Using Array** (Linear Queue)  
2. **Using Circular Array** (Circular Queue)  
3. **Using Linked List** (Dynamic Queue)

---

## 9.2 Linear Queue Using Array

### Declaration

```c
#define MAX 50
int queue[MAX];
int front = -1, rear = -1;
```

### Initial state

```
front = -1, rear = -1   → Empty queue
```

### After insertions

```
Index:  0    1    2    3
      [10] [20] [30] [  ]
        ↑          ↑
      front       rear
```

---

## 9.3 Problem with Linear Queue

After several deletions, free space at the beginning **cannot be reused**.

```
After deleting 10 and 20:

Index:  0    1    2    3
      [  ] [  ] [30] [40]
                 ↑    ↑
               front rear

Space at index 0 and 1 is wasted!
```

Even if empty slots exist at front, rear may reach `MAX-1` → false overflow.

**Solution:** Use **Circular Queue**.

---

## 9.4 Linked List Queue (Concept)

```
Front → [10|*] → [20|*] → [30|*] → NULL
                              ↑
                             Rear
```

- Enqueue = insert at end  
- Dequeue = delete from beginning  
- Dynamic size, no fixed overflow  

---

# 10. Operations of Queue

## 10.1 Basic Operations

| Operation | Meaning |
|---|---|
| `enqueue(x)` / `insert(x)` | Insert at REAR |
| `dequeue()` / `delete()` | Remove from FRONT |
| `peek()` / `front()` | See FRONT element |
| `isEmpty()` | Check empty |
| `isFull()` | Check full |
| `display()` | Show all elements |

---

## 10.2 Algorithm: Enqueue (Linear Queue)

```
Algorithm ENQUEUE(ITEM)
1. If REAR == MAX - 1 then
      Print "Queue Overflow"
      Exit
2. If FRONT == -1 then     // first element
      FRONT = 0
3. REAR = REAR + 1
4. QUEUE[REAR] = ITEM
```

---

## 10.3 Algorithm: Dequeue (Linear Queue)

```
Algorithm DEQUEUE()
1. If FRONT == -1 OR FRONT > REAR then
      Print "Queue Underflow"
      Exit
2. ITEM = QUEUE[FRONT]
3. FRONT = FRONT + 1
4. If FRONT > REAR then     // reset after last deletion
      FRONT = REAR = -1
5. Return ITEM
```

---

## 10.4 Algorithm: Peek

```
Algorithm PEEK()
1. If queue empty then print message
2. Else return QUEUE[FRONT]
```

---

## 10.5 Time Complexity

| Operation | Time |
|---|---|
| Enqueue | O(1) |
| Dequeue | O(1) |
| Peek | O(1) |
| Display | O(n) |

---

## 10.6 Applications of Queue

1. CPU scheduling (FCFS)  
2. Printer / spooling queue  
3. Call center / ticket counters  
4. Breadth First Search (BFS) in graphs  
5. Handling requests in web servers  
6. Buffer for data streams  
7. Simulation of real waiting lines  

---

# 11. Circular Queue

## 11.1 Definition

> **Exam definition:**  
> *A circular queue is a queue in which the last position is connected back to the first position, forming a circle, so that free spaces at the beginning can be reused.*

```
        0
     /     \
   7         1
   |         |
   6         2
     \     /
    5 ---- 3
         4
```

Conceptually, after index `MAX-1`, next index is `0`.

---

## 11.2 Why Circular Queue?

Solves memory wastage of linear queue by reusing deleted slots.

---

## 11.3 Important Formulas

```
Next position of REAR  = (REAR + 1) % MAX
Next position of FRONT = (FRONT + 1) % MAX
```

`%` (modulo) wraps around to beginning.

---

## 11.4 Full and Empty Conditions

One common method (leave one slot empty to distinguish full/empty):

| Condition | Meaning |
|---|---|
| `front == -1` | Empty (initial) |
| `(rear + 1) % MAX == front` | Full |
| Otherwise | Space available |

Another method uses a **count** variable.

---

## 11.5 Algorithms for Circular Queue

### Enqueue

```
Algorithm C_ENQUEUE(ITEM)
1. If (REAR + 1) % MAX == FRONT then
      Print "Circular Queue Overflow"
      Exit
2. If FRONT == -1 then        // first insert
      FRONT = REAR = 0
   Else
      REAR = (REAR + 1) % MAX
3. CQ[REAR] = ITEM
```

### Dequeue

```
Algorithm C_DEQUEUE()
1. If FRONT == -1 then
      Print "Circular Queue Underflow"
      Exit
2. ITEM = CQ[FRONT]
3. If FRONT == REAR then      // only one element
      FRONT = REAR = -1
   Else
      FRONT = (FRONT + 1) % MAX
4. Return ITEM
```

---

## 11.6 Example Trace

`MAX = 5`

```
Enqueue 10,20,30,40
front=0, rear=3
[10][20][30][40][  ]

Dequeue, Dequeue → remove 10,20
front=2, rear=3
[  ][  ][30][40][  ]

Enqueue 50,60
rear moves: 4 then 0
[60][  ][30][40][50]
  ↑ rear=0     ↑ front=2
```

Linear queue could not place 60 at beginning; circular queue can.

---

## 11.7 Advantages of Circular Queue

- Efficient memory use  
- No false overflow  
- Same O(1) operations  

## 11.8 Disadvantages

- Slightly complex implementation  
- One slot may be kept empty (in some methods)  
- Harder for beginners to visualize  

---

# 12. Dequeue (Double Ended Queue)

## 12.1 Definition

> **Exam definition:**  
> *A Dequeue (Double Ended Queue) is a linear data structure in which insertion and deletion can be performed at both ends (FRONT and REAR).*

```
Insert/Delete ← [  ][  ][  ][  ] → Insert/Delete
               FRONT          REAR
```

Also written as: **Deque**, **DEQueue**, **Double Ended Queue**.

---

## 12.2 Types of Dequeue

### 1) Input Restricted Dequeue

- Insertion only at **one end** (usually REAR)  
- Deletion from **both ends**

### 2) Output Restricted Dequeue

- Deletion only at **one end** (usually FRONT)  
- Insertion at **both ends**

---

## 12.3 Operations of Dequeue

| Operation | Meaning |
|---|---|
| `insertFront(x)` | Insert at FRONT |
| `insertRear(x)` | Insert at REAR |
| `deleteFront()` | Delete from FRONT |
| `deleteRear()` | Delete from REAR |
| `getFront()` / `getRear()` | Peek ends |

---

## 12.4 Applications of Dequeue

1. Palindrome checking  
2. Scheduling / job stealing algorithms  
3. Sliding window problems  
4. Undo operations at both ends in some systems  
5. A-Steal / multiprocessing queues (advanced)

---

## 12.5 Dequeue vs Queue vs Stack

| Feature | Stack | Queue | Dequeue |
|---|---|---|---|
| Ends used | One (TOP) | Two (FRONT, REAR) | Two (both for insert/delete) |
| Principle | LIFO | FIFO | More flexible |
| Insert | One end | Rear only | Both ends (generally) |
| Delete | One end | Front only | Both ends (generally) |

---

# 13. Priority Queue

## 13.1 Definition

> **Exam definition:**  
> *A priority queue is a special queue in which each element has a priority, and the element with highest (or lowest) priority is deleted first, regardless of arrival order.*

```
Normal Queue: serve by arrival order
Priority Queue: serve by priority value
```

---

## 13.2 Example

Hospital emergency:

| Patient | Priority |
|---|---|
| Minor injury | Low |
| Fracture | Medium |
| Heart attack | High |

Heart attack patient is treated first even if arrived later.

---

## 13.3 Types of Priority Queue

1. **Ascending Priority Queue**  
   - Smallest value = highest priority (deleted first)

2. **Descending Priority Queue**  
   - Largest value = highest priority (deleted first)

---

## 13.4 Implementation Methods

| Method | Insert | Delete highest priority |
|---|---|---|
| Unsorted array | O(1) | O(n) |
| Sorted array | O(n) | O(1) |
| Linked list | Similar trade-offs | Similar trade-offs |
| Heap (advanced) | O(log n) | O(log n) |

For Sem 3: array/list understanding is enough; mention heap as efficient method.

---

## 13.5 Basic Idea (Array Implementation)

### Insert

Insert element with its priority into queue (at end or proper sorted place).

### Delete

Search element with highest priority and remove it.

---

## 13.6 Applications of Priority Queue

1. CPU process scheduling  
2. Hospital emergency systems  
3. Dijkstra’s shortest path algorithm  
4. Huffman coding  
5. Event-driven simulation  
6. Prim’s algorithm (MST)  

---

# 14. Multiple Stacks & Queues — Combined Notes

## 14.1 Implementation of Multiple Stacks / Queues

Syllabus line often written as:

> *Implementation of Multiple Stack Queues...*

Meaning in teaching context:

1. Multiple stacks in one array (already covered)  
2. Multiple queues in one array (similar idea)  
3. Understanding how several stacks/queues share memory  

### Two Queues in One Array (Concept)

- Queue 1 uses left portion  
- Queue 2 uses right portion  
- Or divide array into two halves  

Less common than two stacks, but same goal: **better memory utilization**.

---

## 14.2 Stack vs Queue (Must-Write Comparison)

| Point | Stack | Queue |
|---|---|---|
| Full form principle | LIFO | FIFO |
| Insertion end | TOP | REAR |
| Deletion end | TOP | FRONT |
| Primary operations | Push, Pop | Enqueue, Dequeue |
| Real-life example | Pile of plates | Ticket line |
| Used in | Recursion, expressions | Scheduling, BFS |
| Ends used | One | Two |

---

## 14.3 Variants Summary Chart

```
STACK
 └── Multiple Stacks

QUEUE
 ├── Linear Queue
 ├── Circular Queue
 ├── Dequeue
 │    ├── Input Restricted
 │    └── Output Restricted
 └── Priority Queue
      ├── Ascending
      └── Descending
```

---

# 15. Programs (Lab Ready)

---

## Program 1: Stack Using Array (Push, Pop, Display)

```c
#include <stdio.h>
#define MAX 5

int stack[MAX];
int top = -1;

void push(int item)
{
    if(top == MAX - 1)
    {
        printf("Stack Overflow\n");
        return;
    }
    top++;
    stack[top] = item;
    printf("%d pushed\n", item);
}

void pop()
{
    if(top == -1)
    {
        printf("Stack Underflow\n");
        return;
    }
    printf("%d popped\n", stack[top]);
    top--;
}

void peek()
{
    if(top == -1)
    {
        printf("Stack is empty\n");
        return;
    }
    printf("Top element = %d\n", stack[top]);
}

void display()
{
    int i;
    if(top == -1)
    {
        printf("Stack is empty\n");
        return;
    }
    printf("Stack elements (TOP to BOTTOM):\n");
    for(i = top; i >= 0; i--)
        printf("%d\n", stack[i]);
}

int main()
{
    int choice, item;
    while(1)
    {
        printf("\n1.Push 2.Pop 3.Peek 4.Display 5.Exit\n");
        printf("Enter choice: ");
        scanf("%d", &choice);

        switch(choice)
        {
            case 1:
                printf("Enter item: ");
                scanf("%d", &item);
                push(item);
                break;
            case 2:
                pop();
                break;
            case 3:
                peek();
                break;
            case 4:
                display();
                break;
            case 5:
                return 0;
            default:
                printf("Invalid choice\n");
        }
    }
}
```

---

## Program 2: Two Stacks in One Array

```c
#include <stdio.h>
#define MAX 10

int arr[MAX];
int top1 = -1;
int top2 = MAX;

void push1(int item)
{
    if(top1 + 1 == top2)
    {
        printf("Overflow\n");
        return;
    }
    arr[++top1] = item;
}

void push2(int item)
{
    if(top1 + 1 == top2)
    {
        printf("Overflow\n");
        return;
    }
    arr[--top2] = item;
}

void pop1()
{
    if(top1 == -1)
    {
        printf("Stack1 Underflow\n");
        return;
    }
    printf("Popped from Stack1: %d\n", arr[top1--]);
}

void pop2()
{
    if(top2 == MAX)
    {
        printf("Stack2 Underflow\n");
        return;
    }
    printf("Popped from Stack2: %d\n", arr[top2++]);
}

void display1()
{
    int i;
    if(top1 == -1) { printf("Stack1 empty\n"); return; }
    printf("Stack1: ");
    for(i = top1; i >= 0; i--)
        printf("%d ", arr[i]);
    printf("\n");
}

void display2()
{
    int i;
    if(top2 == MAX) { printf("Stack2 empty\n"); return; }
    printf("Stack2: ");
    for(i = top2; i < MAX; i++)
        printf("%d ", arr[i]);
    printf("\n");
}

int main()
{
    push1(10); push1(20); push1(30);
    push2(100); push2(200);
    display1();
    display2();
    pop1();
    pop2();
    display1();
    display2();
    return 0;
}
```

---

## Program 3: Linear Queue Using Array

```c
#include <stdio.h>
#define MAX 5

int queue[MAX];
int front = -1, rear = -1;

void enqueue(int item)
{
    if(rear == MAX - 1)
    {
        printf("Queue Overflow\n");
        return;
    }
    if(front == -1)
        front = 0;
    rear++;
    queue[rear] = item;
    printf("%d inserted\n", item);
}

void dequeue()
{
    if(front == -1 || front > rear)
    {
        printf("Queue Underflow\n");
        return;
    }
    printf("%d deleted\n", queue[front]);
    front++;
    if(front > rear)
        front = rear = -1;
}

void display()
{
    int i;
    if(front == -1)
    {
        printf("Queue is empty\n");
        return;
    }
    printf("Queue: ");
    for(i = front; i <= rear; i++)
        printf("%d ", queue[i]);
    printf("\n");
}

int main()
{
    enqueue(10);
    enqueue(20);
    enqueue(30);
    display();
    dequeue();
    display();
    return 0;
}
```

---

## Program 4: Circular Queue

```c
#include <stdio.h>
#define MAX 5

int cq[MAX];
int front = -1, rear = -1;

void enqueue(int item)
{
    if((rear + 1) % MAX == front)
    {
        printf("Circular Queue Overflow\n");
        return;
    }
    if(front == -1)
        front = rear = 0;
    else
        rear = (rear + 1) % MAX;

    cq[rear] = item;
    printf("%d inserted\n", item);
}

void dequeue()
{
    if(front == -1)
    {
        printf("Circular Queue Underflow\n");
        return;
    }
    printf("%d deleted\n", cq[front]);

    if(front == rear)
        front = rear = -1;
    else
        front = (front + 1) % MAX;
}

void display()
{
    int i;
    if(front == -1)
    {
        printf("Queue empty\n");
        return;
    }
    printf("Circular Queue: ");
    i = front;
    while(1)
    {
        printf("%d ", cq[i]);
        if(i == rear)
            break;
        i = (i + 1) % MAX;
    }
    printf("\n");
}

int main()
{
    enqueue(10);
    enqueue(20);
    enqueue(30);
    enqueue(40);
    display();
    dequeue();
    dequeue();
    enqueue(50);
    enqueue(60);
    display();
    return 0;
}
```

---

## Program 5: Check Balanced Parentheses Using Stack

```c
#include <stdio.h>
#include <string.h>
#define MAX 100

char stack[MAX];
int top = -1;

void push(char c)
{
    stack[++top] = c;
}

char pop()
{
    return stack[top--];
}

int match(char a, char b)
{
    if(a == '(' && b == ')') return 1;
    if(a == '{' && b == '}') return 1;
    if(a == '[' && b == ']') return 1;
    return 0;
}

int isBalanced(char exp[])
{
    int i;
    char ch, x;
    for(i = 0; i < strlen(exp); i++)
    {
        ch = exp[i];
        if(ch == '(' || ch == '{' || ch == '[')
            push(ch);
        else if(ch == ')' || ch == '}' || ch == ']')
        {
            if(top == -1) return 0;
            x = pop();
            if(!match(x, ch)) return 0;
        }
    }
    return (top == -1);
}

int main()
{
    char exp[MAX];
    printf("Enter expression: ");
    scanf("%s", exp);

    if(isBalanced(exp))
        printf("Balanced\n");
    else
        printf("Not Balanced\n");

    return 0;
}
```

---

## Program 6: Evaluate Postfix Expression (Single-digit operands)

```c
#include <stdio.h>
#include <ctype.h>

int stack[50];
int top = -1;

void push(int x) { stack[++top] = x; }
int pop() { return stack[top--]; }

int main()
{
    char exp[50];
    int i, a, b, result;
    char ch;

    printf("Enter postfix expression (e.g. 53+2*): ");
    scanf("%s", exp);

    for(i = 0; exp[i] != '\0'; i++)
    {
        ch = exp[i];
        if(isdigit(ch))
            push(ch - '0');
        else
        {
            b = pop();
            a = pop();
            switch(ch)
            {
                case '+': result = a + b; break;
                case '-': result = a - b; break;
                case '*': result = a * b; break;
                case '/': result = a / b; break;
            }
            push(result);
        }
    }

    printf("Result = %d\n", pop());
    return 0;
}
```

---

## Program 7: Simple Priority Queue (Descending — higher number first)

```c
#include <stdio.h>
#define MAX 20

int pq[MAX];
int size = 0;

void insert(int item)
{
    int i;
    if(size == MAX)
    {
        printf("Overflow\n");
        return;
    }
    // insert in sorted order (ascending storage; delete from end)
    i = size - 1;
    while(i >= 0 && pq[i] > item)
    {
        pq[i + 1] = pq[i];
        i--;
    }
    pq[i + 1] = item;
    size++;
}

void deleteMax()
{
    if(size == 0)
    {
        printf("Underflow\n");
        return;
    }
    printf("Deleted highest priority: %d\n", pq[size - 1]);
    size--;
}

void display()
{
    int i;
    if(size == 0) { printf("Empty\n"); return; }
    printf("Priority Queue: ");
    for(i = 0; i < size; i++)
        printf("%d ", pq[i]);
    printf("\n");
}

int main()
{
    insert(30);
    insert(10);
    insert(50);
    insert(20);
    display();
    deleteMax();
    display();
    return 0;
}
```

---

# 16. Summary Cheat Sheet

| Topic | One-line key |
|---|---|
| Stack | LIFO; insert/delete at TOP |
| Push | Insert at TOP |
| Pop | Delete from TOP |
| Overflow | Push on full stack |
| Underflow | Pop on empty stack |
| Multiple stacks | ≥2 stacks in one array |
| Queue | FIFO; insert REAR, delete FRONT |
| Linear queue problem | Free front space wasted |
| Circular queue | Reuses space using `% MAX` |
| Dequeue | Insert/delete at both ends |
| Priority queue | Served by priority, not only arrival |
| Stack ops complexity | O(1) |
| Queue ops complexity | O(1) |

### Condition Box

```
Stack empty:     TOP == -1
Stack full:      TOP == MAX - 1

Queue empty:     FRONT == -1 (or FRONT > REAR)
Queue full:      REAR == MAX - 1   (linear)

Circular full:   (REAR + 1) % MAX == FRONT
Circular next:   (index + 1) % MAX
```

### Formula / Identity

```
Stack  : Last In  → First Out
Queue  : First In → First Out
```

---

# 17. Exam Practice Questions

## 17.1 Short Answers (2–5 marks)

1. Define stack. Explain LIFO with example.  
2. Write algorithms for PUSH and POP.  
3. What is stack overflow and underflow?  
4. List any five applications of stack.  
5. What are multiple stacks? Explain two stacks in one array.  
6. Define queue. Explain FIFO with example.  
7. Differentiate stack and queue.  
8. What is circular queue? Why is it needed?  
9. What is dequeue? Explain its types.  
10. What is priority queue? Give two applications.  

## 17.2 Long Answers (8–12 marks)

1. Explain stack with array implementation. Write algorithms and C program for push, pop, display.  
2. Explain applications of stack in detail (expression conversion/evaluation, recursion, parentheses).  
3. Explain multiple stacks with neat diagram and algorithms for push/pop on both stacks.  
4. Explain linear queue and its limitations. Describe circular queue with algorithms and example.  
5. Explain dequeue and priority queue with types, operations, and applications.  

## 17.3 Differentiate (High scoring)

1. Stack vs Queue  
2. Linear Queue vs Circular Queue  
3. Queue vs Dequeue  
4. Queue vs Priority Queue  
5. Array stack vs Linked stack  

## 17.4 Trace / Numerical

1. Show stack after: PUSH 5, PUSH 8, POP, PUSH 3, PUSH 9, POP  
2. Convert infix `A+B*C` to postfix (final answer: `ABC*+`)  
3. Evaluate postfix `23*54*+`  
4. In circular queue of size 5, show front/rear after: ENQ 10,20,30, DEQ, DEQ, ENQ 40,50,60  

## 17.5 Lab / Program Write-ups

1. Menu-driven stack  
2. Two stacks in one array  
3. Linear queue menu program  
4. Circular queue menu program  
5. Balanced parentheses checker  
6. Postfix evaluation  

---

# Teaching Guide for Faculty

## Suggested 6-Lecture Plan (matches 20% weight)

| Lecture | Topics | Hours |
|---|---|---|
| L1 | Stack intro, definition, array implementation, push/pop/peek | 1 |
| L2 | Stack applications + parentheses + postfix overview | 1 |
| L3 | Multiple stacks + programs/practice | 1 |
| L4 | Queue intro, linear queue ops, limitations | 1 |
| L5 | Circular queue (diagrams + algorithms + program) | 1 |
| L6 | Dequeue + Priority queue + full revision / QA | 1 |

## Classroom Activities

1. Simulate stack with a pile of books  
2. Students as queue in class (FIFO demo)  
3. Dry-run circular queue on board with `%`  
4. Convert 3 infix expressions to postfix as group work  
5. Compare charts from memory (stack vs queue)  

## Common Student Mistakes

- Setting initial `TOP = 0` instead of `-1`  
- Forgetting overflow/underflow checks  
- Confusing FRONT/REAR roles  
- Thinking linear queue reuses front space automatically  
- Wrong circular full condition  
- Mixing LIFO and FIFO definitions  

## Quick Oral Quiz

1. Which end is used in stack? → **TOP**  
2. Queue deletion from? → **FRONT**  
3. Fix for linear queue wastage? → **Circular Queue**  
4. Both-end insert/delete? → **Dequeue**  
5. Serve by importance? → **Priority Queue**  

---

# End of Unit 4 Notes

**Prepared for:** BCA / B.Sc. Computer Science — Semester 3  
**Unit focus:** Stacks, Multiple Stacks, Queues, Circular Queue, Dequeue, Priority Queue  

Before exams, revise: definitions, LIFO/FIFO, overflow-underflow, circular queue formulas, comparison tables, and at least one full stack + one circular queue program.
