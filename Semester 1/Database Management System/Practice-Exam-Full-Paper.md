# Practice Exam — Database Management System

**Course Code:** 006301109  
**Course Name:** Database Management System  
**Semester:** 1st Sem | Major  
**Practice for:** MSE / SEE  

**Time:** 2–3 Hours (as per college pattern)  
**Max Marks:** 25 Theory practice (SEE Th is 25 in scheme) — scale as needed  

---

# SECTION A — Remember / Understand

### Q.1 Answer any FIVE: (2 × 5 = 10)

1. Workbook vs Worksheet.  
2. What is Freeze Panes?  
3. What is CSV?  
4. Define Database and DBMS.  
5. Logical vs Physical data independence.  
6. Define Primary key and Foreign key.  
7. What is Normalization?  
8. Difference between DROP and TRUNCATE.  

### Q.2 Answer any THREE: (3 × 3 = 9)

1. Difference among Column, Bar, and Line charts.  
2. Explain SUMIF and PMT with examples.  
3. Explain 1-tier, 2-tier, 3-tier architecture.  
4. Strong entity vs Weak entity.  
5. Explain ANY three aggregate and three scalar SQL functions.  

---

# SECTION B — Apply

### Q.3 Do any THREE: (4 × 3 = 12) *(for extended practice; trim for 25-mark paper)*

1. Write spreadsheet formulas for Average, Max, Min, and Pass/Fail using IF.  
2. Draw ER diagram for Student–Course–Enroll (M:N).  
3. Normalize the following to 3NF (faculty will give sample redundant table).  
4. Write SQL DDL to create `student(student_id, name, course, marks)` with constraints.  
5. Write SQL queries: WHERE + LIKE + BETWEEN + ORDER BY + GROUP BY.  

### Suggested 25-mark compact paper

| Q | Marks |
|---|---|
| Q.1 any 4 of 6 short (2 each) | 8 |
| Q.2 any 2 of 4 (3 each) | 6 |
| Q.3 any 2 programs/ER/SQL (4 each) | 8 |
| Q.4 one long (normalization OR architecture OR views/constraints) | 3 |
| **Total** | **25** |

---

# SECTION C — Analyse / Create

### Q.4 Answer any ONE: (5–8 marks practice)

1. Explain insertion, update, deletion anomalies with example. Explain 1NF, 2NF, 3NF.  
2. Explain types of keys with examples.  
3. Create view vs table comparison; write CREATE/DROP VIEW.  
4. Explain constraints including ON DELETE CASCADE.  

---

# PRACTICAL SPOT TEST (Sample — 25 marks combined with CA practical)

| Task | Marks |
|---|---|
| Create sheet + formulas (SUM/AVERAGE/IF) + chart | 8 |
| Save CSV + header/footer or freeze panes | 4 |
| SQL CREATE + INSERT + SELECT with WHERE/LIKE | 8 |
| Aggregate functions OR sequence OR view | 5 |

---

# VIVA Sample

1. What is formula bar?  
2. Paste Special use?  
3. STDEV meaning?  
4. What is data independence?  
5. Candidate key vs primary key?  
6. What is transitive dependency?  
7. VARCHAR vs CHAR?  
8. Why use GROUP BY?  
9. What is a sequence?  
10. Can every view be updated?  

---

# ANSWER KEY — Pointers

- **Freeze panes:** keep rows/columns visible while scrolling  
- **CSV:** plain text comma-separated; good for exchange; loses formatting  
- **PMT(rate,nper,pv):** loan installment  
- **1NF:** atomic values; **2NF:** no partial FD; **3NF:** no transitive FD  
- **ON DELETE CASCADE:** delete child rows when parent deleted  
- **View:** virtual table from SELECT  

### Sample SQL

```sql
SELECT name, marks FROM student
WHERE course = 'BCA' AND marks BETWEEN 60 AND 90
ORDER BY marks DESC;

SELECT course, AVG(marks) FROM student GROUP BY course;
```

### Sample IF

```
=IF(B2>=40,"Pass","Fail")
```

---

**Study from:** [Index](00-INDEX-README.md) · [Lab Manual](Lab-Practicals-Manual.md) · [Assignments](Home-Assignments.md)
