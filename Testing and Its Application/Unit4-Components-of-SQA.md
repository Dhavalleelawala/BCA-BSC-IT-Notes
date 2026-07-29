# Unit 4: Components of SQA (Overview & Pre-project Components)

**Course:** Testing and Its Application (006396301)  
**Hours:** 7 | **Weightage:** 11%  
**COs:** CO2, CO3  

*(Based on Galin’s SQA system component architecture)*

---

## Learning Outcomes

- Explain overview of SQA system components  
- Describe pre-project quality components  
- Explain contract review and development/quality plans  

---

# 1. Components of the SQA System — Overview

Galin organizes SQA into major component groups:

```text
                    SQA System
                         |
 ----------------------------------------------------------------
 |              |              |              |                 |
Pre-project   Project life   Infrastructure  Software         Management
components    cycle SQA      components      quality          of SQA
              (reviews,      (procedures,    metrics &        (control,
               testing...)    training...)    costs            standards)
```

### Main component groups (exam list)

1. **Pre-project components**  
   - Contract review  
   - Development and quality plans  

2. **Project life cycle components**  
   - Reviews  
   - Formal design reviews  
   - Peer reviews  
   - Software testing  
   - Maintenance quality assurance  
   - Assurance of external participants’ contributions  

3. **Infrastructure components**  
   - Procedures & work instructions  
   - Templates/forms  
   - Staff training & certification  
   - Preventive & corrective actions  
   - Configuration/documentation control  
   - CASE tools (support)  

4. **Software quality management**  
   - Project progress control  
   - Software quality metrics  
   - Quality costs  

5. **SQA standards / organization / management**  
   - Standards (ISO, CMMI-related concepts as taught)  
   - Management involvement  

> This unit focuses on overview + **pre-project** parts. Later units cover lifecycle testing, infrastructure, metrics.

---

# 2. Pre-project Software Quality Components

Before coding starts, quality risks must be controlled.

Two key pre-project components:

1. **Contract Review**  
2. **Development and Quality Plans**  

---

# 4.1 Contract Review

## What is Contract Review?

> **Contract review** is a formal examination of the project proposal/contract documents to ensure requirements, risks, estimates, and commitments are realistic and clear before agreement/sign-off.

Applies to:

- Customer contracts  
- Internal project authorizations  
- Subcontractor agreements  

## Objectives of Contract Review

1. Clarify customer requirements  
2. Identify unclear/missing requirements  
3. Assess technical feasibility  
4. Assess schedule/budget feasibility  
5. Identify risks and legal obligations  
6. Ensure organization can meet commitments  
7. Prevent “winning a project that will fail”  

## Typical issues found in contract review

- Ambiguous scope  
- Unrealistic deadlines  
- Missing acceptance criteria  
- Unclear maintenance/warranty terms  
- Underestimated staffing needs  
- Vague penalty clauses  
- Undefined change-control process  

## Contract Review participants

- Sales / marketing  
- Project manager  
- Technical leads  
- SQA representative  
- Legal/finance (as needed)

## Outcomes

- Go / No-Go recommendation  
- List of risks & clarifications needed  
- Revised estimates  
- Conditions to include in contract  

### Why important for quality?
Many quality failures begin with **bad commitments** (over-promise). Contract review is defect prevention at the earliest point.

---

# 4.2 Development and Quality Plans

After project approval, planning documents guide controlled execution.

## A) Development Plan

> Describes **how** the software will be developed.

Typical contents:

1. Project scope/objectives  
2. Deliverables & milestones  
3. Process model selected (Waterfall/Agile etc.)  
4. Work Breakdown Structure (WBS)  
5. Schedule (Gantt/timeline)  
6. Resource plan (people, hardware, software)  
7. Risk management plan  
8. Interfaces with customers/subcontractors  
9. Progress monitoring method  

## B) Quality Plan (Software Quality Assurance Plan)

> Describes **what quality activities** will be performed, when, by whom, and to what standards.

Typical contents (map to IEEE SQAP ideas / Galin teaching):

1. Purpose & scope of quality plan  
2. Quality objectives  
3. Reference documents/standards  
4. Management organization & responsibilities (PM, developers, SQA)  
5. Reviews planned (which products, when)  
6. Testing strategy & levels  
7. Test environment/tools (incl. automation tools like Selenium if web app)  
8. Configuration/documentation control approach  
9. Training needs  
10. Metrics to be collected  
11. Supplier/subcontractor quality controls  
12. Problem reporting & corrective action process  
13. Acceptance criteria  

### Development Plan vs Quality Plan

| Development Plan | Quality Plan |
|---|---|
| How to build product | How to assure quality |
| Schedule, resources, tasks | Reviews, tests, standards, metrics |
| Focus: delivery | Focus: conformance & confidence |

Both must be consistent (quality activities need time/resources in schedule).

---

# Relationship to Test Plan (CO2 bridge)

A **Test Plan** is often derived from / aligned with the Quality Plan.

Test plan typically includes:

- Test items/scope  
- Features to be tested / not tested  
- Test strategy (levels, types)  
- Entry/exit criteria  
- Schedule & resources  
- Roles & responsibilities  
- Risks & contingencies  
- Deliverables (test cases, reports)

Students should be able to draft a basic test plan for a sample app (login, search, payment, etc.).

---

# Exam Practice — Unit 4

## Short
1. List major components of an SQA system.  
2. What are pre-project SQA components?  
3. Define contract review.  
4. List objectives of contract review.  
5. What is a development plan?  
6. What is a quality plan?  
7. Differentiate development plan and quality plan.  
8. List contents of a software test plan.  

## Long
1. Explain SQA system components overview.  
2. Explain contract review process, participants, and importance.  
3. Explain development and quality plans with contents and relationship to testing.  

---

**End of Unit 4**
