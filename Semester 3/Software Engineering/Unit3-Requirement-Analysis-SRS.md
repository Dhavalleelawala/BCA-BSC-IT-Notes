# Unit 3: Requirement Analysis & SRS

**Course:** Software Engineering (006302305)  
**Hours:** 12 | **Weightage:** 20%  
**COs:** CO-2, CO-5  

---

## Learning Outcomes

- Explain requirement analysis and its importance  
- Apply fact-finding / requirement gathering techniques  
- Understand effort distribution in software projects  
- Explain SRS characteristics and contents of SRS document  

---

# 3.1 Introduction to Requirement Analysis

## What is a Requirement?

> A **requirement** is a capability, condition, or constraint that a software system must satisfy.

Types:

| Type | Meaning | Example |
|---|---|---|
| Functional | What system should do | Student can login and view marks |
| Non-functional | Quality attributes | Response time < 2 sec, secure login |
| Domain | Domain rules/constraints | Attendance eligibility = 75% |
| Interface | Interaction with other systems | Payment gateway API |

## Requirement Engineering / Analysis

> **Requirement Analysis** is the process of gathering, analyzing, documenting, validating, and managing software requirements.

### Goals

1. Understand customer needs clearly  
2. Resolve conflicts/ambiguities  
3. Document requirements completely  
4. Create baseline for design and testing  
5. Reduce rework later  

### Requirement Engineering activities (overview)

1. Inception / feasibility  
2. Elicitation (gathering)  
3. Elaboration / analysis  
4. Negotiation  
5. Specification (SRS)  
6. Validation  
7. Requirements management (changes)

---

# 3.2 Requirement Gathering Techniques & Fact Finding

## Fact Finding

> **Fact finding** means collecting facts about the current system, business processes, user needs, and problems using systematic techniques.

## Common Techniques

### 1) Interviews

One-to-one or group discussion with stakeholders.

| Type | Use |
|---|---|
| Structured | Fixed questions |
| Unstructured | Open discussion |
| Semi-structured | Mix |

**Pros:** Deep understanding, clarify doubts  
**Cons:** Time-consuming, interviewer bias  

### 2) Questionnaires / Surveys

Written questions distributed to many users.

**Pros:** Reach many people quickly, low cost  
**Cons:** Incomplete answers, no immediate clarification  

### 3) Observation / Job Shadowing

Analyst watches users perform actual work.

**Pros:** Finds real practices vs claimed practices  
**Cons:** Users may behave differently when observed  

### 4) Document Study / Record Review

Study existing forms, reports, manuals, files, emails, old system docs.

**Pros:** Reliable historical data  
**Cons:** Docs may be outdated  

### 5) Brainstorming

Group generates many ideas quickly.

Useful for new product features.

### 6) Prototyping

Build quick UI/model; users give feedback.

Excellent when requirements are unclear.

### 7) Workshops / JAD (Joint Application Development)

Structured meetings with stakeholders and analysts together.

### 8) Use Cases / User Stories

Capture requirements from user goal perspective (Agile).

### 9) Focus Groups

Selected users discuss needs/problems.

---

## Recording the Outcome

Gathered facts must be recorded clearly for analysis and SRS.

### Ways to record

1. Interview notes / minutes of meeting  
2. Requirement list / backlog  
3. Process narratives  
4. Use case descriptions  
5. Data dictionaries  
6. Sample forms/reports attached  
7. Models: DFD context diagrams, ER sketches, UML use cases  

### Good recording practices

- Date, stakeholder name, role  
- Clear statement of need  
- Priority (High/Medium/Low)  
- Source of requirement  
- Open issues / conflicts  
- Acceptance criteria  

### Example requirement record

```text
Req ID: FR-01
Statement: System shall allow registered students to view semester marksheet.
Source: Exam section interview (12-Jan)
Priority: High
Type: Functional
Acceptance: Student can download PDF marksheet after login.
```

---

# 3.3 Effort Distribution

> **Effort distribution** means how total project effort/time is divided among phases such as requirements, design, coding, testing, and maintenance.

### Typical approximate distribution (classic teaching view)

| Phase | Approx % Effort |
|---|---|
| Requirements / Analysis | 10–15% |
| Design | 20–25% |
| Coding | 20–25% |
| Testing | 25–35% |
| Installation & training / deployment | 5–10% |

> Maintenance often costs more than development over full life cycle (can exceed 50% of total lifetime cost). Pressman emphasizes maintenance significance.

### Why coding is not the largest part

Students often think coding = most work. In reality:

- Understanding requirements takes time  
- Design prevents costly mistakes  
- Testing consumes large effort  
- Maintenance dominates long-term cost  

### 40-20-40 Rule (classic)

Often taught as:

- 40% analysis & design  
- 20% coding  
- 40% testing  

