# Unit 2: Arrays, Pointers and Strings

**Course:** BCA / B.Sc. (Computer Science / IT) — Semester 3  
**Subject:** Data Structures  
**Hours:** — | **Weightage:** as per syllabus  
**Purpose:** Complete teaching notes with definitions, diagrams, C programs, and exam questions

---

## Learning Outcomes

- Declare, initialize, and process 1-D and multi-D arrays  
- Explain pointers, pointer arithmetic, and pointer–array relationship  
- Use pointer to structure (`->` operator)  
- Write basic string programs conceptually and in C  
- Solve array and pointer programs for lab/exams  

---

# UNIT 2: ARRAYS, POINTERS AND STRINGS

---

# 1. Introduction to Arrays

## 1.1 Why Arrays?

Suppose we need to store marks of 50 students.

**Without array:**

```c
int m1, m2, m3, ... m50;   // 50 separate variables â€” impractical
```

**With array:**

```c
int marks[50];   // one name, 50 values
```

An array lets us store **many values of the same type** under **one name**, and access each value using an **index**.

## 1.2 Real-life Analogy

Think of a row of lockers numbered 0, 1, 2, 3, ...

- Locker number = **index**  
- Item inside locker = **value**  
- All lockers are of same size/type = **homogeneous**  
- Lockers are side by side = **contiguous memory**

---

# 2. Definition of Array

> **Exam definition:**  
> *An array is a linear data structure that stores a fixed number of elements of the same data type in contiguous (consecutive) memory locations, accessible using a common name and an index.*

### Key points in the definition

| Word in definition | Meaning |
|---|---|
| Linear | Elements in sequence |
| Same data type | Homogeneous (all int / all float, etc.) |
| Contiguous | Continuous memory blocks |
| Index | Position used to access element |
| Fixed number | Size usually fixed at declaration (static array) |

## 2.1 Characteristics of Arrays

1. Homogeneous elements  
2. Contiguous memory allocation  
3. Random access using index â€” **O(1)**  
4. Index usually starts from **0** in C  
5. Size fixed for static arrays  
6. Array name represents **base address** (address of first element)

## 2.2 General Syntax (C)

```c
data_type array_name[size];
```

Examples:

```c
int a[10];
float salary[100];
char name[30];
```

---

# 3. One Dimensional Arrays

## 3.1 What is a 1-D Array?

A **one-dimensional array** is a linear list of elements stored under a single name and accessed by a single index.

```
Index:   0    1    2    3    4
Value:  10   20   30   40   50
Name:   A[0] A[1] A[2] A[3] A[4]
```

## 3.2 Declaration and Initialization

### Method 1: Declare then assign

```c
int A[5];
A[0] = 10;
A[1] = 20;
A[2] = 30;
A[3] = 40;
A[4] = 50;
```

### Method 2: Initialize at declaration

```c
int A[5] = {10, 20, 30, 40, 50};
int B[]  = {1, 2, 3};      // size automatically = 3
int C[5] = {1, 2};         // remaining elements become 0
```

## 3.3 Memory Representation

Assume:

- Base address of `A` = 1000  
- Size of `int` = 2 bytes  

| Element | Index | Address |
|---|---|---|
| 10 | 0 | 1000 |
| 20 | 1 | 1002 |
| 30 | 2 | 1004 |
| 40 | 3 | 1006 |
| 50 | 4 | 1008 |

### Address Formula (1-D)

```
Address(A[i]) = Base(A) + i Ã— sizeof(element)
```

**Example:** Address of `A[3]` = 1000 + 3 Ã— 2 = **1006**

## 3.4 Accessing Elements

```c
printf("%d", A[2]);   // prints 30
A[2] = 99;            // updates third element
```

Valid indices for `A[5]`: **0 to 4**  
Accessing `A[5]` or `A[-1]` is **out of bounds** (undefined behavior in C).

## 3.5 Traversing a 1-D Array

