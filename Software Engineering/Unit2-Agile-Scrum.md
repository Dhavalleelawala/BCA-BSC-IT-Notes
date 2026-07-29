# Unit 2: Introduction to Agile & Scrum

**Course:** Software Engineering (006302305)  
**Hours:** 12 | **Weightage:** 20%  
**COs:** CO-2, CO-3  

---

## Learning Outcomes

- Explain Agile philosophy and Agile Manifesto  
- Compare Scrum, XP, Lean, and Kanban  
- Explain Scrum process, events, artifacts, and roles  

---

# 2.1 Introduction to Agile

## What is Agile?

> **Agile** is an iterative and incremental approach to software development that focuses on customer collaboration, quick delivery of working software, flexibility to change, and continuous improvement.

Instead of one big delivery at the end (classic Waterfall), Agile delivers software in **small usable increments**.

### Why Agile?

Traditional models often faced:

- Late feedback  
- Difficulty handling changing requirements  
- Big-bang integration risk  

Agile addresses this by:

1. Short development cycles  
2. Frequent customer feedback  
3. Working software as progress measure  
4. Adapting to change  

### Agile vs Waterfall (quick)

| Point | Waterfall | Agile |
|---|---|---|
| Approach | Sequential | Iterative/incremental |
| Requirements | Fixed early | Can evolve |
| Delivery | At end | Frequent releases |
| Customer involvement | Low/medium | High continuous |
| Change handling | Difficult | Welcomed |
| Best for | Stable requirements | Dynamic projects |

---

# 2.2 Agile Methodologies & Agile Manifesto

## Agile Manifesto (2001) — Must Memorize

Individuals and interactions over processes and tools  
Working software over comprehensive documentation  
Customer collaboration over contract negotiation  
Responding to change over following a plan  

> Left side is valued **more**, but right side is still important.

### 12 Agile Principles (exam-friendly short list)

1. Satisfy customer through early & continuous delivery  
2. Welcome changing requirements  
3. Deliver working software frequently  
4. Business people & developers work daily together  
5. Build projects around motivated individuals  
6. Face-to-face conversation is best  
7. Working software is primary measure of progress  
8. Sustainable development pace  
9. Continuous technical excellence & good design  
10. Simplicity is essential  
11. Self-organizing teams  
12. Regular reflection and adjustment  

---

## Agile Methodologies

### 1) Scrum (most popular — detailed in 2.3)

Framework with sprints, roles (Product Owner, Scrum Master, Developers), events, and artifacts.

### 2) XP (Extreme Programming)

Focus on engineering practices for high-quality code.

Key practices:

- Pair programming  
- Test-Driven Development (TDD)  
- Continuous integration  
- Simple design  
- Refactoring  
- Small releases  
- Collective code ownership  

Best when requirements change often and code quality is critical.

### 3) Lean

Inspired by Lean manufacturing (Toyota). Focus: **eliminate waste**, maximize value.

Waste examples in software:

- Unused features  
- Waiting  
- Extra processes/docs no one reads  
- Defects  

Lean ideas: deliver fast, amplify learning, decide late (when possible), empower team, build integrity/quality in.

### 4) Kanban

Visual workflow management method.

Features:

- Kanban board: To Do → In Progress → Done  
- Work In Progress (WIP) limits  
- Continuous flow (not fixed sprint length necessarily)  
- Measure cycle time  
- Improve gradually  

Useful for support/maintenance teams and continuous delivery.

### Comparison Table

| Method | Focus | Cadence | Famous for |
|---|---|---|---|
| Scrum | Framework for product delivery | Time-boxed sprints | Roles + events |
| XP | Technical excellence | Short iterations | TDD, pairing |
| Lean | Remove waste / value | Continuous | Value stream |
| Kanban | Flow visualization | Continuous flow | WIP limits + board |

---

# 2.3 Scrum: Process and Roles

## Definition

> **Scrum** is a lightweight Agile framework that helps teams deliver products iteratively through fixed-length iterations called **Sprints**, with defined roles, events, and artifacts.

Scrum is based on:

- Transparency  
- Inspection  
- Adaptation  

---

## Scrum Roles (3 Accountabilities)

### 1) Product Owner (PO)

- Owns **Product Backlog**  
- Defines and prioritizes features (value maximization)  
- Represents customer/business stakeholders  
- Clarifies requirements to team  
- Decides what to build next  

### 2) Scrum Master (SM)

