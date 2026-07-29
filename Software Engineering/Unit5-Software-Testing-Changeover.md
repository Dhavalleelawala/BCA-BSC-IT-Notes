# Unit 5: Software Testing & Changeover

**Course:** Software Engineering (006302305)  
**Hours:** 12 | **Weightage:** 20%  
**COs:** CO-1, CO-2  

---

## Learning Outcomes

- Explain testing fundamentals and principles  
- Differentiate Black Box and White Box testing  
- Explain Unit, Integration, and System testing  
- Explain changeover and its types  

---

# 5.1 Testing Fundamentals and Principles

## What is Software Testing?

> **Software Testing** is the process of executing software with the intent of finding defects and verifying that it meets specified requirements.

Testing checks:

1. Does it do what it should? (**Verification/Validation aspects**)  
2. Does it not fail in unexpected ways?  

### Verification vs Validation (classic)

| Verification | Validation |
|---|---|
| Are we building the product **right**? | Are we building the **right** product? |
| Checks documents/design/code against specs | Checks whether user needs are satisfied |
| Reviews, walkthroughs, inspections | Testing with real/user perspective |

### Error / Defect / Failure

| Term | Meaning |
|---|---|
| Error | Human mistake |
| Defect/Bug/Fault | Flaw in software due to error |
| Failure | Incorrect behavior observed during execution |

### Objectives of Testing

1. Detect defects early  
2. Ensure requirement conformance  
3. Improve quality and reliability  
4. Reduce risk of failure in production  
5. Build confidence in the product  

---

## Testing Principles (Must Memorize)

1. **Testing shows presence of defects**, not their absence  
2. **Exhaustive testing is impossible**  
3. **Early testing** — start as early as possible  
4. **Defect clustering** — most defects often in few modules  
5. **Pesticide paradox** — same tests lose effectiveness; revise tests  
6. **Testing is context dependent** — banking ≠ game testing  
7. **Absence-of-errors fallacy** — bug-free but useless software still fails if it doesn’t meet needs  

### Test Case basics

A test case typically includes:

- Test ID  
- Description / objective  
- Preconditions  
- Steps  
- Input data  
- Expected result  
- Actual result  
- Status (Pass/Fail)  

---

# 5.2 Types of Testing

Testing can be classified by:

- Knowledge of code (Black / White / Grey)  
- Level (Unit / Integration / System / Acceptance)  
- Purpose (Smoke, Regression, Performance, Security, etc.)

Syllabus focus below.

---

## 5.2.1 Black Box & White Box Testing

### Black Box Testing

> Tests functionality **without knowing internal code structure**. Tester focuses on inputs and expected outputs.

Also called: Behavioral / Specification-based testing.

**Techniques:**

1. Equivalence Partitioning  
2. Boundary Value Analysis  
3. Decision Table Testing  
4. Use Case Testing  

**Example:** Login form — valid/invalid username-password combinations.

**Pros:** User-oriented; no need for code access  
**Cons:** May miss internal path errors; duplicate tests possible  

### White Box Testing

> Tests internal logic/structure of code. Tester knows program design and code.

Also called: Structural / Glass-box testing.

**Techniques:**

1. Statement coverage  
2. Branch/Decision coverage  
3. Path coverage  
4. Condition coverage  
5. Loop testing  

**Example:** Ensure every `if-else` branch in grade calculation executes.

**Pros:** Finds hidden logic errors; thorough for critical modules  
**Cons:** Needs programming skill; cannot guarantee missing requirements  

### Comparison

| Point | Black Box | White Box |
|---|---|---|
| Code knowledge | Not required | Required |
| Focus | Requirements/behavior | Internal logic |
| Done by | Testers / QA often | Developers / specialized testers |
| Coverage basis | Specs | Code paths |
| Example | UI functional tests | Unit path tests |

### Grey Box (brief)

Combination: partial knowledge of internals + functional testing.

---

## 5.2.2 Unit Testing

> **Unit Testing** tests individual modules/components/classes/functions in isolation.

Usually done by developers.

### Goals

1. Verify module logic  
2. Find defects early (cheapest to fix)  
3. Support safe refactoring  

### Characteristics

- Smallest testable parts  
- Often automated (JUnit, NUnit, etc.)  
- Uses stubs/drivers if dependencies exist  

```text
Driver → [Module under test] → Stub
```

- **Driver:** calls the module  
- **Stub:** simulates missing lower-level module  

---

## 5.2.3 Integration Testing

> **Integration Testing** verifies interfaces and interaction between integrated modules.

Even if units work alone, their combination may fail.

### Approaches

### 1) Big Bang Integration
All modules combined at once and tested.

**Pros:** Simple for small systems  
**Cons:** Hard to locate faults; risky for large systems  

### 2) Incremental Integration (preferred)

#### Top-Down
Higher modules first; stubs for lower modules.

