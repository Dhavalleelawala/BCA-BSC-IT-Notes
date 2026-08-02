# Unit 2: Database Backup and CSV Handling

**Course:** Database Handling Using Python (006301301) — Semester 3  
**Hours:** 6 | **Weightage:** 20%  
**Level:** Beginner to Intermediate  

---

## Table of Contents

1. [Introduction to Database Dump / Backup](#1-introduction-to-database-dump--backup)
2. [Dump Specific Table into a File](#2-dump-specific-table-into-a-file)
3. [Dump Only Table Structure](#3-dump-only-table-structure)
4. [Dump Entire Database](#4-dump-entire-database)
5. [Dump Data of One or More Tables](#5-dump-data-of-one-or-more-tables)
6. [CSV Import into a Table](#6-csv-import-into-a-table)
7. [CSV Export from a Table](#7-csv-export-from-a-table)
8. [Restore from Dump](#8-restore-from-dump)
9. [Summary Cheat Sheet](#9-summary-cheat-sheet)
10. [Exam Practice Questions](#10-exam-practice-questions)

---

## Learning Outcomes

- Dump a specific table or entire database into a file  
- Dump only structure (schema) without data  
- Dump data of one or more tables  
- Import CSV files into SQLite tables  
- Export table data to CSV files  
- Restore a database from a dump file  

---

# 1. Introduction to Database Dump / Backup

A **dump** is a text file containing SQL statements (CREATE, INSERT, etc.) that can recreate the database or selected objects.

### Why dump / backup?

1. Protect against accidental data loss  
2. Move database to another machine  
3. Share structure/data with teammates  
4. Version control schema  
5. Convert between environments  

### Sample database for this unit

```sql
sqlite3 shop.db

CREATE TABLE products (
    product_id INTEGER PRIMARY KEY,
    name TEXT,
    price REAL,
    category TEXT
);

CREATE TABLE customers (
    customer_id INTEGER PRIMARY KEY,
    cname TEXT,
    city TEXT
);

INSERT INTO products VALUES
(1, 'Pen', 10, 'Stationery'),
(2, 'Notebook', 50, 'Stationery'),
(3, 'Mouse', 400, 'Electronics'),
(4, 'Keyboard', 800, 'Electronics');

INSERT INTO customers VALUES
(1, 'Asha', 'Surat'),
(2, 'Ravi', 'Ahmedabad'),
(3, 'Neha', 'Vadodara');

.quit
```

---

# 2. Dump Specific Table into a File

From **command prompt / PowerShell** (not inside sqlite prompt for redirection, or use `.output` inside):

### Method A — Shell redirection

```powershell
sqlite3 shop.db ".dump products" > products_dump.sql
```

### Method B — Inside SQLite shell

```sql
sqlite3 shop.db
.output products_dump.sql
.dump products
.output stdout
.quit
```

**What the file contains (example):**

```sql
PRAGMA foreign_keys=OFF;
BEGIN TRANSACTION;
CREATE TABLE products (
    product_id INTEGER PRIMARY KEY,
    name TEXT,
    price REAL,
    category TEXT
);
INSERT INTO products VALUES(1,'Pen',10.0,'Stationery');
INSERT INTO products VALUES(2,'Notebook',50.0,'Stationery');
INSERT INTO products VALUES(3,'Mouse',400.0,'Electronics');
INSERT INTO products VALUES(4,'Keyboard',800.0,'Electronics');
COMMIT;
```

---

# 3. Dump Only Table Structure

Use `.schema` instead of `.dump` when you need **CREATE statements only** (no INSERT data).

### One table structure

```powershell
sqlite3 shop.db ".schema products" > products_structure.sql
```

### All tables structure

```powershell
sqlite3 shop.db ".schema" > all_structure.sql
```

### Inside shell

```sql
.output schema_only.sql
.schema products
.output stdout
```

**Example content:**

```sql
CREATE TABLE products (
    product_id INTEGER PRIMARY KEY,
    name TEXT,
    price REAL,
    category TEXT
);
```

| Command | Includes data? | Includes CREATE? |
|---|---|---|
| `.dump` | Yes | Yes |
| `.schema` | No | Yes |

---

# 4. Dump Entire Database

```powershell
sqlite3 shop.db .dump > shop_full_backup.sql
```

Or:

```sql
sqlite3 shop.db
.output shop_full_backup.sql
.dump
.output stdout
.quit
```

This creates a complete SQL script to rebuild **all tables + data + indexes + triggers + views**.

### Also copy the DB file (binary backup)

```powershell
copy shop.db shop_backup.db
```

| Method | Format | Notes |
|---|---|---|
| `.dump` | Text SQL | Portable, editable |
| File copy | Binary `.db` | Fast, exact clone |

---

# 5. Dump Data of One or More Tables

## 5.1 Dump one table (structure + data)

```powershell
sqlite3 shop.db ".dump products" > products_dump.sql
```

## 5.2 Dump multiple tables

```powershell
sqlite3 shop.db ".dump products customers" > two_tables.sql
```

## 5.3 Dump **data only** (INSERT statements) — practical approach

SQLite `.dump` includes CREATE. For **data-only**, export as SQL inserts via query, or:

### Option 1: Dump then manually keep INSERT lines

### Option 2: Generate INSERT statements

```sql
.mode insert products
.output products_data.sql
SELECT * FROM products;
.output stdout
```

**Generated style:**

```sql
INSERT INTO products VALUES(1,'Pen',10.0,'Stationery');
INSERT INTO products VALUES(2,'Notebook',50.0,'Stationery');
...
```

### Option 3: Dump two tables' data only

```sql
.mode insert products
.output multi_data.sql
SELECT * FROM products;
.mode insert customers
SELECT * FROM customers;
.output stdout
```

---

# 6. CSV Import into a Table

## 6.1 Prepare a CSV file

Create `products.csv` (e.g. in Notepad):

```csv
product_id,name,price,category
5,USB Cable,150,Electronics
6,Eraser,5,Stationery
7,Monitor,7000,Electronics
```

## 6.2 Import steps

```sql
sqlite3 shop.db
.mode csv
.headers on

-- If table already exists and CSV has header row:
.import --skip 1 products.csv products

-- Or older style: import into temp then insert
```

### Full clean example (recommended for students)

```sql
-- Create table first (structure must match CSV columns)
CREATE TABLE IF NOT EXISTS products (
    product_id INTEGER PRIMARY KEY,
    name TEXT,
    price REAL,
    category TEXT
);

.mode csv
.import --skip 1 products.csv products

SELECT * FROM products;
```

### If table does not exist

SQLite can create a table from CSV:

```sql
.mode csv
.import products.csv products_imported
.schema products_imported
SELECT * FROM products_imported;
```

> **Tip:** First row becomes column names if table is auto-created. Use `--skip 1` when importing into an existing table that already has a header row in the CSV.

### Common import issues

| Problem | Fix |
|---|---|
| Header imported as data | Use `.import --skip 1` |
| Wrong separator | `.separator ,` |
| Encoding issues | Save CSV as UTF-8 |
| Datatype surprises | Create table first with correct types |

```sql
.separator ,
.mode csv
.import --skip 1 products.csv products
```

---

# 7. CSV Export from a Table

## 7.1 Export entire table

```sql
sqlite3 shop.db
.headers on
.mode csv
.output products_export.csv
SELECT * FROM products;
.output stdout
```

**Or from PowerShell:**

```powershell
sqlite3 -header -csv shop.db "SELECT * FROM products;" > products_export.csv
```

## 7.2 Export selected columns / filtered rows

```sql
.headers on
.mode csv
.output electronics.csv
SELECT product_id, name, price
FROM products
WHERE category = 'Electronics';
.output stdout
```

## 7.3 Export with custom separator

```sql
.separator "|"
.mode list
.output products_pipe.txt
SELECT * FROM products;
.output stdout
```

## 7.4 Export to text file

```powershell
sqlite3 -header -column shop.db "SELECT * FROM customers;" > customers.txt
```

Or:

```sql
.headers on
.mode column
.output customers.txt
SELECT * FROM customers;
.output stdout
```

---

# 8. Restore from Dump

## 8.1 Restore into a new database

```powershell
sqlite3 shop_restored.db < shop_full_backup.sql
```

**PowerShell note:** `<` redirection can behave differently. Safer:

```powershell
Get-Content shop_full_backup.sql | sqlite3 shop_restored.db
```

Or:

```powershell
sqlite3 shop_restored.db ".read shop_full_backup.sql"
```

## 8.2 Restore inside shell

```sql
sqlite3 shop_restored.db
.read shop_full_backup.sql
.tables
SELECT * FROM products;
.quit
```

## 8.3 Restore only one table from dump

1. Open dump file  
2. Copy CREATE + INSERT for that table  
3. Save as `products_only.sql`  
4. Run `.read products_only.sql`  

---

# 9. Summary Cheat Sheet

| Task | Command |
|---|---|
| Dump entire DB | `sqlite3 db.db .dump > backup.sql` |
| Dump one table | `sqlite3 db.db ".dump tablename" > t.sql` |
| Dump multiple tables | `sqlite3 db.db ".dump t1 t2" > t.sql` |
| Structure only | `sqlite3 db.db ".schema" > schema.sql` |
| Data as INSERT | `.mode insert tablename` then `SELECT *` |
| Import CSV | `.mode csv` then `.import --skip 1 file.csv table` |
| Export CSV | `.headers on` `.mode csv` `.output file.csv` then `SELECT` |
| Restore | `sqlite3 new.db ".read backup.sql"` |
| Binary copy | `copy db.db db_backup.db` |

### Complete lab workflow

```powershell
# 1. Backup all
sqlite3 shop.db .dump > shop_full_backup.sql

# 2. Backup structure only
sqlite3 shop.db .schema > shop_schema.sql

# 3. Export CSV
sqlite3 -header -csv shop.db "SELECT * FROM products;" > products_export.csv

# 4. Import CSV into new DB
sqlite3 newshop.db
```

```sql
CREATE TABLE products (
    product_id INTEGER PRIMARY KEY,
    name TEXT,
    price REAL,
    category TEXT
);
.mode csv
.import --skip 1 products_export.csv products
SELECT * FROM products;
.quit
```

---

# 10. Exam Practice Questions

## A. Short Answer (2–5 marks)

1. What is a database dump? Why is it useful?  
2. Difference between `.dump` and `.schema`.  
3. How do you dump only one table?  
4. Steps to import a CSV file into SQLite.  
5. Steps to export a table to CSV.  
6. Difference between SQL dump backup and copying `.db` file.  
7. How do you restore a database from a dump file?  

## B. Practical / Apply

1. Create `college.db` with `students` and `courses` tables.  
2. Dump entire database to `college_backup.sql`.  
3. Dump only `students` table.  
4. Dump only structure of both tables.  
5. Export `students` to `students.csv`.  
6. Create empty `college2.db` and import `students.csv`.  
7. Restore `college_backup.sql` into `college_restored.db` and verify data.  

## C. Long Answer (8–10 marks)

1. Explain with examples: dump specific table, dump structure only, dump entire database, and dump data of multiple tables.  
2. Write complete steps (with commands) to import a CSV into a table and export filtered rows back to another CSV.  

---

**Previous:** [Unit 1 — Introduction to SQLite](Unit1-Introduction-to-SQLite.md)  
**Next:** [Unit 3 — Python Interaction with SQLite](Unit3-Python-Interaction-with-SQLite.md)
