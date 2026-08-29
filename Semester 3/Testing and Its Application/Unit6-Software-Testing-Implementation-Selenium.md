# Unit 6: Software Testing — Implementation (incl. Automation & Selenium)

**Course:** Testing and Its Application (006396301)  
**Hours:** 9 | **Weightage:** 15%  
**COs:** CO1, CO2, CO3, CO4  

---

## Learning Outcomes

- Explain the testing process and testing life cycle  
- Design test cases and a basic test plan  
- Understand automated testing and Selenium WebDriver basics  
- Explain quality assurance for maintenance and external participants  
- Explain CASE tools’ effect on software quality  

---

# 1. The Testing Process

Typical process steps:

1. **Test planning** — scope, strategy, resources, schedule  
2. **Test design** — test scenarios/cases/data  
3. **Test environment setup** — hardware, software, test data, tools  
4. **Test execution** — run cases, log results  
5. **Defect reporting & tracking**  
6. **Re-testing & regression testing**  
7. **Test closure** — summary report, lessons learned  

### Entry criteria examples
- Requirements baseline available  
- Test environment ready  
- Builds deployed  

### Exit criteria examples
- Planned cases executed  
- Critical defects closed  
- Coverage goals met  
- Sign-off obtained  

---

# 2. Test Case Design

> A **test case** is a documented set of preconditions, steps, inputs, and expected results used to verify a requirement.

## Test Case Template

| Field | Example |
|---|---|
| Test Case ID | TC_LOGIN_01 |
| Module | Login |
| Title | Valid login |
| Priority | High |
| Preconditions | User registered; app open |
| Steps | 1. Enter valid username 2. Enter valid password 3. Click Login |
| Test Data | user=riya@mail.com / pass=Admin@123 |
| Expected Result | Navigate to dashboard; welcome message shown |
| Actual Result | (after execution) |
| Status | Pass/Fail |

### Good test case properties
- Traceable to requirement  
- Clear & unambiguous  
- Independent as much as possible  
- Repeatable  
- Includes positive and negative cases  

### Test Scenario vs Test Case
- Scenario: “Check login functionality” (what)  
- Cases: multiple detailed variations (how)

---

# 3. Test Plan (CO2)

> A **Test Plan** describes scope, approach, resources, and schedule of intended testing activities.

## Sample contents
1. Introduction / objectives  
2. Scope (in-scope / out-of-scope)  
3. Test items  
4. Features to be tested  
5. Testing strategy & levels  
6. Test deliverables  
7. Environment needs  
8. Roles & responsibilities  
9. Schedule  
10. Risks & mitigation  
11. Entry/exit criteria  
12. Approval  

---

# 4. Automated Testing

> **Test automation** uses software tools to execute tests, compare actual vs expected results, and report outcomes with minimal manual effort.

## Why automate?
1. Faster regression  
2. Repeatability  
3. Cost saving long-term for frequent releases  
4. Cross-browser consistency checks  
5. Supports Agile/DevOps continuous testing  

## What to automate first?
- Stable regression suites  
- Repetitive data-driven tests  
- Smoke/sanity packs  
- Cross-browser checks  

## What not to automate first?
- Frequently changing UI  
- One-time tests  
- Exploratory testing  
- Usability subjective checks  

---

# 5. Selenium WebDriver (Focus for CO4)

> **Selenium WebDriver** is an open-source tool/API for automating web browsers to test web applications.

## Selenium suite overview
- Selenium IDE (record/playback)  
- WebDriver (main programming interface)  
- Selenium Grid (parallel/distributed)

## Why WebDriver?
- Supports multiple browsers (Chrome, Firefox, Edge...)  
- Works with Java/Python/C#... (Java common in this course)  
- Good for functional UI automation  

## Basic WebDriver flow (Java idea)

```java
WebDriver driver = new ChromeDriver();
driver.get("https://example.com/login");
driver.findElement(By.id("username")).sendKeys("riya");
driver.findElement(By.id("password")).sendKeys("Admin@123");
driver.findElement(By.id("btnLogin")).click();
// assert dashboard visible
driver.quit();
```