```c
for(i = 0; i < n; i++)
{
    printf("%d ", A[i]);
}
```

Time complexity: **O(n)**

## 3.6 Operations on 1-D Arrays

| Operation | Description | Typical Time |
|---|---|---|
| Traversal | Visit each element | O(n) |
| Insertion | Insert at position (with shifting) | O(n) |
| Deletion | Delete at position (with shifting) | O(n) |
| Searching | Linear / Binary search | O(n) / O(log n) |
| Updating | Change value at index | O(1) |
| Sorting | Arrange in order | O(nÂ²) or better |

## 3.7 Advantages & Disadvantages (1-D)

**Advantages**

- Easy to declare and use  
- Fast random access  
- Less memory overhead  

**Disadvantages**

- Fixed size  
- Costly insertion/deletion in middle  
- Wastage if unused slots remain  

---

# 4. Multidimensional Arrays

## 4.1 Introduction

A **multidimensional array** is an array of arrays. Most common:

- **2-D array** â†’ matrix / table  
- **3-D array** â†’ collection of matrices / cube-like data  

> **Exam definition:**  
> *A multidimensional array is an array with more than one index/subscript used to represent tabular or higher-dimensional data.*

## 4.2 Two-Dimensional Arrays

### Declaration

```c
data_type name[rows][columns];

int M[3][4];   // 3 rows, 4 columns â†’ 12 elements
```

### Conceptual view

```
           Column 0   Column 1   Column 2   Column 3
Row 0        M[0][0]    M[0][1]    M[0][2]    M[0][3]
Row 1        M[1][0]    M[1][1]    M[1][2]    M[1][3]
Row 2        M[2][0]    M[2][1]    M[2][2]    M[2][3]
```

### Initialization

```c
int M[2][3] = {
    {1, 2, 3},
    {4, 5, 6}
};

// Or flat:
int M[2][3] = {1, 2, 3, 4, 5, 6};
```

## 4.3 Memory Storage of 2-D Arrays

Memory is still **linear (1-D physically)**. Mapping methods:

### 1) Row-major order (used in C)

Store row by row:

```
M[0][0], M[0][1], M[0][2], M[1][0], M[1][1], M[1][2], ...
```

**Address formula (0-based, row-major):**

```
Address(M[i][j]) = Base + (i Ã— number_of_columns + j) Ã— sizeof(element)
```

### 2) Column-major order (Fortran style)

Store column by column:

```
Address(M[i][j]) = Base + (j Ã— number_of_rows + i) Ã— sizeof(element)
```

> For BCA/BSc exams: remember **C uses row-major**.

### Worked example

`int M[3][4];` Base = 2000, sizeof(int) = 2  
Find address of `M[2][1]` in row-major:

```
= 2000 + (2 Ã— 4 + 1) Ã— 2
= 2000 + (8 + 1) Ã— 2
= 2000 + 18
= 2018
```

## 4.4 Traversing a 2-D Array

```c
for(i = 0; i < rows; i++)
{
    for(j = 0; j < cols; j++)
    {
        printf("%d ", M[i][j]);
    }
    printf("\n");
}
```

Complexity: **O(rows Ã— cols)**

## 4.5 Three-Dimensional Arrays (Brief)

```c
int T[2][3][4];
// 2 blocks, each with 3 rows and 4 columns
```

Think of it as:

```
T[block][row][column]
```

Used less in early semesters; know declaration and meaning.

## 4.6 Applications of Multidimensional Arrays

1. Matrix operations (add, multiply, transpose)  
2. Game boards (chess, tic-tac-toe)  
3. Image pixels (2-D grid)  
4. Tables / spreadsheets  
5. Graphs using adjacency matrix  

---

# 5. Pointers

## 5.1 What is a Pointer?

A **pointer** is a variable that stores the **memory address** of another variable.

> **Exam definition:**  
> *A pointer is a derived data type that stores the address of another variable.*