- Servant leader / coach  
- Ensures Scrum is understood and followed  
- Removes impediments  
- Protects team from interruptions  
- Facilitates events  
- Helps PO and organization adopt Agile  

> Scrum Master is **not** a traditional boss/project manager.

### 3) Developers (Development Team)

- Cross-functional people who create the Increment  
- Self-managing  
- Estimate and pull backlog items into sprint  
- Deliver “Done” product increment each sprint  

Typical team size idea: about 3–9 developers (varies by org).

---

## Scrum Artifacts

### 1) Product Backlog

Ordered list of everything needed in product (features, bugs, improvements). Owned by Product Owner.

Item form often: **User Story**

```text
As a <user>, I want <goal>, so that <benefit>.
```

### 2) Sprint Backlog

Set of Product Backlog items selected for the Sprint + plan to deliver them. Owned by Developers.

### 3) Increment

The usable product output of a Sprint that meets the **Definition of Done (DoD)**.

### Commitment terms (Scrum Guide vocabulary)

- Product Backlog → **Product Goal**  
- Sprint Backlog → **Sprint Goal**  
- Increment → **Definition of Done**  

---

## Scrum Events / Process

### 1) Sprint

Heart of Scrum. Time-box usually **1–4 weeks** (commonly 2 weeks).  
Creates a done Increment.

### 2) Sprint Planning

Plan what can be delivered in Sprint and how.  
Output: Sprint Goal + Sprint Backlog.

### 3) Daily Scrum (Daily Stand-up)

15-minute daily event for Developers to inspect progress toward Sprint Goal and adapt plan.

Classic questions (traditional format):

1. What did I do yesterday?  
2. What will I do today?  
3. Any blockers?  

### 4) Sprint Review

Inspect Increment with stakeholders; get feedback; adapt Product Backlog.

### 5) Sprint Retrospective

Team inspects itself and plans process improvements for next Sprint.

---

## Scrum Process Flow (Draw in exams)

```text
Product Backlog
      |
      v
Sprint Planning -----> Sprint Backlog
                            |
                            v
                     Sprint (1-4 weeks)
                     + Daily Scrum
                            |
                            v
                     Potentially Shippable
                     Increment
                            |
              +-------------+--------------+
              v                            v
        Sprint Review              Sprint Retrospective
              |
              v
     Update Product Backlog / next Sprint
```

---

## Definition of Done (DoD)

Shared checklist that means “complete”, e.g.:

- Code completed & reviewed  
- Unit tests passed  
- Integrated  
- Documentation updated  
- Acceptance criteria met  

Without DoD, “done” becomes ambiguous.

---

## Benefits of Scrum

1. Faster feedback  
2. Better stakeholder visibility  
3. Higher adaptability  
4. Improved team collaboration  
5. Reduced risk via incremental delivery  

## Limitations / Challenges

1. Needs experienced/committed team  
2. Unclear Product Owner hurts outcomes  
3. Hard for fixed-scope/fixed-price contracts if poorly managed  
4. Ceremonies can become mechanical without Agile mindset  

---

# Exam Practice Questions — Unit 2

## Short (2–5 marks)

1. What is Agile? Why is it used?  
2. Write Agile Manifesto values.  
3. List any six Agile principles.  
4. What is XP? List four XP practices.  
5. What is Lean software development?  
6. What is Kanban? What is WIP limit?  
7. Differentiate Scrum and Kanban.  
8. Define Scrum.  
9. Explain roles of Product Owner and Scrum Master.  
10. What is Product Backlog and Sprint Backlog?  
11. What is a Sprint?  
12. What is Daily Scrum?  
13. What is Definition of Done?  

## Long (8–12 marks)

1. Explain Agile Manifesto and principles. Compare Agile with Waterfall.  
2. Explain Agile methodologies: Scrum, XP, Lean, and Kanban.  
3. Explain Scrum process with roles, events, and artifacts (diagram).  
4. Explain Scrum roles in detail with responsibilities.  

## Assignment / Seminar Ideas

1. Create a Kanban board for your mini project.  
2. Write 10 user stories for a Library Management System.  
3. Present “Scrum in industry” case study (10–15 slides).  

---

# Quick Revision Box

- Agile = iterative + customer collaboration + respond to change  
- Manifesto = 4 values  
- Scrum roles = PO, Scrum Master, Developers  
- Events = Sprint, Planning, Daily Scrum, Review, Retro  
- Artifacts = Product Backlog, Sprint Backlog, Increment  

---

**End of Unit 2**