(Exact numbers vary by project/model; use as exam-oriented guideline.)

### Agile note

Effort is distributed across sprints continuously (analysis/design/code/test happen repeatedly in increments).

---

# 3.4 Importance of Requirement Specifications

If requirements are wrong/incomplete:

1. Wrong product built  
2. Costly rework  
3. Schedule delays  
4. Customer dissatisfaction  
5. Testing becomes ineffective (no clear expected behavior)  
6. Project failure risk increases  

### Benefits of good requirement specification

- Common understanding between client & developers  
- Basis for project estimation and planning  
- Foundation for design  
- Source of test cases  
- Helps change control  
- Legal/contractual clarity  

> **Golden line:** Fixing a requirement error in later phases costs much more than fixing it early.

---

# 3.5 SRS Characteristics

> **SRS (Software Requirements Specification)** is a document that completely describes what the software will do and its constraints, without detailing how it will be implemented.

## Desired Characteristics of a Good SRS (IEEE style)

| Characteristic | Meaning |
|---|---|
| **Correct** | Every requirement is what customer really needs |
| **Complete** | All significant requirements included |
| **Consistent** | No conflicting requirements |
| **Unambiguous** | Only one interpretation |
| **Verifiable** | Can be tested/checked |
| **Modifiable** | Easy to update with controlled changes |
| **Traceable** | Each req has ID; can link to design/tests |
| **Ranked / Prioritized** | Importance/stability indicated |
| **Understandable** | Clear to stakeholders |

### Additional quality points

- Feasible / realistic  
- Necessary (no gold-plating)  
- Concise  

### Bad requirement example

```text
The system should be user-friendly and fast.
```

Problems: ambiguous, not verifiable.

### Better requirement example

```text
The system shall load the student dashboard within 3 seconds
on a broadband connection of at least 10 Mbps for 95% of requests.
```

---

# 3.6 Software Requirement Specification Document

## Purpose of SRS Document

1. Communication tool between client and developer  
2. Contractual baseline  
3. Input to design and testing  
4. Reference for validation and future maintenance  

## Typical SRS Contents / Template

### 1. Introduction
- Purpose  
- Scope  
- Definitions/acronyms  
- References  
- Overview  

### 2. Overall Description
- Product perspective  
- Product functions (summary)  
- User characteristics  
- Constraints (regulatory, hardware, standards)  
- Assumptions and dependencies  

### 3. Specific Requirements
- Functional requirements (detailed)  
- External interface requirements (UI, hardware, software, communication)  
- Non-functional requirements (performance, security, reliability, usability)  
- Database requirements (high level)  

### 4. Appendices
- Analysis models (optional)  
- Sample forms/reports  
- Glossary  

### Sample functional requirement style

```text
FR-10: Add Student
Description: Admin can add new student record.
Input: Roll No, Name, Course, Mobile
Processing: Validate unique Roll No; save to database
Output: Success message / error message
```

---

## Stakeholders in Requirements

- Customers / Clients  
- End users  
- Product Owner / Managers  
- Developers & Testers  
- Support / Operations  
- Regulatory bodies (if any)  

---

## Requirements Validation Techniques

1. Reviews / walkthroughs  
2. Prototyping feedback  
3. Test-case generation from requirements  
4. Customer sign-off  

---

# Exam Practice Questions — Unit 3

## Short (2–5 marks)

1. What is requirement analysis?  
2. Differentiate functional and non-functional requirements.  
3. What is fact finding? List four techniques.  
4. Explain interview and questionnaire methods.  
5. Why is observation useful in requirement gathering?  
6. What is effort distribution in software projects?  
7. Explain 40-20-40 rule.  
8. Why are requirement specifications important?  
9. List any six SRS characteristics.  
10. What is an SRS document?  
11. Write contents/structure of SRS.  
12. Give one example of ambiguous requirement and improve it.  

## Long (8–12 marks)

1. Explain requirement gathering/fact-finding techniques with advantages and disadvantages.  
2. Explain importance of requirements and characteristics of a good SRS.  
3. Explain SRS document structure in detail with examples of functional requirements.  
4. Explain effort distribution across SDLC phases and justify why testing/maintenance need significant effort.  

## Assignment Ideas

1. Prepare SRS (8–10 pages) for Library / Hostel / Attendance system.  
2. Conduct mock interviews and record requirements for a College ERP module.  

---

# Quick Revision Box

- Requirement Analysis = gather + analyze + document + validate needs  
- Fact finding: interview, questionnaire, observation, records, brainstorming, prototype  
- Effort: coding is not everything; testing & maintenance are huge  
- Good SRS: correct, complete, consistent, unambiguous, verifiable, traceable  
- SRS = WHAT the system should do, not detailed HOW  

---

**End of Unit 3**
