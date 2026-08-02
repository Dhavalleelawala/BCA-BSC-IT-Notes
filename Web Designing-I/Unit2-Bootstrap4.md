# Unit 2: Design Web Sites Using Bootstrap 4

**Course:** Web Designing-I (006301305) — Semester 3  
**Hours:** 5 | **Weightage:** 17%  
**Level:** Beginner to Intermediate  

---

## Table of Contents

1. [Bootstrap Introduction](#1-bootstrap-introduction)
2. [Grid Structure](#2-grid-structure)
3. [Tables, Colours, Alerts, Form Controls](#3-tables-colours-alerts-form-controls)
4. [Buttons and Button Groups](#4-buttons-and-button-groups)
5. [Images and Media Objects](#5-images-and-media-objects)
6. [Pagination](#6-pagination)
7. [Bootstrap Grids (Responsive Layouts)](#7-bootstrap-grids-responsive-layouts)
8. [Bootstrap Themes](#8-bootstrap-themes)
9. [Summary Cheat Sheet](#9-summary-cheat-sheet)
10. [Exam Practice Questions](#10-exam-practice-questions)

---

## Learning Outcomes

- Set up Bootstrap 4 in a webpage  
- Build responsive layouts using the 12-column grid  
- Use tables, colors, alerts, and form controls  
- Style buttons, images, media objects, and pagination  
- Apply Bootstrap themes for consistent look  

---

# 1. Bootstrap Introduction

**Bootstrap** is a free front-end framework for faster, responsive web design.

### Why Bootstrap?

1. Mobile-first responsive design  
2. Ready-made components (buttons, forms, navbars, alerts)  
3. Consistent cross-browser look  
4. Grid system for layouts  
5. Less custom CSS needed for common UI  

### Include Bootstrap 4 (CDN)

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Bootstrap Demo</title>
  <!-- Bootstrap 4 CSS -->
  <link rel="stylesheet"
    href="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/css/bootstrap.min.css">
</head>
<body>
  <div class="container">
    <h1 class="text-primary">Hello Bootstrap</h1>
  </div>

  <!-- Optional JS (for dropdowns, modals, etc.) -->
  <script src="https://cdn.jsdelivr.net/npm/jquery@3.5.1/dist/jquery.slim.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

> Always include viewport meta tag for responsive behavior.

### Containers

| Class | Behavior |
|---|---|
| `.container` | Fixed width at breakpoints |
| `.container-fluid` | Full width always |

---

# 2. Grid Structure

Bootstrap uses a **12-column grid**.

```
.container
  └── .row
        ├── .col   (or .col-md-6, etc.)
        └── .col
```

### Basic example

```html
<div class="container">
  <div class="row">
    <div class="col border p-2">Column 1</div>
    <div class="col border p-2">Column 2</div>
    <div class="col border p-2">Column 3</div>
  </div>
</div>
```

### Fixed column sizes (must sum to 12)

```html
<div class="row">
  <div class="col-4 bg-light">4</div>
  <div class="col-8 bg-secondary text-white">8</div>
</div>

<div class="row mt-2">
  <div class="col-3">3</div>
  <div class="col-3">3</div>
  <div class="col-6">6</div>
</div>
```

---

# 3. Tables, Colours, Alerts, Form Controls

## 3.1 Tables

```html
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
```

| Class | Effect |
|---|---|
| `.table` | Basic Bootstrap table |
| `.table-bordered` | Borders around cells |
| `.table-striped` | Alternating row colors |
| `.table-hover` | Highlight on hover |
| `.table-dark` | Dark table |
| `.thead-dark` | Dark header |

## 3.2 Colours (text & background)

```html
<p class="text-primary">Primary</p>
<p class="text-success">Success</p>
<p class="text-danger">Danger</p>
<p class="text-warning">Warning</p>
<p class="text-info">Info</p>
<p class="text-muted">Muted</p>

<div class="bg-primary text-white p-2">Primary BG</div>
<div class="bg-success text-white p-2">Success BG</div>
<span class="badge badge-danger">New</span>
```

## 3.3 Alerts

```html
<div class="alert alert-success">Saved successfully!</div>
<div class="alert alert-danger">Error occurred!</div>
<div class="alert alert-warning alert-dismissible fade show">
  Warning message
  <button type="button" class="close" data-dismiss="alert">&times;</button>
</div>
<div class="alert alert-info">Information note</div>
```

## 3.4 Form Controls

### Vertical / Basic form

```html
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
      <option>Vadodara</option>
    </select>
  </div>

  <div class="form-group">
    <label for="msg">Message</label>
    <textarea class="form-control" id="msg" rows="3"></textarea>
  </div>

  <div class="form-check">
    <input type="checkbox" class="form-check-input" id="agree">
    <label class="form-check-label" for="agree">I agree</label>
  </div>

  <button type="submit" class="btn btn-primary mt-2">Submit</button>
</form>
```

| Class | Use on |
|---|---|
| `.form-group` | Group label + control |
| `.form-control` | input, select, textarea |
| `.form-check` | checkbox / radio wrapper |

---

# 4. Buttons and Button Groups

## 4.1 Buttons

```html
<button class="btn btn-primary">Primary</button>
<button class="btn btn-secondary">Secondary</button>
<button class="btn btn-success">Success</button>
<button class="btn btn-danger">Danger</button>
<button class="btn btn-warning">Warning</button>
<button class="btn btn-info">Info</button>
<button class="btn btn-light">Light</button>
<button class="btn btn-dark">Dark</button>
<button class="btn btn-link">Link</button>

<!-- Outline -->
<button class="btn btn-outline-primary">Outline</button>

<!-- Sizes -->
<button class="btn btn-primary btn-lg">Large</button>
<button class="btn btn-primary btn-sm">Small</button>

<!-- Block -->
<button class="btn btn-success btn-block">Full Width</button>
```

## 4.2 Button Groups

```html
<div class="btn-group" role="group">
  <button type="button" class="btn btn-primary">Left</button>
  <button type="button" class="btn btn-primary">Middle</button>
  <button type="button" class="btn btn-primary">Right</button>
</div>

<div class="btn-group-vertical mt-2">
  <button class="btn btn-secondary">One</button>
  <button class="btn btn-secondary">Two</button>
</div>
```

---

# 5. Images and Media Objects

## 5.1 Images

```html
<img src="photo.jpg" class="img-fluid" alt="Responsive">
<img src="photo.jpg" class="img-thumbnail" alt="Thumbnail" width="150">
<img src="photo.jpg" class="rounded" alt="Rounded" width="150">
<img src="photo.jpg" class="rounded-circle" alt="Circle" width="150">
<img src="photo.jpg" class="float-left mr-2" alt="Float" width="120">
```

| Class | Effect |
|---|---|
| `.img-fluid` | Responsive (max-width 100%) |
| `.img-thumbnail` | Bordered thumbnail |
| `.rounded` | Rounded corners |
| `.rounded-circle` | Circular image |

## 5.2 Media Objects

Useful for comments, profiles, news lists:

```html
<div class="media border p-3">
  <img src="user.png" class="mr-3 rounded-circle" alt="User" width="60">
  <div class="media-body">
    <h5 class="mt-0">Asha Patel</h5>
    This is a sample media object — image on left, text on right.
  </div>
</div>
```

---

# 6. Pagination

```html
<nav>
  <ul class="pagination">
    <li class="page-item disabled"><a class="page-link" href="#">Previous</a></li>
    <li class="page-item active"><a class="page-link" href="#">1</a></li>
    <li class="page-item"><a class="page-link" href="#">2</a></li>
    <li class="page-item"><a class="page-link" href="#">3</a></li>
    <li class="page-item"><a class="page-link" href="#">Next</a></li>
  </ul>
</nav>

<!-- Centered / large -->
<ul class="pagination pagination-lg justify-content-center">
  <li class="page-item"><a class="page-link" href="#">1</a></li>
  <li class="page-item"><a class="page-link" href="#">2</a></li>
</ul>
```

---

# 7. Bootstrap Grids (Responsive Layouts)

### Breakpoint prefixes

| Prefix | Screen |
|---|---|
| `.col-` | Extra small &lt;576px |
| `.col-sm-` | ≥576px |
| `.col-md-` | ≥768px |
| `.col-lg-` | ≥992px |
| `.col-xl-` | ≥1200px |

```html
<div class="container">
  <div class="row">
    <!-- On mobile: full width; on md+: 8 and 4 -->
    <div class="col-md-8 bg-light p-3">Main Content</div>
    <div class="col-md-4 bg-secondary text-white p-3">Sidebar</div>
  </div>

  <div class="row mt-3">
    <div class="col-12 col-sm-6 col-lg-3 p-2 border">Box 1</div>
    <div class="col-12 col-sm-6 col-lg-3 p-2 border">Box 2</div>
    <div class="col-12 col-sm-6 col-lg-3 p-2 border">Box 3</div>
    <div class="col-12 col-sm-6 col-lg-3 p-2 border">Box 4</div>
  </div>
</div>
```

> **Exam definition:** Bootstrap grid is a mobile-first flexbox system of 12 columns with responsive breakpoints.

---

# 8. Bootstrap Themes

A **theme** is a consistent visual style applied using Bootstrap classes (and optional custom CSS / theme kits).

### Built-in contextual theme colors

Use `primary`, `success`, `danger`, `warning`, `info`, `dark`, `light` across components:

```html
<nav class="navbar navbar-dark bg-dark mb-3">
  <a class="navbar-brand" href="#">College Portal</a>
</nav>

<div class="card text-white bg-primary mb-3" style="max-width: 18rem;">
  <div class="card-header">Notice</div>
  <div class="card-body">
    <h5 class="card-title">Theme Card</h5>
    <p class="card-text">Using Bootstrap color theme classes.</p>
  </div>
</div>
```

### Simple custom theme override

```html
<style>
  :root {
    /* conceptual — Bootstrap 4 often uses SASS variables;
       for class-level theme, override components: */
  }
  .btn-primary { background-color: #6a1b9a; border-color: #6a1b9a; }
  .bg-brand { background-color: #6a1b9a; }
</style>
```

### Theme tips for exams/labs

1. Stick to one color family (primary) across navbar, buttons, alerts  
2. Use spacing utilities: `m-`, `p-`, `mt-`, `mb-`  
3. Use typography utilities: `text-center`, `font-weight-bold`  
4. Combine grid + components for a complete page theme  

### Mini themed page skeleton

```html
<body class="bg-light">
  <nav class="navbar navbar-expand-md navbar-dark bg-primary">
    <a class="navbar-brand" href="#">WebLab</a>
  </nav>
  <div class="container mt-4">
    <div class="alert alert-info">Welcome to Bootstrap Theme Demo</div>
    <div class="row">
      <div class="col-md-8">
        <div class="card">
          <div class="card-body">
            <h4 class="card-title text-primary">Main Panel</h4>
            <p>Content goes here.</p>
            <button class="btn btn-primary">Action</button>
          </div>
        </div>
      </div>
      <div class="col-md-4">
        <ul class="list-group">
          <li class="list-group-item active">Menu</li>
          <li class="list-group-item">Home</li>
          <li class="list-group-item">About</li>
        </ul>
      </div>
    </div>
  </div>
</body>
```

---

# 9. Summary Cheat Sheet

| Component | Key classes |
|---|---|
| Layout | `container`, `row`, `col-*` |
| Table | `table table-bordered table-striped` |
| Text color | `text-primary`, `text-danger`… |
| Background | `bg-success`, `bg-dark`… |
| Alert | `alert alert-warning` |
| Form | `form-group`, `form-control` |
| Button | `btn btn-primary` |
| Button group | `btn-group` |
| Image | `img-fluid`, `rounded-circle` |
| Media | `media`, `media-body` |
| Pagination | `pagination`, `page-item`, `page-link` |

---

# 10. Exam Practice Questions

## A. Short Answer

1. What is Bootstrap? List advantages.  
2. Explain 12-column grid with example.  
3. Difference between `container` and `container-fluid`.  
4. Write classes for bordered striped table.  
5. What are Bootstrap breakpoints?  
6. Explain button groups.  
7. What is a Bootstrap theme?  

## B. Programs

1. Create Bootstrap table with Emp_name, Emp_city, Emp_email_id and borders.  
2. Create a vertical Bootstrap form (name, email, city, message, submit).  
3. Create a responsive 2-column layout (content + sidebar) using grid.  
4. Create a page with alerts, buttons, pagination, and a media object.  

---

**Previous:** [Unit 1 — HTML5 & CSS](Unit1-HTML5-and-CSS.md)  
**Next:** [Unit 3 — JavaScript Overview](Unit3-JavaScript-Overview.md)