### Analogy

- Variable = house  
- Value = person living inside  
- Address = house number  
- Pointer = paper on which house number is written  

## 5.2 Declaring Pointers

```c
data_type *pointer_name;

int *p;      // pointer to int
float *q;    // pointer to float
char *r;     // pointer to char
```

## 5.3 Address Operator `&` and Dereference Operator `*`

| Operator | Name | Meaning |
|---|---|---|
| `&` | Address-of | Gives address of a variable |
| `*` | Indirection / Dereference | Accesses value at that address |

### Example

```c
int x = 10;
int *p;

p = &x;        // p stores address of x

printf("%d", x);   // 10  (value)
printf("%p", p);   // address of x
printf("%d", *p);  // 10  (value at address stored in p)
```

```
   x (at 1000)         p (at 2000)
   +------+            +------+
   |  10  | <--------- | 1000 |
   +------+            +------+
     value              address of x
```

## 5.4 Pointer Initialization Rules

```c
int a = 5;
int *p = &a;     // correct

int *q;
q = &a;          // correct

int *r = NULL;   // safe null pointer
```

Never dereference an uninitialized pointer.

## 5.5 Pointer Arithmetic

If `p` points to an element of an array:

| Expression | Meaning |
|---|---|
| `p + 1` | Next element (address increases by sizeof(type)) |
| `p - 1` | Previous element |
| `p++` | Move pointer to next element |
| `*p` | Value currently pointed to |
| `*(p + i)` | Same as `A[i]` if `p` points to `A[0]` |

### Example

```c
int A[5] = {10, 20, 30, 40, 50};
int *p = A;      // or &A[0]

printf("%d", *p);       // 10
printf("%d", *(p+2));   // 30
p++;
printf("%d", *p);       // 20
```

## 5.6 Relationship Between Arrays and Pointers

In C:

- Array name `A` acts like constant pointer to first element  
- `A[i]` is equivalent to `*(A + i)`  
- `&A[i]` is equivalent to `(A + i)`

```c
int A[3] = {5, 6, 7};

A[0]     == *(A + 0)
A[1]     == *(A + 1)
A[2]     == *(A + 2)
```

> Important: `A` itself cannot be reassigned (`A++` invalid), but a pointer can (`p++` valid).

## 5.7 Pointer to Pointer

```c
int x = 10;
int *p = &x;
int **pp = &p;   // pointer to pointer

printf("%d", **pp);  // 10
```

## 5.8 Advantages of Pointers

1. Dynamic memory allocation  
2. Efficient array/string handling  
3. Needed for linked lists, trees, graphs  
4. Functions can modify callerâ€™s variables (call by reference)  
5. Reduce data copying for large structures  

## 5.9 Common Pointer Mistakes (Teach carefully)

1. Using uninitialized pointer  
2. Dereferencing NULL  
3. Accessing freed memory (dangling pointer)  
4. Forgetting `*` or `&`  
5. Wrong pointer type  

---

# 6. Pointer to Structure

## 6.1 Quick Recap: Structure

A **structure** groups variables of different types under one name (heterogeneous).

```c
struct Student
{
    int roll;
    char name[20];
    float marks;
};
```

## 6.2 What is Pointer to Structure?

A pointer that stores the address of a structure variable.

> **Exam definition:**  
> *A pointer to structure is a pointer variable that holds the address of a structure variable and is used to access its members.*

## 6.3 Declaration and Use

```c
struct Student s1 = {101, "Riya", 88.5};
struct Student *ptr;

ptr = &s1;
```

## 6.4 Accessing Members

### Using variable (dot operator)

```c
s1.roll;
s1.marks;
```

### Using pointer (arrow operator)

```c
ptr->roll;
ptr->name;
ptr->marks;
```

Equivalent forms:

```c
ptr->roll      ==   (*ptr).roll
```

> Prefer `->` for readability.

## 6.5 Example Program: Pointer to Structure

