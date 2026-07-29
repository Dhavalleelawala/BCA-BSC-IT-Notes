# Unit 8: Software Quality Metrics & Cost of Quality

**Course:** Testing and Its Application (006396301)  
**Hours:** 5 | **Weightage:** 9%  
**COs:** CO3, CO4  

---

## Learning Outcomes

- Define software quality metrics and their uses  
- List common product/process metrics relevant to testing  
- Explain Cost of Quality (CoQ) categories  
- Interpret metrics for quality improvement decisions  

---

# 1. Software Quality Metrics

## Definition

> A **software quality metric** is a quantitative measure of a software attribute that helps assess quality, process effectiveness, or project status.

```text
Metric = measurable indicator
Measurement → Analysis → Decision → Improvement
```

## Why metrics?
1. Track quality objectively  
2. Compare releases/projects  
3. Identify weak modules (defect clustering)  
4. Judge testing effectiveness  
5. Support management decisions  
6. Demonstrate improvement  

## Desirable properties of metrics
- Meaningful  
- Collectable at reasonable cost  
- Controllable / actionable  
- Independent of observer bias as much as possible  

---

# 2. Categories of Metrics

## A) Product Metrics
Measure the software product.

Examples:
- Defect density = Defects / Size (KLOC or FP)  
- Number of open critical defects  
- Reliability measures (failure rate, MTBF concepts)  
- Complexity (cyclomatic complexity)  
- Customer-reported defects after release  

## B) Process Metrics
Measure effectiveness of process/SQA activities.

Examples:
- Review effectiveness = defects found in reviews / total defects  
- Test case productivity = cases prepared / day  
- Defect removal efficiency (DRE)  
- Percentage automation coverage  
- Average defect fix time  

## C) Project Metrics
Schedule/effort/size related (support quality management).

Examples:
- Effort variance  
- Schedule variance  
- Requirement change count  

---

# 3. Important Testing / SQA Metrics (Exam set)

### 1) Defect Density
```text
Defect Density = Total Defects / Size
```
Size may be KLOC (thousand lines of code) or Function Points.

### 2) Defect Removal Efficiency (DRE)
```text
DRE = E / (E + D)
```
- E = defects found before delivery  
- D = defects found after delivery  

Higher DRE → better pre-release quality control.

### 3) Test Coverage
```text
Requirement coverage = requirements mapped to tests / total requirements
Code coverage = executed statements/branches / total
```

### 4) Test Execution Progress
```text
% Executed = executed cases / planned cases
% Passed = passed / executed
```

### 5) Defect Severity Distribution
Critical / Major / Minor / Cosmetic counts — helps release readiness judgment.

### 6) Mean Time To Repair (MTTR) / Fix cycle time
Average time from defect open to closed.

---

# 4. Using Metrics Carefully (warnings)

1. Don’t use metrics to punish individuals blindly  
2. Metrics can be gamed if poorly chosen  
3. Combine multiple metrics + qualitative review  
4. Context matters (embedded safety-critical ≠ mobile game)  

---

# 5. Cost of Quality (CoQ)

## Definition

> **Cost of Quality** is the total cost incurred to prevent defects, detect defects, and failures due to defects (internal/external).

CoQ helps management see that **poor quality is expensive** and investment in prevention/appraisal can reduce failure costs.

## Categories of Cost of Quality

### A) Prevention Costs
Costs to **avoid** defects before they occur.

Examples:
- Training  
- Process definition  
- Quality planning  
- Tool setup for static analysis  
- Requirement workshops  
- Coding standards creation  

### B) Appraisal Costs
Costs to **find** defects (evaluate product).

Examples:
- Reviews/inspections  
- Writing & executing test cases  
- Test environment setup  
- Audits  
- Automation script development (as appraisal support)

### C) Internal Failure Costs
Costs of defects found **before** delivery to customer.

Examples:
- Rework/bug fixing before release  
- Re-testing  
- Scrap of wrong builds  
- Delays due to failed internal QA  

### D) External Failure Costs
Costs of defects found **after** delivery.

Examples:
- Customer support  
- Warranty/patches  
- Refunds/penalties  
- Brand reputation loss  
- Emergency hotfixes  
- Legal/compliance issues  

```text
CoQ = Prevention + Appraisal + Internal Failure + External Failure
```

---

# 6. Quality Economics Insight (very important)

```text
Spend more on Prevention + Appraisal
        ↓
Internal/External Failure costs usually drop
        ↓
Total Cost of Quality often reduces
```

Late defects (especially external failures) are typically the most expensive.

### Example narrative for exams
If a company cuts testing to save money, external failures rise (support calls, patches), total cost becomes higher than money “saved”.

---

# 7. Linking Metrics and CoQ to Selenium/Automation

Automation investment = mostly prevention/appraisal cost initially.  
Benefit = reduced regression effort + fewer escaped defects → lower failure costs over releases.

Metrics to justify automation:
- Regression time before vs after automation  
- Escaped defect trend  
- Release frequency improvement  

---

# Exam Practice — Unit 8

## Short
1. Define software quality metric.  
2. List any four product and four process metrics.  
3. What is defect density?  
4. What is defect removal efficiency?  
5. Define Cost of Quality.  
6. List four CoQ categories with two examples each.  
7. Why can increasing prevention cost reduce total CoQ?  

## Long
1. Explain software quality metrics with examples and uses in testing projects.  
2. Explain Cost of Quality categories with examples and discuss quality economics.  

## Numerical practice
If pre-release defects=80 and post-release=20, find DRE.  
`DRE = 80/(80+20)=0.8 = 80%`

---

# Quick Revision Box

- Metrics make quality measurable  
- DRE & defect density are must-know  
- CoQ = Prevention + Appraisal + Internal Failure + External Failure  
- Prevention is cheaper than external failure  

---

**End of Unit 8**