## Common WebDriver commands/actions
| Command/concept | Use |
|---|---|
| `get(url)` | Open URL |
| `findElement` | Locate element |
| `sendKeys` | Type text |
| `click` | Click element |
| `getText` | Read text |
| `getTitle` | Page title |
| Locators | id, name, xpath, cssSelector, className, linkText |
| Waits | implicit/explicit waits |
| Assertions | validate expected outcomes (via TestNG/JUnit) |

## Simple locator examples
- `By.id("username")`  
- `By.name("password")`  
- `By.xpath("//button[@type='submit']")`  
- `By.cssSelector("#btnLogin")`  

## Automation test script structure
1. Setup driver  
2. Navigate  
3. Perform steps  
4. Check expected result  
5. Close browser  

### Limitations of Selenium
- Web UI focused (not desktop/native mobile directly)  
- Needs programming skill  
- Maintenance needed when UI changes  
- Not a complete performance tool (use JMeter etc. for load)

---

# 6. Testing Life Cycle (STLC)

> **STLC** is a sequence of testing activities from planning to closure, parallel to development life cycle.

Phases:

1. Requirement analysis (testability)  
2. Test planning  
3. Test case development  
4. Environment setup  
5. Test execution  
6. Test cycle closure  

Each phase has entry/exit criteria and deliverables.

---

# 7. Software Quality Implementation (practical view)

Implementing quality means executing the quality plan:

- Conduct planned reviews  
- Execute test cycles  
- Log/track defects (severity, status)  
- Enforce coding/documentation standards  
- Collect metrics and act on them  
- Release only after exit criteria met  

### Defect life cycle (brief)
New → Assigned → Open → Fixed → Retest → Closed (or Reopen)

---

# 8. Assuring Quality of Software Maintenance Components

Maintenance types:

1. Corrective (fix faults)  
2. Adaptive (environment changes)  
3. Perfective (improvements)  
4. Preventive (reduce future faults)

### Maintenance SQA activities
- Impact analysis before change  
- Code/design reviews for patches  
- Regression testing mandatory  
- Update documentation  
- Control versions/releases  
- Monitor post-release defects  

Most lifetime cost is in maintenance → quality here is critical.

---

# 9. Assuring Quality of External Participants’ Contributions

External participants: subcontractors, freelancers, COTS vendors, open-source components, outsourced teams.

### Risks
- Hidden defects  
- Unclear ownership  
- Integration failures  
- Security/IP issues  

### Assurance methods
1. Contractual quality clauses  
2. Review of supplier processes/certificates  
3. Acceptance testing of delivered components  
4. Code escrow / documentation requirements  
5. Continuous integration tests for third-party updates  
6. Security checks for external libraries  

---

# 10. CASE Tools and Their Effect on Software Quality

> **CASE (Computer-Aided Software Engineering) tools** support SE activities: modeling, coding assistance, testing, CM, project management.

Examples by category:
- Requirements tools  
- UML modeling tools  
- IDEs / debuggers  
- Test automation (Selenium, JUnit)  
- Defect tracking (Jira)  
- CI tools  

### Effects on quality
**Positive**
- Standardization  
- Faster detection of inconsistencies  
- Better traceability  
- Automation reduces human error in regression  
- Improved documentation/control  

**Limitations**
- Tool cost/learning curve  
- Over-reliance without process maturity  
- Bad data in → bad reports out  

---

# Exam Practice — Unit 6

## Short
1. List steps of testing process.  
2. What is a test case? Write template fields.  
3. What is a test plan? List contents.  
4. What is automated testing? Pros?  
5. What is Selenium WebDriver?  
6. Write any five WebDriver methods/commands.  
7. What is STLC?  
8. How do you assure maintenance quality?  
9. How to assure external participant quality?  
10. What are CASE tools? Effect on quality?  

## Long
1. Explain testing process, STLC, test plan, and test case design with examples.  
2. Explain automated testing and Selenium WebDriver with sample script/commands.  
3. Explain maintenance SQA, external participants’ assurance, and CASE tools’ impact.  

## Application (CO1/CO2/CO4)
For an Online Shopping Login + Add-to-Cart module:
- Write a mini test plan  
- Write 8 test cases  
- Identify which cases to automate in Selenium and why  

---

**End of Unit 6**
