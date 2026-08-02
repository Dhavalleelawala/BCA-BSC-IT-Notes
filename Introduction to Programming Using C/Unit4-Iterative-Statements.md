# Unit 4: Iterative Statements (Loops)

**Course:** Introduction to Programming Using C (006301107) — Semester 1  
**Hours:** 6 | **Weightage:** 20%  
**Level:** Beginner  

---

## Table of Contents

1. [goto for Iteration](#1-goto-for-iteration)
2. [while Loop](#2-while-loop)
3. [do…while Loop](#3-dowhile-loop)
4. [for Loop](#4-for-loop)
5. [Nested Loops](#5-nested-loops)
6. [break and continue](#6-break-and-continue)
7. [Loop Comparison](#7-loop-comparison)
8. [Summary & Exercises](#8-summary--exercises)

---

## Learning Outcomes

- Use while, do-while, and for loops  
- Write nested loops for patterns  
- Apply break and continue  
- Understand goto-based iteration (and why structured loops are preferred)  

---

# 1. goto for Iteration

`goto` transfers control to a labeled statement.

```c
#include <stdio.h>
int main()
{
    int i = 1;
start:
    if (i <= 5)
    {
        printf("%d ", i);
        i++;
        goto start;
    }
    return 0;
}
```

> Works for looping but reduces readability. Prefer `while` / `for`. Still asked in syllabus exams.

---

# 2. while Loop

Entry-controlled: checks condition **before** entering.

```c
while (condition)
{
    statements;
    update;
}
```

```c
int i = 1;
while (i <= 5)
{
    printf("%d ", i);
    i++;
}
```

### Sum of n numbers

```c
int n, i = 1, sum = 0, x;
scanf("%d", &n);
while (i <= n)
{
    scanf("%d", &x);
    sum += x;
    i++;
}
printf("Sum = %d", sum);
```

---

# 3. do…while Loop

Exit-controlled: body executes **at least once**, then checks condition.

```c
do
{
    statements;
} while (condition);   // semicolon required
```

```c
int i = 1;
do
{
    printf("%d ", i);
    i++;
} while (i <= 5);
```

### Menu at least once

```c
int choice;
do
{
    printf("\n1.Add 2.Exit\n");
    scanf("%d", &choice);
} while (choice != 2);
```

---

# 4. for Loop

Compact loop with init; condition; update.

```c
for (initialization; condition; update)
{
    statements;
}
```

```c
for (int i = 1; i <= 5; i++)
    printf("%d ", i);
```

### Factorial

```c
int n, i;
long fact = 1;
scanf("%d", &n);
for (i = 1; i <= n; i++)
    fact = fact * i;
printf("Factorial = %ld", fact);
```

### Table of a number

```c
int n, i;
scanf("%d", &n);
for (i = 1; i <= 10; i++)
    printf("%d x %d = %d\n", n, i, n * i);
```

---

# 5. Nested Loops

Loop inside another loop — used for patterns and 2D processing.

### Star pattern (right triangle)

```c
int i, j, n = 5;
for (i = 1; i <= n; i++)
{
    for (j = 1; j <= i; j++)
        printf("* ");
    printf("\n");
}
```

Output:
```
*
* *
* * *
* * * *
* * * * *
```

### Nested while example

```c
int i = 1, j;
while (i <= 3)
{
    j = 1;
    while (j <= 3)
    {
        printf("(%d,%d) ", i, j);
        j++;
    }
    printf("\n");
    i++;
}
```

---

# 6. break and continue

| Statement | Effect |
|---|---|
| **break** | Exit the **innermost** loop/switch immediately |
| **continue** | Skip rest of current iteration; go to next iteration |

```c
for (int i = 1; i <= 10; i++)
{
    if (i == 5)
        break;
    printf("%d ", i);   // 1 2 3 4
}
```

```c
for (int i = 1; i <= 5; i++)
{
    if (i == 3)
        continue;
    printf("%d ", i);   // 1 2 4 5
}
```

---

# 7. Loop Comparison

| Feature | while | do-while | for |
|---|---|---|---|
| Condition check | Before | After | Before |
| Minimum executions | 0 | 1 | 0 |
| Best for | Unknown count | Menu / at least once | Known count |
| Semicolon after | No | Yes after while() | No |

---

# 8. Summary & Exercises

### Exercises

1. Print 1 to N using while, do-while, and for.  
2. Sum of digits of a number.  
3. Reverse a number.  
4. Fibonacci series.  
5. Prime number check.  
6. Patterns: triangle, inverted triangle, pyramid.  
7. Demonstrate break and continue.  

### Exam questions

1. while vs do-while.  
2. Explain for loop with syntax.  
3. What is nested loop? Write star pattern program.  
4. Difference between break and continue.  
5. Explain goto with example. Why avoid it?  

---

**Previous:** [Unit 3](Unit3-Decision-Making-Statements.md)  
**Next:** [Unit 5 — Arrays and Pointers](Unit5-Arrays-and-Pointers.md)
