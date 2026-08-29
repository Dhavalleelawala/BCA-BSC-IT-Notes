# Unit 5: Concepts of Arrays and Pointers

**Course:** Introduction to Programming Using C (006301107) — Semester 1  
**Hours:** 6 | **Weightage:** 20%  
**Level:** Intermediate  

---

## Table of Contents

1. [Single-Dimensional Numeric Arrays](#1-single-dimensional-numeric-arrays)
2. [Array Operations](#2-array-operations)
3. [Bubble Sort and Selection Sort](#3-bubble-sort-and-selection-sort)
4. [Linear Search](#4-linear-search)
5. [Character Arrays (Strings)](#5-character-arrays-strings)
6. [Escape Sequences \\0, \\n, \\t](#6-escape-sequences-0-n-t)
7. [Pointers](#7-pointers)
8. [Pointer to 1D Numeric Array](#8-pointer-to-1d-numeric-array)
9. [Summary & Exercises](#9-summary--exercises)

---

## Learning Outcomes

- Declare and use 1D numeric and character arrays  
- Sort using bubble and selection sort  
- Search using linear search  
- Declare/initialize pointers and link them to arrays  

---

# 1. Single-Dimensional Numeric Arrays

An **array** is a collection of elements of the **same data type** stored in **contiguous** memory, referenced by a common name and index.

```c
int a[5];              // declaration
int b[5] = {10, 20, 30, 40, 50};  // init
int c[] = {1, 2, 3};   // size inferred = 3
```

- Index starts from **0**  
- `a[0]` first element, `a[4]` last for size 5  
- Accessing out of bounds is undefined (bug)

```c
#include <stdio.h>
int main()
{
    int a[5], i;
    for (i = 0; i < 5; i++)
        scanf("%d", &a[i]);
    for (i = 0; i < 5; i++)
        printf("%d ", a[i]);
    return 0;
}
```

---

# 2. Array Operations

Common operations:

- Input / display  
- Sum / average / max / min  
- Copy / reverse  
- Sort / search  

```c
int sum = 0, max, min, i;
max = min = a[0];
for (i = 0; i < n; i++)
{
    sum += a[i];
    if (a[i] > max) max = a[i];
    if (a[i] < min) min = a[i];
}
printf("Sum=%d Avg=%.2f Max=%d Min=%d", sum, sum/(float)n, max, min);
```

---

# 3. Bubble Sort and Selection Sort

## 3.1 Bubble Sort

Repeatedly swap adjacent elements if out of order.

**Ascending:**

```c
void bubbleSort(int a[], int n)
{
    int i, j, temp;
    for (i = 0; i < n - 1; i++)
    {
        for (j = 0; j < n - i - 1; j++)
        {
            if (a[j] > a[j + 1])
            {
                temp = a[j];
                a[j] = a[j + 1];
                a[j + 1] = temp;
            }
        }
    }
}
```

For **descending**, use `if (a[j] < a[j + 1])`.

## 3.2 Selection Sort

Find minimum (or maximum) and place it at correct position each pass.

```c
void selectionSort(int a[], int n)
{
    int i, j, min, temp;
    for (i = 0; i < n - 1; i++)
    {
        min = i;
        for (j = i + 1; j < n; j++)
        {
            if (a[j] < a[min])
                min = j;
        }
        temp = a[i];
        a[i] = a[min];
        a[min] = temp;
    }
}
```

| Sort | Idea |
|---|---|
| Bubble | Adjacent swaps “bubble” largest to end |
| Selection | Select min/max and swap into place |

---

# 4. Linear Search

Check each element one by one until key is found or array ends.

```c
#include <stdio.h>
int main()
{
    int a[10], n, i, key, found = 0;
    printf("Enter size: ");
    scanf("%d", &n);
    for (i = 0; i < n; i++)
        scanf("%d", &a[i]);
    printf("Enter key: ");
    scanf("%d", &key);

    for (i = 0; i < n; i++)
    {
        if (a[i] == key)
        {
            printf("Found at index %d", i);
            found = 1;
            break;
        }
    }
    if (!found)
        printf("Not found");
    return 0;
}
```

---

# 5. Character Arrays (Strings)

In C, a **string** is a character array ending with null character `'\0'`.

```c
char name[20] = "Asha";
char city[] = {'S','u','r','a','t','\0'};
```

```c
char s[50];
scanf("%s", s);     // reads until whitespace
// gets(s);         // older; reads line
printf("%s", s);
```

### Character array operations (manual)

- Length without `strlen`  
- Copy, concatenate, reverse, compare using loops  
- Convert lowercase to uppercase  

```c
// lower to upper
for (i = 0; s[i] != '\0'; i++)
{
    if (s[i] >= 'a' && s[i] <= 'z')
        s[i] = s[i] - 32;
}
```

---

# 6. Escape Sequences `\0`, `\n`, `\t`

| Sequence | Meaning |
|---|---|
| `\0` | Null terminator — end of string |
| `\n` | Newline |
| `\t` | Horizontal tab |

```c
printf("Name:\tAsha\nCourse:\tBCA\n");
```

Without `'\0'`, string functions may read garbage beyond the string.

---

# 7. Pointers

A **pointer** is a variable that stores the **address** of another variable.

```c
int x = 10;
int *p;      // pointer to int
p = &x;      // p stores address of x
printf("%d", *p);  // dereference → 10
```

| Symbol | Meaning |
|---|---|
| `&` | Address of |
| `*` | Value at address (dereference) / declare pointer |

### Declaring and initializing different pointers

```c
int a = 5;
float b = 3.5f;
char c = 'Z';

int *pi = &a;
float *pf = &b;
char *pc = &c;
void *pv = &a;     // generic pointer; cast before dereference

printf("%d %.1f %c", *pi, *pf, *pc);
```

```c
void *pv = &a;
printf("%d", *(int *)pv);  // cast void* to int*
```

---

# 8. Pointer to 1D Numeric Array

Array name acts like address of first element.

```c
int a[5] = {10, 20, 30, 40, 50};
int *p = a;          // same as &a[0]
int i;

for (i = 0; i < 5; i++)
    printf("%d ", *(p + i));   // pointer arithmetic

for (i = 0; i < 5; i++)
    printf("%d ", p[i]);       // same as a[i]
```

```
a[i]  ≡  *(a + i)  ≡  *(p + i)  ≡  p[i]
```

---

# 9. Summary & Exercises

### Cheat sheet

| Topic | Key |
|---|---|
| Array index | Starts at 0 |
| String end | `'\0'` |
| Bubble sort | Adjacent swap |
| Selection sort | Min/max select + swap |
| Linear search | Scan one by one |
| Pointer | Stores address |
| `*p` | Value at p |

### Exercises

1. Read n numbers; print sum and average.  
2. Sort array ascending using bubble and selection.  
3. Linear search program.  
4. Reverse a string without `strrev`.  
5. Convert lowercase string to uppercase.  
6. Print array elements using pointers.  
7. Star pattern using nested loops (lab practical).  

### Exam questions

1. What is an array? How is it declared?  
2. Explain bubble sort with algorithm.  
3. Explain selection sort.  
4. Linear search algorithm and program.  
5. Role of `'\0'` in strings.  
6. What is a pointer? Declare int/float/char/void pointers.  
7. Explain relationship between arrays and pointers.  

---

**Previous:** [Unit 4](Unit4-Iterative-Statements.md)  
**Next:** [Lab Practicals Manual](Lab-Practicals-Manual.md)
