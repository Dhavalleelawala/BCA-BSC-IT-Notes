# Data Structures — Full Practice Exam

**Course:** BCA / B.Sc. (Computer Science / IT) — Semester 3  
**Subject:** Data Structures  
**Total Marks:** 70 (Theory style) + Practical suggestions  
**Time:** 2 Hours 30 Minutes (theory)

Use this for prelim / internals / self-test. Write answers with definitions, diagrams, algorithms, and examples.

---

# SECTION A — Objective / Very Short (1 mark × 10 = 10)

1. Algorithm must terminate after __________ number of steps.  
2. Big-O of binary search is __________.  
3. Array elements are stored in __________ memory locations.  
4. Stack follows __________ principle.  
5. Queue deletion is done from __________ end.  
6. In singly linked list, last node points to __________.  
7. BST inorder traversal gives elements in __________ order.  
8. BFS uses __________ data structure.  
9. Worst-case time of bubble sort is __________.  
10. When two keys map to same hash index, it is called __________.  

<details>
<summary>Answers</summary>

1. Finite  
2. O(log n)  
3. Contiguous / consecutive  
4. LIFO  
5. Front  
6. NULL  
7. Sorted / ascending  
8. Queue  
9. O(n²)  
10. Collision  

</details>

---

# SECTION B — Short Answers (3 marks × 6 = 18)

Answer any **6**.

1. Define algorithm. List any four characteristics.  
2. What is a flowchart? Draw symbols for Start, Process, Decision, I/O.  
3. Differentiate best, worst, and average case.  
4. Define data structure. Give two linear and two non-linear examples.  
5. Differentiate static and dynamic memory allocation.  
6. What is recursion? Write recursive definition of factorial.  
7. Define array. Write 1-D address calculation formula.  
8. What is a pointer? Explain `*` and `&`.  
9. Differentiate primitive and non-primitive data structures.  
10. Define stack. What is overflow and underflow?  
11. Differentiate linear queue and circular queue.  
12. What is doubly linked list? Give two advantages.  
13. Define Binary Search Tree with example property.  
14. Differentiate BFS and DFS.  
15. What is hashing? What is collision?  

---

# SECTION C — Long Answers (8 marks × 4 = 32)

Answer any **4**.

1. Explain algorithm characteristics and complexity (Big-O) with common orders and examples. Draw flowchart to find largest of three numbers.  
2. Explain arrays (1-D and 2-D), address calculation, and relationship between arrays and pointers with example.  
3. Classify data structures into primitive and non-primitive. Explain linear and non-linear with neat diagram.  
4. Explain stack with array implementation. Write PUSH/POP algorithms and any four applications.  
5. Explain queue, circular queue, dequeue, and priority queue with differences.  
6. Explain singly linked list operations (insert/delete) with diagrams/algorithms.  
7. Explain binary tree types, BST, and tree traversals (inorder/preorder/postorder) with example.  
8. Explain searching (linear/binary) and sorting (bubble/selection/quick/merge) with complexity comparison.  
9. Explain graph representations, BFS/DFS, and hashing with any two collision resolution techniques.  

---

# SECTION D — Application / Trace (10 marks × 1 = 10)

Attempt **one**.

### Option 1 — Trace + Construct

1. Construct BST for: `50, 30, 70, 20, 40, 60, 80`  
2. Write Inorder, Preorder, Postorder  
3. Show stack after: PUSH 5, PUSH 8, POP, PUSH 3, PUSH 9, POP  
4. Evaluate postfix: `5 3 + 2 *`

### Option 2 — Design + Complexity

Design a student marks system conceptually using:

- Array of structures OR linked list of student nodes  
- Search by roll number  
- Sort by percentage  

Explain which DS you choose and why, with time complexity of search/sort.

---

# PRACTICAL / LAB EXAM SETS (30 Marks Pattern)

## Set A

1. Array: sum, average, max, min (8)  
2. Stack using array: push, pop, display (menu) (10)  
3. Linear + Binary search (8)  
4. Viva (4)  

## Set B

1. Singly linked list: insert beg/end, delete beg, display (12)  
2. Bubble OR Selection sort (8)  
3. Factorial recursive + iterative (6)  
4. Viva (4)  

## Set C

1. Circular queue enqueue/dequeue/display (10)  
2. BST insert + inorder traversal (10)  
3. Hashing with linear probing (insert/search) (6)  
4. Viva (4)  

## Set D

1. Queue using array (8)  
2. Matrix addition / transpose (8)  
3. Merge sort OR Quick sort (10)  
4. Viva (4)  

---

# VIVA VOCE BANK

1. Why analyze algorithms?  
2. Why circular queue is better than linear queue?  
3. Why linked list over array for frequent insert/delete?  
4. What happens if recursive function has no base case?  
5. Why binary search needs sorted data?  
6. Can Dijkstra handle negative weights?  
7. Difference between complete and full binary tree?  
8. AVL balance factor allowed values?  
9. B-Tree vs B+ Tree — where is data stored?  
10. Chaining vs linear probing?

---

# UNIT-WISE QUICK BLUEPRINT

| Unit | Must-Revise |
|---|---|
| 1 | Algorithm traits, flowchart symbols, Big-O list, recursion |
| 2 | Array address formulas, pointers, `->`, string `\0`, programs |
| 3 | Classification diagram, primitive vs non-primitive, linear vs non-linear |
| 4 | LIFO/FIFO, push/pop, circular queue `%`, dequeue, priority queue |
| 5 | List types, BST property, 3 traversals, AVL/B/B+ overview |
| 6 | Matrix vs list, BFS/DFS, sort complexity table, hashing CRT |

---

# 7-Day Revision Plan

| Day | Focus |
|---|---|
| 1 | Unit 1 theory + complexity drill |
| 2 | Unit 2 arrays/pointers programs |
| 3 | Unit 3 classification diagrams + Unit 4 stack/queue |
| 4 | Unit 5 linked list + tree traversals/BST |
| 5 | Unit 6 graphs + searching/sorting dry-runs |
| 6 | Hashing + full program revision |
| 7 | Full practice exam + viva |

---

# Scoring Tips for Students

1. Start long answers with **exact definition**  
2. Always draw **diagram** for DS questions  
3. Write **algorithm steps** numbered clearly  
4. Give **time complexity** wherever relevant  
5. For programs: mention logic + key code, not only output  
6. Comparison questions → use **tables**  

---

# Must-Memorize Boxes

### Complexity order
```
O(1) < O(log n) < O(n) < O(n log n) < O(n²) < O(2ⁿ)
```

### Traversals
```
Inorder   = Left Root Right
Preorder  = Root Left Right
Postorder = Left Right Root
```

### Circular queue
```
next = (index + 1) % MAX
full when (rear + 1) % MAX == front
```

### Sort complexities
```
Bubble/Selection : O(n²)
Quick (avg)      : O(n log n)
Merge            : O(n log n) always
```

---

**All the best for Sem 3 Data Structures exams!**

Notes folder:

`Desktop\test\Data structure\`