#### Bottom-Up
Lower modules first; drivers for higher modules.

#### Sandwich / Hybrid
Combination of top-down and bottom-up.

### Interface errors commonly found

- Incorrect parameter passing  
- Timing/order issues  
- Mismatched data formats  

---

## 5.2.4 System Testing

> **System Testing** tests the complete integrated system against requirements (functional + non-functional).

Performed on a production-like environment.

### Includes / subtypes often discussed

1. **Functional System Testing** — end-to-end features  
2. **Performance Testing** — speed, throughput  
3. **Load / Stress Testing** — under heavy/extreme load  
4. **Security Testing** — unauthorized access, vulnerabilities  
5. **Usability Testing** — ease of use  
6. **Compatibility Testing** — OS/browser/devices  
7. **Recovery Testing** — crash recovery  
8. **Regression Testing** — old features still work after changes  

### Acceptance Testing (related, often asked)

Done by customer/end users before final acceptance.

- Alpha testing (at developer site)  
- Beta testing (at user sites)  

---

# Testing Levels Pyramid (Revision View)

```text
            /\
           /  \      Acceptance
          /----\
         /      \    System
        /--------\
       /          \  Integration
      /------------\
     /              \ Unit
    /________________\
```

Many unit tests, fewer high-level tests.

---

# 5.3 Introduction to Changeover

## What is Changeover?

> **Changeover** (conversion / cutover) is the process of moving from an old system to a newly developed system and making the new system operational.

It includes:

- Data migration  
- User training  
- Going live  
- Support after launch  

### Why changeover needs planning

1. Business continuity risk  
2. Data loss risk  
3. User resistance  
4. Parallel running costs  
5. Rollback needs if failure occurs  

---

## 5.3.1 Types of Changeover

### 1) Direct Changeover (Big Bang)

Old system stopped; new system started immediately.

```text
Old System ----X
New System -------->
```

**Pros:** Fast, low parallel cost  
**Cons:** High risk; if new system fails, operations suffer  

Best for: small systems / low-risk environments / when old system cannot run parallel.

---

### 2) Parallel Changeover

Old and new systems run together for some time; outputs compared; then old stopped.

```text
Old System ------------>
New System ------------>
                 (compare results)
```

**Pros:** Very safe; easy to verify correctness  
**Cons:** Expensive; double work for users  

Best for: critical systems (banking, exams, payroll).

---

### 3) Pilot Changeover

New system introduced for one department/branch/location first; then rolled out widely.

```text
Pilot site: New system
Other sites: Old system  → later migrate
```

**Pros:** Risk limited to pilot area; lessons learned before full rollout  
**Cons:** Integration issues between pilot and non-pilot units possible  

---

### 4) Phased / Gradual Changeover

System implemented module-by-module or phase-by-phase.

```text
Phase1: Admission module
Phase2: Exam module
Phase3: Fees module
```

**Pros:** Controlled risk; users adapt gradually  
**Cons:** Longer overall transition; temporary interfaces between old/new parts  

---

### Comparison Table (Exam Favorite)

| Type | Risk | Cost | Speed | Best use |
|---|---|---|---|---|
| Direct | High | Low | Fast | Small/low risk |
| Parallel | Low | High | Medium | Critical systems |
| Pilot | Medium-Low | Medium | Medium | Multi-branch orgs |
| Phased | Medium-Low | Medium | Slower | Large modular systems |

---

# Exam Practice Questions — Unit 5

## Short (2–5 marks)

1. Define software testing.  
2. Differentiate verification and validation.  
3. Differentiate error, defect, and failure.  
4. List any five testing principles.  
5. Differentiate Black Box and White Box testing.  
6. What is Unit Testing? What are stubs and drivers?  
7. What is Integration Testing? List approaches.  
8. What is System Testing? Name any four types.  
9. What is Regression Testing?  
10. What is changeover?  
11. Explain direct and parallel changeover.  
12. Differentiate pilot and phased changeover.  

## Long (8–12 marks)

1. Explain testing fundamentals and principles in detail.  
2. Explain Black Box and White Box testing with techniques, advantages, and differences.  
3. Explain Unit, Integration, and System testing with suitable diagrams/examples.  
4. Explain changeover and compare its types with advantages and disadvantages.  

## Assignment / Case Ideas

1. Write 10 test cases for Login + Fee Payment modules.  
2. Choose changeover type for College ERP deployment and justify.  
3. Seminar: “Why production bugs still occur after testing.”  

---

# Quick Revision Box

- Testing finds defects; cannot prove zero defects  
- Black box = behavior; White box = code logic  
- Unit → Integration → System → Acceptance  
- Changeover types: Direct, Parallel, Pilot, Phased  
- Critical systems prefer Parallel/Pilot/Phased over Direct  

---

**End of Unit 5**
