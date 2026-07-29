# Unit 6: Graphs, Searching, Sorting and Hashing

**Course:** BCA / B.Sc. (Computer Science) — Semester 3  
**Subject:** Data Structures  
**Level:** Beginner to Intermediate  
**Purpose:** Complete teaching notes with definitions, diagrams, algorithms, dry-runs, C programs, and exam questions

---

## Table of Contents

### Part A — Graphs
1. [Introduction to Graphs](#1-introduction-to-graphs)
2. [Representation of Graphs](#2-representation-of-graphs)
3. [Graph Traversals](#3-graph-traversals)
4. [Shortest Path Algorithms](#4-shortest-path-algorithms)

### Part B — Searching and Sorting
5. [Searching](#5-searching)
6. [Types of Searching](#6-types-of-searching)
7. [Sorting](#7-sorting)
8. [Types of Sorting](#8-types-of-sorting)

### Part C — Hashing
9. [Hashing Introduction](#9-hashing-introduction)
10. [Hash Function](#10-hash-function)
11. [Types of Hash Functions](#11-types-of-hash-functions)
12. [Collision](#12-collision)
13. [Collision Resolution Techniques (CRT)](#13-collision-resolution-techniques-crt)
14. [Perfect Hashing](#14-perfect-hashing)

15. [Programs (Lab Ready)](#15-programs-lab-ready)
16. [Summary Cheat Sheet](#16-summary-cheat-sheet)
17. [Exam Practice Questions](#17-exam-practice-questions)

---

## Learning Outcomes

After this unit, students will be able to:

- Represent graphs using adjacency matrix and adjacency list  
- Perform BFS and DFS traversals  
- Explain shortest path ideas (Dijkstra / basic path concepts)  
- Apply linear and binary search  
- Dry-run Bubble, Selection, Quick, and Merge Sort  
- Explain hashing, collisions, CRT methods, and perfect hashing  

---

# PART A — GRAPHS

---

# 1. Introduction to Graphs

## 1.1 Why Graphs?

Many real problems are about **connections**:

- Cities connected by roads  
- Friends on social media  
- Computers in a network  
- Web pages linked by hyperlinks  
- Flights between airports  

A **graph** models objects and relationships between them.

## 1.2 Definition

> **Exam definition:**  
> *A graph G is an ordered pair G = (V, E), where V is a finite set of vertices (nodes) and E is a set of edges (links) connecting pairs of vertices.*

```
Vertices V = {A, B, C, D}
Edges    E = {(A,B), (B,C), (A,C), (C,D)}

    A —— B
    |   /
    |  /
    C —— D
```

## 1.3 Basic Graph Terminology

| Term | Meaning |
|---|---|
| **Vertex / Node** | An endpoint / object |
| **Edge / Arc** | Connection between two vertices |
| **Adjacent vertices** | Two vertices connected by an edge |
| **Degree of vertex** | Number of edges incident on it |
| **Path** | Sequence of vertices connected by edges |
| **Cycle** | Path that starts and ends at same vertex |
| **Connected graph** | Path exists between every pair of vertices |
| **Weighted graph** | Edges have weights/costs |
| **Directed graph (Digraph)** | Edges have direction (A → B) |
| **Undirected graph** | Edges have no direction (A — B) |
| **Simple graph** | No self-loops, no multiple edges |
| **Complete graph** | Every pair of vertices is connected |
| **Loop** | Edge from a vertex to itself |
| **Parallel edges** | Multiple edges between same pair |

## 1.4 Types of Graphs (Overview)

```
GRAPH
 ├── Undirected Graph
 ├── Directed Graph (Digraph)
 ├── Weighted Graph
 ├── Unweighted Graph
 ├── Connected / Disconnected
 ├── Complete Graph
 ├── Cyclic / Acyclic
 └── Tree (special connected acyclic graph)
```

## 1.5 Directed vs Undirected

| Undirected | Directed |
|---|---|
| Edge (A,B) = A—B both ways | Edge A→B one way only |
| Degree = number of incident edges | In-degree + Out-degree |
| Example: road (two-way) | Example: one-way street, Twitter follow |

## 1.6 Applications of Graphs

1. Social networks  
2. Maps and GPS routing  
3. Computer networks  
4. Dependency graphs in compilers/projects  
5. Recommendation systems  
6. Circuit design  
7. Shortest path / network flow problems  

---

# 2. Representation of Graphs

Two common representations:

1. **Adjacency Matrix**  
2. **Adjacency List**

---

## 2.1 Adjacency Matrix

> **Definition:**  
> *An adjacency matrix of a graph with n vertices is an n × n matrix A where A[i][j] = 1 if there is an edge from vertex i to j, otherwise 0.*

For weighted graphs, store weight instead of 1.

### Example

```
Vertices: 0,1,2,3

   0 —— 1
   |    |
   3 —— 2

Adjacency Matrix (undirected):

     0  1  2  3
  0  0  1  0  1
  1  1  0  1  0
  2  0  1  0  1
  3  1  0  1  0
```

### Properties

- Matrix is **symmetric** for undirected graphs  
- Space = **O(n²)**  
- Edge check = **O(1)**  
- Good for **dense graphs** (many edges)

---

## 2.2 Adjacency List

> **Definition:**  
> *An adjacency list represents a graph as an array of lists, where each list stores the neighbors of a vertex.*

```
0 → 1 → 3
1 → 0 → 2
2 → 1 → 3
3 → 0 → 2
```

### Properties

- Space = **O(n + e)**  
- Better for **sparse graphs**  
- Finding all neighbors is efficient  
- Edge existence check may take O(degree)

---

## 2.3 Comparison: Matrix vs List

| Point | Adjacency Matrix | Adjacency List |
|---|---|---|
| Space | O(n²) | O(n + e) |
| Add edge | O(1) | O(1) |
| Check edge | O(1) | O(degree) |
| Best for | Dense graphs | Sparse graphs |
| Memory waste | High if few edges | Low |
| Implementation | 2-D array | Array of linked lists |

---

# 3. Graph Traversals

**Graph traversal** means visiting vertices in a systematic way.

Two standard methods:

1. **BFS — Breadth First Search** (uses Queue)  
2. **DFS — Depth First Search** (uses Stack / Recursion)

---

## 3.1 BFS (Breadth First Search)

> **Definition:**  
> *BFS explores the graph level by level. It visits all neighbors of a vertex before going deeper.*

### Idea

- Use a **Queue**  
- Mark visited vertices to avoid repeats  

### Algorithm (BFS)

```
Algorithm BFS(start)
1. Mark all vertices as unvisited
2. Enqueue start; mark start visited
3. While queue is not empty
4.     v = dequeue()
5.     Visit v
6.     For each adjacent unvisited vertex u of v
7.         Mark u visited
8.         Enqueue u
```

### Example

```
    0 —— 1 —— 2
    |
    3 —— 4

Start = 0
BFS order: 0, 1, 3, 2, 4
```

### Applications of BFS

1. Shortest path in **unweighted** graphs  
2. Level-order exploration  
3. Social network “friends within k distance”  
4. Web crawling (breadth style)  
5. Connected components  

### Complexity

- Time: **O(n + e)** with adjacency list  
- Space: **O(n)** for queue + visited array  

---

## 3.2 DFS (Depth First Search)

> **Definition:**  
> *DFS explores as far as possible along one branch before backtracking.*

### Idea

- Use **Stack** (explicit) or **Recursion** (call stack)  
- Go deep first  

### Algorithm (DFS Recursive)

```
Algorithm DFS(v)
1. Mark v visited
2. Visit v
3. For each adjacent unvisited vertex u of v
4.     DFS(u)
```

### Example

```
    0 —— 1 —— 2
    |
    3 —— 4

One possible DFS from 0: 0, 1, 2, 3, 4
(Actual order depends on adjacency order)
```

### Applications of DFS

1. Cycle detection  
2. Topological sorting  
3. Path finding / maze solving  
4. Connected components  
5. Solving puzzles / backtracking  

### Complexity

- Time: **O(n + e)**  
- Space: **O(n)** (recursion/stack + visited)

---

## 3.3 BFS vs DFS

| Point | BFS | DFS |
|---|---|---|
| Data structure | Queue | Stack / Recursion |
| Exploration | Level by level | Branch by branch (deep) |
| Shortest path (unweighted) | Yes | Not guaranteed |
| Memory | More for wide graphs | More for deep graphs |
| Typical use | Shortest path, levels | Cycle, topo sort, search paths |

---

# 4. Shortest Path Algorithms

## 4.1 What is Shortest Path?

Find a path between two vertices with **minimum total weight** (or minimum number of edges if unweighted).

### Cases

| Graph type | Common method |
|---|---|
| Unweighted | BFS |
| Weighted (non-negative) | Dijkstra |
| Weighted (may have negative) | Bellman-Ford |
| All pairs | Floyd-Warshall |

For Sem 3: focus on **concept + Dijkstra**, mention others.

---

## 4.2 Shortest Path using BFS (Unweighted)

In unweighted graphs, each edge cost = 1.  
BFS finds minimum number of edges from source to every reachable vertex.

---

## 4.3 Dijkstra’s Algorithm

> **Exam definition:**  
> *Dijkstra’s algorithm finds the shortest path from a single source vertex to all other vertices in a weighted graph with non-negative edge weights.*

### Idea

1. Maintain distance array `dist[]`, initially ∞ except source = 0  
2. Repeatedly select unvisited vertex with smallest distance  
3. Relax (update) distances of its adjacent vertices  

### Algorithm (High Level)

```
Algorithm Dijkstra(G, source)
1. For all vertices v:
      dist[v] = INF
      visited[v] = false
2. dist[source] = 0
3. Repeat n times:
4.     u = unvisited vertex with minimum dist[u]
5.     visited[u] = true
6.     For each adjacent vertex v of u:
7.         If dist[u] + weight(u,v) < dist[v] then
8.             dist[v] = dist[u] + weight(u,v)
```

### Example

```
   0 --4-- 1
   |      / \
   1    2    5
   |   /      \
   2 -/        3

(Exact numbers depend on edges; teach with classroom dry-run)
```

Typical dry-run table columns: Vertex selected | dist updates.

### Complexity

- Simple implementation: **O(n²)**  
- With min-heap / priority queue: better for sparse graphs  

### Limitations

- Does **not** work correctly with **negative edge weights**  
- Use Bellman-Ford if negatives exist  

---

## 4.4 Other Shortest Path Algorithms (Brief for Exams)

### Bellman-Ford

- Handles negative weights  
- Detects negative cycles  
- Time: O(n·e)

### Floyd-Warshall

- All-pairs shortest paths  
- Uses DP  
- Time: O(n³)

---

# PART B — SEARCHING AND SORTING

---

# 5. Searching

## 5.1 Definition

> **Exam definition:**  
> *Searching is the process of finding the location of a given element (key) in a collection of data elements.*

### Outcomes

- **Successful search:** key found  
- **Unsuccessful search:** key not present  

## 5.2 Why Searching Matters

Used in:

- Databases  
- Dictionaries  
- Contact lists  
- Inventory systems  
- Almost every software lookup feature  

---

# 6. Types of Searching

Main types for syllabus:

1. **Linear Search (Sequential Search)**  
2. **Binary Search**

(Also mention: Jump, Interpolation — optional)

---

## 6.1 Linear Search

> **Definition:**  
> *Linear search checks each element of the list one by one from beginning to end until the key is found or the list ends.*

### Algorithm

```
Algorithm LINEAR_SEARCH(A, n, key)
1. For i = 0 to n-1
2.     If A[i] == key then return i
3. Return -1   // not found
```

### Example

```
A = [10, 25, 30, 45, 50], key = 45
Compare: 10 ✗, 25 ✗, 30 ✗, 45 ✓ → index 3
```

### Complexity

| Case | Comparisons | Time |
|---|---|---|
| Best | 1 (first element) | O(1) |
| Worst | n | O(n) |
| Average | n/2 approx | O(n) |

### Advantages

- Works on sorted or unsorted data  
- Simple  

### Disadvantages

- Slow for large n  

---

## 6.2 Binary Search

> **Definition:**  
> *Binary search finds a key in a **sorted** array by repeatedly dividing the search interval into half.*

### Precondition

Array **must be sorted** (ascending or descending).

### Algorithm (Ascending)

```
Algorithm BINARY_SEARCH(A, n, key)
1. low = 0, high = n-1
2. While low <= high
3.     mid = (low + high) / 2
4.     If A[mid] == key return mid
5.     Else if key < A[mid] then high = mid - 1
6.     Else low = mid + 1
7. Return -1
```

### Example

```
A = [10, 20, 30, 40, 50, 60, 70], key = 60

low=0, high=6, mid=3 → A[3]=40 < 60 → low=4
low=4, high=6, mid=5 → A[5]=60 = key → found
```

### Complexity

| Case | Time |
|---|---|
| Best | O(1) |
| Worst / Average | O(log n) |

### Advantages

- Very fast for large sorted data  

### Disadvantages

- Requires sorted array  
- Efficient mainly with random access (arrays)

---

## 6.3 Linear vs Binary Search

| Point | Linear | Binary |
|---|---|---|
| Data order | Any | Must be sorted |
| Time | O(n) | O(log n) |
| Implementation | Simple | Medium |
| Suitable for | Small / unsorted | Large sorted arrays |

---

# 7. Sorting

## 7.1 Definition

> **Exam definition:**  
> *Sorting is the process of arranging data elements in a particular order, usually ascending or descending.*

### Example

```
Unsorted: 42, 15, 8, 23
Ascending: 8, 15, 23, 42
Descending: 42, 23, 15, 8
```

## 7.2 Why Sorting?

1. Faster searching (binary search needs sorted data)  
2. Better data presentation  
3. Needed in many algorithms (matching, uniqueness, etc.)  
4. Database and report generation  

## 7.3 Classification of Sorting (Overview)

| Classification | Meaning | Examples |
|---|---|---|
| **Internal** | Data fits in memory | Bubble, Quick, Merge |
| **External** | Large data on disk | External merge sort |
| **Comparison-based** | Order by comparing elements | Bubble, Quick, Merge, Selection |
| **Non-comparison** | Use counting/radix style | Counting, Radix (extra) |
| **Stable** | Equal keys keep relative order | Merge, Bubble (basic) |
| **Unstable** | Relative order may change | Quick, Selection |

---

# 8. Types of Sorting

Syllabus focus:

1. Bubble Sort  
2. Selection Sort  
3. Quick Sort  
4. Merge Sort  

---

## 8.1 Bubble Sort

> **Definition:**  
> *Bubble sort repeatedly compares adjacent elements and swaps them if they are in wrong order. Larger elements “bubble” to the end.*

### Algorithm

```
Algorithm BUBBLE_SORT(A, n)
1. For i = 0 to n-2
2.     For j = 0 to n-2-i
3.         If A[j] > A[j+1] then
4.             Swap A[j] and A[j+1]
```

### Dry Run

```
A = [5, 1, 4, 2]

Pass1: (5,1)->[1,5,4,2]
       (5,4)->[1,4,5,2]
       (5,2)->[1,4,2,5]

Pass2: (1,4)->[1,4,2,5]
       (4,2)->[1,2,4,5]

Pass3: (1,2)->[1,2,4,5]
Sorted: [1,2,4,5]
```

### Complexity

| Case | Time |
|---|---|
| Best (already sorted, optimized) | O(n) |
| Average | O(n²) |
| Worst | O(n²) |
| Space | O(1) |

**Stable:** Yes (typical implementation)

---

## 8.2 Selection Sort

> **Definition:**  
> *Selection sort repeatedly selects the minimum element from the unsorted part and places it at the beginning.*

### Algorithm

```
Algorithm SELECTION_SORT(A, n)
1. For i = 0 to n-2
2.     minIndex = i
3.     For j = i+1 to n-1
4.         If A[j] < A[minIndex] then minIndex = j
5.     Swap A[i] and A[minIndex]
```

### Dry Run

```
A = [64, 25, 12, 22, 11]

i=0 → min=11 → [11, 25, 12, 22, 64]
i=1 → min=12 → [11, 12, 25, 22, 64]
i=2 → min=22 → [11, 12, 22, 25, 64]
i=3 → min=25 → [11, 12, 22, 25, 64]
```

### Complexity

| Case | Time |
|---|---|
| Best/Avg/Worst | O(n²) |
| Space | O(1) |

**Stable:** No (generally)

---

## 8.3 Quick Sort

> **Definition:**  
> *Quick sort is a divide-and-conquer sorting algorithm that selects a pivot element and partitions the array so that elements less than pivot are on left and greater are on right, then recursively sorts both sides.*

### High-level steps

1. Choose **pivot** (first / last / middle / random)  
2. **Partition** array around pivot  
3. Recursively quick-sort left and right parts  

### Algorithm (Conceptual)

```
Algorithm QUICK_SORT(A, low, high)
1. If low < high then
2.     p = PARTITION(A, low, high)
3.     QUICK_SORT(A, low, p-1)
4.     QUICK_SORT(A, p+1, high)
```

### Partition Idea (Lomuto style, pivot = last)

```
Place pivot at correct sorted position
All smaller to left, larger to right
```

### Example

```
A = [10, 7, 8, 9, 1, 5], pivot = 5
After partition around 5:
[1, 5, 8, 9, 10, 7]  (exact intermediate depends on method)
Then recursively sort left of 5 and right of 5
```

### Complexity

| Case | Time |
|---|---|
| Best | O(n log n) |
| Average | O(n log n) |
| Worst (already sorted + bad pivot) | O(n²) |
| Space | O(log n) average (recursion) |

**Stable:** No  
**In-place:** Yes (mostly)

### Note for exams

Worst case avoided by better pivot choice (median/random).

---

## 8.4 Merge Sort

> **Definition:**  
> *Merge sort is a divide-and-conquer algorithm that divides the array into halves, recursively sorts each half, and then merges the two sorted halves.*

### Algorithm

```
Algorithm MERGE_SORT(A, left, right)
1. If left < right then
2.     mid = (left + right) / 2
3.     MERGE_SORT(A, left, mid)
4.     MERGE_SORT(A, mid+1, right)
5.     MERGE(A, left, mid, right)
```

### Merge step idea

Compare smallest remaining of left half and right half; pick smaller into result.

### Example

```
[38, 27, 43, 3]

Split: [38,27] and [43,3]
Split: [38][27] and [43][3]
Merge: [27,38] and [3,43]
Merge: [3,27,38,43]
```

### Complexity

| Case | Time |
|---|---|
| Best/Avg/Worst | O(n log n) |
| Space | O(n) extra |

**Stable:** Yes  
Guaranteed good performance.

---

## 8.5 Sorting Comparison Table (Very Important)

| Sort | Best | Average | Worst | Space | Stable | Method |
|---|---|---|---|---|---|---|
| Bubble | O(n) | O(n²) | O(n²) | O(1) | Yes | Exchange |
| Selection | O(n²) | O(n²) | O(n²) | O(1) | No | Selection |
| Quick | O(n log n) | O(n log n) | O(n²) | O(log n) | No | Partition |
| Merge | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes | Divide & Merge |

### When to use what (teaching tip)

| Need | Prefer |
|---|---|
| Simple teaching / tiny data | Bubble / Selection |
| Fast average in-memory sort | Quick Sort |
| Guaranteed O(n log n), stable | Merge Sort |
| Minimum swaps conceptually | Selection |

---

# PART C — HASHING

---

# 9. Hashing Introduction

## 9.1 What is Hashing?

> **Exam definition:**  
> *Hashing is a technique used to map data (keys) to specific locations in a hash table using a hash function, so that insertion, deletion, and searching can be performed efficiently, ideally in O(1) time.*

```
Key ──► Hash Function ──► Index in Hash Table
```

### Example

```
Keys: 25, 17, 41
Hash table size m = 10
h(k) = k % 10

25 → 5
17 → 7
41 → 1
```

## 9.2 Why Hashing?

Searching in array:

- Linear: O(n)  
- Binary: O(log n)  

Hashing aims for **average O(1)** lookup.

## 9.3 Hash Table

A **hash table** is an array (usually) where each slot can store a key/record.

```
Index: 0 1 2 3 4 5 6 7 8 9
Data :     41       25    17
```

---

# 10. Hash Function

## 10.1 Definition

> **Exam definition:**  
> *A hash function is a function h that converts a given key k into an index (hash value) within a fixed range 0 to m−1 for a hash table of size m.*

```
h(k) → {0, 1, 2, ..., m-1}
```

## 10.2 Characteristics of a Good Hash Function

1. Easy and fast to compute  
2. Distributes keys uniformly  
3. Uses all bits of key meaningfully  
4. Minimizes collisions  
5. Deterministic (same key → same hash always)  

---

# 11. Types of Hash Functions

## 11.1 Division Method

```
h(k) = k mod m
```

Choose `m` as a **prime number** (often) for better distribution.

Example: `m=11`, `k=123` → `123 % 11 = 2`

## 11.2 Multiplication Method

```
h(k) = floor( m * (k * A mod 1) )
```

where `A` is a constant (0 < A < 1).  
Less dependent on choice of m.

## 11.3 Mid-Square Method

1. Square the key  
2. Extract middle digits as hash  

Example idea: `k=45` → `45²=2025` → take middle `02` → index 2  
(Exact digit selection depends on table size.)

## 11.4 Folding Method

Split key into parts and add them.

Example: key `123456`, parts `12 + 34 + 56 = 102`  
Then maybe `102 % m`.

## 11.5 Digit Analysis / Extraction

Select and rearrange specific digits of key based on distribution analysis (useful for long IDs).

---

# 12. Collision

## 12.1 Definition

> **Exam definition:**  
> *A collision occurs when two different keys hash to the same index in the hash table.*

```
h(k1) = h(k2) and k1 ≠ k2
```

Example:

```
m = 10
h(25)=5, h(35)=5 → Collision at index 5
```

## 12.2 Why Collisions Happen

Hash table size is finite; number of possible keys can be huge (pigeonhole principle).  
Collisions are **normal** and must be handled.

---

# 13. Collision Resolution Techniques (CRT)

Two major families:

1. **Open Addressing (Closed Hashing)** — store in another slot of same table  
2. **Chaining (Open Hashing / Separate Chaining)** — store multiple keys in a list at same index  

---

## 13.1 Separate Chaining

> Each hash table index points to a linked list of records that hashed to that index.

```
Index
0 →
1 → 41 → 11
2 →
5 → 25 → 35 → 15
7 → 17
```

### Pros

- Simple to implement  
- Table never “fills” in strict sense (lists grow)  
- Easy deletion  

### Cons

- Extra memory for pointers  
- Lists may become long → slower search  

Average search: O(1 + α) where **α = n/m** (load factor)

---

## 13.2 Open Addressing

All keys stored **inside** the table itself. On collision, probe for next empty slot.

Common methods:

### A) Linear Probing

```
h'(k, i) = (h(k) + i) % m    for i = 0,1,2,...
```

Try index, then +1, +2, +3...

**Problem:** Primary clustering (long consecutive filled slots)

### B) Quadratic Probing

```
h'(k, i) = (h(k) + i²) % m
```

Try +1, +4, +9...  
Reduces primary clustering; may have secondary clustering.

### C) Double Hashing

Use two hash functions:

```
h'(k, i) = (h1(k) + i * h2(k)) % m
```

One of the best open addressing methods; reduces clustering.

---

## 13.3 Comparison of CRT

| Method | Idea | Advantage | Disadvantage |
|---|---|---|---|
| Chaining | List at index | Simple, flexible | Extra memory |
| Linear probing | +1,+2,+3... | Simple | Clustering |
| Quadratic probing | +i² | Less primary clustering | May miss slots |
| Double hashing | two functions | Better distribution | More computation |

---

## 13.4 Load Factor

```
Load Factor α = (Number of keys n) / (Table size m)
```

- For chaining, α can be > 1  
- For open addressing, α < 1 (table cannot be completely treated as infinite)  
- Keep α small for performance  

---

# 14. Perfect Hashing

## 14.1 Definition

> **Exam definition:**  
> *Perfect hashing is a hashing technique that maps keys to unique hash table slots with no collisions for a static (fixed) set of keys.*

```
For a given fixed set S of keys,
h(k1) ≠ h(k2) for all distinct k1,k2 in S
```

## 14.2 Minimal Perfect Hashing

A perfect hash where table size = number of keys (no empty wasted slots).

```
m = n and no collisions
```

## 14.3 When Perfect Hashing is Used

- Static dictionaries (keywords of a language)  
- Compiler symbol tables for reserved words  
- Fixed lookup datasets  

## 14.4 Two-level Perfect Hashing (Concept)

Often taught briefly:

1. First-level hash may collide  
2. For each bucket that collides, choose a second hash function that is collision-free for that small group  

This gives **worst-case O(1)** lookup for static sets.

## 14.5 Perfect vs Ordinary Hashing

| Point | Ordinary Hashing | Perfect Hashing |
|---|---|---|
| Collisions | Possible | None (for given key set) |
| Key set | Dynamic usually | Typically static |
| Lookup | Average O(1) | Worst-case O(1) |
| Construction | Simple | More complex / preprocessing |

---

# 15. Programs (Lab Ready)

---

## Program 1: Linear Search

```c
#include <stdio.h>

int linearSearch(int a[], int n, int key)
{
    int i;
    for(i = 0; i < n; i++)
        if(a[i] == key)
            return i;
    return -1;
}

int main()
{
    int a[50], n, key, i, pos;
    printf("Enter n: ");
    scanf("%d", &n);
    printf("Enter elements:\n");
    for(i = 0; i < n; i++)
        scanf("%d", &a[i]);
    printf("Enter key: ");
    scanf("%d", &key);

    pos = linearSearch(a, n, key);
    if(pos == -1)
        printf("Not found\n");
    else
        printf("Found at index %d\n", pos);
    return 0;
}
```

---

## Program 2: Binary Search

```c
#include <stdio.h>

int binarySearch(int a[], int n, int key)
{
    int low = 0, high = n - 1, mid;
    while(low <= high)
    {
        mid = (low + high) / 2;
        if(a[mid] == key)
            return mid;
        else if(key < a[mid])
            high = mid - 1;
        else
            low = mid + 1;
    }
    return -1;
}

int main()
{
    int a[50], n, key, i, pos;
    printf("Enter n (sorted array): ");
    scanf("%d", &n);
    printf("Enter sorted elements:\n");
    for(i = 0; i < n; i++)
        scanf("%d", &a[i]);
    printf("Enter key: ");
    scanf("%d", &key);

    pos = binarySearch(a, n, key);
    if(pos == -1)
        printf("Not found\n");
    else
        printf("Found at index %d\n", pos);
    return 0;
}
```

---

## Program 3: Bubble Sort

```c
#include <stdio.h>

void bubbleSort(int a[], int n)
{
    int i, j, temp;
    for(i = 0; i < n - 1; i++)
    {
        for(j = 0; j < n - 1 - i; j++)
        {
            if(a[j] > a[j + 1])
            {
                temp = a[j];
                a[j] = a[j + 1];
                a[j + 1] = temp;
            }
        }
    }
}

int main()
{
    int a[50], n, i;
    printf("Enter n: ");
    scanf("%d", &n);
    printf("Enter elements:\n");
    for(i = 0; i < n; i++)
        scanf("%d", &a[i]);

    bubbleSort(a, n);

    printf("Sorted: ");
    for(i = 0; i < n; i++)
        printf("%d ", a[i]);
    return 0;
}
```

---

## Program 4: Selection Sort

```c
#include <stdio.h>

void selectionSort(int a[], int n)
{
    int i, j, min, temp;
    for(i = 0; i < n - 1; i++)
    {
        min = i;
        for(j = i + 1; j < n; j++)
            if(a[j] < a[min])
                min = j;
        temp = a[i];
        a[i] = a[min];
        a[min] = temp;
    }
}

int main()
{
    int a[50], n, i;
    printf("Enter n: ");
    scanf("%d", &n);
    for(i = 0; i < n; i++)
        scanf("%d", &a[i]);
    selectionSort(a, n);
    printf("Sorted: ");
    for(i = 0; i < n; i++)
        printf("%d ", a[i]);
    return 0;
}
```

---

## Program 5: Quick Sort

```c
#include <stdio.h>

void swap(int *a, int *b)
{
    int t = *a; *a = *b; *b = t;
}

int partition(int a[], int low, int high)
{
    int pivot = a[high];
    int i = low - 1, j;
    for(j = low; j < high; j++)
    {
        if(a[j] < pivot)
        {
            i++;
            swap(&a[i], &a[j]);
        }
    }
    swap(&a[i + 1], &a[high]);
    return i + 1;
}

void quickSort(int a[], int low, int high)
{
    if(low < high)
    {
        int p = partition(a, low, high);
        quickSort(a, low, p - 1);
        quickSort(a, p + 1, high);
    }
}

int main()
{
    int a[50], n, i;
    printf("Enter n: ");
    scanf("%d", &n);
    for(i = 0; i < n; i++)
        scanf("%d", &a[i]);
    quickSort(a, 0, n - 1);
    printf("Sorted: ");
    for(i = 0; i < n; i++)
        printf("%d ", a[i]);
    return 0;
}
```

---

## Program 6: Merge Sort

```c
#include <stdio.h>

void merge(int a[], int left, int mid, int right)
{
    int n1 = mid - left + 1;
    int n2 = right - mid;
    int L[50], R[50];
    int i, j, k;

    for(i = 0; i < n1; i++) L[i] = a[left + i];
    for(j = 0; j < n2; j++) R[j] = a[mid + 1 + j];

    i = 0; j = 0; k = left;
    while(i < n1 && j < n2)
    {
        if(L[i] <= R[j])
            a[k++] = L[i++];
        else
            a[k++] = R[j++];
    }
    while(i < n1) a[k++] = L[i++];
    while(j < n2) a[k++] = R[j++];
}

void mergeSort(int a[], int left, int right)
{
    if(left < right)
    {
        int mid = (left + right) / 2;
        mergeSort(a, left, mid);
        mergeSort(a, mid + 1, right);
        merge(a, left, mid, right);
    }
}

int main()
{
    int a[50], n, i;
    printf("Enter n: ");
    scanf("%d", &n);
    for(i = 0; i < n; i++)
        scanf("%d", &a[i]);
    mergeSort(a, 0, n - 1);
    printf("Sorted: ");
    for(i = 0; i < n; i++)
        printf("%d ", a[i]);
    return 0;
}
```

---

## Program 7: Hash Table with Linear Probing (Insert + Search)

```c
#include <stdio.h>
#define SIZE 10
#define EMPTY -1

int hashTable[SIZE];

int hash(int key)
{
    return key % SIZE;
}

void init()
{
    int i;
    for(i = 0; i < SIZE; i++)
        hashTable[i] = EMPTY;
}

void insert(int key)
{
    int i, index = hash(key);
    for(i = 0; i < SIZE; i++)
    {
        int pos = (index + i) % SIZE;
        if(hashTable[pos] == EMPTY)
        {
            hashTable[pos] = key;
            printf("%d inserted at %d\n", key, pos);
            return;
        }
    }
    printf("Hash table full\n");
}

int search(int key)
{
    int i, index = hash(key);
    for(i = 0; i < SIZE; i++)
    {
        int pos = (index + i) % SIZE;
        if(hashTable[pos] == EMPTY)
            return -1;
        if(hashTable[pos] == key)
            return pos;
    }
    return -1;
}

void display()
{
    int i;
    for(i = 0; i < SIZE; i++)
    {
        if(hashTable[i] == EMPTY)
            printf("[%d] : /\n", i);
        else
            printf("[%d] : %d\n", i, hashTable[i]);
    }
}

int main()
{
    int pos;
    init();
    insert(25);
    insert(35);  // collision with 25 if SIZE=10
    insert(17);
    display();
    pos = search(35);
    if(pos != -1)
        printf("35 found at %d\n", pos);
    else
        printf("35 not found\n");
    return 0;
}
```

---

## Program 8: BFS on Graph (Adjacency Matrix)

```c
#include <stdio.h>
#define MAX 20

int queue[MAX], front = -1, rear = -1;

void enqueue(int v)
{
    if(rear == MAX - 1) return;
    if(front == -1) front = 0;
    queue[++rear] = v;
}

int dequeue()
{
    if(front == -1 || front > rear) return -1;
    return queue[front++];
}

void bfs(int adj[MAX][MAX], int n, int start)
{
    int visited[MAX] = {0};
    int i, v;
    enqueue(start);
    visited[start] = 1;

    printf("BFS: ");
    while(front != -1 && front <= rear)
    {
        v = dequeue();
        printf("%d ", v);
        for(i = 0; i < n; i++)
        {
            if(adj[v][i] == 1 && !visited[i])
            {
                enqueue(i);
                visited[i] = 1;
            }
        }
    }
}

int main()
{
    int n = 5;
    int adj[MAX][MAX] = {
        {0,1,0,1,0},
        {1,0,1,0,0},
        {0,1,0,0,0},
        {1,0,0,0,1},
        {0,0,0,1,0}
    };
    bfs(adj, n, 0);
    return 0;
}
```

---

## Program 9: DFS on Graph (Recursive)

```c
#include <stdio.h>
#define MAX 20

void dfs(int adj[MAX][MAX], int visited[], int n, int v)
{
    int i;
    printf("%d ", v);
    visited[v] = 1;
    for(i = 0; i < n; i++)
        if(adj[v][i] == 1 && !visited[i])
            dfs(adj, visited, n, i);
}

int main()
{
    int n = 5;
    int visited[MAX] = {0};
    int adj[MAX][MAX] = {
        {0,1,0,1,0},
        {1,0,1,0,0},
        {0,1,0,0,0},
        {1,0,0,0,1},
        {0,0,0,1,0}
    };
    printf("DFS: ");
    dfs(adj, visited, n, 0);
    return 0;
}
```

---

# 16. Summary Cheat Sheet

## Graphs

| Topic | Key |
|---|---|
| Graph | G=(V,E) |
| Matrix | O(n²) space; O(1) edge check |
| List | O(n+e) space; good for sparse |
| BFS | Queue; level order |
| DFS | Stack/recursion; deep first |
| Dijkstra | Shortest path, non-negative weights |

## Searching / Sorting

| Topic | Key |
|---|---|
| Linear search | O(n), any order |
| Binary search | O(log n), sorted only |
| Bubble | Adjacent swap, O(n²) |
| Selection | Pick min each pass, O(n²) |
| Quick | Pivot + partition, avg O(n log n) |
| Merge | Divide & merge, always O(n log n) |

## Hashing

| Topic | Key |
|---|---|
| Hash function | key → index |
| Collision | two keys → same index |
| Chaining | list at index |
| Linear probing | (h+i) % m |
| Quadratic | (h+i²) % m |
| Double hashing | (h1 + i·h2) % m |
| Perfect hashing | no collisions for fixed key set |
| Load factor | α = n/m |

---

# 17. Exam Practice Questions

## 17.1 Short Answers (2–5 marks)

1. Define graph. Differentiate directed and undirected graph.  
2. Explain adjacency matrix with example.  
3. Differentiate adjacency matrix and adjacency list.  
4. What is BFS? Give applications.  
5. What is DFS? How does it differ from BFS?  
6. What is shortest path problem? Name any two algorithms.  
7. Define searching. Differentiate linear and binary search.  
8. What is sorting? Why is it needed?  
9. Explain bubble sort with one pass example.  
10. Differentiate quick sort and merge sort.  
11. Define hashing and hash function.  
12. What is collision? Explain any two CRT methods.  
13. What is perfect hashing?  

## 17.2 Long Answers (8–12 marks)

1. Explain graph representations with examples and comparison.  
2. Explain BFS and DFS with algorithms, examples, and applications.  
3. Explain Dijkstra’s shortest path algorithm with suitable example.  
4. Explain linear and binary search with algorithms, examples, and complexity.  
5. Explain Bubble, Selection, Quick, and Merge sort with complexity comparison.  
6. Explain hashing, types of hash functions, collisions, CRT, and perfect hashing.  

## 17.3 Dry-run / Numerical

1. Draw adjacency matrix/list for a given graph.  
2. Give BFS and DFS order from a start vertex.  
3. Binary search dry-run for key in sorted array.  
4. Sort `[42, 12, 8, 25, 3]` using Bubble and Selection (show passes).  
5. Hash keys `23, 43, 13, 27` into table size 10 with `h(k)=k%10` using linear probing.  

## 17.4 Differentiate

1. BFS vs DFS  
2. Linear vs Binary Search  
3. Bubble vs Selection Sort  
4. Quick vs Merge Sort  
5. Chaining vs Open Addressing  
6. Ordinary Hashing vs Perfect Hashing  

## 17.5 Lab Programs

1. Linear + Binary search  
2. Bubble / Selection / Quick / Merge sort  
3. Hashing with linear probing  
4. BFS / DFS on adjacency matrix  

---

# Teaching Guide for Faculty

## Suggested Lecture Plan (10–12 hours)

| Lecture | Topics | Hours |
|---|---|---|
| L1 | Graph intro, terminology, representations | 1–2 |
| L2 | BFS + DFS with dry-runs | 1–2 |
| L3 | Shortest path (BFS + Dijkstra overview) | 1 |
| L4 | Searching: linear + binary | 1 |
| L5 | Bubble + Selection sort | 1 |
| L6 | Quick + Merge sort | 1–2 |
| L7 | Hashing + hash functions + collisions | 1 |
| L8 | CRT + Perfect hashing + revision | 1 |

## Classroom Activities

1. Students as cities; chalk edges; run BFS with queue on board  
2. Sort 6 students by height using bubble/selection demo  
3. Hash roll numbers into 7 slots live  
4. Collision role-play: two students same index → probing/chaining  

## Common Student Mistakes

- Forgetting visited[] in BFS/DFS → infinite loops  
- Applying binary search on unsorted data  
- Wrong mid update (`mid+1` / `mid-1` forgotten)  
- Confusing stable vs unstable sorts  
- Saying quick sort always O(n log n) (worst is O(n²))  
- Thinking hashing never has collisions  

## Quick Oral Quiz

1. BFS uses? → **Queue**  
2. DFS uses? → **Stack/Recursion**  
3. Binary search needs? → **Sorted array**  
4. Merge sort time? → **O(n log n)** always  
5. Collision means? → **Same hash index for different keys**  
6. Perfect hashing collisions? → **None (for fixed set)**  

---

# End of Unit 6 Notes

**Prepared for:** BCA / B.Sc. Computer Science — Semester 3  
**Unit focus:** Graphs (representation, BFS/DFS, shortest paths), Searching, Sorting (Bubble/Selection/Quick/Merge), Hashing (functions, collision, CRT, perfect hashing)

Before exams, revise: matrix vs list, BFS/DFS comparison, sort complexity table, and CRT methods with one dry-run each.
