# Unit 3: Decision Making Statements

**Course:** Introduction to Programming Using C (006301107) — Semester 1  
**Hours:** 6 | **Weightage:** 20%  
**Level:** Beginner  

---

## Table of Contents

1. [Simple if](#1-simple-if)
2. [if…else](#2-ifelse)
3. [if…else if…else](#3-ifelse-ifelse)
4. [Nested if](#4-nested-if)
5. [switch…case](#5-switchcase)
6. [break and default](#6-break-and-default)
7. [switch vs if](#7-switch-vs-if)
8. [Summary & Exercises](#8-summary--exercises)

---

## Learning Outcomes

- Write programs using if, if-else, else-if ladder, nested if  
- Use switch-case with break and default  
- Choose between if and switch appropriately  

---

# 1. Simple if

Executes a block only when condition is true.

```c
if (condition)
{
    // statements
}
```

```c
#include <stdio.h>
int main()
{
    int marks;
    printf("Enter marks: ");
    scanf("%d", &marks);
    if (marks >= 40)
        printf("Pass");
    return 0;
}
```

---

# 2. if…else

Chooses one of two paths.

```c
if (condition)
{
    // true part
}
else
{
    // false part
}
```

### Even or odd

```c
#include <stdio.h>
int main()
{
    int n;
    scanf("%d", &n);
    if (n % 2 == 0)
        printf("Even");
    else
        printf("Odd");
    return 0;
}
```

---

# 3. if…else if…else

Multiple conditions checked in order (ladder).

```c
if (condition1)
    statement1;
else if (condition2)
    statement2;
else if (condition3)
    statement3;
else
    statement4;
```

### Grade example

```c
#include <stdio.h>
int main()
{
    int m;
    scanf("%d", &m);
    if (m >= 75)
        printf("Distinction");
    else if (m >= 60)
        printf("First Class");
    else if (m >= 40)
        printf("Pass");
    else
        printf("Fail");
    return 0;
}
```

---

# 4. Nested if

An `if` inside another `if`.

```c
#include <stdio.h>
int main()
{
    int a, b, c;
    scanf("%d%d%d", &a, &b, &c);

    if (a > b)
    {
        if (a > c)
            printf("Largest = %d", a);
        else
            printf("Largest = %d", c);
    }
    else
    {
        if (b > c)
            printf("Largest = %d", b);
        else
            printf("Largest = %d", c);
    }
    return 0;
}
```

---

# 5. switch…case

Selects a block based on the value of an expression (usually int/char).

```c
switch (expression)
{
    case value1:
        statements;
        break;
    case value2:
        statements;
        break;
    default:
        statements;
}
```

```c
#include <stdio.h>
int main()
{
    int day;
    scanf("%d", &day);
    switch (day)
    {
        case 1: printf("Monday"); break;
        case 2: printf("Tuesday"); break;
        case 3: printf("Wednesday"); break;
        case 4: printf("Thursday"); break;
        case 5: printf("Friday"); break;
        case 6: printf("Saturday"); break;
        case 7: printf("Sunday"); break;
        default: printf("Invalid day");
    }
    return 0;
}
```

### Calculator skeleton

```c
char op;
int a, b;
scanf("%d %c %d", &a, &op, &b);
switch (op)
{
    case '+': printf("%d", a + b); break;
    case '-': printf("%d", a - b); break;
    case '*': printf("%d", a * b); break;
    case '/': printf("%d", a / b); break;
    default: printf("Invalid operator");
}
```

---

# 6. break and default

| Keyword | Role in switch |
|---|---|
| **break** | Exit switch; prevents fall-through to next case |
| **default** | Runs if no case matches (optional but recommended) |

### Fall-through example (no break)

```c
switch (x)
{
    case 1:
        printf("One ");
    case 2:
        printf("Two");  // if x==1 prints "One Two"
        break;
}
```

---

# 7. switch vs if

| Point | if / else-if | switch |
|---|---|---|
| Condition type | Any relational/logical expression | Equality with constant cases (int/char typically) |
| Ranges | Easy (`marks >= 60`) | Awkward for ranges |
| Multiple exact values | Longer | Cleaner |
| Float comparisons | Possible | Not suitable |
| Fall-through | N/A | Possible if break omitted |

> Use **if** for ranges and complex conditions; use **switch** for discrete constant choices (menu, day, operator).

---

# 8. Summary & Exercises

### Exercises

1. Largest of two / three numbers using if-else.  
2. Leap year check.  
3. Vowel or consonant using if and using switch.  
4. Simple menu-driven program with switch.  
5. Nested if for login-like check (username code + password code as numbers).  

### Exam questions

1. Explain if-else with example.  
2. What is nested if?  
3. Explain switch-case with break and default.  
4. Difference between switch and if.  
5. What is fall-through in switch?  

---

**Previous:** [Unit 2](Unit2-IO-Operators-and-Functions.md)  
**Next:** [Unit 4 — Iterative Statements](Unit4-Iterative-Statements.md)
