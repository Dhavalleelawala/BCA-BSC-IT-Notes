# Lab Practicals Manual — Web Designing-I

**Course Code:** 006301305  
**Course Name:** Web Designing-I  
**Practical Hours:** 4 hrs/week × 15 = **60 hrs**  

---

## Practical Index

| No. | Practical | Unit | Duration |
|---|---|---|---|
| 1 | HTML program — basic structure | 1 | 6 |
| 2 | HTML admission form (all listed fields) | 1 | 6 |
| 3 | Bootstrap table with border (Emp fields) | 2 | 6 |
| 4 | Vertical / basic Bootstrap form | 2 | 6 |
| 5 | JavaScript to print Hello in `<p>` tag | 3 | 6 |
| 6 | Example of event on key press | 3 | 6 |
| 7 | Mouse event — mouseenter | 4 | 6 |
| 8 | JavaScript simple validation | 4 | 6 |
| 9 | Registration form — field validations | 5 | 6 |
| 10 | Function returning sum of two numbers | 5 | 6 |
| | **Total** | | **60** |

---

# Practical 1: Basic HTML Structure

## Objective
Create a webpage with correct HTML5 basic structure.

## Code

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Basic HTML Structure</title>
  <style>
    body { font-family: Arial; margin: 30px; }
    h1 { color: navy; }
  </style>
</head>
<body>
  <h1>Welcome to Web Designing-I</h1>
  <h2>Basic Structure Demo</h2>
  <p>This page shows DOCTYPE, html, head, and body.</p>
  <a href="https://www.w3schools.com" target="_blank">W3Schools</a>
  <br><br>
  <img src="https://via.placeholder.com/200x80" alt="Sample Banner" width="200" height="80">
</body>
</html>
```

## Viva
- What is `<!DOCTYPE html>`?  
- Difference between `<head>` and `<body>`?  

---

# Practical 2: Admission Form

## Objective
Create admission form with: Course, First/Middle/Last name, Address, Gender, Birth Date, Phone, Email, Password, Re-type Password.

## Code

```html
<!DOCTYPE html>
<html>
<head>
  <title>Admission Form</title>
  <style>
    body { font-family: Arial; margin: 20px; }
    label { display: inline-block; width: 150px; margin-top: 8px; vertical-align: top; }
    input, select, textarea { margin-top: 8px; }
  </style>
</head>
<body>
  <h2>Admission Form</h2>
  <form action="#" method="post" autocomplete="on">
    <label>Course:</label>
    <select name="course" required>
      <option value="">Select</option>
      <option>BCA</option>
      <option>BSc</option>
      <option>BBA</option>
    </select><br>

    <label>First Name:</label>
    <input type="text" name="fname" required><br>

    <label>Middle Name:</label>
    <input type="text" name="mname"><br>

    <label>Last Name:</label>
    <input type="text" name="lname" required><br>

    <label>Address:</label>
    <textarea name="address" rows="3" cols="30"></textarea><br>

    <label>Gender:</label>
    <input type="radio" name="gender" value="Male"> Male
    <input type="radio" name="gender" value="Female"> Female<br>

    <label>Birth Date:</label>
    <input type="date" name="bdate"><br>

    <label>Phone:</label>
    <input type="tel" name="phone"><br>

    <label>Email:</label>
    <input type="email" name="email" required><br>

    <label>Password:</label>
    <input type="password" name="pass" required><br>

    <label>Re-type Password:</label>
    <input type="password" name="repass" required><br><br>

    <input type="submit" value="Submit">
    <input type="reset" value="Reset">
  </form>
</body>
</html>
```

## Viva
- GET vs POST?  
- Why use `label` with form controls?  

---

# Practical 3: Bootstrap Table with Border

## Objective
Bootstrap table with border for Emp_name, Emp_city, Emp_email_id.

## Code

```html
<!DOCTYPE html>
<html>
<head>
  <title>Employee Table</title>
  <link rel="stylesheet"
    href="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/css/bootstrap.min.css">
