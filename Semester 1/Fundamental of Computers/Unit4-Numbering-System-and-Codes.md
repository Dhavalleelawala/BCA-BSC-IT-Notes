# Unit 4: Numbering System and Codes

**Course:** Fundamental of Computers (006301111) — Semester 1  
**Hours:** 15 | **Weightage:** 20%  
**Level:** Beginner to Intermediate  

---

## Table of Contents

1. [Binary Codes and Memory Units](#1-binary-codes-and-memory-units)
2. [Types of Numbering Systems](#2-types-of-numbering-systems)
3. [Decimal ↔ Binary](#3-decimal--binary)
4. [Binary ↔ Octal](#4-binary--octal)
5. [Binary ↔ Hexadecimal](#5-binary--hexadecimal)
6. [Octal ↔ Decimal & Hexadecimal](#6-octal--decimal--hexadecimal)
7. [Hexadecimal ↔ Decimal & Octal](#7-hexadecimal--decimal--octal)
8. [Practice Conversion Set](#8-practice-conversion-set)
9. [Summary Cheat Sheet](#9-summary-cheat-sheet)
10. [Exam Practice Questions](#10-exam-practice-questions)

---

## Learning Outcomes

- Explain bit, nibble, byte, KB–PB, parity/sign/carry bits  
- Convert among Binary, Octal, Decimal, and Hexadecimal  
- Solve typical exam conversion problems step-by-step  

---

# 1. Binary Codes and Memory Units

Computers use **binary** (0 and 1) because digital circuits have two stable states (OFF/ON).

## 1.1 Bit, Nibble, Byte

| Term | Meaning | Size |
|---|---|---|
| **Bit** | Binary digit — 0 or 1 | Smallest unit |
| **Nibble** | Group of 4 bits | 4 bits |
| **Byte** | Group of 8 bits | 8 bits = 1 byte |

```
1 Byte = 8 bits
Example byte: 1 0 1 1 0 1 0 0
              └─nibble─┘ └─nibble─┘
```

## 1.2 Special bits

| Bit | Meaning |
|---|---|
| **Carry bit** | Extra bit generated when addition overflows the bit width (e.g., 1+1 in binary produces carry) |
| **Parity bit** | Extra bit added for **error detection** (even/odd parity) |
| **Sign bit** | In signed numbers, leftmost bit shows sign (0 = positive, 1 = negative in common sign-magnitude / 2’s complement conventions) |

### Parity example (even parity)

Data: `1011001` (four 1s — already even) → parity bit `0`  
Data: `1011000` (three 1s — odd) → parity bit `1` to make total 1s even.

## 1.3 Storage capacity units

| Unit | Approx. value (decimal teaching) | Exact binary (power of 2) often used |
|---|---|---|
| **KB** Kilobyte | 10³ bytes ≈ 1000 | 2¹⁰ = 1024 bytes |
| **MB** Megabyte | 10⁶ ≈ 1 million | 2²⁰ bytes |
| **GB** Gigabyte | 10⁹ ≈ 1 billion | 2³⁰ bytes |
| **TB** Terabyte | 10¹² | 2⁴⁰ bytes |
| **PB** Petabyte | 10¹⁵ | 2⁵⁰ bytes |

> Syllabus lists `kb/mb/gb/tb/hb` — treat **HB** as a likely typo for **PB (Petabyte)** / sometimes written in older notes inconsistently. In answers use standard: KB, MB, GB, TB, PB.

```
8 bits = 1 byte
1024 bytes = 1 KB
1024 KB = 1 MB
1024 MB = 1 GB
1024 GB = 1 TB
1024 TB = 1 PB
```

---

# 2. Types of Numbering Systems

| System | Base (radix) | Digits used |
|---|---|---|
| **Binary** | 2 | 0, 1 |
| **Octal** | 8 | 0–7 |
| **Decimal** | 10 | 0–9 |
| **Hexadecimal** | 16 | 0–9, A–F (A=10 … F=15) |

### Place value idea

In any system, value = Σ (digit × base^position)

Example decimal 275 = 2×10² + 7×10¹ + 5×10⁰

---

# 3. Decimal ↔ Binary

## 3.1 Decimal → Binary (Division by 2 method)

Convert **25₁₀** to binary:

```
25 ÷ 2 = 12 remainder 1
12 ÷ 2 =  6 remainder 0
 6 ÷ 2 =  3 remainder 0
 3 ÷ 2 =  1 remainder 1
 1 ÷ 2 =  0 remainder 1
```

Read remainders **bottom → top**: **11001₂**

### More examples

| Decimal | Binary |
|---|---|
| 10 | 1010 |
| 15 | 1111 |
| 32 | 100000 |
| 45 | 101101 |

**45 → binary:**

```
45/2=22 r1
22/2=11 r0
11/2=5  r1
5/2=2   r1
2/2=1   r0
1/2=0   r1
→ 101101₂
```

## 3.2 Binary → Decimal (Place values)

Positions from right: 2⁰, 2¹, 2², 2³, …

Convert **11001₂**:

```
1×2⁴ + 1×2³ + 0×2² + 0×2¹ + 1×2⁰
= 16 + 8 + 0 + 0 + 1
= 25₁₀
```

Convert **101101₂**:

```
1×32 + 0×16 + 1×8 + 1×4 + 0×2 + 1×1
= 32+8+4+1 = 45₁₀
```

---

# 4. Binary ↔ Octal

Rule: group binary bits in **sets of 3** (because 2³ = 8).

## 4.1 Binary → Octal

Convert **11010110₂** to octal:

```
Group from right in 3s:  011  010  110
                          (add leading 0 if needed)
Binary groups:            011  010  110
Octal digits:               3    2    6
→ 326₈
```

## 4.2 Octal → Binary

Each octal digit → 3 binary bits.

Convert **326₈**:

```
3 → 011
2 → 010
6 → 110
→ 011010110₂ (leading zero may be dropped: 11010110₂)
```

### Octal–Binary nibble chart (3-bit)

| Octal | Binary |
|---|---|
| 0 | 000 |
| 1 | 001 |
| 2 | 010 |
| 3 | 011 |
| 4 | 100 |
| 5 | 101 |
| 6 | 110 |
| 7 | 111 |

---

# 5. Binary ↔ Hexadecimal

Rule: group binary in **sets of 4** (because 2⁴ = 16).

## 5.1 Binary → Hexadecimal

Convert **11010110₂** to hex:

```
Group from right in 4s:  1101  0110
Hex:                       D      6
→ D6₁₆
```

## 5.2 Hexadecimal → Binary

Each hex digit → 4 bits.

Convert **D6₁₆**:

```
D (13) → 1101
6      → 0110
→ 11010110₂
```

### Hex chart

| Hex | Dec | Binary |
|---|---|---|
| 0 | 0 | 0000 |
| 1 | 1 | 0001 |
| 2 | 2 | 0010 |
| 3 | 3 | 0011 |
| 4 | 4 | 0100 |
| 5 | 5 | 0101 |
| 6 | 6 | 0110 |
| 7 | 7 | 0111 |
| 8 | 8 | 1000 |
| 9 | 9 | 1001 |
| A | 10 | 1010 |
| B | 11 | 1011 |
| C | 12 | 1100 |
| D | 13 | 1101 |
| E | 14 | 1110 |
| F | 15 | 1111 |

---

# 6. Octal ↔ Decimal & Hexadecimal

## 6.1 Octal → Decimal

Convert **326₈**:

```
3×8² + 2×8¹ + 6×8⁰
= 3×64 + 2×8 + 6×1
= 192 + 16 + 6
= 214₁₀
```

## 6.2 Decimal → Octal

Divide by 8, read remainders bottom→top.

Convert **214₁₀**:

```
214 ÷ 8 = 26 r 6
26 ÷ 8  = 3  r 2
3 ÷ 8   = 0  r 3
→ 326₈
```

## 6.3 Octal ↔ Hex (via binary — safest for exams)

**326₈ → Hex**

```
326₈ → 011 010 110 → 011010110
Group 4s: 1 1010 1100 wait — pad left:
011010110 → 0 1101 0110 → 0 D 6 → D6₁₆
```

---

# 7. Hexadecimal ↔ Decimal & Octal

## 7.1 Hex → Decimal

Convert **D6₁₆**:

```
D×16¹ + 6×16⁰
= 13×16 + 6×1
= 208 + 6
= 214₁₀
```

## 7.2 Decimal → Hex

Divide by 16.

Convert **214₁₀**:

```
214 ÷ 16 = 13 r 6
13 ÷ 16  = 0  r 13 (D)
→ D6₁₆
```

## 7.3 Hex → Octal (via binary)

```
D6₁₆ → 1101 0110 → 11010110
Group 3s: 011 010 110 → 326₈
```

---

# 8. Practice Conversion Set

### Solved

1. **(42)₁₀ → Binary**  
   42/2… → **101010₂**

2. **(101010)₂ → Decimal**  
   32+8+2 = **42₁₀**

3. **(42)₁₀ → Octal**  
   42/8=5 r2; 5/8=0 r5 → **52₈**

4. **(42)₁₀ → Hex**  
   42/16=2 r10(A) → **2A₁₆**

5. **(2A)₁₆ → Binary**  
   2→0010, A→1010 → **00101010₂** = 101010₂

6. **(52)₈ → Binary**  
   5→101, 2→010 → **101010₂**

### Try yourself (answers below)

| # | Convert |
|---|---|
| 1 | (100)₁₀ → Binary, Octal, Hex |
| 2 | (1111011)₂ → Decimal, Octal, Hex |
| 3 | (777)₈ → Decimal and Binary |
| 4 | (1F)₁₆ → Decimal, Binary, Octal |

**Answers:**  
1) 1100100₂ , 144₈ , 64₁₆  
2) 123₁₀ , 173₈ , 7B₁₆  
3) 511₁₀ , 111111111₂  
4) 31₁₀ , 00011111₂ , 37₈  

---

# 9. Summary Cheat Sheet

| Conversion | Method |
|---|---|
| Dec → Bin/Oct/Hex | Repeated divide by 2/8/16; read remainders bottom→top |
| Bin/Oct/Hex → Dec | Expand using place values |
| Bin ↔ Oct | Groups of **3** bits |
| Bin ↔ Hex | Groups of **4** bits |
| Oct ↔ Hex | Convert via binary |

| Unit | Bits |
|---|---|
| Bit | 1 |
| Nibble | 4 |
| Byte | 8 |

---

# 10. Exam Practice Questions

## A. Short Answer (2–3 marks)

1. Define bit, nibble, byte.  
2. What is parity bit? Sign bit? Carry bit?  
3. Convert 1 GB into MB (approx teaching value).  
4. Why do computers use binary?  
5. List four number systems with bases.  

## B. Conversion problems (3–5 marks each)

1. (55)₁₀ = (?)₂ = (?)₈ = (?)₁₆  
2. (1101110)₂ = (?)₁₀ = (?)₈ = (?)₁₆  
3. (456)₈ = (?)₂ = (?)₁₀ = (?)₁₆  
4. (A8)₁₆ = (?)₂ = (?)₈ = (?)₁₀  
5. Explain even parity with an example.  

## C. Long Answer

1. Explain memory units from bit to PB.  
2. With examples, explain conversion methods among binary, octal, decimal, and hexadecimal.  

---

**Previous:** [Unit 3 — Output Devices](Unit3-Output-Devices.md)  
**Next:** [Unit 5 — Emerging Technologies, OS & Virus](Unit5-Emerging-Technologies-OS-Virus.md)
