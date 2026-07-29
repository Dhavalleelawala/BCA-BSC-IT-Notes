# Unit 7: Software Quality Infrastructure Components (Introduction)

**Course:** Testing and Its Application (006396301)  
**Hours:** 10 | **Weightage:** 17%  
**COs:** CO3, CO5  

*(Introduction-level coverage as per syllabus)*

---

## Learning Outcomes

- Explain infrastructure components supporting SQA  
- Describe procedures and work instructions  
- Explain staff training and certification  
- Explain corrective and preventive actions (CAPA)  
- Explain documentation control  

---

# Why Quality Infrastructure?

Project-level testing/reviews alone are not enough.  
Organizations need **permanent support systems** that make quality repeatable across projects.

```text
Infrastructure components
= “quality highways” used by all projects
```

Syllabus focus:

1. Procedures and work instructions  
2. Staff training and certification  
3. Corrective and preventive actions  
4. Documentation control  

---

# 1. Procedures and Work Instructions

## Procedures

> A **procedure** is an approved documented method describing how a process should be performed consistently (who does what, when, in what order).

Examples:
- Requirement review procedure  
- Defect reporting procedure  
- Release procedure  
- Change-request procedure  
- Test execution & sign-off procedure  

### Characteristics of good procedures
- Clear scope and purpose  
- Defined roles/responsibilities  
- Step-by-step activities  
- Inputs/outputs  
- Related templates/forms  
- Revision history  

## Work Instructions

> **Work instructions** are more detailed, task-level guidance for performing a specific activity (more granular than procedures).

Example:
- Procedure: “Unit Testing Process”  
- Work instruction: “How to write and run JUnit tests for service classes in Project X”

### Procedure vs Work Instruction

| Point | Procedure | Work Instruction |
|---|---|---|
| Level | Process-level | Task-level detail |
| Audience | Broader roles | Specific performers |
| Detail | Medium | High |
| Example | Defect management process | How to log defect in Jira fields |

### Quality benefit
People do work the same correct way → fewer process defects → more predictable quality.

---

# 2. Staff Training and Certification

## Why training is an SQA infrastructure component

Most software defects are human-process related. Skilled people produce better quality.

### Training areas
1. Domain knowledge (banking/retail/education)  
2. Programming/testing tools (Java, Selenium)  
3. Process training (reviews, Agile, SQA procedures)  
4. Soft skills (communication, review etiquette)  
5. Security/privacy awareness  

### Training process (simple)
Need identification → plan → conduct → evaluate effectiveness → improve

### Certification
> Formal recognition that a person has demonstrated required competence.

Examples (illustrative):
- Internal tool certification (can run release independently)  
- ISTQB (software testing)  
- Vendor certifications  

### Benefits
- Uniform baseline skill  
- Reduced onboarding defects  
- Clear qualification for critical roles (e.g., who can approve release)  

### Management responsibility
Allocate time/budget for training; do not assume quality without competence.

---

# 3. Corrective and Preventive Actions (CAPA)

Defects and process failures must lead to improvement, not only local fixes.

## Corrective Action

> Action taken to eliminate the **cause of an existing** defect/nonconformity and prevent recurrence.

Example:
- Many login defects due to unclear requirement  
- Corrective action: improve requirement review checklist + add mandatory BVA test design for input fields

## Preventive Action

> Action taken to eliminate the **cause of a potential** defect/nonconformity before it occurs.

Example:
- Upcoming festival sale expected high traffic  
- Preventive action: early performance test cycle + capacity planning

### CAPA cycle (intro)

```text
Identify issue/risk
   → Analyze root cause
   → Define action
   → Implement
   → Verify effectiveness
   → Update procedures/training if needed
```

### Tools often used
- Root cause analysis (5 Whys, fishbone)  
- Defect trend charts  
- Retrospectives (Agile)  

### Quality impact
Moves organization from firefighting to learning system.

---

# 4. Documentation Control

> **Documentation control** ensures that project and quality documents are properly created, reviewed, approved, versioned, distributed, and retired so everyone uses the correct version.

## Documents typically controlled
- SRS / design docs  
- Test plans & test cases  
- Quality plans / procedures  
- User manuals  
- Review/test reports  
- Contracts / change requests  

## Key control activities
1. Unique document ID & naming  
2. Version numbering  
3. Author / reviewer / approver  
4. Effective date  
5. Access permissions  
6. Change history  
7. Obsolete document marking/removal  
8. Secure storage/backup  

### Problems without documentation control
- Teams use outdated SRS  
- Two “final” test plans conflict  
- Cannot audit what was tested for a release  
- Knowledge loss when people leave  

### Link to configuration management (intro)
Documentation control works with version control systems (Git) and baseline management for code+docs consistency.

---

# Other Infrastructure Notes (brief, for completeness)

Though not expanded in syllabus list, Galin also discusses:
- Templates and checklists  
- Configuration management  
- Quality records retention  
- Internal audits  

Mentioning them in long answers shows broader understanding.

---

# Exam Practice — Unit 7

## Short
1. What are SQA infrastructure components? Why needed?  
2. Differentiate procedure and work instruction.  
3. Why is staff training important for quality?  
4. What is certification in SQA context?  
5. Differentiate corrective and preventive action.  
6. What is documentation control? List any five activities.  
7. Give one example each of corrective and preventive action in testing projects.  

## Long
1. Explain software quality infrastructure components: procedures/work instructions, training & certification, CAPA, and documentation control.  
2. Explain how infrastructure components improve repeatability and reduce defects across projects.  

## Case question
A team repeatedly misses regression bugs after hotfixes.  
Propose CAPA + documentation/training improvements.

---

**End of Unit 7**
