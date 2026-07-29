# Unit 3: XML (Extensible Markup Language)

**Course:** Mobile Application Development – 1 (006302301)  
**Hours:** 6 | **Weightage:** 20%  
**COs covered:** CO3  

---

## Learning Outcomes

- Explain XML characteristics and uses  
- Write correct XML syntax (declaration, tags, elements)  
- Understand root element and case sensitivity  
- Explain document prolog and document element sections  
- Apply XML rules for Android layout and data files  

---

# 3.1 Characteristics and Use of XML

## Definition

> **XML (Extensible Markup Language)** is a markup language designed to store and transport data in a structured, both human-readable and machine-readable format.

It is **not** a programming language. It describes data.

## Characteristics of XML

1. **Self-descriptive** — tags describe data meaning  
2. **Extensible** — you can define your own tags  
3. **Platform independent**  
4. **Case sensitive**  
5. **Structured / hierarchical** (tree structure)  
6. **Unicode support**  
7. Separates data from presentation  
8. Can be validated against schema/DTD (advanced)

## Uses of XML

| Area | Example |
|---|---|
| Android UI | `activity_main.xml` layouts |
| Android resources | `strings.xml`, `colors.xml`, `AndroidManifest.xml` |
| Data exchange | Web services / config files |
| Documents | Office formats (internally use XML-based standards) |
| Configuration | Many tools use XML configs |

### Why XML is important in Android

Almost every Android UI screen is designed using XML layout files. Manifest and many resources are also XML.

---

# 3.2 XML Syntax

## 3.2.1 Declaration, Tags, Elements

### XML Declaration (Prolog start)

```xml
<?xml version="1.0" encoding="UTF-8"?>
```

- Optional but recommended  
- Must be first line if present  
- Specifies version and character encoding  

### Tags

Tags are enclosed in angle brackets.

| Type | Example |
|---|---|
| Start tag | `<student>` |
| End tag | `</student>` |
| Empty tag | `<br />` or `<img ... />` |

### Elements

> An **element** is start tag + content + end tag.

```xml
<name>Riya</name>
```

Elements can be nested:

```xml
<student>
    <roll>101</roll>
    <name>Riya</name>
</student>
```

### Attributes

Extra information inside start tag:

```xml
<student id="101" course="FYBCA">
    <name>Riya</name>
</student>
```

Attribute values must be in quotes.

---

## 3.2.2 Root Element and Case Sensitivity

### Root Element

> Every XML document must have **exactly one root element** that contains all other elements.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<students>
    <student>...</student>
    <student>...</student>
</students>
```

Here `<students>` is root.

### Case Sensitivity

XML is **case-sensitive**.

```xml
<Name> and <name> are DIFFERENT tags
```

Wrong:

```xml
<Name>Riya</name>   <!-- invalid -->
```

Correct:

```xml
<name>Riya</name>
```

---

# 3.3 XML Document Structure

An XML document generally has two main sections:

1. **Document Prolog Section**  
2. **Document Element Section**

```text
[ Prolog ]
[ Root Element / Document Element with nested content ]
```

---

## 3.3.1 Document Prolog Section

Appears at the **beginning**.

May include:

1. XML declaration  
2. Processing instructions (optional)  
3. Document type declaration / DTD (optional)  
4. Comments (optional)

### Example prolog pieces

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- Student data file -->
```

Comments in XML:

```xml
<!-- this is a comment -->
```

---

## 3.3.2 Document Element Section

Contains the **actual data** under one root element.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<college>
    <student>
        <roll>101</roll>
        <name>Amit</name>
        <marks>88</marks>
    </student>
    <student>
        <roll>102</roll>
        <name>Neha</name>
        <marks>91</marks>
    </student>
</college>
```

Tree view:

```text
college
 ├─ student
 │   ├─ roll
 │   ├─ name
 │   └─ marks
 └─ student
     ├─ roll
     ├─ name
     └─ marks
```

---

# 3.4 XML Declaration and Rules of Declaration

## Declaration syntax

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
```

| Part | Meaning |
|---|---|
| `version` | XML version (usually 1.0) |
| `encoding` | Character set (UTF-8 common) |
| `standalone` | Whether external DTD needed (`yes`/`no`) |

## Rules of XML Declaration

1. If used, it must be the **first line** of document  
2. No space/comment before declaration  
3. `version` is required in declaration  
4. `encoding` and `standalone` are optional  
5. Declaration is case-sensitive in keywords (`xml` lowercase in `<?xml ...?>`)  
6. Attribute values in quotes  

---

# Well-formed XML Rules (Very Important)

A document is **well-formed** if it follows XML syntax rules:

1. Exactly one root element  
2. All tags properly closed  
3. Tags properly nested (no overlapping)  
4. Case-sensitive matching start/end tags  
5. Attribute values quoted  
6. Special characters escaped when needed:

| Character | Escape |
|---|---|
| `<` | `&lt;` |
| `>` | `&gt;` |
| `&` | `&amp;` |
| `'` | `&apos;` |
| `"` | `&quot;` |

### Valid nesting

Correct:

```xml
<a><b>text</b></a>
```

Wrong:

```xml
<a><b>text</a></b>
```

---

# Android Connection (Teaching Bridge)

### Layout XML (UI)

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical">

    <TextView
        android:id="@+id/tvMsg"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Hello XML" />
</LinearLayout>
```

### strings.xml (resources)

```xml
<resources>
    <string name="app_name">MyFirstApp</string>
    <string name="hello">Hello World</string>
</resources>
```

Students should connect: **XML stores structured UI/data; Java/Kotlin reads and uses it.**

---

# Exam Practice Questions — Unit 3

## Short (2–5 marks)

1. Define XML. List any four characteristics.  
2. Write any four uses of XML.  
3. What is XML declaration? Give example.  
4. What is root element? Why is it required?  
5. Explain case sensitivity in XML with example.  
6. Differentiate start tag, end tag, and empty tag.  
7. What is document prolog section?  
8. What is document element section?  
9. List rules of XML declaration.  
10. What is well-formed XML? List four rules.  

## Long (8–12 marks)

1. Explain XML characteristics, uses, and syntax with example document.  
2. Explain structure of XML document: Prolog and Document Element sections.  
3. Explain XML declaration rules and well-formed XML rules with examples.  
4. Explain importance of XML in Android application development with layout example.  

## Practice Write XML

Create XML for 3 students with roll, name, course, marks. Mark root as `<class>`.

---

# Quick Revision Box

- XML = data description language  
- Must have one root  
- Case sensitive  
- Declaration first line if present  
- Prolog = metadata/declaration area  
- Document element = actual data tree  
- Android layouts/manifest/resources use XML heavily  

---

**End of Unit 3**
