# Practice Exam — Web Designing-I

**Course Code:** 006301305  
**Course Name:** Web Designing-I  
**Semester:** 3rd Sem | Major Course  
**Practice Paper for:** MSE / SEE  

**Time:** 3 Hours  
**Max Marks:** 50 (practice pattern)  

---

## Instructions

1. Attempt questions as instructed.  
2. Write neat HTML / CSS / Bootstrap / JavaScript code.  
3. Numbers in brackets are marks.  

---

# SECTION A — Remember & Understand

### Q.1 Answer any FIVE: (2 marks each) = 10

1. List three ways to add CSS to a webpage.  
2. Explain `_blank` and `_self` link targets.  
3. Absolute URL vs Relative URL.  
4. What is Bootstrap? List two advantages.  
5. Client-side vs server-side scripting.  
6. Difference between `==` and `===`.  
7. List any four JavaScript string functions.  
8. What is DOM?  

### Q.2 Answer any THREE: (3 marks each) = 9

1. Explain form attributes: action, method, autocomplete, target.  
2. Explain Bootstrap 12-column grid with example.  
3. Explain if…else and switch…case with examples.  
4. Three ways to create objects in JavaScript.  
5. Difference between alert, confirm, and prompt.  

---

# SECTION B — Apply

### Q.3 Write code for any FOUR: (3 marks each) = 12

1. HTML image tag with src, alt, width, height, style.  
2. HTML dropdown using select/option + a textarea.  
3. Bootstrap bordered table with 3 columns.  
4. JavaScript program using for loop to print 1 to 5.  
5. Demonstrate concat(), split(), replace() on a string.  
6. Date object showing current date on a webpage.  

### Q.4 Write programs (any TWO): (5 marks each) = 10

1. Admission form (HTML) with name, gender radio, course select, email, submit/reset.  
2. Vertical Bootstrap form with name, email, message and primary button.  
3. JS function that takes two numbers and returns their sum; display in `<p>`.  

---

# SECTION C — Analyse & Evaluate

### Q.5 Answer any TWO: (5 marks each) = 10

1. Compare inline, internal, and external CSS — when to use each.  
2. Analyse mouse events vs keyboard events vs form events with examples.  
3. Compare `getElementById()` and `getElementsByName()` with suitable use cases.  

### Q.6 Answer any ONE: (6 marks) = 6

1. Design a responsive Bootstrap page layout: navbar + 8/4 grid content/sidebar + alert + pagination. Explain class choices.  
2. Design client-side validation rules for registration (name, email, mobile, password). Write important JS validation code.  

---

# SECTION D — Create

### Q.7 Compulsory: (8 marks) = 8

Create a mini **College Enquiry Page** outline that includes:

1. HTML5 structure + external CSS idea  
2. Enquiry form fields  
3. Bootstrap button / alert usage  
4. JavaScript basic validation + one event (e.g., onfocus/onsubmit)  
5. Optional: redirect to thank-you page after successful validation  

*(Write structured code snippets; full lengthy CSS optional.)*

---

# PRACTICAL / LAB SPOT EXAM (Sample — 25 marks)

| Q | Task | Marks |
|---|---|---|
| P1 | Create HTML page with structure + image + links (`_blank`) | 5 |
| P2 | Bootstrap table OR vertical form | 6 |
| P3 | JS: print Hello in `<p>` + keydown OR mouseenter demo | 6 |
| P4 | Form validation (empty check + email OR mobile) | 8 |

### Sample combined problem

Build `register.html`:

1. Bootstrap styled registration form  
2. Validate name (≥4), email format, 10-digit mobile  
3. On success, `alert` and redirect to `success.html`  

---

# VIVA VOCE — Sample Questions

1. What does viewport meta tag do?  
2. GET vs POST in forms?  
3. Why is Bootstrap called mobile-first?  
4. What is a breakpoint in Bootstrap?  
5. List JavaScript data types.  
6. break vs continue?  
7. What is an object constructor?  
8. Why is Date month 0-based?  
9. Why return false in form onsubmit validation?  
10. What is a strong password policy?  

---

# ANSWER KEY — Brief Pointers

- **CSS methods:** inline `style`, internal `<style>`, external `<link>`  
- **Targets:** `_self` same tab, `_blank` new tab, `_parent` parent frame, `_top` full window  
- **Grid:** 12 columns; e.g. `col-md-8` + `col-md-4`  
- **== vs ===:** value only vs value+type  
- **Dialogs:** alert message; confirm boolean; prompt input  
- **getElementById:** one element; **getElementsByName:** collection  

### Sample sum function

```javascript
function getSum(a, b) {
  return a + b;
}
```

### Sample mobile check

```javascript
if (!/^\d{10}$/.test(mobile)) {
  alert("Enter 10 digit mobile");
  return false;
}
```

---

### Bloom’s guideline mapping

| Level | Weight | Sections |
|---|---|---|
| Remember | 15% | Q.1 |
| Understand | 25% | Q.2 + parts of B |
| Apply | 20% | Q.3, Q.4 |
| Analyse | 20% | Q.5 |
| Evaluate | 10% | Q.5 / Q.6 |
| Create | 10% | Q.7 |

---

**Study from:** [Unit Index](00-INDEX-README.md) · [Lab Manual](Lab-Practicals-Manual.md)
