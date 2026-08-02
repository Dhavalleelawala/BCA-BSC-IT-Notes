# Unit 1: Working with HTML5 and CSS

**Course:** Web Designing-I (006301305) — Semester 3  
**Hours:** 5 | **Weightage:** 17%  
**Level:** Beginner  

---

## Table of Contents

1. [Web Basics & HTML5 Structure](#1-web-basics--html5-structure)
2. [Concepts of CSS](#2-concepts-of-css)
3. [HTML Links and Attributes](#3-html-links-and-attributes)
4. [Absolute URL vs Relative URL](#4-absolute-url-vs-relative-url)
5. [Image Tag and Attributes](#5-image-tag-and-attributes)
6. [HTML Forms](#6-html-forms)
7. [Media — Audio & Video](#7-media--audio--video)
8. [Summary Cheat Sheet](#8-summary-cheat-sheet)
9. [Exam Practice Questions](#9-exam-practice-questions)

---

## Learning Outcomes

- Add CSS using inline, internal, and external methods  
- Create links with target attributes and absolute/relative URLs  
- Use `<img>` with src, alt, width, height, style  
- Build forms with input, label, select, textarea, button, datalist  
- Embed audio and video in web pages  

---

# 1. Web Basics & HTML5 Structure

**HTML (HyperText Markup Language)** defines structure of a web page.  
**CSS (Cascading Style Sheets)** defines presentation (look and style).

### Basic HTML5 document

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My First Page</title>
</head>
<body>
  <h1>Welcome</h1>
  <p>This is a paragraph.</p>
</body>
</html>
```

| Tag | Purpose |
|---|---|
| `<!DOCTYPE html>` | Declares HTML5 document |
| `<html>` | Root element |
| `<head>` | Meta info, title, CSS, scripts |
| `<body>` | Visible page content |

---

# 2. Concepts of CSS

CSS styles HTML elements (color, size, layout, fonts, spacing).

## 2.1 Three ways to add CSS

### A) Inline CSS — `style` attribute on element

```html
<p style="color: blue; font-size: 18px;">Inline styled text</p>
```

- Highest priority for that element  
- Hard to maintain for large sites  

### B) Internal CSS — `<style>` inside `<head>`

```html
<!DOCTYPE html>
<html>
<head>
  <title>Internal CSS</title>
  <style>
    h1 { color: darkgreen; text-align: center; }
    p  { font-family: Arial; font-size: 16px; }
  </style>
</head>
<body>
  <h1>College Website</h1>
  <p>Welcome to Web Designing-I</p>
</body>
</html>
```

### C) External CSS — separate `.css` file

**style.css**

```css
body { background-color: #f5f5f5; }
h1 { color: navy; }
a { text-decoration: none; color: #0066cc; }
```

**index.html**

```html
<head>
  <link rel="stylesheet" href="style.css">
</head>
```

| Method | Where written | Best for |
|---|---|---|
| Inline | Element attribute | Quick one-off style |
| Internal | `<style>` in page | Single page styling |
| External | `.css` file | Whole website (recommended) |

### CSS Cascade priority (simplified)

**Inline > Internal > External** (when specificity is equal; later rules can override earlier ones).

---

# 3. HTML Links and Attributes

```html
<a href="https://www.example.com">Visit Example</a>
```

## 3.1 `target` attribute values

| Value | Meaning |
|---|---|
| `_self` | Open in same tab/window (default) |
| `_blank` | Open in new tab/window |
| `_parent` | Open in parent frame |
| `_top` | Open in full window (breaks out of frames) |

```html
<a href="about.html" target="_self">About (same tab)</a>
<a href="https://www.google.com" target="_blank">Google (new tab)</a>
<a href="home.html" target="_parent">Parent frame</a>
<a href="full.html" target="_top">Full window</a>
```

### Other useful link attributes

```html
<a href="contact.html" title="Go to Contact">Contact Us</a>
<a href="#section2">Jump to Section 2</a>   <!-- same-page anchor -->
```

---

# 4. Absolute URL vs Relative URL

| Type | Meaning | Example |
|---|---|---|
| **Absolute URL** | Full path including protocol & domain | `https://www.college.edu/notes/unit1.html` |
| **Relative URL** | Path relative to current page location | `notes/unit1.html` or `../images/logo.png` |

```html
<!-- Absolute -->
<a href="https://www.w3schools.com/html/">W3Schools HTML</a>

<!-- Relative (same folder) -->
<a href="about.html">About</a>

<!-- Relative (subfolder) -->
<a href="pages/contact.html">Contact</a>

<!-- Relative (parent folder) -->
<a href="../index.html">Home</a>
```

> **Exam tip:** Absolute URLs work from anywhere; Relative URLs depend on the current file’s folder.

---

# 5. Image Tag and Attributes

```html
<img src="logo.png" alt="College Logo" width="200" height="80" style="border: 1px solid #333;">
```

| Attribute | Purpose |
|---|---|
| `src` | Image file path / URL |
| `alt` | Alternative text (accessibility + if image fails) |
| `width` | Width in pixels (or %) |
| `height` | Height in pixels (or %) |
| `style` | Inline CSS for the image |

```html
<!-- Relative image -->
<img src="images/banner.jpg" alt="Campus Banner" width="100%">

<!-- Absolute image -->
<img src="https://via.placeholder.com/300" alt="Sample" height="150">
```

---

# 6. HTML Forms

A **form** collects user input and sends it to a server (or handles it with JavaScript).

## 6.1 `<form>` attributes

| Attribute | Purpose | Example |
|---|---|---|
| `action` | URL where data is sent | `action="submit.php"` |
| `method` | HTTP method | `get` or `post` |
| `novalidate` | Disable browser validation | `novalidate` |
| `autocomplete` | Browser autofill | `on` / `off` |
| `target` | Where to open response | `_self`, `_blank`, etc. |

```html
<form action="register.php" method="post" autocomplete="on" target="_self">
  <!-- form fields here -->
</form>
```

| method | Notes |
|---|---|
| `GET` | Data in URL (visible, bookmarkable, not for passwords) |
| `POST` | Data in request body (better for sensitive/large data) |

## 6.2 Label and Input

```html
<label for="fname">First Name:</label>
<input type="text" id="fname" name="fname" placeholder="Enter first name" required>
```

### Common input types (syllabus)

```html
<!-- Text -->
<input type="text" name="fullname" id="fullname">

<!-- Radio buttons (same name = one choice) -->
Gender:
<input type="radio" name="gender" id="male" value="Male">
<label for="male">Male</label>
<input type="radio" name="gender" id="female" value="Female">
<label for="female">Female</label>

<!-- Checkboxes (multiple choices) -->
Hobbies:
<input type="checkbox" name="hobby" value="Reading"> Reading
<input type="checkbox" name="hobby" value="Sports"> Sports

<!-- Submit / Reset -->
<input type="submit" value="Submit">
<input type="reset" value="Clear">
```

## 6.3 Select + Option

```html
<label for="course">Course:</label>
<select id="course" name="course">
  <option value="">-- Select --</option>
  <option value="BCA">BCA</option>
  <option value="BSc">BSc</option>
  <option value="BBA">BBA</option>
</select>
```

## 6.4 Textarea

```html
<label for="address">Address:</label>
<textarea id="address" name="address" rows="4" cols="40" placeholder="Enter address"></textarea>
```

| Attribute | Meaning |
|---|---|
| `rows` | Visible height (lines) |
| `cols` | Visible width (characters) |
| `name` | Field name sent with form |

## 6.5 Button

```html
<button type="button" onclick="alert('Hello!')">Click Me</button>
<button type="submit">Submit Form</button>
<button type="reset">Reset</button>
```

| `type` | Behavior |
|---|---|
| `button` | No default submit — use with JS |
| `submit` | Submits the form |
| `reset` | Clears form fields |

## 6.6 Datalist

Provides autocomplete suggestions for an input:

```html
<label for="browser">Browser:</label>
<input list="browsers" id="browser" name="browser">
<datalist id="browsers">
  <option value="Chrome">
  <option value="Firefox">
  <option value="Edge">
  <option value="Safari">
</datalist>
```

## 6.7 Complete Admission Form Example

```html
<!DOCTYPE html>
<html>
<head>
  <title>Admission Form</title>
  <style>
    body { font-family: Arial; margin: 20px; }
    label { display: inline-block; width: 140px; margin-top: 8px; }
    input, select, textarea { margin-top: 8px; }
  </style>
</head>
<body>
  <h2>College Admission Form</h2>
  <form action="#" method="post" autocomplete="on">

    <label for="course">Course:</label>
    <select id="course" name="course" required>
      <option value="">Select</option>
      <option>BCA</option>
      <option>BSc</option>
    </select><br>

    <label for="fname">First Name:</label>
    <input type="text" id="fname" name="fname" required><br>

    <label for="mname">Middle Name:</label>
    <input type="text" id="mname" name="mname"><br>

    <label for="lname">Last Name:</label>
    <input type="text" id="lname" name="lname" required><br>

    <label for="address">Address:</label>
    <textarea id="address" name="address" rows="3" cols="30"></textarea><br>

    <label>Gender:</label>
    <input type="radio" name="gender" value="Male"> Male
    <input type="radio" name="gender" value="Female"> Female<br>

    <label for="bdate">Birth Date:</label>
    <input type="date" id="bdate" name="bdate"><br>

    <label for="phone">Phone:</label>
    <input type="tel" id="phone" name="phone"><br>

    <label for="email">Email:</label>
    <input type="email" id="email" name="email" required><br>

    <label for="pass">Password:</label>
    <input type="password" id="pass" name="pass" required><br>

    <label for="repass">Re-type Password:</label>
    <input type="password" id="repass" name="repass" required><br><br>

    <input type="submit" value="Submit">
    <input type="reset" value="Reset">
  </form>
</body>
</html>
```

---

# 7. Media — Audio & Video

## 7.1 Video

```html
<video width="400" height="240" controls>
  <source src="sample.mp4" type="video/mp4">
  <source src="sample.webm" type="video/webm">
  Your browser does not support the video tag.
</video>
```

| Attribute | Purpose |
|---|---|
| `controls` | Show play/pause UI |
| `autoplay` | Start automatically |
| `loop` | Repeat |
| `muted` | Start muted |
| `poster` | Preview image before play |
| `width` / `height` | Size |

## 7.2 Audio

```html
<audio controls>
  <source src="song.mp3" type="audio/mpeg">
  <source src="song.ogg" type="audio/ogg">
  Your browser does not support the audio element.
</audio>
```

```html
<!-- With more options -->
<audio controls autoplay loop muted>
  <source src="bgmusic.mp3" type="audio/mpeg">
</audio>
```

---

# 8. Summary Cheat Sheet

| Topic | Key syntax |
|---|---|
| Inline CSS | `style="color:red;"` |
| Internal CSS | `<style> p{...} </style>` |
| External CSS | `<link rel="stylesheet" href="style.css">` |
| Link targets | `_self _blank _parent _top` |
| Absolute URL | `https://domain/path` |
| Relative URL | `folder/page.html` |
| Image | `<img src="" alt="" width="" height="">` |
| Form | `<form action="" method="post">` |
| Inputs | text, radio, checkbox, submit, reset |
| Select | `<select><option>` |
| Textarea | `rows` `cols` |
| Datalist | `<input list="">` + `<datalist>` |
| Media | `<video controls>` `<audio controls>` |

---

# 9. Exam Practice Questions

## A. Short Answer (2–3 marks)

1. Difference between inline, internal, and external CSS.  
2. Explain `_blank` and `_self` target attributes.  
3. Absolute URL vs Relative URL with examples.  
4. Purpose of `alt` attribute in `<img>`.  
5. Difference between GET and POST.  
6. What is a datalist?  
7. Write syntax of audio and video tags.  

## B. Programs

1. Create a webpage with external CSS styling heading and paragraph.  
2. Create an admission form with all fields listed in Practical 2.  
3. Embed a video with controls and an audio player on the same page.  
4. Create navigation links using relative URLs and one absolute URL opening in new tab.  

## C. Practical Exercises

1. Build `index.html`, `about.html`, link them relatively.  
2. Style the site using one external `style.css`.  
3. Add college logo image with width/height and alt text.  

---

**Next:** [Unit 2 — Bootstrap 4](Unit2-Bootstrap4.md)
