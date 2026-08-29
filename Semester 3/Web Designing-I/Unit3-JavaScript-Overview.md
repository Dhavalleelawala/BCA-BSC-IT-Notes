# Unit 3: Overview of JavaScript

**Course:** Web Designing-I (006301305) — Semester 3  
**Hours:** 5 | **Weightage:** 17%  
**Level:** Beginner  

---

## Table of Contents

1. [Client-side & Server-side Scripting](#1-client-side--server-side-scripting)
2. [Structure of JavaScript](#2-structure-of-javascript)
3. [Data Types and Variables](#3-data-types-and-variables)
4. [Operators](#4-operators)
5. [Control Structures](#5-control-structures)
6. [JavaScript Strings](#6-javascript-strings)
7. [JavaScript Events](#7-javascript-events)
8. [Summary Cheat Sheet](#8-summary-cheat-sheet)
9. [Exam Practice Questions](#9-exam-practice-questions)

---

## Learning Outcomes

- Differentiate client-side and server-side scripting  
- Declare variables and use JS data types  
- Apply arithmetic, assignment, comparison, logical, conditional operators  
- Use if/else, switch, loops, break/continue  
- Use string functions and handle mouse/keyboard/form events  

---

# 1. Client-side & Server-side Scripting

| | Client-side | Server-side |
|---|---|---|
| **Runs on** | User’s browser | Web server |
| **Examples** | JavaScript, HTML, CSS | PHP, Python, Node.js, ASP.NET |
| **Use** | UI interactivity, validation, DOM | Database, auth, business logic |
| **Visibility** | Code visible in browser | Code hidden on server |

> JavaScript in this course is mainly **client-side scripting**.

```html
<!-- Client-side JS in browser -->
<script>
  alert("Runs in your browser!");
</script>
```

---

# 2. Structure of JavaScript

### Ways to include JS

**1) Inline event**

```html
<button onclick="alert('Hi')">Click</button>
```

**2) Internal script**

```html
<script>
  document.write("Hello JavaScript");
</script>
```

**3) External script**

```html
<script src="script.js"></script>
```

### Basic structure

```html
<!DOCTYPE html>
<html>
<head>
  <title>JS Demo</title>
</head>
<body>
  <h1>JavaScript</h1>
  <p id="demo"></p>

  <script>
    // Single-line comment
    /* Multi-line
       comment */
    document.getElementById("demo").innerHTML = "Hello in paragraph tag";
  </script>
</body>
</html>
```

> Place scripts often before `</body>` so HTML loads first.

---

# 3. Data Types and Variables

## 3.1 Variables

```javascript
var name = "Asha";      // function-scoped (older)
let age = 20;           // block-scoped (modern)
const PI = 3.14;        // constant — cannot reassign
```

## 3.2 Data types

| Type | Example |
|---|---|
| String | `"Hello"`, `'Web'` |
| Number | `10`, `3.14` |
| Boolean | `true`, `false` |
| Object | `{name: "Asha"}` |
| Array (object) | `[1, 2, 3]` |
| Undefined | `let x;` → `undefined` |
| Null | `let y = null;` |

```javascript
let course = "BCA";
let marks = 85;
let passed = true;
let hobbies = ["Reading", "Coding"];
let student = { name: "Ravi", age: 21 };

console.log(typeof course);  // string
console.log(typeof marks);   // number
```

---

# 4. Operators

## 4.1 Arithmetic

| Operator | Meaning | Example |
|---|---|---|
| `+` | Add | `5 + 2` → 7 |
| `-` | Subtract | `5 - 2` → 3 |
| `*` | Multiply | `5 * 2` → 10 |
| `/` | Divide | `5 / 2` → 2.5 |
| `%` | Modulus | `5 % 2` → 1 |
| `**` | Exponent | `2 ** 3` → 8 |
| `++` | Increment | `a++` |
| `--` | Decrement | `a--` |

## 4.2 Assignment

```javascript
let x = 10;
x += 5;   // 15
x -= 2;   // 13
x *= 2;   // 26
x /= 2;   // 13
x %= 4;   // 1
```

## 4.3 Comparison

| Operator | Meaning |
|---|---|
| `==` | Equal (value) |
| `===` | Equal (value + type) |
| `!=` | Not equal |
| `!==` | Not equal value/type |
| `>`, `>=`, `<`, `<=` | Relational |

```javascript
5 == "5"    // true
5 === "5"   // false
```

## 4.4 Logical

| Operator | Meaning |
|---|---|
| `&&` | AND |
| `\|\|` | OR |
| `!` | NOT |

```javascript
let age = 20;
if (age >= 18 && age <= 60) {
  console.log("Eligible");
}
```

## 4.5 Conditional (Ternary) Operator

```javascript
let marks = 75;
let result = (marks >= 40) ? "Pass" : "Fail";
console.log(result);
```

---

# 5. Control Structures

## 5.1 if…else

```javascript
let marks = 72;

if (marks >= 75) {
  console.log("Distinction");
} else if (marks >= 60) {
  console.log("First Class");
} else if (marks >= 40) {
  console.log("Pass");
} else {
  console.log("Fail");
}
```

## 5.2 switch…case

```javascript
let day = 3;
switch (day) {
  case 1: console.log("Mon"); break;
  case 2: console.log("Tue"); break;
  case 3: console.log("Wed"); break;
  default: console.log("Other");
}
```

## 5.3 while loop

```javascript
let i = 1;
while (i <= 5) {
  document.write(i + "<br>");
  i++;
}
```

## 5.4 do…while loop

```javascript
let i = 1;
do {
  document.write(i + " ");
  i++;
} while (i <= 5);
```

> `do…while` runs **at least once**.

## 5.5 for loop

```javascript
for (let i = 1; i <= 5; i++) {
  console.log("Number: " + i);
}
```

## 5.6 break and continue

```javascript
for (let i = 1; i <= 10; i++) {
  if (i === 5) break;      // stop loop completely
  console.log(i);
}

for (let i = 1; i <= 5; i++) {
  if (i === 3) continue;   // skip current iteration
  console.log(i);
}
```

---

# 6. JavaScript Strings

## 6.1 String types / creation

```javascript
let s1 = "Hello";           // double quotes
let s2 = 'World';           // single quotes
let s3 = `Hello ${s2}`;     // template literal
let s4 = new String("Hi");  // string object (avoid usually)
```

## 6.2 String functions (syllabus)

```javascript
let text = "  Hello JavaScript World  ";

// concat()
console.log("Hello".concat(" ", "JS"));          // Hello JS

// split()
console.log("A,B,C".split(","));                 // ["A","B","C"]

// indexOf()
console.log("JavaScript".indexOf("Script"));     // 4

// lastIndexOf()
console.log("hello hello".lastIndexOf("hello")); // 6

// substring()
console.log("JavaScript".substring(0, 4));       // Java

// trim()
console.log(text.trim());                        // removes spaces both sides

// slice()
console.log("JavaScript".slice(4, 10));          // Script
console.log("JavaScript".slice(-6));             // Script

// replace()
console.log("Hello World".replace("World", "JS")); // Hello JS

// charAt()
console.log("Hello".charAt(1));                  // e
```

| Function | Purpose |
|---|---|
| `concat()` | Join strings |
| `split()` | Split into array |
| `indexOf()` | First index of substring (−1 if not found) |
| `lastIndexOf()` | Last index of substring |
| `substring()` | Extract between indices |
| `trim()` | Remove leading/trailing spaces |
| `slice()` | Extract section (supports negative index) |
| `replace()` | Replace first match |
| `charAt()` | Character at index |

### Practical print Hello in `<p>` tag

```html
<p id="msg"></p>
<script>
  document.getElementById("msg").innerHTML = "Hello";
</script>
```

---

# 7. JavaScript Events

An **event** is an action the user (or browser) performs — click, key press, submit, etc.

## 7.1 Mouse Events

| Event | When |
|---|---|
| `click` | Mouse click |
| `mouseover` | Pointer enters element |
| `mouseout` | Pointer leaves element |
| `mouseup` | Mouse button released |
| `mouseenter` | Similar to mouseover (no bubble to children) |

> Syllabus also lists `mouseremove` — treat as **mouseout / mouseleave** concept in exams (standard names: `mouseout`, `mouseleave`).

```html
<button onclick="alert('Clicked!')">Click</button>

<p onmouseover="this.style.color='red'"
   onmouseout="this.style.color='black'">
   Hover over me
</p>

<div onmouseup="this.innerHTML='Mouse Up!'"
     style="border:1px solid #333; padding:20px;">
  Press and release mouse here
</div>
```

### mouseenter example (Practical 7 style)

```html
<div id="box"
     onmouseenter="document.getElementById('box').style.background='lightblue'"
     style="width:200px;height:100px;border:1px solid #000;">
  Mouse Enter Box
</div>
```

## 7.2 Keyboard Events

| Event | When |
|---|---|
| `keydown` | Key is pressed down |
| `keyup` | Key is released |

```html
<input type="text" onkeydown="showKey(event)" onkeyup="showUp(event)">
<p id="out"></p>

<script>
function showKey(e) {
  document.getElementById("out").innerHTML = "KeyDown: " + e.key;
}
function showUp(e) {
  document.getElementById("out").innerHTML = "KeyUp: " + e.key;
}
</script>
```

### Key press style demo

```html
<input type="text" onkeypress="document.getElementById('kp').innerHTML = 'Key: ' + event.key">
<p id="kp"></p>
```

> Note: `keypress` is older; prefer `keydown` in modern JS, but labs may still ask keypress.

## 7.3 Form Events

| Event | When |
|---|---|
| `focus` | Element receives focus |
| `blur` | Element loses focus |
| `change` | Value changes (and leaves field / select changes) |
| `submit` | Form is submitted |

```html
<form onsubmit="alert('Form submitted'); return true;">
  <input type="text"
         onfocus="this.style.background='yellow'"
         onblur="this.style.background='white'"
         onchange="alert('Value changed to: ' + this.value)"
         placeholder="Name">
  <input type="submit" value="Send">
</form>
```

---

# 8. Summary Cheat Sheet

| Topic | Key points |
|---|---|
| Client JS | Runs in browser |
| Variables | `var`, `let`, `const` |
| Operators | Arithmetic, Assignment, Comparison, Logical, Ternary |
| Decisions | `if`, `else`, `switch` |
| Loops | `while`, `do…while`, `for` |
| Jump | `break`, `continue` |
| Strings | concat, split, indexOf, lastIndexOf, substring, trim, slice, replace, charAt |
| Events | mouse / keyboard / form |

---

# 9. Exam Practice Questions

## A. Short Answer

1. Client-side vs server-side scripting.  
2. Difference between `==` and `===`.  
3. Explain ternary operator with example.  
4. while vs do…while.  
5. List five string functions with purpose.  
6. List mouse events and form events.  

## B. Programs

1. Print “Hello” inside a `<p>` tag using JavaScript.  
2. WAP using if…else to find pass/fail.  
3. WAP to demonstrate `split()`, `replace()`, `charAt()` on a string.  
4. WAP for keydown/keyup showing pressed key.  
5. WAP for mouseover/mouseout changing text color.  

---

**Previous:** [Unit 2 — Bootstrap 4](Unit2-Bootstrap4.md)  
**Next:** [Unit 4 — Objects & DOM](Unit4-JavaScript-Objects-DOM.md)
