# Unit 2: Input/Output Statements and Operators

**Course:** Introduction to Programming Using C (006301107) — Semester 1  
**Hours:** 6 | **Weightage:** 20%  
**Level:** Beginner  

---

## Table of Contents

1. [Header Files and Preprocessor Directives](#1-header-files-and-preprocessor-directives)
2. [Input Statements](#2-input-statements)
3. [Output Statements and Format Specifiers](#3-output-statements-and-format-specifiers)
4. [Operators](#4-operators)
5. [String Functions](#5-string-functions)
6. [Mathematical Functions](#6-mathematical-functions)
7. [Summary & Exercises](#7-summary--exercises)

---

## Learning Outcomes

- Use `#include` and `#define`  
- Perform I/O with `scanf`, `printf`, `getchar`, `gets`, etc.  
- Apply arithmetic, relational, logical, assignment, increment operators  
- Use string and math library functions  

---

# 1. Header Files and Preprocessor Directives

## Header files

| Header | Purpose |
|---|---|
| `stdio.h` | Standard I/O (`printf`, `scanf`) |
| `conio.h` | Console I/O (`getch`, `clrscr`) — Turbo C / non-standard |
| `string.h` | String functions |
| `math.h` | Math functions |
| `stdlib.h` | Utility functions (`abs` in some setups) |

## Preprocessor directives

Processed **before** compilation.

```c
#include <stdio.h>     // include system header
#include "myheader.h"  // include user header

#define PI 3.14159     // macro constant
#define SQUARE(x) ((x)*(x))
```

| Directive | Use |
|---|---|
| `#include` | Insert header file contents |
| `#define` | Define constant / macro |

---

# 2. Input Statements

| Function | Header | Purpose |
|---|---|---|
| `scanf()` | stdio.h | Formatted input |
| `getchar()` | stdio.h | Read one character |
| `gets()` | stdio.h | Read string (unsafe; older syllabus) |
| `getc()` | stdio.h | Read char from file/stream |
| `getch()` | conio.h | Read char without Enter / no echo (Turbo C) |

```c
int n;
char ch;
char name[30];

scanf("%d", &n);       // note: & address-of
ch = getchar();
gets(name);            // reads line (avoid in modern C; use fgets)
ch = getch();          // Turbo C
```

> `scanf` needs `&` for variables (except arrays/strings as name already decays to address).

---

# 3. Output Statements and Format Specifiers

| Function | Purpose |
|---|---|
| `printf()` | Formatted output |
| `putchar()` | Output one character |
| `puts()` | Output string + newline |
| `putc()` | Output char to stream |

```c
printf("Hello");
putchar('A');
puts("Welcome");
```

## Format / type specifiers

| Specifier | Type |
|---|---|
| `%d` | int |
| `%ld` | long |
| `%f` | float |
| `%lf` | double (scanf); also printf double commonly `%f`/`%lf` |
| `%c` | char |
| `%s` | string |

```c
int a = 10;
long b = 100000L;
float c = 3.5f;
double d = 3.14159;
char ch = 'Z';
char str[] = "C Language";

printf("%d %ld %f %lf %c %s", a, b, c, d, ch, str);
printf("Char demo: %c", 'A');
```

### Width / precision (useful)

```c
printf("%5d", 12);      // width 5
printf("%.2f", 3.14159); // 2 decimals → 3.14
```

---

# 4. Operators

## Arithmetic

`+  -  *  /  %`

```c
int a = 17, b = 4;
printf("%d", a + b);  // 21
printf("%d", a % b);  // 1
```

## Assignment

`=  +=  -=  *=  /=  %=`

```c
a += 5;  // a = a + 5
```

## Relational

`==  !=  >  <  >=  <=`  → result 1 (true) or 0 (false)

## Logical

`&&` AND, `||` OR, `!` NOT

## Increment / Decrement

```c
int x = 5;
x++;    // post-increment
++x;    // pre-increment
x--;
--x;
```

```c
int a = 5, b;
b = a++;  // b=5, a=6
b = ++a;  // a becomes 7, b=7
```

## Conditional (ternary)

```c
max = (a > b) ? a : b;
```

## sizeof / others (brief)

```c
printf("%zu", sizeof(int));
```

---

# 5. String Functions

Include: `#include <string.h>`

| Function | Purpose |
|---|---|
| `strlen(s)` | Length without `'\0'` |
| `strcmp(s1,s2)` | Compare (0 if equal) |
| `strcpy(dest,src)` | Copy |
| `strcat(dest,src)` | Concatenate |
| `strrev(s)` | Reverse (non-standard; Turbo C / some compilers) |

```c
#include <stdio.h>
#include <string.h>

int main()
{
    char a[30] = "Hello";
    char b[30] = "World";
    char c[30];

    printf("Length = %d\n", strlen(a));
    strcpy(c, a);
    strcat(c, b);          // HelloWorld
    printf("%s\n", c);
    printf("cmp = %d\n", strcmp(a, b));
    // strrev(a);          // if supported
    return 0;
}
```

---

# 6. Mathematical Functions

Include: `#include <math.h>`  
(Link math library on some systems: `-lm`)

| Function | Meaning |
|---|---|
| `abs(x)` | Absolute value (integer; `stdlib.h`) |
| `fabs(x)` | Absolute value for float/double (`math.h`) |
| `floor(x)` | Greatest integer ≤ x |
| `ceil(x)` | Smallest integer ≥ x |
| `round(x)` | Round to nearest (C99+) |
| `sqrt(x)` | Square root |
| `exp(x)` | e^x |
| `log(x)` | Natural log |
| `sin`, `cos`, `tan` | Trig (radians) |
| `pow(x,y)` | x^y |
| `trunc(x)` | Truncate fractional part (C99+) |

```c
#include <stdio.h>
#include <math.h>

int main()
{
    printf("%f\n", ceil(3.2));    // 4.000000
    printf("%f\n", floor(3.8));   // 3.000000
    printf("%f\n", sqrt(25));     // 5
    printf("%f\n", pow(2, 3));    // 8
    printf("%f\n", round(3.6));   // 4
    return 0;
}
```

---

# 7. Summary & Exercises

### Mini programs

**Arithmetic operators**

```c
#include <stdio.h>
int main()
{
    int a, b;
    scanf("%d%d", &a, &b);
    printf("Sum=%d Diff=%d Product=%d\n", a+b, a-b, a*b);
    printf("Quotient=%d Remainder=%d\n", a/b, a%b);
    return 0;
}
```

**%c specifier**

```c
char ch;
scanf("%c", &ch);
printf("You entered: %c", ch);
```

### Exam questions

1. What is a header file? Explain `#include` and `#define`.  
2. Difference between `getchar` and `getch`.  
3. List format specifiers.  
4. Explain increment and decrement with example.  
5. Explain `strlen`, `strcpy`, `strcat`, `strcmp`.  
6. Difference between `floor` and `ceil`.  

---

**Previous:** [Unit 1](Unit1-Introduction-to-C.md)  
**Next:** [Unit 3 — Decision Making](Unit3-Decision-Making-Statements.md)