```c
#include <stdio.h>

struct Employee
{
    int id;
    char name[30];
    float salary;
};

int main()
{
    struct Employee e1 = {1, "Amit", 35000.0};
    struct Employee *p;

    p = &e1;

    printf("ID     : %d\n", p->id);
    printf("Name   : %s\n", p->name);
    printf("Salary : %.2f\n", p->salary);

    p->salary = p->salary + 5000;   // update via pointer
    printf("Updated Salary : %.2f\n", p->salary);

    return 0;
}
```

## 6.6 Array of Structures with Pointer

```c
struct Student s[3];
struct Student *p = s;   // points to first student

// Access i-th student:
(p + i)->roll;
```

## 6.7 Why Pointer to Structure is Important

1. Efficient passing of large structures to functions  
2. Used in linked lists (`struct Node *next`)  
3. Dynamic creation of structure objects (`malloc`)  
4. Foundation for advanced data structures  

### Dynamic structure allocation

```c
struct Student *p;
p = (struct Student*) malloc(sizeof(struct Student));

p->roll = 10;
scanf("%s", p->name);

free(p);
```

---

# 7. Strings

## 7.1 What is a String?

In C, a **string** is a sequence of characters stored in a character array and terminated by a **null character** `'\0'`.

> **Exam definition:**  
> *A string is a one-dimensional array of characters terminated by the null character `\0`.*

```
Index:  0   1   2   3   4   5
Char:  'H' 'E' 'L' 'L' 'O' '\0'
```

## 7.2 Declaring and Initializing Strings

```c
char s1[6] = {'H','E','L','L','O','\0'};
char s2[]  = "HELLO";          // compiler adds '\0'
char s3[20] = "Data";
```

## 7.3 Reading and Printing Strings

```c
char name[50];

scanf("%s", name);      // reads until space
gets(name);             // older method (unsafe)
fgets(name, 50, stdin); // safer

printf("%s", name);
puts(name);
```

## 7.4 Common String Library Functions (`string.h`)

| Function | Purpose | Example |
|---|---|---|
| `strlen(s)` | Length without `'\0'` | `strlen("Hi")` â†’ 2 |
| `strcpy(d,s)` | Copy s into d | `strcpy(a,b)` |
| `strcat(d,s)` | Concatenate s at end of d | `strcat(a,b)` |
| `strcmp(a,b)` | Compare two strings | 0 if equal |
| `strrev(s)` | Reverse (non-standard in some compilers) | â€” |

## 7.5 String vs Character Array

| Character Array | String |
|---|---|
| May or may not end with `'\0'` | Must end with `'\0'` |
| Can store raw characters | Represents textual data |
| Length may be fixed size | Logical length till `'\0'` |

## 7.6 Pointers and Strings

```c
char str[] = "HELLO";
char *p = str;

printf("%c", *p);       // H
printf("%c", *(p+1));   // E
printf("%s", p);        // HELLO
```

---

# 8. Programs: Arrays and Pointers

> Teaching note: Ask students to dry-run each program once on paper (trace table).

---

## Program 1: Sum and Average of Array Elements

```c
#include <stdio.h>

int main()
{
    int a[50], n, i, sum = 0;
    float avg;

    printf("Enter number of elements: ");
    scanf("%d", &n);

    printf("Enter %d elements:\n", n);
    for(i = 0; i < n; i++)
    {
        scanf("%d", &a[i]);
        sum = sum + a[i];
    }

    avg = (float)sum / n;
    printf("Sum = %d\n", sum);
    printf("Average = %.2f\n", avg);

    return 0;
}
```

**Complexity:** O(n) time, O(1) extra space (ignoring array storage)

---

## Program 2: Find Largest and Smallest in Array

