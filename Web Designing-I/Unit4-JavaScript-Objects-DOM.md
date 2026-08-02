# Unit 4: JavaScript Objects

**Course:** Web Designing-I (006301305) — Semester 3  
**Hours:** 7 | **Weightage:** 23%  
**Level:** Intermediate  

---

## Table of Contents

1. [Creating Objects](#1-creating-objects)
2. [Date Object](#2-date-object)
3. [Document Object Model (DOM)](#3-document-object-model-dom)
4. [DOM Properties](#4-dom-properties)
5. [DOM Methods](#5-dom-methods)
6. [Worked Examples](#6-worked-examples)
7. [Summary Cheat Sheet](#7-summary-cheat-sheet)
8. [Exam Practice Questions](#8-exam-practice-questions)

---

## Learning Outcomes

- Create objects using literal, `new Object()`, and constructor  
- Use Date constructors and date methods  
- Explain DOM concepts, properties, and methods  
- Use `write()`, `writeln()`, `getElementById()`, `getElementsByName()`  

---

# 1. Creating Objects

An **object** stores related data as **properties** (key-value) and can have **methods** (functions).

## 1.1 By Object Literal

```javascript
let student = {
  name: "Asha",
  age: 20,
  course: "BCA",
  display: function () {
    return this.name + " - " + this.course;
  }
};

console.log(student.name);
console.log(student["age"]);
console.log(student.display());
```

## 1.2 By creating instance of Object

```javascript
let student = new Object();
student.name = "Ravi";
student.age = 21;
student.course = "BSc";

console.log(student.name + " studies " + student.course);
```

## 1.3 By using an Object Constructor

```javascript
function Student(name, age, course) {
  this.name = name;
  this.age = age;
  this.course = course;
  this.info = function () {
    return this.name + " (" + this.course + ")";
  };
}

let s1 = new Student("Neha", 19, "BCA");
let s2 = new Student("Amit", 22, "BBA");

console.log(s1.info());
console.log(s2.name);
```

| Method | Style |
|---|---|
| Object literal | `{ key: value }` — quick & common |
| `new Object()` | Create empty then assign |
| Constructor | Reusable blueprint with `new` |

---

# 2. Date Object

JavaScript `Date` handles dates and times.

## 2.1 Date Constructors

```javascript
// 1) Current date/time
let d1 = new Date();

// 2) Milliseconds since Jan 1, 1970 UTC
let d2 = new Date(0);
let d3 = new Date(1609459200000);

// 3) Date string
let d4 = new Date("2026-08-02");
let d5 = new Date("August 2, 2026 14:30:00");

// 4) Year, month, day, hours, minutes, seconds, ms
// NOTE: month is 0-based (0=Jan, 7=Aug)
let d6 = new Date(2026, 7, 2, 14, 30, 0, 0);

console.log(d1);
console.log(d4);
console.log(d6);
```

| Constructor | Meaning |
|---|---|
| `Date()` / `new Date()` | Current date-time |
| `Date(milliseconds)` | From epoch ms |
| `Date(datestring)` | Parse date string |
| `Date(y, m, d, h, min, s, ms)` | Component-based (month 0–11) |

> In browsers, calling `Date()` without `new` returns a **string**; `new Date()` returns a **Date object**.

## 2.2 Important Date Methods

```javascript
let d = new Date();

// Get methods
d.getFullYear();   // 2026
d.getMonth();      // 0-11
d.getDate();       // day of month 1-31
d.getDay();        // day of week 0-6 (Sun=0)
d.getHours();
d.getMinutes();
d.getSeconds();
d.getMilliseconds();
d.getTime();       // ms since epoch

// Set methods
d.setFullYear(2027);
d.setMonth(0);     // January
d.setDate(15);
d.setHours(10);
d.setMinutes(45);

// Convert to string
d.toString();
d.toDateString();
d.toTimeString();
d.toLocaleString();
```

### Display today’s date on page

```html
<p id="today"></p>
<script>
  let now = new Date();
  document.getElementById("today").innerHTML =
    "Today: " + now.toDateString() + " | Time: " + now.toLocaleTimeString();
</script>
```

### Age-like calculation example

```javascript
let birth = new Date(2005, 5, 15); // 15 June 2005
let now = new Date();
let age = now.getFullYear() - birth.getFullYear();
console.log("Approx age:", age);
```

---

# 3. Document Object Model (DOM)

## 3.1 DOM Concepts

The **DOM** is a tree-like representation of an HTML document created by the browser.

```
Document
 └── html
      ├── head
      │    └── title
      └── body
           ├── h1
           ├── p
           └── form
```

JavaScript can:

- Read / change content  
- Change attributes and styles  
- Add / remove elements  
- React to events  

> **Exam definition:** *DOM is a programming interface that represents HTML documents as a tree of objects so scripts can access and update content, structure, and style.*

---

# 4. DOM Properties

Common properties used with document / elements:

| Property | Purpose |
|---|---|
| `document.title` | Page title |
| `document.URL` | Current page URL |
| `document.body` | Body element |
| `element.innerHTML` | HTML content inside element |
| `element.innerText` / `textContent` | Text content |
| `element.style` | Inline style access |
| `element.value` | Value of form controls |
| `element.id` / `element.className` | id / class |

```javascript
document.title = "DOM Demo";
document.body.style.backgroundColor = "#f0f8ff";

let p = document.getElementById("demo");
p.innerHTML = "<b>Updated</b> content";
p.style.color = "green";
```

---

# 5. DOM Methods

## 5.1 write() and writeln()

```javascript
document.write("Hello World");
document.writeln("Line with newline in document stream<br>");
document.write("<h2>Heading via write()</h2>");
```

| Method | Notes |
|---|---|
| `document.write()` | Writes into the document stream |
| `document.writeln()` | Same, adds newline in source stream |

> Caution: calling `write()` after page load can overwrite the whole page. Prefer `innerHTML` / DOM methods for updates.

## 5.2 getElementById()

Returns **one element** with given `id`.

```html
<p id="msg">Old text</p>
<button onclick="changeMsg()">Change</button>

<script>
function changeMsg() {
  let el = document.getElementById("msg");
  el.innerHTML = "Hello from getElementById";
  el.style.fontSize = "20px";
}
</script>
```

## 5.3 getElementsByName()

Returns a **NodeList / collection** of elements with given `name` (often form fields).

```html
<input type="radio" name="gender" value="Male"> Male
<input type="radio" name="gender" value="Female"> Female
<button onclick="showGender()">Show</button>
<p id="out"></p>

<script>
function showGender() {
  let options = document.getElementsByName("gender");
  for (let i = 0; i < options.length; i++) {
    if (options[i].checked) {
      document.getElementById("out").innerHTML = "Selected: " + options[i].value;
    }
  }
}
</script>
```

### Related useful methods (bonus for labs)

```javascript
document.getElementsByTagName("p");
document.getElementsByClassName("box");
document.querySelector("#msg");
document.querySelectorAll(".item");
```

---

# 6. Worked Examples

## Example 1: Object + DOM together

```html
<!DOCTYPE html>
<html>
<body>
  <h2>Student Info</h2>
  <p id="info"></p>

  <script>
    function Student(name, course) {
      this.name = name;
      this.course = course;
    }
    let s = new Student("Asha", "BCA");
    document.getElementById("info").innerHTML =
      "Name: " + s.name + "<br>Course: " + s.course;
  </script>
</body>
</html>
```

## Example 2: Live clock with Date + DOM

```html
<p id="clock"></p>
<script>
function updateClock() {
  let now = new Date();
  document.getElementById("clock").innerHTML = now.toLocaleString();
}
setInterval(updateClock, 1000);
updateClock();
</script>
```

## Example 3: Simple validation using getElementById (bridge to Unit 5)

```html
Name: <input type="text" id="uname">
<button onclick="check()">Check</button>
<p id="result"></p>

<script>
function check() {
  let name = document.getElementById("uname").value;
  if (name === "") {
    document.getElementById("result").innerHTML = "Name is required";
  } else {
    document.getElementById("result").innerHTML = "Hello, " + name;
  }
}
</script>
```

## Example 4: mouseenter with DOM style change

```html
<div id="box" style="width:220px;height:100px;border:1px solid #333;">
  Move mouse here
</div>

<script>
let box = document.getElementById("box");
box.addEventListener("mouseenter", function () {
  box.style.backgroundColor = "lightgreen";
  box.innerHTML = "Mouse Entered!";
});
box.addEventListener("mouseleave", function () {
  box.style.backgroundColor = "white";
  box.innerHTML = "Move mouse here";
});
</script>
```

---

# 7. Summary Cheat Sheet

| Topic | Key |
|---|---|
| Literal object | `let o = {a:1};` |
| Instance | `let o = new Object();` |
| Constructor | `function Person(){ this.x=... }` + `new` |
| Date now | `new Date()` |
| Date parts | month is **0-based** |
| DOM | HTML as object tree |
| write / writeln | Stream writing |
| getElementById | Single element by id |
| getElementsByName | Collection by name |

---

# 8. Exam Practice Questions

## A. Short Answer

1. Three ways to create objects in JavaScript.  
2. Explain Date constructors with examples.  
3. What is DOM? Draw a simple DOM tree for a page with h1 and p.  
4. Difference between `getElementById` and `getElementsByName`.  
5. Difference between `write()` and `writeln()`.  
6. Why is month 0-based in JavaScript Date?  

## B. Programs

1. Create student object using constructor and display properties in a paragraph.  
2. Display current date and time using Date methods.  
3. Use `getElementById` to change text and color of a heading on button click.  
4. Use `getElementsByName` to read selected radio button.  
5. Demonstrate mouseenter event changing background of a div.  

---

**Previous:** [Unit 3 — JS Overview](Unit3-JavaScript-Overview.md)  
**Next:** [Unit 5 — Functions & Validation](Unit5-JavaScript-Functions-Validation.md)