</head>
<body>
  <div class="container mt-4">
    <h3 class="mb-3">Employee Details</h3>
    <table class="table table-bordered table-striped table-hover">
      <thead class="thead-dark">
        <tr>
          <th>Emp_name</th>
          <th>Emp_city</th>
          <th>Emp_email_id</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>Asha Patel</td>
          <td>Surat</td>
          <td>asha@mail.com</td>
        </tr>
        <tr>
          <td>Ravi Shah</td>
          <td>Ahmedabad</td>
          <td>ravi@mail.com</td>
        </tr>
        <tr>
          <td>Neha Mehta</td>
          <td>Vadodara</td>
          <td>neha@mail.com</td>
        </tr>
      </tbody>
    </table>
  </div>
</body>
</html>
```

## Viva
- What does `table-bordered` do?  
- Why include viewport meta in Bootstrap pages?  

---

# Practical 4: Vertical / Basic Bootstrap Form

## Objective
Create a vertical Bootstrap form.

## Code

```html
<!DOCTYPE html>
<html>
<head>
  <title>Bootstrap Form</title>
  <link rel="stylesheet"
    href="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/css/bootstrap.min.css">
</head>
<body>
  <div class="container mt-4">
    <h3>Contact Form</h3>
    <form class="w-50">
      <div class="form-group">
        <label for="name">Name</label>
        <input type="text" class="form-control" id="name" placeholder="Enter name">
      </div>
      <div class="form-group">
        <label for="email">Email</label>
        <input type="email" class="form-control" id="email" placeholder="Enter email">
      </div>
      <div class="form-group">
        <label for="city">City</label>
        <select class="form-control" id="city">
          <option>Surat</option>
          <option>Ahmedabad</option>
          <option>Rajkot</option>
        </select>
      </div>
      <div class="form-group">
        <label for="msg">Message</label>
        <textarea class="form-control" id="msg" rows="3"></textarea>
      </div>
      <button type="submit" class="btn btn-primary">Submit</button>
      <button type="reset" class="btn btn-secondary">Reset</button>
    </form>
  </div>
</body>
</html>
```

## Viva
- Purpose of `form-control`?  
- What is `form-group`?  

---

# Practical 5: Print Hello in `<p>` Tag

## Objective
Use JavaScript to display Hello inside a paragraph.

## Code

```html
<!DOCTYPE html>
<html>
<head><title>Hello in P</title></head>
<body>
  <h2>JavaScript Output</h2>
  <p id="demo"></p>

  <script>
    document.getElementById("demo").innerHTML = "Hello";
    // Alternative:
    // document.write("<p>Hello</p>");
  </script>
</body>
</html>
```

## Viva
- Client-side vs server-side scripting?  
- What does `innerHTML` do?  

---

# Practical 6: Key Press Event

## Objective
Demonstrate key press / keyboard event.

## Code

```html
<!DOCTYPE html>
<html>
<head><title>Key Press Event</title></head>
<body>
  <h2>Type in the box</h2>
  <input type="text" id="txt"
         onkeydown="showKey(event)"
         onkeyup="showUp(event)"
         placeholder="Press any key">
  <p id="out"></p>

  <script>
  function showKey(e) {
    document.getElementById("out").innerHTML =
      "KeyDown / Press: <b>" + e.key + "</b> (code: " + e.keyCode + ")";
  }
  function showUp(e) {
    document.getElementById("out").innerHTML +=
      "<br>KeyUp: <b>" + e.key + "</b>";
  }
  </script>
</body>
</html>
```

## Viva
- Difference between keydown and keyup?  
- What is an event in JavaScript?  

---

# Practical 7: Mouse Enter Event

## Objective
Demonstrate `mouseenter` event.

## Code

```html
<!DOCTYPE html>
<html>
<head>
  <title>Mouse Enter</title>
  <style>
    #box {
      width: 250px; height: 120px;
      border: 2px solid #333;
      text-align: center; line-height: 120px;
      margin: 30px; font-family: Arial;
    }
  </style>
</head>
<body>
  <h2>Mouse Enter Demo</h2>
  <div id="box">Move mouse inside</div>

  <script>
  let box = document.getElementById("box");
  box.addEventListener("mouseenter", function () {
    box.style.backgroundColor = "lightblue";
    box.innerHTML = "Mouse Entered!";
  });
  box.addEventListener("mouseleave", function () {
    box.style.backgroundColor = "white";
    box.innerHTML = "Move mouse inside";
  });
  </script>
