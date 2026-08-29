# Unit 5: Linked Lists and Trees

**Course:** BCA / B.Sc. (Computer Science) — Semester 3  
**Subject:** Data Structures  
**Level:** Beginner to Intermediate  
**Purpose:** Complete teaching notes with definitions, diagrams, algorithms, C programs, and exam questions

---

## Table of Contents

### Part A — Linked Lists
1. [Introduction to Linked Lists](#1-introduction-to-linked-lists)
2. [Representation of Linked Lists](#2-representation-of-linked-lists)
3. [Operations on Linked Lists](#3-operations-on-linked-lists)
4. [Singly Linked List](#4-singly-linked-list)
5. [Doubly Linked List](#5-doubly-linked-list)
6. [Circular Linked List](#6-circular-linked-list)
7. [Circular Doubly Linked List](#7-circular-doubly-linked-list)

### Part B — Trees
8. [Introduction to Trees](#8-introduction-to-trees)
9. [Tree Terminology](#9-tree-terminology)
10. [Binary Tree](#10-binary-tree)
11. [Types of Binary Trees](#11-types-of-binary-trees)
12. [Binary Search Tree (BST)](#12-binary-search-tree-bst)
13. [Tree Traversal](#13-tree-traversal)
14. [Threaded Binary Tree](#14-threaded-binary-tree)
15. [AVL Tree](#15-avl-tree)
16. [B Tree](#16-b-tree)
17. [B+ Tree](#17-b-tree-1)

18. [Programs (Lab Ready)](#18-programs-lab-ready)
19. [Summary Cheat Sheet](#19-summary-cheat-sheet)
20. [Exam Practice Questions](#20-exam-practice-questions)

---

## Learning Outcomes

After this unit, students will be able to:

- Explain linked list representation and compare it with arrays  
- Perform insert, delete, search, traverse on singly/doubly/circular lists  
- Define tree terminology and draw binary trees  
- Construct and use Binary Search Trees  
- Perform Inorder, Preorder, Postorder traversals  
- Explain Threaded BT, AVL, B-Tree, and B+ Tree conceptually for exams  

---

# PART A — LINKED LISTS

---

# 1. Introduction to Linked Lists

## 1.1 Why Linked Lists?

**Arrays** have limitations:

| Array problem | Effect |
|---|---|
| Fixed size | Overflow / wasted space |
| Contiguous memory | May fail if large continuous block unavailable |
| Insert/Delete in middle | Needs shifting → O(n) |

**Linked List** solves these by storing elements in **nodes** connected by **pointers**. Memory need not be contiguous.

## 1.2 Real-life Analogy

Think of a treasure hunt:

```
Clue1 → points to Clue2 → points to Clue3 → END
```

Each clue has:

- Some information (data)  
- Address of next clue (link)

## 1.3 Definition

> **Exam definition:**  
> *A linked list is a linear data structure consisting of a sequence of nodes, where each node contains data and a pointer (link) to the next node in the sequence.*

```
HEAD → [Data|Next] → [Data|Next] → [Data|Next] → NULL
```

---

# 2. Representation of Linked Lists

## 2.1 Node Structure

### Singly Linked List Node

```c
struct Node
{
    int data;              // information
    struct Node *next;     // address of next node
};
```

```
+------+------+
| Data | Next |
+------+------+
```

## 2.2 Head / Start Pointer

- `HEAD` (or `START`) points to the **first node**  
- If list empty → `HEAD = NULL`

## 2.3 Memory Representation

Nodes may be scattered in memory:

```
HEAD = 1000

Address: 1000           2000           1500
       [10 |2000] → [20 |1500] → [30 |NULL]
```

Logical order is by links, not by physical addresses.

## 2.4 Array vs Linked List

| Point | Array | Linked List |
|---|---|---|
| Memory | Contiguous | Non-contiguous |
| Size | Fixed (static) | Dynamic |
| Access | Random O(1) | Sequential O(n) |
| Insert/Delete middle | Costly (shift) | Efficient (relink) |
| Extra memory | No | Pointer field(s) |
| Cache locality | Better | Weaker |

---

# 3. Operations on Linked Lists

Common operations for all list types:

| Operation | Meaning |
|---|---|
| **Creation** | Create empty list / first node |
| **Traversal** | Visit each node |
| **Insertion** | Add node (begin / end / middle) |
| **Deletion** | Remove node (begin / end / given key) |
| **Searching** | Find node with given data |
| **Counting** | Count number of nodes |
| **Display** | Print all data values |
| **Reversing** | Reverse links (singly especially) |

### Typical complexities (singly linked list)

| Operation | Time |
|---|---|
| Insert at beginning | O(1) |
| Insert at end (no rear pointer) | O(n) |
| Delete at beginning | O(1) |
| Search | O(n) |
| Traversal | O(n) |

---

# 4. Singly Linked List

## 4.1 Definition

> **Exam definition:**  
> *A singly linked list is a linked list in which each node points only to the next node, and the last node points to NULL.*

```
HEAD → [10|*] → [20|*] → [30|*] → NULL
```

Movement is **forward only**.

---

## 4.2 Algorithm: Traversal / Display

```
Algorithm TRAVERSE(HEAD)
1. Set PTR = HEAD
2. While PTR != NULL repeat
3.     Process PTR->DATA
4.     PTR = PTR->NEXT
5. End
```

---

## 4.3 Insertion in Singly Linked List

### A) Insert at Beginning

```
Algorithm INSERT_BEG(HEAD, ITEM)
1. Create new node NEW
2. NEW->DATA = ITEM
3. NEW->NEXT = HEAD
4. HEAD = NEW
5. Return HEAD
```

```
Before: HEAD → [20] → [30] → NULL
Insert 10 at begin
After:  HEAD → [10] → [20] → [30] → NULL
```

### B) Insert at End

```
Algorithm INSERT_END(HEAD, ITEM)
1. Create NEW; NEW->DATA = ITEM; NEW->NEXT = NULL
2. If HEAD == NULL then
      HEAD = NEW
      Return HEAD
3. PTR = HEAD
4. While PTR->NEXT != NULL
      PTR = PTR->NEXT
5. PTR->NEXT = NEW
6. Return HEAD
```

### C) Insert After a Given Node / at Position

```
Algorithm INSERT_AFTER(HEAD, KEY, ITEM)
1. PTR = HEAD
2. Find node with DATA == KEY
3. If not found → print message and exit
4. Create NEW; NEW->DATA = ITEM
5. NEW->NEXT = PTR->NEXT
6. PTR->NEXT = NEW
```

---

## 4.4 Deletion in Singly Linked List

### A) Delete from Beginning

```
Algorithm DELETE_BEG(HEAD)
1. If HEAD == NULL → Underflow
2. TEMP = HEAD
3. HEAD = HEAD->NEXT
4. Free TEMP
5. Return HEAD
```

### B) Delete from End

```
Algorithm DELETE_END(HEAD)
1. If HEAD == NULL → Underflow
2. If HEAD->NEXT == NULL then
      Free HEAD; HEAD = NULL; Return
3. PTR = HEAD
4. While PTR->NEXT->NEXT != NULL
      PTR = PTR->NEXT
5. Free PTR->NEXT
6. PTR->NEXT = NULL
```

### C) Delete by Value

```
Algorithm DELETE_KEY(HEAD, KEY)
1. If HEAD empty → exit
2. If HEAD->DATA == KEY → delete beginning
3. Else find previous node of KEY node
4. PREV->NEXT = TEMP->NEXT
5. Free TEMP
```

---

## 4.5 Searching

```
Algorithm SEARCH(HEAD, KEY)
1. PTR = HEAD
2. While PTR != NULL
3.     If PTR->DATA == KEY → return FOUND
4.     PTR = PTR->NEXT
5. Return NOT FOUND
```

---

## 4.6 Advantages & Disadvantages (Singly)

**Advantages**

- Dynamic size  
- Easy insertion/deletion at beginning  
- Efficient memory use for variable length data  

**Disadvantages**

- No backward traversal  
- No random access  
- Extra pointer memory  
- Accessing end needs O(n) if no rear pointer  

---

# 5. Doubly Linked List

## 5.1 Definition

> **Exam definition:**  
> *A doubly linked list is a linked list in which each node contains two links: one to the next node and one to the previous node.*

### Node structure

```c
struct DNode
{
    int data;
    struct DNode *prev;
    struct DNode *next;
};
```

```
NULL ← [*|10|*] ⇄ [*|20|*] ⇄ [*|30|*] → NULL
         ↑
        HEAD
```

## 5.2 Why Doubly Linked List?

- Traverse in **both directions**  
- Deletion easier if pointer to node is known (no need to find previous separately)  
- Useful in browsers (back/forward), music playlists, etc.

## 5.3 Insertion at Beginning

```
Algorithm DINSERT_BEG(HEAD, ITEM)
1. Create NEW
2. NEW->DATA = ITEM
3. NEW->PREV = NULL
4. NEW->NEXT = HEAD
5. If HEAD != NULL then HEAD->PREV = NEW
6. HEAD = NEW
```

## 5.4 Deletion of a Given Node (concept)

If `TEMP` points to node to delete:

```
1. TEMP->PREV->NEXT = TEMP->NEXT   (if prev exists)
2. TEMP->NEXT->PREV = TEMP->PREV   (if next exists)
3. Free TEMP
```

Handle HEAD / last node as special cases.

## 5.5 Comparison: Singly vs Doubly

| Point | Singly | Doubly |
|---|---|---|
| Links per node | 1 | 2 |
| Direction | Forward | Both |
| Extra memory | Less | More |
| Deletion ease | Needs previous | Easier |
| Implementation | Simpler | Slightly complex |

---

# 6. Circular Linked List

## 6.1 Definition

> **Exam definition:**  
> *A circular linked list is a linked list in which the last node points back to the first node instead of NULL, forming a circle.*

### Singly Circular

```
HEAD → [10|*] → [20|*] → [30|*] ┐
         ↑______________________┘
```

There is **no NULL** at the end.

## 6.2 Important Property

Starting from any node, you can reach every other node by following links.

## 6.3 Traversal Condition

```
PTR = HEAD
do
   process PTR->DATA
   PTR = PTR->NEXT
while(PTR != HEAD)
```

Use **do-while**, not simple while, because first node address equals HEAD.

## 6.4 Applications

1. Round-robin CPU scheduling  
2. Multiplayer games (turns)  
3. Circular playlist  
4. Josephus problem  
5. Repeated cycling through resources  

## 6.5 Advantages

- Can start from any node  
- Useful for cyclic processing  
- Last to first access is easy (especially with rear pointer)

## 6.6 Disadvantages

- Risk of infinite loop if termination condition wrong  
- Slightly harder implementation  

---

# 7. Circular Doubly Linked List

## 7.1 Definition

> **Exam definition:**  
> *A circular doubly linked list is a doubly linked list in which the last node’s next points to the first node, and the first node’s prev points to the last node.*

```
      ┌─────────────────────────────┐
      ↓                             |
   [*|10|*] ⇄ [*|20|*] ⇄ [*|30|*]
      |                             ↑
      └─────────────────────────────┘
```

Both ends are connected in both directions.

## 7.2 Features

- Bidirectional + circular  
- From any node, move forward or backward and wrap around  
- HEAD’s previous = last node  
- Last node’s next = HEAD  

## 7.3 Applications

1. Advanced navigation systems (next/previous with wrap)  
2. Browser-like circular history experiments  
3. Puzzle games / circular boards  
4. Implementation of some data buffers  

## 7.4 All Linked List Types — Comparison

| Type | Links | Ends | Direction | NULL used? |
|---|---|---|---|---|
| Singly | 1 | Linear | Forward | Yes (last) |
| Doubly | 2 | Linear | Both | Yes (both ends) |
| Circular Singly | 1 | Circular | Forward | No |
| Circular Doubly | 2 | Circular | Both | No |

---

# PART B — TREES

---

# 8. Introduction to Trees

## 8.1 Why Trees?

Linear structures (arrays, lists, stacks, queues) are not ideal for hierarchical data such as:

- Family hierarchy  
- File/folder system  
- Organization chart  
- Expression structure  
- Database indexing  

A **tree** stores data hierarchically.

## 8.2 Definition

> **Exam definition:**  
> *A tree is a non-linear data structure consisting of nodes connected by edges, with one special node called the root, and no cycles.*

```
            [A]  ← Root
           /   \
        [B]     [C]
       /  \       \
    [D]   [E]     [F]
```

## 8.3 Tree vs Graph (brief)

| Tree | Graph |
|---|---|
| No cycles | May have cycles |
| One root (usually) | No required root |
| n nodes ⇒ n−1 edges | Edges can vary |
| Hierarchical | Network |

---

# 9. Tree Terminology

Memorize these definitions — frequently asked.

| Term | Definition |
|---|---|
| **Node** | Element containing data |
| **Root** | Topmost node; no parent |
| **Edge** | Link between parent and child |
| **Parent** | Immediate predecessor of a node |
| **Child** | Immediate successor of a node |
| **Siblings** | Nodes with same parent |
| **Leaf / External node** | Node with no children |
| **Internal node** | Node with at least one child |
| **Degree of node** | Number of children of that node |
| **Degree of tree** | Maximum degree of any node |
| **Level** | Distance from root (root level = 0 or 1 as per convention) |
| **Depth of node** | Length of path from root to node |
| **Height of node** | Longest path from node down to a leaf |
| **Height of tree** | Height of root |
| **Path** | Sequence of nodes connected by edges |
| **Ancestor** | Any parent / grandparent... of node |
| **Descendant** | Any child / grandchild... of node |
| **Subtree** | Tree formed by a node and its descendants |
| **Forest** | Collection of disjoint trees |

### Example on diagram

```
            A
           / \
          B   C
         / \
        D   E
```

- Root = A  
- Leaves = D, E, C  
- Parent of D = B  
- Siblings = D and E  
- Degree of B = 2  
- Height of tree (edges) = 2  

> Note: Some books count root level as 1; mention the convention you follow in exam.

---

# 10. Binary Tree

## 10.1 Definition

> **Exam definition:**  
> *A binary tree is a tree in which each node has at most two children, referred to as left child and right child.*

```
        [50]
       /    \
    [30]    [70]
    /  \       \
 [20] [40]     [80]
```

## 10.2 Properties of Binary Tree

For a binary tree with **n** nodes:

1. Maximum nodes at level `i` (root level 0) = **2ⁱ**  
2. Maximum nodes in tree of height `h` (edges) = **2^(h+1) − 1**  
3. Minimum possible height for n nodes ≈ **⌊log₂ n⌋**  
4. Number of edges = **n − 1**  
5. In any binary tree:  
   `n0 = n2 + 1`  
   where `n0` = number of leaf nodes, `n2` = nodes with 2 children  

## 10.3 Representation of Binary Tree

### A) Array Representation

Store nodes level by level.

For node at index `i` (0-based):

```
Left child index  = 2i + 1
Right child index = 2i + 2
Parent index      = (i - 1) / 2
```

Good for **complete** binary trees; wastes space for skewed trees.

### B) Linked Representation (common)

```c
struct TNode
{
    int data;
    struct TNode *left;
    struct TNode *right;
};
```

```
      [left|data|right]
```

---

# 11. Types of Binary Trees

## 11.1 Full / Strictly Binary Tree

> **Strictly Binary Tree:** every node has either **0 or 2** children (no node has only one child).

```
      A
     / \
    B   C
       / \
      D   E
```

Also called **2-tree** / **proper binary tree** in some books.

## 11.2 Complete Binary Tree

> **Complete Binary Tree:** all levels are completely filled except possibly the last level, and the last level is filled from **left to right**.

```
        A
       / \
      B   C
     / \  /
    D  E F
```

Used in **heaps**.

## 11.3 Perfect Binary Tree

All internal nodes have 2 children and all leaves are at same level.

```
        A
       / \
      B   C
     / \ / \
    D  E F  G
```

Nodes = 2^(h+1) − 1

## 11.4 Skewed Binary Tree

- **Left skewed:** only left children  
- **Right skewed:** only right children  

```
A              A
 \            /
  B          B
   \        /
    C      C
```

## 11.5 Comparison Snapshot

| Type | Key rule |
|---|---|
| Strictly / Full | 0 or 2 children only |
| Complete | Filled level by level, left to right |
| Perfect | All levels full |
| Skewed | Nodes only on one side |

---

# 12. Binary Search Tree (BST)

## 12.1 Definition

> **Exam definition:**  
> *A Binary Search Tree is a binary tree in which for every node: all values in left subtree are less than the node’s value, and all values in right subtree are greater than the node’s value.*

```
For node X:
Left subtree values  < X
Right subtree values > X
```

### Example

Insert: 50, 30, 70, 20, 40, 60, 80

```
            50
          /    \
        30      70
       /  \    /  \
     20   40  60   80
```

## 12.2 Operations on BST

### Search

```
Algorithm BST_SEARCH(ROOT, KEY)
1. If ROOT == NULL → Not found
2. If KEY == ROOT->DATA → Found
3. If KEY < ROOT->DATA → search left
4. Else search right
```

Average time: **O(log n)** Worst (skewed): **O(n)**

### Insert

```
Algorithm BST_INSERT(ROOT, ITEM)
1. If ROOT == NULL → create node and return it
2. If ITEM < ROOT->DATA →
      ROOT->LEFT = BST_INSERT(ROOT->LEFT, ITEM)
3. Else if ITEM > ROOT->DATA →
      ROOT->RIGHT = BST_INSERT(ROOT->RIGHT, ITEM)
4. Return ROOT
```

### Delete (3 cases)

1. **Leaf node** → simply remove  
2. **One child** → replace node by its child  
3. **Two children** → replace by **inorder successor** (min in right subtree) or **inorder predecessor**, then delete that successor/predecessor  

## 12.3 Applications of BST

1. Dictionary / symbol table  
2. Searching and sorting related tasks  
3. Priority-like ordered data  
4. Basis for advanced trees (AVL, Red-Black)

## 12.4 Advantage & Limitation

**Advantage:** Fast search/insert/delete when balanced  
**Limitation:** Becomes skewed if data inserted in sorted order → degrades to linked list performance  

**Solution:** Use balanced trees like **AVL**.

---

# 13. Tree Traversal

## 13.1 What is Traversal?

Visiting each node of the tree exactly once in a systematic order.

For binary trees, three standard DFS traversals:

1. **Inorder**   → Left, Root, Right  
2. **Preorder**  → Root, Left, Right  
3. **Postorder** → Left, Right, Root  

Also: **Level Order** (BFS) using queue.

---

## 13.2 Inorder Traversal (LNR)

```
Algorithm INORDER(ROOT)
1. If ROOT != NULL then
2.     INORDER(ROOT->LEFT)
3.     Visit ROOT
4.     INORDER(ROOT->RIGHT)
```

For BST, inorder gives **sorted ascending order**.

Example tree:

```
      A
     / \
    B   C
```

Inorder: **B A C**

---

## 13.3 Preorder Traversal (NLR)

```
Algorithm PREORDER(ROOT)
1. If ROOT != NULL then
2.     Visit ROOT
3.     PREORDER(ROOT->LEFT)
4.     PREORDER(ROOT->RIGHT)
```

Uses: copy tree, prefix expression  

Preorder of above: **A B C**

---

## 13.4 Postorder Traversal (LRN)

```
Algorithm POSTORDER(ROOT)
1. If ROOT != NULL then
2.     POSTORDER(ROOT->LEFT)
3.     POSTORDER(ROOT->RIGHT)
4.     Visit ROOT
```

Uses: delete tree, postfix expression  

Postorder of above: **B C A**

---

## 13.5 Level Order Traversal

Visit level by level left to right using **queue**.

```
      A
     / \
    B   C
   / \
  D   E

Level order: A B C D E
```

---

## 13.6 Memory Tip

| Name | Order | Mnemonic |
|---|---|---|
| Inorder | Left Root Right | **I**n = root **in** middle |
| Preorder | Root Left Right | **Pre** = root **first** |
| Postorder | Left Right Root | **Post** = root **last** |

---

# 14. Threaded Binary Tree

## 14.1 Problem in Normal Binary Tree

Many `left` / `right` pointers are **NULL** (wasted).  
Also, inorder successor finding may need stack/recursion.

## 14.2 Definition

> **Exam definition:**  
> *A threaded binary tree is a binary tree in which NULL pointers are replaced by special links called threads that point to the inorder predecessor or inorder successor of the node.*

## 14.3 Types

1. **One-way threaded**
   - Right NULL → thread to inorder successor  
   (or left NULL → predecessor)

2. **Two-way threaded**
   - Left NULL → inorder predecessor  
   - Right NULL → inorder successor  

## 14.4 Example Idea

```
Normal:
    A
   / \
  B   C
 / \
D   E

Some NULLs replaced by threads to inorder neighbors.
Inorder: D B E A C
```

## 14.5 Advantages

1. Efficient inorder traversal **without stack/recursion**  
2. Better use of NULL pointers  
3. Faster access to predecessor/successor  

## 14.6 Disadvantages

1. More complex insertion/deletion  
2. Extra boolean flags needed to distinguish thread vs child pointer  
3. Implementation harder for beginners  

---

# 15. AVL Tree

## 15.1 Definition

> **Exam definition:**  
> *An AVL tree is a height-balanced binary search tree in which for every node, the difference between heights of left and right subtrees is at most 1.*

Named after **Adelson-Velsky and Landis**.

### Balance Factor (BF)

```
BF(node) = Height(Left subtree) − Height(Right subtree)
```

Allowed BF values: **−1, 0, +1**  
If BF = **±2** → unbalanced → need **rotation**

## 15.2 Why AVL?

Normal BST can become skewed.  
AVL keeps height **O(log n)** → search/insert/delete remain efficient.

## 15.3 Rotations (Must Know Names)

### 1) LL Rotation (Right Rotation)
Caused by insertion in **Left-Left**  
Fix: rotate right around unbalanced node

### 2) RR Rotation (Left Rotation)
Caused by insertion in **Right-Right**  
Fix: rotate left

### 3) LR Rotation (Left-Right)
Double rotation: left rotate child, then right rotate node

### 4) RL Rotation (Right-Left)
Double rotation: right rotate child, then left rotate node

```
Unbalance cases:
LL → single right rotation
RR → single left rotation
LR → left then right
RL → right then left
```

## 15.4 Example (conceptual)

Insert 10, 20, 30 into empty AVL:

```
Without balance:   10
                    \
                     20
                      \
                       30   (RR case)

After RR rotation:
        20
       /  \
     10    30
```

## 15.5 Time Complexity

| Operation | Time |
|---|---|
| Search | O(log n) |
| Insert | O(log n) |
| Delete | O(log n) |

## 15.6 Applications

1. Databases needing balanced search  
2. Situations requiring guaranteed log-time operations  
3. Memory-efficient ordered maps/sets (conceptually)

---

# 16. B Tree

## 16.1 Definition

> **Exam definition:**  
> *A B-Tree of order m is a balanced multiway search tree in which each node can have more than two children and all leaf nodes are at the same level.*

Used heavily in **databases** and **file systems**.

## 16.2 Why B-Tree?

- Disk access is slow  
- Store many keys in one node → fewer disk reads  
- Remains balanced automatically  

## 16.3 Properties of B-Tree of Order m

1. Every node has at most **m** children  
2. Every node except root has at least **⌈m/2⌉** children  
3. Root has at least 2 children (unless it is a leaf)  
4. A node with **k** children contains **k − 1** keys  
5. All leaves are at the **same level**  
6. Keys inside a node are sorted  

### Example shape (order 3 idea)

```
              [ 30 | 60 ]
             /     |     \
        [10|20] [40|50] [70|80]
```

## 16.4 Operations (Overview)

- **Search:** similar to multiway BST  
- **Insert:** insert in leaf; if overflow → **split** node and push middle key up  
- **Delete:** may need **borrow** or **merge** nodes  

## 16.5 Applications

1. Database indexing  
2. File system directories  
3. Large external storage search structures  

---

# 17. B+ Tree

## 17.1 Definition

> **Exam definition:**  
> *A B+ Tree is a variant of B-Tree in which all data records (or references) are stored in leaf nodes, and internal nodes store only keys for navigation. Leaf nodes are usually linked sequentially.*

## 17.2 Key Differences: B Tree vs B+ Tree

| Point | B-Tree | B+ Tree |
|---|---|---|
| Data storage | In internal + leaf nodes | **Only in leaf nodes** |
| Internal nodes | Store keys + data/pointers | Store keys for routing only |
| Leaf linking | Not necessarily linked | Leaves linked as a list |
| Range queries | Slower | **Very efficient** |
| Search | May end at internal node | Always goes to leaf |
| Use | Databases / files | Especially indexed sequential access |

## 17.3 Structure Idea

```
Internal (index only):
           [ 20 | 40 ]
          /     |     \
Leaf: [5|10|15]⇄[20|25|30]⇄[40|50]
       (all actual records in leaves)
```

## 17.4 Advantages of B+ Tree

1. Faster range retrieval (scan linked leaves)  
2. Shallower trees often (more keys in internal nodes)  
3. Consistent search path length to leaf  
4. Excellent for disk-based indexing  

## 17.5 Applications

1. DBMS indexing (most common)  
2. File systems  
3. Multilevel indexing  

---

# Tree Family Overview Chart

```
TREE
 └── Binary Tree
      ├── Strictly / Full Binary Tree
      ├── Complete Binary Tree
      ├── Perfect Binary Tree
      ├── Skewed Binary Tree
      ├── Binary Search Tree (BST)
      │    └── AVL Tree (balanced BST)
      └── Threaded Binary Tree

MULTIWAY TREES
 ├── B Tree
 └── B+ Tree
```

---

# 18. Programs (Lab Ready)

---

## Program 1: Singly Linked List — Insert Beg/End, Delete Beg, Display

```c
#include <stdio.h>
#include <stdlib.h>

struct Node
{
    int data;
    struct Node *next;
};

struct Node *head = NULL;

void insertBeg(int item)
{
    struct Node *newNode = (struct Node*)malloc(sizeof(struct Node));
    newNode->data = item;
    newNode->next = head;
    head = newNode;
}

void insertEnd(int item)
{
    struct Node *newNode = (struct Node*)malloc(sizeof(struct Node));
    struct Node *temp;
    newNode->data = item;
    newNode->next = NULL;

    if(head == NULL)
    {
        head = newNode;
        return;
    }
    temp = head;
    while(temp->next != NULL)
        temp = temp->next;
    temp->next = newNode;
}

void deleteBeg()
{
    struct Node *temp;
    if(head == NULL)
    {
        printf("List empty\n");
        return;
    }
    temp = head;
    head = head->next;
    printf("Deleted %d\n", temp->data);
    free(temp);
}

void display()
{
    struct Node *temp = head;
    if(temp == NULL)
    {
        printf("List empty\n");
        return;
    }
    printf("List: ");
    while(temp != NULL)
    {
        printf("%d -> ", temp->data);
        temp = temp->next;
    }
    printf("NULL\n");
}

int main()
{
    insertBeg(30);
    insertBeg(20);
    insertBeg(10);
    insertEnd(40);
    display();
    deleteBeg();
    display();
    return 0;
}
```

---

## Program 2: Search in Singly Linked List

```c
#include <stdio.h>
#include <stdlib.h>

struct Node { int data; struct Node *next; };

struct Node* create(int item)
{
    struct Node *n = (struct Node*)malloc(sizeof(struct Node));
    n->data = item;
    n->next = NULL;
    return n;
}

int search(struct Node *head, int key)
{
    int pos = 1;
    while(head != NULL)
    {
        if(head->data == key)
            return pos;
        head = head->next;
        pos++;
    }
    return -1;
}

int main()
{
    struct Node *head = create(10);
    head->next = create(20);
    head->next->next = create(30);

    int p = search(head, 20);
    if(p != -1)
        printf("Found at position %d\n", p);
    else
        printf("Not found\n");
    return 0;
}
```

---

## Program 3: Binary Tree Traversals (Inorder, Preorder, Postorder)

```c
#include <stdio.h>
#include <stdlib.h>

struct TNode
{
    int data;
    struct TNode *left, *right;
};

struct TNode* newNode(int item)
{
    struct TNode *n = (struct TNode*)malloc(sizeof(struct TNode));
    n->data = item;
    n->left = n->right = NULL;
    return n;
}

void inorder(struct TNode *root)
{
    if(root != NULL)
    {
        inorder(root->left);
        printf("%d ", root->data);
        inorder(root->right);
    }
}

void preorder(struct TNode *root)
{
    if(root != NULL)
    {
        printf("%d ", root->data);
        preorder(root->left);
        preorder(root->right);
    }
}

void postorder(struct TNode *root)
{
    if(root != NULL)
    {
        postorder(root->left);
        postorder(root->right);
        printf("%d ", root->data);
    }
}

int main()
{
    /*      1
           / \
          2   3
         / \
        4   5   */
    struct TNode *root = newNode(1);
    root->left = newNode(2);
    root->right = newNode(3);
    root->left->left = newNode(4);
    root->left->right = newNode(5);

    printf("Inorder  : "); inorder(root);   printf("\n");
    printf("Preorder : "); preorder(root);  printf("\n");
    printf("Postorder: "); postorder(root); printf("\n");
    return 0;
}
```

**Output for this tree:**

```
Inorder  : 4 2 5 1 3
Preorder : 1 2 4 5 3
Postorder: 4 5 2 3 1
```

---

## Program 4: Binary Search Tree — Insert and Inorder

```c
#include <stdio.h>
#include <stdlib.h>

struct TNode
{
    int data;
    struct TNode *left, *right;
};

struct TNode* newNode(int item)
{
    struct TNode *n = (struct TNode*)malloc(sizeof(struct TNode));
    n->data = item;
    n->left = n->right = NULL;
    return n;
}

struct TNode* insert(struct TNode *root, int item)
{
    if(root == NULL)
        return newNode(item);
    if(item < root->data)
        root->left = insert(root->left, item);
    else if(item > root->data)
        root->right = insert(root->right, item);
    return root;
}

void inorder(struct TNode *root)
{
    if(root != NULL)
    {
        inorder(root->left);
        printf("%d ", root->data);
        inorder(root->right);
    }
}

int main()
{
    struct TNode *root = NULL;
    root = insert(root, 50);
    insert(root, 30);
    insert(root, 70);
    insert(root, 20);
    insert(root, 40);
    insert(root, 60);
    insert(root, 80);

    printf("BST Inorder (sorted): ");
    inorder(root);
    return 0;
}
```

---

## Program 5: Count Nodes / Leaf Nodes in Binary Tree

```c
#include <stdio.h>
#include <stdlib.h>

struct TNode { int data; struct TNode *left, *right; };

struct TNode* newNode(int x)
{
    struct TNode *n = (struct TNode*)malloc(sizeof(struct TNode));
    n->data = x; n->left = n->right = NULL; return n;
}

int countNodes(struct TNode *root)
{
    if(root == NULL) return 0;
    return 1 + countNodes(root->left) + countNodes(root->right);
}

int countLeaves(struct TNode *root)
{
    if(root == NULL) return 0;
    if(root->left == NULL && root->right == NULL) return 1;
    return countLeaves(root->left) + countLeaves(root->right);
}

int main()
{
    struct TNode *root = newNode(1);
    root->left = newNode(2);
    root->right = newNode(3);
    root->left->left = newNode(4);

    printf("Total nodes = %d\n", countNodes(root));
    printf("Leaf nodes  = %d\n", countLeaves(root));
    return 0;
}
```

---

# 19. Summary Cheat Sheet

## Linked Lists

| Topic | Key point |
|---|---|
| Linked List | Nodes with data + link(s) |
| Singly | One next pointer; ends with NULL |
| Doubly | prev + next; bidirectional |
| Circular | Last points to first |
| Circular Doubly | Both directions + circular |
| Insert at beg (singly) | O(1) |
| Search | O(n) |

## Trees

| Topic | Key point |
|---|---|
| Tree | Non-linear hierarchical structure |
| Binary Tree | ≤ 2 children per node |
| Strictly Binary | 0 or 2 children only |
| Complete Binary | Filled left to right |
| BST | Left < Root < Right |
| Inorder | LNR (sorted for BST) |
| Preorder | NLR |
| Postorder | LRN |
| Threaded BT | NULL replaced by successor/predecessor links |
| AVL | BST with BF ∈ {−1,0,1} |
| B-Tree | Balanced multiway tree; all leaves same level |
| B+ Tree | Data in leaves only; leaves linked |

### Traversal formulas to remember

```
Inorder   = Left → Root → Right
Preorder  = Root → Left → Right
Postorder = Left → Right → Root
```

### BST property

```
All left descendants < node < all right descendants
```

### AVL balance factor

```
BF = H(left) − H(right) ∈ {−1, 0, +1}
```

---

# 20. Exam Practice Questions

## 20.1 Short Answers (2–5 marks)

1. Define linked list. Differentiate array and linked list.  
2. What is singly linked list? Draw node structure.  
3. Define doubly linked list. Give two advantages.  
4. What is circular linked list? Give two applications.  
5. What is circular doubly linked list?  
6. Define tree. Explain any five terminologies.  
7. What is binary tree? State any three properties.  
8. Define strictly binary tree and complete binary tree.  
9. What is Binary Search Tree? Give example.  
10. Explain inorder, preorder, and postorder traversal.  
11. What is threaded binary tree?  
12. Define AVL tree. What is balance factor?  
13. What is B-Tree? Give two applications.  
14. Differentiate B-Tree and B+ Tree.  

## 20.2 Long Answers (8–12 marks)

1. Explain singly linked list with algorithms for insertion and deletion.  
2. Compare singly, doubly, circular, and circular doubly linked lists.  
3. Explain binary tree representation (array + linked) and properties.  
4. Explain BST operations: search, insert, delete with examples.  
5. Explain tree traversals with algorithms and example.  
6. Explain AVL tree and rotations (LL, RR, LR, RL).  
7. Explain B-Tree and B+ Tree with differences and applications.  

## 20.3 Trace Problems

1. For linked list `10→20→30→40`, show list after insert 25 after 20 and delete 10.  
2. Construct BST for: 40, 20, 60, 10, 30, 50, 70. Write inorder/preorder/postorder.  
3. Given tree, write all three traversals.  
4. Identify whether a given tree is complete / strictly binary / skewed.  

## 20.4 Differentiate

1. Array vs Linked List  
2. Singly vs Doubly Linked List  
3. Linear Linked List vs Circular Linked List  
4. Binary Tree vs Binary Search Tree  
5. Complete Binary Tree vs Full/Strictly Binary Tree  
6. AVL Tree vs BST  
7. B Tree vs B+ Tree  

## 20.5 Lab Programs

1. Menu-driven singly linked list  
2. Reverse a singly linked list  
3. Doubly linked list insert/display  
4. Binary tree traversals  
5. BST creation + sorted output via inorder  
6. Count nodes and leaves  

---

# Teaching Guide for Faculty

## Suggested Lecture Plan (10–12 hours)

| Lecture | Topics | Hours |
|---|---|---|
| L1 | Linked list intro, representation, vs arrays | 1 |
| L2 | Singly linked list operations + programs | 1–2 |
| L3 | Doubly + Circular + Circular Doubly | 1–2 |
| L4 | Tree intro + terminology | 1 |
| L5 | Binary tree types + representation | 1 |
| L6 | BST + traversals (heavy practice) | 2 |
| L7 | Threaded BT + AVL overview | 1 |
| L8 | B Tree + B+ Tree + revision | 1 |

## Classroom Activities

1. Students act as nodes holding next-person’s name (human linked list)  
2. Draw BST from random roll numbers  
3. Compute three traversals for same tree in groups  
4. Identify tree type from diagrams quiz  
5. One-page comparison chart contest (B vs B+)  

## Common Student Mistakes

- Forgetting to update `HEAD` after insert/delete at beginning  
- Losing pointer to rest of list (memory leak / broken list)  
- Using `while(ptr != HEAD)` incorrectly for circular lists (should use do-while)  
- Confusing complete vs full binary tree  
- Writing wrong traversal order  
- Saying AVL BF can be 2 (invalid without rotation)  
- Mixing B-Tree and B+ Tree data storage rules  

## Quick Oral Quiz

1. Last node of singly list points to? → **NULL**  
2. Circular last node points to? → **First node**  
3. BST inorder gives? → **Sorted order**  
4. Preorder root position? → **First**  
5. AVL allowed BF? → **−1, 0, +1**  
6. B+ data stored in? → **Leaf nodes only**  

---

# End of Unit 5 Notes

**Prepared for:** BCA / B.Sc. Computer Science — Semester 3  
**Unit focus:** Linked Lists (Singly, Doubly, Circular, Circular Doubly) and Trees (Binary, BST, Traversals, Threaded, AVL, B-Tree, B+ Tree)

Before exams, revise: list diagrams, insert/delete algorithms, tree terminology, BST construction, three traversals, and B vs B+ comparison table.
