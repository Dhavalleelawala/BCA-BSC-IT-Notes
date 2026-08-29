# Lab Practicals Manual — Introduction to Programming Using C

**Course Code:** 006301107  
**Practical Hours:** 60  

---

## Practical Index

| No. | Practical | Unit | Hours |
|---|---|---|---|
| 1 | Print “Hello World” | 1 | 6 |
| 2 | Number is even or odd | 1 | 6 |
| 3 | Type specifier `%c` | 2 | 6 |
| 4 | Arithmetic operators | 2 | 6 |
| 5 | Increment and decrement operators | 3 | 6 |
| 6 | String function `strcat()` | 3 | 6 |
| 7 | Mathematical function `ceil()` | 4 | 6 |
| 8 | Convert lower to uppercase | 4 | 6 |
| 9 | Print star `*` pattern | 5 | 6 |
| 10 | Searching element from array | 5 | 6 |
| | **Total** | | **60** |

---

# Practical 1: Hello World

```c
#include <stdio.h>
int main()
{
    printf("Hello World");
    return 0;
}
```

**Viva:** What is `main()`? Role of `stdio.h`?

---

# Practical 2: Even or Odd

```c
#include <stdio.h>
int main()
{
    int n;
    printf("Enter a number: ");
    scanf("%d", &n);
    if (n % 2 == 0)
        printf("%d is Even", n);
    else
        printf("%d is Odd", n);
    return 0;
}
```

**Viva:** Why `%` operator? Meaning of `==`?

---

# Practical 3: Type Specifier `%c`

```c
#include <stdio.h>
int main()
{
    char ch;
    printf("Enter a character: ");
    scanf("%c", &ch);
    printf("You entered: %c\n", ch);
    printf("ASCII code: %d\n", ch);
    return 0;
}
```

**Viva:** Difference between `%c` and `%s`?

---

# Practical 4: Arithmetic Operators

```c
#include <stdio.h>
int main()
{
    int a, b;
    printf("Enter two integers: ");
    scanf("%d%d", &a, &b);
    printf("a + b = %d\n", a + b);
    printf("a - b = %d\n", a - b);
    printf("a * b = %d\n", a * b);
    printf("a / b = %d\n", a / b);
    printf("a %% b = %d\n", a % b);
    return 0;
}
```

**Viva:** Integer division of `5/2`? What is modulus?

---

# Practical 5: Increment and Decrement

```c
#include <stdio.h>
int main()
{
    int x = 5, y;

    printf("x = %d\n", x);
    y = x++;
    printf("Post-increment: y=%d x=%d\n", y, x);

    y = ++x;
    printf("Pre-increment: y=%d x=%d\n", y, x);

    y = x--;
    printf("Post-decrement: y=%d x=%d\n", y, x);

    y = --x;
    printf("Pre-decrement: y=%d x=%d\n", y, x);
    return 0;
}
```

**Viva:** Difference between `++x` and `x++`?

---

# Practical 6: `strcat()`

```c
#include <stdio.h>
#include <string.h>

int main()
{
    char s1[50] = "Hello ";
    char s2[] = "World";
    strcat(s1, s2);
    printf("Concatenated string: %s\n", s1);
    printf("Length: %d\n", strlen(s1));
    return 0;
}
```

**Viva:** Which header for `strcat`? Does `s1` need enough space?

---

# Practical 7: `ceil()`

```c
#include <stdio.h>
#include <math.h>

int main()
{
    double x;
    printf("Enter a number: ");
    scanf("%lf", &x);
    printf("ceil(%.2f) = %.2f\n", x, ceil(x));
    printf("floor(%.2f) = %.2f\n", x, floor(x));
    return 0;
}
```

> On some Linux gcc setups compile with: `gcc file.c -o file -lm`

**Viva:** ceil(3.2)? floor(3.8)?

---

# Practical 8: Lower to Uppercase

```c
#include <stdio.h>
int main()
{
    char s[100];
    int i;
    printf("Enter lowercase string: ");
    scanf("%s", s);

    for (i = 0; s[i] != '\0'; i++)
    {
        if (s[i] >= 'a' && s[i] <= 'z')
            s[i] = s[i] - 32;
    }
    printf("Uppercase: %s\n", s);
    return 0;
}
```

**Alternate using library:** `#include <ctype.h>` and `toupper(s[i])`.

**Viva:** Why subtract 32? Role of `'\0'`?

---

# Practical 9: Star Pattern

```c
#include <stdio.h>
int main()
{
    int i, j, n;
    printf("Enter number of rows: ");
    scanf("%d", &n);

    for (i = 1; i <= n; i++)
    {
        for (j = 1; j <= i; j++)
            printf("* ");
        printf("\n");
    }
    return 0;
}
```

**Sample output (n=5):**
```
*
* *
* * *
* * * *
* * * * *
```

**Viva:** What is a nested loop?

---

# Practical 10: Search Element in Array

```c
#include <stdio.h>
int main()
{
    int a[50], n, i, key, found = 0;
    printf("Enter size of array: ");
    scanf("%d", &n);

    printf("Enter %d elements:\n", n);
    for (i = 0; i < n; i++)
        scanf("%d", &a[i]);

    printf("Enter element to search: ");
    scanf("%d", &key);

    for (i = 0; i < n; i++)
    {
        if (a[i] == key)
        {
            printf("Element found at position %d (index %d)\n", i + 1, i);
            found = 1;
            break;
        }
    }
    if (!found)
        printf("Element not found\n");
    return 0;
}
```

**Viva:** What is linear search? Best/worst comparisons for n elements?

---

# Lab Submission Checklist

1. Aim  
2. Algorithm / flowchart (if required)  
3. Source code  
4. Input & output screenshots  
5. Conclusion  

---

**Related:** [Index](00-INDEX-README.md) · [Practice Exam](Practice-Exam-Full-Paper.md)
