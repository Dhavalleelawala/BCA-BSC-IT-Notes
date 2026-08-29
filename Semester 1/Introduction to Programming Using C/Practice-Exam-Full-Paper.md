# Practice Exam — Introduction to Programming Using C

**Course Code:** 006301107  
**Semester:** 1st | Major  
**Practice for:** MSE / SEE Theory + Practical  

---

# THEORY PRACTICE (25 Marks pattern)

## Section A — Short (any 4 × 2 = 8)

1. Source code vs object code vs executable.  
2. Compiler vs interpreter.  
3. Rules for identifiers.  
4. What is `#define`?  
5. Format specifiers: `%d %f %c %s`.  
6. break vs continue.  
7. What is a pointer?  
8. Role of `'\0'` in strings.  

## Section B — Brief (any 3 × 3 = 9)

1. Structure of a C program with example.  
2. while vs do-while with examples.  
3. switch vs if.  
4. Explain bubble sort algorithm.  
5. Explain `strlen`, `strcpy`, `strcat`, `strcmp`.  

## Section C — Programs (any 2 × 4 = 8)

1. Even/odd OR largest of three numbers.  
2. Factorial using loop OR sum of digits.  
3. Linear search in array.  
4. Star pattern using nested for.  

---

# LONG / ANALYSE PRACTICE (extra)

1. Draw flowchart + write C program for prime check.  
2. Explain arrays and pointers relationship with program.  
3. Selection sort program and dry run on `{5,2,8,1}`.  

---

# PRACTICAL SPOT (Sample 25)

| Task | Marks |
|---|---|
| Write & run Hello World / even-odd | 5 |
| Arithmetic + increment demo | 5 |
| String strcat OR lower→upper | 5 |
| Pattern OR linear search | 10 |

---

# VIVA Sample

1. Why include `<stdio.h>`?  
2. Why `&` in `scanf` for int?  
3. ASCII difference 'A' and 'a'?  
4. Entry-controlled vs exit-controlled loop?  
5. What does `*p` mean?  
6. Index of first array element?  
7. What is fall-through in switch?  
8. Header for `ceil()`?  

---

# ANSWER KEY — Pointers

- **Compiler:** whole program → machine code; **Interpreter:** line by line  
- **`x++`:** use then increase; **`++x`:** increase then use  
- **`ceil(3.2)=4`**, **`floor(3.8)=3`**  
- **Linear search:** compare key with each element  
- **Array & pointer:** `a[i] == *(a+i)`  

### Sample star pattern idea

Outer loop → rows; inner loop → stars in row.

### Sample linear search idea

```
for i = 0 to n-1
  if a[i]==key → found, break
```

---

**Study from:** [Index](00-INDEX-README.md) · [Lab Manual](Lab-Practicals-Manual.md) · [Assignments](Home-Assignments.md)
