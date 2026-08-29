# Unit 2: Software Process Models

**Course:** Testing and Its Application (006396301)  
**Hours:** 7 | **Weightage:** 11%  
**COs:** CO3, CO5  

---

## Learning Outcomes

- Explain major SDLC/process models  
- Compare Waterfall, Prototype, Incremental, Spiral, Agile  
- Relate where testing fits in each model  

---

# What is a Software Process Model?

> A **process model** is a structured framework describing stages/activities used to build software (requirements → maintenance).

Also called SDLC models (Software Development Life Cycle).

Common activities across models:

1. Requirements  
2. Design  
3. Implementation/Coding  
4. Testing  
5. Deployment  
6. Maintenance  

---

# 1. Waterfall Model

Sequential model: each phase finishes before next begins.

```text
Requirements → Design → Coding → Testing → Deployment → Maintenance
```

### Features
- Simple, document-driven  
- Clear milestones  
- Testing mainly after coding (late)

### Pros
- Easy to understand/manage for stable requirements  
- Good for small/clear projects  

### Cons
- Late testing → costly defect fixes  
- Poor handling of requirement changes  
- Working software late  

### Testing relevance
Test planning can start early, but major execution is late → high risk.

---

# 2. Prototype Model

Build a working prototype quickly → user feedback → refine → final product.

```text
Requirements → Quick Design → Prototype → User Evaluation
        ↑______________________|
                 → Full Design/Code/Test/Deploy
```

### Types (brief)
- Throwaway prototype  
- Evolutionary prototype  

### Pros
- Clarifies unclear requirements  
- Early user involvement  

### Cons
- Prototype may be mistaken as final product  
- Management of changes needed  

### Testing relevance
Users validate prototype early; reduces requirement defects before full build.

---

# 3. Incremental Model

Product developed and delivered in increments/versions.

```text
Increment1 (core) → Increment2 → Increment3 → ...
Each increment: analyze-design-code-test
```

### Pros
- Early partial delivery  
- Feedback after each increment  
- Easier risk management  

### Cons
- Needs good planning of increments  
- Total cost may rise if poorly managed  

### Testing relevance
Each increment is tested; regression testing becomes important across increments.

---

# 4. Spiral Model (Boehm)

Risk-driven evolutionary model with cycles (spirals).

Each loop includes:

1. Determine objectives  
2. Identify/resolve risks  
3. Development & testing  
4. Plan next iteration  

```text
Planning → Risk Analysis → Engineering → Evaluation → (repeat)
```

### Pros
- Strong risk handling  
- Good for large, high-risk projects  

### Cons
- Complex/costly  
- Needs risk expertise  

### Testing relevance
Risk analysis guides what/how much to test; prototypes and validations occur every cycle.

---

# 5. Agile Model

Iterative incremental approach with frequent working software and customer collaboration.

Examples: Scrum, XP, Kanban.

### Agile Manifesto (short)
- Individuals & interactions  
- Working software  
- Customer collaboration  
- Responding to change  

### Pros
- Fast feedback  
- Welcomes change  
- Continuous testing culture  

### Cons
- Needs experienced/collaborative team  
- Documentation may be lighter (must still be adequate)

### Testing relevance (very important for this course)
- Testing continuous in each sprint  
- Automation highly valued  
- Testers collaborate with developers daily  
- Definition of Done includes tests passed  

---

# Comparison Table (Exam Favorite)

| Model | Approach | Change handling | Testing timing | Best for |
|---|---|---|---|---|
| Waterfall | Sequential | Difficult | Late | Stable requirements |
| Prototype | Feedback-based | Good for unclear needs | Early validation | Unclear UI/requirements |
| Incremental | Part-by-part | Medium-Good | Per increment + regression | Staged delivery |
| Spiral | Risk-driven | Good | Each cycle | Large/high risk |
| Agile | Iterative short cycles | Excellent | Continuous | Dynamic products |

---

# Where Defects Are Introduced vs Detected

```text
Introduced early (requirements/design) often detected late (testing)
→ Cost increases heavily
```

Good models + SQA push defect detection earlier (reviews, continuous testing).

---

# Exam Practice — Unit 2

## Short
1. What is a process model?  
2. Explain Waterfall advantages/disadvantages.  
3. What is prototype model?  
4. Differentiate incremental and spiral.  
5. Why is Agile preferred for changing requirements?  
6. Where does testing fit in Waterfall vs Agile?  

## Long
1. Explain Waterfall, Prototype, Incremental, Spiral, and Agile with diagrams and comparison.  
2. Discuss impact of process models on software testing strategy.  

---

**End of Unit 2**
