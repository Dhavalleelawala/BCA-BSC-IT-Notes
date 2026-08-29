# Unit 5: SQA in Project Life Cycle & Testing Strategies

**Course:** Testing and Its Application (006396301)  
**Hours:** 9 | **Weightage:** 15%  
**COs:** CO1, CO3  

---

## Learning Outcomes

- Integrate quality activities across SDLC  
- Explain reviews as SQA tools  
- Explain software testing strategies  
- Apply Black Box and White Box testing concepts  

---

# 1. Integrating Quality Activities in the Project Life Cycle

Quality is not only a final testing phase.

```text
Requirements → Design → Coding → Testing → Deployment → Maintenance
    |            |         |         |           |            |
 reviews      reviews   reviews/  planned     acceptance   maintenance
 inspections  Fagan/    unit tests testing    testing      quality
              peer      static
              reviews   analysis
```

### Quality activities by phase

| Phase | Quality activities |
|---|---|
| Requirements | Reviews, prototyping validation, requirement testability check |
| Design | Design reviews, checklist, traceability to requirements |
| Coding | Coding standards, code review, static analysis, unit tests |
| Testing | Integration/system/acceptance tests, defect tracking |
| Deployment | Installation checks, smoke tests |
| Maintenance | Regression tests, change impact analysis |

### Shift-left idea
Find defects earlier → cheaper fixes → better SQA effectiveness.

---

# 2. Reviews

> A **review** is a formal/informal examination of software work products (SRS, design, code, test plan) to find defects and improve quality.

## Types of reviews

### 1) Formal Technical Reviews / Formal Design Reviews
Planned meetings with roles (author, moderator, reviewers, recorder), checklists, and documented outcomes.

### 2) Peer Reviews / Walkthroughs
Author presents product; peers ask questions and find issues.

### 3) Inspections (Fagan-style concept)
More formal defect-detection process with preparation and metrics.

### Benefits of reviews
1. Detect defects before testing  
2. Knowledge sharing  
3. Improve standards compliance  
4. Reduce downstream cost  

### Review vs Testing
- Review: static (no execution)  
- Testing: dynamic (execution)

Both are complementary SQA components.

---

# 3. Software Testing — Strategies

> A **test strategy** defines the approach, levels, types, and organization of testing for a project.

## Strategic questions
- What to test?  
- How much to test?  
- Which levels (unit/integration/system/acceptance)?  
- Manual vs automated?  
- Risk-based priorities?  

## Common strategic models

### A) Bottom-up / Top-down testing related to integration
- Bottom-up: test lower modules first (drivers needed)  
- Top-down: top modules first (stubs needed)  

### B) Incremental testing strategy
Test as modules are integrated gradually (preferred over big-bang for large systems).

### C) Risk-based testing
More testing effort on high-risk / high-business-impact features.

### D) Agile testing strategy
Continuous testing each sprint; automation of regression suite; collaborative “whole team” quality.

---

# Testing Levels (Strategy backbone)

1. **Unit Testing** — module/function level  
2. **Integration Testing** — interfaces between modules  
3. **System Testing** — complete system vs requirements  
4. **Acceptance Testing** — customer validation (Alpha/Beta)

```text
Unit → Integration → System → Acceptance
```

---

# 5.2 Black Box Testing

> Tests external behavior without knowledge of internal code.

### Focus
Inputs → Outputs / expected behavior from specifications.

### Techniques
1. **Equivalence Partitioning** — divide inputs into valid/invalid classes  
2. **Boundary Value Analysis (BVA)** — test edges (min, min+1, max-1, max)  
3. **Decision Table Testing** — combinations of conditions  
4. **State Transition Testing** — for stateful systems  
5. **Use Case / User Scenario Testing**  
6. **Error Guessing** — based on experience  

### Example (Age field 18–60)
- Equivalence: <18 invalid, 18–60 valid, >60 invalid  
- BVA: 17, 18, 19, 59, 60, 61  

### Pros
User-oriented; good for missing functionality detection relative to specs.  
### Cons
Cannot guarantee all internal paths tested.

---

# White Box Testing

> Tests internal structure/logic with code knowledge.

### Techniques
1. Statement coverage  
2. Branch / decision coverage  
3. Condition coverage  
4. Path coverage  
5. Loop testing  

### Pros
Finds logical/hidden errors; improves code robustness.  
### Cons
Needs programming skill; may miss omitted requirements.

---

# Black Box vs White Box

| Point | Black Box | White Box |
|---|---|---|
| Code access | No | Yes |
| Basis | Requirements/specs | Code structure |
| Tester skill | Domain + analysis | Programming + logic |
| Best at | Missing functions, UI/business rules | Logic/path defects |
| Typical stage | System/acceptance too | Unit/integration heavily |

### Grey Box
Partial internal knowledge + behavioral testing.

---

# Exam Practice — Unit 5

## Short
1. How are quality activities integrated into SDLC?  
2. What is a review? List types.  
3. Differentiate review and testing.  
4. What is a test strategy?  
5. List testing levels.  
6. Explain equivalence partitioning and BVA.  
7. Differentiate black box and white box testing.  

## Long
1. Explain integration of SQA activities across project life cycle with reviews and testing.  
2. Explain software testing strategies and levels.  
3. Explain black box & white box techniques with examples.  

## Application
Prepare black-box test ideas for Login module and white-box coverage goals for an `if-else` grade calculator.

---

**End of Unit 5**