```c
#include <stdio.h>

int main()
{
    int a[50], n, i, max, min;

    printf("Enter n: ");
    scanf("%d", &n);

    for(i = 0; i < n; i++)
        scanf("%d", &a[i]);

    max = min = a[0];

    for(i = 1; i < n; i++)
    {
        if(a[i] > max) max = a[i];
        if(a[i] < min) min = a[i];
    }

    printf("Largest = %d\n", max);
    printf("Smallest = %d\n", min);

    return 0;
}
```

---

## Program 3: Linear Search

```c
#include <stdio.h>

int main()
{
    int a[50], n, i, key, found = 0;

    printf("Enter n: ");
    scanf("%d", &n);

    for(i = 0; i < n; i++)
        scanf("%d", &a[i]);

    printf("Enter key to search: ");
    scanf("%d", &key);

    for(i = 0; i < n; i++)
    {
        if(a[i] == key)
        {
            printf("Found at position %d (index %d)\n", i + 1, i);
            found = 1;
            break;
        }
    }

    if(!found)
        printf("Element not found\n");

    return 0;
}
```

**Best case:** O(1)â€ƒ**Worst case:** O(n)

---

## Program 4: Matrix Addition (2-D Array)

```c
#include <stdio.h>

int main()
{
    int a[10][10], b[10][10], c[10][10];
    int r, col, i, j;

    printf("Enter rows and columns: ");
    scanf("%d%d", &r, &col);

    printf("Enter matrix A:\n");
    for(i = 0; i < r; i++)
        for(j = 0; j < col; j++)
            scanf("%d", &a[i][j]);

    printf("Enter matrix B:\n");
    for(i = 0; i < r; i++)
        for(j = 0; j < col; j++)
            scanf("%d", &b[i][j]);

    for(i = 0; i < r; i++)
        for(j = 0; j < col; j++)
            c[i][j] = a[i][j] + b[i][j];

    printf("Resultant Matrix:\n");
    for(i = 0; i < r; i++)
    {
        for(j = 0; j < col; j++)
            printf("%d ", c[i][j]);
        printf("\n");
    }

    return 0;
}
```

---

## Program 5: Access Array Using Pointers

```c
#include <stdio.h>

int main()
{
    int a[5] = {10, 20, 30, 40, 50};
    int *p, i;

    p = a;   // points to first element

    printf("Elements using pointer:\n");
    for(i = 0; i < 5; i++)
    {
        printf("a[%d] = %d  address = %p\n", i, *(p + i), (p + i));
    }

    return 0;
}
```

---

## Program 6: Swap Two Numbers Using Pointers

```c
#include <stdio.h>

void swap(int *x, int *y)
{
    int temp;
    temp = *x;
    *x = *y;
    *y = temp;
}

int main()
{
    int a = 5, b = 9;

    printf("Before: a = %d, b = %d\n", a, b);
    swap(&a, &b);
    printf("After : a = %d, b = %d\n", a, b);

    return 0;
}
```

**Concept taught:** Call by reference using pointers

---

## Program 7: Sum of Array Elements Using Pointers

```c
#include <stdio.h>

int main()
{
    int a[5], i, sum = 0;
    int *p;

    printf("Enter 5 elements:\n");
    for(i = 0; i < 5; i++)
        scanf("%d", &a[i]);

    p = a;
    for(i = 0; i < 5; i++)
        sum = sum + *(p + i);

    printf("Sum = %d\n", sum);
    return 0;
}
```

---

## Program 8: Reverse an Array Using Pointers

```c
#include <stdio.h>

int main()
{
    int a[5], i, temp;
    int *start, *end;

    printf("Enter 5 elements:\n");
    for(i = 0; i < 5; i++)
        scanf("%d", &a[i]);

    start = a;
    end = a + 4;

    while(start < end)
    {
        temp = *start;
        *start = *end;
        *end = temp;
        start++;
        end--;
    }

    printf("Reversed array:\n");
    for(i = 0; i < 5; i++)
        printf("%d ", a[i]);

    return 0;
}
```

---

## Program 9: Pointer to Structure (Student Record)