</body>
</html>
```

## Viva
- mouseenter vs mouseover?  
- Name other mouse events.  

---

# Practical 8: Simple Validation

## Objective
Validate that form fields are filled (basic validation).

## Code

```html
<!DOCTYPE html>
<html>
<head><title>Simple Validation</title></head>
<body>
  <h2>Login</h2>
  <form onsubmit="return simpleValidate()">
    Username: <input type="text" id="user"><br><br>
    Password: <input type="password" id="pass"><br><br>
    <input type="submit" value="Login">
  </form>
  <p id="msg" style="color:red;"></p>

  <script>
  function simpleValidate() {
    let u = document.getElementById("user").value.trim();
    let p = document.getElementById("pass").value.trim();
    if (u === "" || p === "") {
      document.getElementById("msg").innerHTML = "Please fill all details.";
      alert("All fields are required!");
      return false;
    }
    alert("Validation OK");
    return true;
  }
  </script>
</body>
</html>
```

## Viva
- Why return false in onsubmit?  
- What is basic validation?  

---

# Practical 9: Registration Form Field Validation

## Objective
Validate: name min 4 chars, email format, strong password, mobile 10 digits.

## Code

```html
<!DOCTYPE html>
<html>
<head>
  <title>Registration Validation</title>
  <style>
    body { font-family: Arial; margin: 20px; }
    label { display: inline-block; width: 120px; }
    .err { color: red; } .ok { color: green; }
  </style>
</head>
<body>
  <h2>Registration</h2>
  <form onsubmit="return validateAll()">
    <label>Name:</label> <input type="text" id="name"><br><br>
    <label>Email:</label> <input type="text" id="email"><br><br>
    <label>Mobile:</label> <input type="text" id="mobile"><br><br>
    <label>Password:</label> <input type="password" id="password"><br><br>
    <input type="submit" value="Register">
  </form>
  <p id="message"></p>

  <script>
  function validateAll() {
    let name = document.getElementById("name").value.trim();
    let email = document.getElementById("email").value.trim();
    let mobile = document.getElementById("mobile").value.trim();
    let pass = document.getElementById("password").value;
    let msg = document.getElementById("message");

    if (!name || !email || !mobile || !pass) {
      msg.className = "err"; msg.innerHTML = "Fill all fields"; return false;
    }
    if (name.length < 4 || !/^[A-Za-z ]+$/.test(name)) {
      msg.className = "err"; msg.innerHTML = "Name: min 4 letters"; return false;
    }
    if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) {
      msg.className = "err"; msg.innerHTML = "Invalid email"; return false;
    }
    if (!/^\d{10}$/.test(mobile)) {
      msg.className = "err"; msg.innerHTML = "Mobile must be 10 digits"; return false;
    }
    let strong = /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&#]).{8,}$/;
    if (!strong.test(pass)) {
      msg.className = "err";
      msg.innerHTML = "Strong password required";
      return false;
    }
    msg.className = "ok"; msg.innerHTML = "Success!";
    return true;
  }
  </script>
</body>
</html>
```

## Viva
- What makes a strong password?  
- Why validate on client side?  

---

# Practical 10: Return Sum of Two Numbers

## Objective
Write a function that returns sum of two numbers.

## Code

```html
<!DOCTYPE html>
<html>
<head><title>Sum Function</title></head>
<body>
  <h2>Sum of Two Numbers</h2>
  Number 1: <input type="number" id="n1"><br><br>
  Number 2: <input type="number" id="n2"><br><br>
  <button onclick="showSum()">Calculate Sum</button>
  <p id="out"></p>

  <script>
  function getSum(a, b) {
    return a + b;   // return statement
  }
  function showSum() {
    let x = Number(document.getElementById("n1").value);
    let y = Number(document.getElementById("n2").value);
    let result = getSum(x, y);
    document.getElementById("out").innerHTML = "Sum = " + result;
  }
  </script>
</body>
</html>
```

## Viva
- Difference between function with and without return?  
- Why use `Number()` here?  

---

# Lab Submission Checklist

1. Aim  
2. Software / browser used  
3. Source code  
4. Output screenshot  
5. Conclusion  

---

**Related:** [Unit Index](00-INDEX-README.md) · [Practice Exam](Practice-Exam-Full-Paper.md)
