# Unit 5: JavaScript Functions, Dialogs & Form Validation

**Course:** Web Designing-I (006301305) — Semester 3  
**Hours:** 8 | **Weightage:** 26%  
**Level:** Intermediate  

---

## Table of Contents

1. [JavaScript Functions](#1-javascript-functions)
2. [Page Redirection](#2-page-redirection)
3. [Dialog Boxes](#3-dialog-boxes)
4. [Form Validation — Basic](#4-form-validation--basic)
5. [Form Validation — Data Format](#5-form-validation--data-format)
6. [Complete Registration Form](#6-complete-registration-form)
7. [Summary Cheat Sheet](#7-summary-cheat-sheet)
8. [Exam Practice Questions](#8-exam-practice-questions)

---

## Learning Outcomes

- Define and call functions with/without parameters and return values  
- Redirect pages using JavaScript  
- Use alert, confirm, and prompt dialogs  
- Perform basic and data-format validation (name, email, number, mobile, password)  

---

# 1. JavaScript Functions

A **function** is a reusable block of code designed to perform a task.

## 1.1 Defining a function — without parameters

```javascript
function sayHello() {
  document.write("Hello Students!");
}
```

## 1.2 Defining a function — with parameters

```javascript
function greet(name) {
  document.write("Welcome, " + name);
}

function add(a, b) {
  document.write("Sum = " + (a + b));
}
```

## 1.3 Calling a function

```html
<button onclick="sayHello()">Say Hello</button>
<button onclick="greet('Asha')">Greet</button>

<script>
  sayHello();        // call on load
  greet("Ravi");
  add(10, 20);
</script>
```

## 1.4 return statement

```javascript
function sum(a, b) {
  return a + b;   // sends value back to caller
}

let result = sum(15, 25);
document.getElementById("out").innerHTML = "Sum = " + result;
```

```html
<!-- Practical: return sum of two numbers -->
<input type="number" id="n1">
<input type="number" id="n2">
<button onclick="showSum()">Add</button>
<p id="out"></p>

<script>
function getSum(a, b) {
  return a + b;
}
function showSum() {
  let x = Number(document.getElementById("n1").value);
  let y = Number(document.getElementById("n2").value);
  document.getElementById("out").innerHTML = "Sum = " + getSum(x, y);
}
</script>
```

### Function expression / arrow (optional awareness)

```javascript
const multiply = function (a, b) { return a * b; };
const square = (n) => n * n;
```

---

# 2. Page Redirection

```javascript
// Immediate redirect
window.location.href = "https://www.example.com";

// Or
window.location = "about.html";

// Replace current history entry
window.location.replace("home.html");

// Delayed redirect
setTimeout(function () {
  window.location.href = "thankyou.html";
}, 3000); // after 3 seconds
```

```html
<button onclick="window.location.href='contact.html'">Go to Contact</button>
```

---

# 3. Dialog Boxes

## 3.1 alert()

Shows a message with OK button.

```javascript
alert("Data saved successfully!");
```

## 3.2 confirm()

Shows OK / Cancel. Returns `true` or `false`.

```javascript
let ans = confirm("Do you want to delete this record?");
if (ans) {
  alert("Record deleted");
} else {
  alert("Cancelled");
}
```

## 3.3 prompt()

Asks user for input. Returns string or `null` (if Cancel).

```javascript
let name = prompt("Enter your name:", "Student");
if (name !== null && name !== "") {
  alert("Hello, " + name);
} else {
  alert("No name entered");
}
```

| Dialog | Returns | Buttons |
|---|---|---|
| `alert(msg)` | nothing useful | OK |
| `confirm(msg)` | true / false | OK, Cancel |
| `prompt(msg, default)` | string / null | OK, Cancel |

---

# 4. Form Validation — Basic

**Basic validation** checks that required fields are not empty.

```html
<form onsubmit="return basicValidate()">
  <input type="text" id="fname" placeholder="First name">
  <input type="email" id="email" placeholder="Email">
  <input type="submit" value="Submit">
</form>
<p id="err" style="color:red;"></p>

<script>
function basicValidate() {
  let fname = document.getElementById("fname").value.trim();
  let email = document.getElementById("email").value.trim();
  let err = document.getElementById("err");

  if (fname === "" || email === "") {
    err.innerHTML = "Please fill all details.";
    alert("All fields are required!");
    return false; // stop form submit
  }
  err.innerHTML = "";
  return true;
}
</script>
```

> Returning `false` from `onsubmit` prevents form submission.

---

# 5. Form Validation — Data Format

Validate **format** of data, not just emptiness.

## 5.1 Name — letters only / minimum length

Syllabus practical: **name minimum 4 characters** (word length).

```javascript
function validateName(name) {
  if (name.length < 4) {
    return "Name must be at least 4 characters";
  }
  // letters and spaces only
  let namePattern = /^[A-Za-z ]+$/;
  if (!namePattern.test(name)) {
    return "Name must contain only letters";
  }
  return "";
}
```

## 5.2 Email format

```javascript
function validateEmail(email) {
  let pattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  if (!pattern.test(email)) {
    return "Invalid email format";
  }
  return "";
}
```

## 5.3 Number

```javascript
function validateNumber(value) {
  if (value === "" || isNaN(value)) {
    return "Please enter a valid number";
  }
  return "";
}
```

## 5.4 Mobile number — 10 digits

```javascript
function validateMobile(mobile) {
  let pattern = /^[6-9]\d{9}$/;  // Indian-style 10-digit starting 6-9
  // Or simply: /^\d{10}$/
  if (!pattern.test(mobile)) {
    return "Mobile number must be 10 digits";
  }
  return "";
}
```

## 5.5 Strong password

Typical rules used in labs:

- Minimum 8 characters  
- At least one uppercase  
- At least one lowercase  
- At least one digit  
- At least one special character  

```javascript
function validatePassword(pass) {
  let pattern = /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&#]).{8,}$/;
  if (!pattern.test(pass)) {
    return "Password must be 8+ chars with upper, lower, digit & special char";
  }
  return "";
}
```

## 5.6 String-only field

```javascript
function validateString(value) {
  if (!/^[A-Za-z]+$/.test(value)) {
    return "Only alphabets allowed";
  }
  return "";
}
```

---

# 6. Complete Registration Form

Matches Practical 9 requirements:

- Name minimum 4 characters  
- Email format  
- Strong password  
- Mobile 10 digits  

```html
<!DOCTYPE html>
<html>
<head>
  <title>Registration Validation</title>
  <style>
    body { font-family: Arial; margin: 20px; }
    label { display: inline-block; width: 140px; }
    .err { color: red; }
    .ok { color: green; }
  </style>
</head>
<body>
  <h2>Registration Form</h2>
  <form onsubmit="return validateForm()">
    <label>Name:</label>
    <input type="text" id="name"><br><br>

    <label>Email:</label>
    <input type="text" id="email"><br><br>

    <label>Mobile:</label>
    <input type="text" id="mobile"><br><br>

    <label>Password:</label>
    <input type="password" id="password"><br><br>

    <input type="submit" value="Register">
    <input type="reset" value="Clear">
  </form>
  <p id="message"></p>

  <script>
  function validateForm() {
    let name = document.getElementById("name").value.trim();
    let email = document.getElementById("email").value.trim();
    let mobile = document.getElementById("mobile").value.trim();
    let password = document.getElementById("password").value;
    let msg = document.getElementById("message");

    if (name === "" || email === "" || mobile === "" || password === "") {
      msg.className = "err";
      msg.innerHTML = "Please fill all fields.";
      return false;
    }

    if (name.length < 4 || !/^[A-Za-z ]+$/.test(name)) {
      msg.className = "err";
      msg.innerHTML = "Name: min 4 letters (alphabets only).";
      return false;
    }

    if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) {
      msg.className = "err";
      msg.innerHTML = "Enter valid email format.";
      return false;
    }

    if (!/^\d{10}$/.test(mobile)) {
      msg.className = "err";
      msg.innerHTML = "Mobile number must be exactly 10 digits.";
      return false;
    }

    let strong = /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&#]).{8,}$/;
    if (!strong.test(password)) {
      msg.className = "err";
      msg.innerHTML = "Strong password required (8+, upper, lower, digit, special).";
      return false;
    }

    msg.className = "ok";
    msg.innerHTML = "Validation successful!";
    alert("Form submitted successfully");
    return true;
  }
  </script>
</body>
</html>
```

### Simple validation (Practical 8 style)

```html
<form onsubmit="return simpleCheck()">
  Username: <input type="text" id="user"><br>
  Password: <input type="password" id="pass"><br>
  <input type="submit" value="Login">
</form>

<script>
function simpleCheck() {
  if (document.getElementById("user").value === "" ||
      document.getElementById("pass").value === "") {
    alert("Please fill all fields");
    return false;
  }
  return true;
}
</script>
```

---

# 7. Summary Cheat Sheet

| Topic | Syntax / idea |
|---|---|
| Define | `function name(params) { ... }` |
| Call | `name(args);` |
| Return | `return value;` |
| Redirect | `window.location.href = "page.html"` |
| alert | message only |
| confirm | true/false |
| prompt | user text / null |
| Basic validation | check empty fields → `return false` |
| Email | regex with `@` and `.` |
| Mobile | `/^\d{10}$/` |
| Strong password | upper+lower+digit+special+length |

---

# 8. Exam Practice Questions

## A. Short Answer

1. What is a function? Explain with and without parameters.  
2. Purpose of `return` statement.  
3. Difference between alert, confirm, and prompt.  
4. How does page redirection work in JavaScript?  
5. What is basic validation vs data format validation?  
6. Write regex for 10-digit mobile number.  

## B. Programs

1. Function that returns sum of two numbers and displays it.  
2. Use confirm before deleting a record (simulate with alert).  
3. Prompt user name and display welcome message.  
4. Simple form validation — all fields required.  
5. Full registration validation: name (≥4), email, mobile (10), strong password.  

## C. Long Answer

1. Explain JavaScript functions with examples of parameters, calling, and return.  
2. Design and explain complete client-side validation for a registration form.  

---

**Previous:** [Unit 4 — Objects & DOM](Unit4-JavaScript-Objects-DOM.md)  
**Next:** [Lab Practicals Manual](Lab-Practicals-Manual.md)