```c
#include <stdio.h>

struct Student
{
    int roll;
    char name[30];
    float marks;
};

int main()
{
    struct Student s;
    struct Student *p = &s;

    printf("Enter roll, name, marks:\n");
    scanf("%d", &p->roll);
    scanf("%s", p->name);
    scanf("%f", &p->marks);

    printf("\nStudent Details\n");
    printf("Roll  : %d\n", p->roll);
    printf("Name  : %s\n", p->name);
    printf("Marks : %.2f\n", p->marks);

    return 0;
}
```

---

## Program 10: Length of String Without `strlen`

```c
#include <stdio.h>

int main()
{
    char str[100];
    int i = 0;

    printf("Enter a string: ");
    scanf("%s", str);

    while(str[i] != '\0')
        i++;

    printf("Length = %d\n", i);
    return 0;
}
```

---

## Program 11: Copy String Using Pointers

```c
#include <stdio.h>

int main()
{
    char src[100], dest[100];
    char *p1, *p2;

    printf("Enter source string: ");
    scanf("%s", src);

    p1 = src;
    p2 = dest;

    while(*p1 != '\0')
    {
        *p2 = *p1;
        p1++;
        p2++;
    }
    *p2 = '\0';

    printf("Copied string: %s\n", dest);
    return 0;
}
```

---

## Program 12: Transpose of Matrix

```c
#include <stdio.h>

int main()
{
    int a[10][10], t[10][10];
    int r, c, i, j;

    printf("Enter rows and columns: ");
    scanf("%d%d", &r, &c);

    printf("Enter matrix:\n");
    for(i = 0; i < r; i++)
        for(j = 0; j < c; j++)
            scanf("%d", &a[i][j]);

    for(i = 0; i < r; i++)
        for(j = 0; j < c; j++)
            t[j][i] = a[i][j];

    printf("Transpose:\n");
    for(i = 0; i < c; i++)
    {
        for(j = 0; j < r; j++)
            printf("%d ", t[i][j]);
        printf("\n");
    }

    return 0;
}
```

---

# Summary Cheat Sheet (Unit 2)

| Topic | Remember |
|---|---|
| Array | Homogeneous + contiguous + index access |
| 1-D Address | `Base + i × size` |
| 2-D Address (row-major) | `Base + (i × cols + j) × size` |
| Pointer | Stores address |
| `*p` / `&x` | Value at address / address of variable |
| `A[i]` | Same as `*(A + i)` |
| Pointer to structure | Use `->` |
| String | `char` array ending with `'\0'` |

---

# Exam Practice Questions — Unit 2

## Short Answers (2–5 marks)

1. Define array. List any four characteristics.  
2. Differentiate 1-D and 2-D arrays.  
3. What is a pointer? Explain `*` and `&` operators.  
4. Show that `A[i]` and `*(A+i)` are equivalent.  
5. What is pointer to structure? Explain `->` operator.  
6. Define string in C. Why is `'\0'` required?  
7. Write address formula for 1-D and 2-D arrays.  
8. Differentiate call by value and call by reference using pointers.  

## Long Answers (8–12 marks)

1. Explain one-dimensional arrays with memory representation and address calculation.  
2. Explain multidimensional arrays and row-major address calculation with example.  
3. Explain pointers, pointer arithmetic, and array–pointer relationship with programs.  
4. Explain pointer to structure with a suitable C program.  

## Programs

1. Sum, average, max, min of 1-D array  
2. Linear search  
3. Matrix addition / transpose  
4. Array access using pointers  
5. Swap using pointers  
6. Reverse array using pointers  
7. Student record using pointer to structure  
8. String length / copy using pointers  

## Address Problems

1. `int A[6];` Base=1000, size=2. Address of `A[4]`? → **1008**  
2. `int M[3][4];` Base=2000, size=2, row-major. Address of `M[1][2]`? → **2012**  

---

**End of Unit 2**
