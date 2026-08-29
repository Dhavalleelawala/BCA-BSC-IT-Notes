# Unit 3: Database Access (ADO.NET)

**Course:** ASP.NET (006301505) — Semester 5  
**Hours:** 6 | **Weightage:** 20% | **CO:** CO3  
**Textbooks:** Dave Mercer — *ASP.NET – A Beginner’s Guide* · Bipin Joshi et al. — *Professional ADO.NET* (Wrox)

---

## How to read this unit

This unit is the **bridge between the website and the database**. After this, your pages can **save** and **show** real student records.

**Need this first**

| Idea | Simple meaning |
|---|---|
| **Database** (organised store of data) | Like Excel, but made for many users and rules |
| **Table** | Rows and columns — e.g. `Students` |
| **Record / row** | One student |
| **SQL** (Structured Query Language) | Language to talk to the database: `SELECT`, `INSERT`, `UPDATE`, `DELETE` |
| **SQL Server** | Microsoft’s database (we use **LocalDB** or **Express** in lab) |
| **Connection string** | Address + login info: *where is the database and how do I enter?* |

**Lab database (create once in Visual Studio → SQL Server Object Explorer, or SSMS)**

```sql
CREATE DATABASE CollegeDB;
GO
USE CollegeDB;
CREATE TABLE Students
(
    RollNo INT PRIMARY KEY,
    Name   VARCHAR(50) NOT NULL,
    Course VARCHAR(20),
    Marks  INT
);

INSERT INTO Students VALUES (1, 'Asha', 'BCA', 78);
INSERT INTO Students VALUES (2, 'Ravi', 'BCA', 55);
INSERT INTO Students VALUES (3, 'Neha', 'B.Sc.IT', 91);
```

---

## Table of Contents

1. [Introduction about ADO.NET](#1-introduction-about-adonet)
2. [Introduction about Provider](#2-introduction-about-provider)
3. [Connection and Command (needed before Adapter and Reader)](#3-connection-and-command-needed-before-adapter-and-reader)
4. [Reader (DataReader)](#4-reader-datareader)
5. [Adapter (DataAdapter)](#5-adapter-dataadapter)
6. [Command Builder](#6-command-builder)
7. [Database Access using ADO.NET (full CRUD)](#7-database-access-using-adonet-full-crud)
8. [Unit Summary Cheat Sheet](#8-unit-summary-cheat-sheet)
9. [Exam Practice](#9-exam-practice)

---

## Learning Outcomes

- Explain ADO.NET and why we need it  
- Name providers (SqlClient, OleDb, Odbc)  
- Use Connection, Command, DataReader  
- Use DataAdapter + DataSet  
- Use CommandBuilder for insert/update/delete  
- Write a small insert–select–update–delete (CRUD) page  

---

# 1. Introduction about ADO.NET

### In simple words

**ADO.NET** **(ActiveX Data Objects .NET)** is the part of .NET that **talks to databases**. ASP.NET draws the page. ADO.NET **reads and writes** tables.

### Hard words

| Term | Meaning |
|---|---|
| **ADO.NET** | .NET library for database work |
| **Connected architecture** | Stay linked to the database while you read (DataReader) |
| **Disconnected architecture** | Copy data into memory (DataSet), work, then update database (DataAdapter) |
| **DataSet** | In-memory mini-database (can hold many tables) |
| **DataTable** | One in-memory table |
| **CRUD** | Create, Read, Update, Delete — the four basic jobs |

### In detail

**Without ADO.NET**, your GridView can only show a list you typed in C#. With ADO.NET, the GridView can show **real** rows from SQL Server.

**Two styles (very important for exams)**

```
CONNECTED                          DISCONNECTED
----------                         -------------
Open connection                    Open connection briefly
Read with DataReader               Fill DataSet with DataAdapter
Must stay connected                Close connection
Fast, forward-only                 Can browse, sort, update in memory
One row at a time                  Whole table (or query result) in RAM
```

**Main objects you will use**

| Object | Job |
|---|---|
| `SqlConnection` | Open the road to SQL Server |
| `SqlCommand` | Hold an SQL statement |
| `SqlDataReader` | Read rows quickly (connected) |
| `SqlDataAdapter` | Ferry data between DB and DataSet |
| `DataSet` / `DataTable` | Data in memory |
| `SqlCommandBuilder` | Auto-create INSERT/UPDATE/DELETE commands |

**Namespace:** `using System.Data;` and `using System.Data.SqlClient;`

**Say it your way:**  
*“ADO.NET is the .NET tool to connect a website to a database. DataReader is connected and fast. DataAdapter plus DataSet is disconnected and good for editing.”*

---

# 2. Introduction about Provider

### In simple words

A **provider** **(driver / plug)** is the piece of ADO.NET made for **one kind of database**. SQL Server needs a different plug than Access or Oracle.

### Hard words

| Term | Meaning |
|---|---|
| **Data provider** | Set of classes: Connection, Command, DataReader, DataAdapter for one DB |
| **SqlClient** | Provider for **Microsoft SQL Server** (we use this) |
| **OleDb** | Older general provider (Access, etc.) |
| **Odbc** | Open Database Connectivity — another general path |
| **OracleClient / others** | For Oracle (often third-party today) |

### In detail

Think of **phone chargers**: a USB-C charger does not fit an old Nokia pin. The **provider** is the correct charger for that database.

| Provider namespace | Database | Connection class |
|---|---|---|
| `System.Data.SqlClient` | SQL Server / LocalDB | `SqlConnection` |
| `System.Data.OleDb` | Access, some others | `OleDbConnection` |
| `System.Data.Odbc` | Any ODBC source | `OdbcConnection` |

**Each provider has the same family of objects** (easy to remember):

```
XxxConnection
XxxCommand
XxxDataReader
XxxDataAdapter
XxxParameter
```

For SQL Server, `Xxx` = `Sql`.

**Factory idea (viva):** you can write code that picks a provider from `web.config` so the same app could switch database type. For this course, **hard-code SqlClient** is enough.

**Say it your way:**  
*“A provider is the ADO.NET plug for a particular database. For SQL Server we use SqlClient: SqlConnection, SqlCommand, SqlDataReader, SqlDataAdapter.”*

---

# 3. Connection and Command (needed before Adapter and Reader)

### In simple words

**Connection** = phone call to the database.  
**Command** = the sentence you speak (SQL).

You cannot read or save without both.

### Hard words

| Term | Meaning |
|---|---|
| **Connection string** | Text with server name, database name, security |
| **`Integrated Security=True`** | Use Windows login (common on student PCs) |
| **`Open()` / `Close()`** | Start / end the connection |
| **`CommandText`** | The SQL string |
| **`CommandType`** | `Text` (SQL) or `StoredProcedure` |
| **Parameter** (`@RollNo`) | Safe placeholder — stops **SQL injection** (hacker putting SQL inside a text box) |
| **`ExecuteReader`** | Run SELECT, get a reader |
| **`ExecuteNonQuery`** | Run INSERT/UPDATE/DELETE; returns how many rows changed |
| **`ExecuteScalar`** | Run SQL that returns **one value** (COUNT, MAX) |

### In detail

**Typical LocalDB connection string**

```text
Data Source=(localdb)\MSSQLLocalDB;Initial Catalog=CollegeDB;Integrated Security=True
```

**Typical SQL Express**

```text
Data Source=localhost\SQLEXPRESS;Initial Catalog=CollegeDB;Integrated Security=True
```

Put this in `Web.config` (Unit 5) later. For now you may keep it in C# to learn.

**Always close the connection.** `using` does that even if an error happens:

```csharp
using (SqlConnection con = new SqlConnection(cs))
{
    con.Open();
    // work
} // Close is automatic here
```

### Practical example — count students (`ExecuteScalar`)

```csharp
string cs = @"Data Source=(localdb)\MSSQLLocalDB;Initial Catalog=CollegeDB;Integrated Security=True";
using (SqlConnection con = new SqlConnection(cs))
{
    SqlCommand cmd = new SqlCommand("SELECT COUNT(*) FROM Students", con);
    con.Open();
    int n = Convert.ToInt32(cmd.ExecuteScalar());
    lblCount.Text = "Total students = " + n;
}
```

**Say it your way:**  
*“SqlConnection opens the database. SqlCommand holds SQL. ExecuteReader is for many rows, ExecuteNonQuery for insert/update/delete, ExecuteScalar for one value.”*

---

# 4. Reader (DataReader)

### In simple words

**DataReader** reads query results **row by row**, **forward only**, while the connection stays **open**. It is like reading a register from top to bottom — you cannot jump back.

### Hard words

| Term | Meaning |
|---|---|
| **DataReader** | Fast connected reader |
| **Forward-only** | Next row, never previous |
| **Read-only** | You cannot change DB **through** the reader |
| **`Read()`** | Move to next row; returns false when finished |
| **`HasRows`** | Are there any rows? |

### In detail

**When to use DataReader**

- Only **display** data (GridView can also bind a reader, but DataTable is easier)  
- Reports, drop-down fill  
- You want **speed** and **low memory**

**When NOT to use**

- You need to close connection and still use the data  
- You need to **update** rows in memory and send back  
- You need random access (row 5 then row 1)

**Loop pattern (memorise)**

```csharp
con.Open();
SqlDataReader dr = cmd.ExecuteReader();
while (dr.Read())
{
    // dr["Name"] or dr[1]
}
dr.Close();
con.Close();
```

### Practical example — fill a Label with names

```csharp
string cs = @"Data Source=(localdb)\MSSQLLocalDB;Initial Catalog=CollegeDB;Integrated Security=True";
using (SqlConnection con = new SqlConnection(cs))
{
    SqlCommand cmd = new SqlCommand("SELECT RollNo, Name, Marks FROM Students", con);
    con.Open();
    SqlDataReader dr = cmd.ExecuteReader();
    string html = "";
    while (dr.Read())
    {
        html += dr["RollNo"] + " - " + dr["Name"] + " - " + dr["Marks"] + "<br/>";
    }
    lblList.Text = html;
}
```

**Bind GridView from Reader** (optional): load into a DataTable, **then** bind — because GridView likes a closed, in-memory table:

```csharp
DataTable dt = new DataTable();
dt.Load(dr);           // copies all reader rows into the table
gvStudents.DataSource = dt;
gvStudents.DataBind();
```

**Say it your way:**  
*“DataReader is a connected, forward-only, read-only cursor. We Open the connection, ExecuteReader, loop with Read, then Close.”*

---

# 5. Adapter (DataAdapter)

### In simple words

A **DataAdapter** is a **bridge** **(ferry)**. It **fills** a DataSet/DataTable from the database, and can **push changes** back. The connection can **close** after `Fill`. That is **disconnected** work.

### Hard words

| Term | Meaning |
|---|---|
| **DataAdapter** | Object with `Fill` and `Update` |
| **`Fill`** | SELECT → copy into DataSet |
| **`Update`** | Send inserts/updates/deletes from DataSet back to DB |
| **`SelectCommand`** | Command used to read |
| **`InsertCommand` / `UpdateCommand` / `DeleteCommand`** | Commands used to write back |

### In detail

```
SQL Server  --SelectCommand.Fill-->  DataSet (in RAM)
SQL Server  <--Insert/Update/Delete.Update--  DataSet
```

**Fill example**

```csharp
string cs = @"Data Source=(localdb)\MSSQLLocalDB;Initial Catalog=CollegeDB;Integrated Security=True";
DataSet ds = new DataSet();
using (SqlConnection con = new SqlConnection(cs))
{
    SqlDataAdapter da = new SqlDataAdapter("SELECT * FROM Students", con);
    da.Fill(ds, "Students");   // table name inside the DataSet
}
gvStudents.DataSource = ds.Tables["Students"];
gvStudents.DataBind();
// connection is already closed — data still in ds
```

You do **not** always call `con.Open()` yourself; `Fill` can open and close for you.

**DataSet vs DataTable**

| | DataTable | DataSet |
|---|---|---|
| What | One table in memory | Can hold **many** tables + relations |
| Use | One GridView | Complex apps, master-detail |

**Say it your way:**  
*“DataAdapter fills a DataSet from the database and can update the database from that DataSet. After Fill, we can close the connection. That is disconnected architecture.”*

---

# 6. Command Builder

### In simple words

**CommandBuilder** **looks at** your `SELECT` and **automatically writes** INSERT, UPDATE, and DELETE commands for a **single table**. You type less SQL.

### Hard words

| Term | Meaning |
|---|---|
| **CommandBuilder** | Helper that generates write commands |
| **`GetInsertCommand()`** | The INSERT it built (for viva / debug) |
| **Limitation** | Works well for **one simple table** with a **primary key** |

### In detail

If you only set `SelectCommand`, the adapter does not know how to `Update`. CommandBuilder fills that gap.

**Rules / limits (write in exam)**

1. `SELECT` should be from **one** table (not a complex JOIN).  
2. Table should have a **primary key** (`RollNo`).  
3. Column names must be valid; avoid tricky computed columns.  
4. For big professional apps, programmers often write SQL themselves (clearer, more control).

### Practical example — auto commands

```csharp
string cs = @"Data Source=(localdb)\MSSQLLocalDB;Initial Catalog=CollegeDB;Integrated Security=True";
using (SqlConnection con = new SqlConnection(cs))
{
    SqlDataAdapter da = new SqlDataAdapter("SELECT * FROM Students", con);
    SqlCommandBuilder cb = new SqlCommandBuilder(da);

    DataSet ds = new DataSet();
    da.Fill(ds, "Students");

    // Change a row in memory
    ds.Tables["Students"].Rows[0]["Marks"] = 80;

    da.Update(ds, "Students");  // CommandBuilder supplies UPDATE
}
```

**Say it your way:**  
*“SqlCommandBuilder creates Insert, Update and Delete commands from a simple Select, so DataAdapter.Update can save changes. The table needs a primary key.”*

---

# 7. Database Access using ADO.NET (full CRUD)

### In simple words

**CRUD** is the whole student form: **add**, **show**, **edit**, **remove**. This is CO3 in action: **connection between database and .NET**.

### Hard words

| Term | Meaning |
|---|---|
| **INSERT** | Add a row |
| **SELECT** | Read rows |
| **UPDATE** | Change a row |
| **DELETE** | Remove a row |
| **SQL injection** | Dangerous trick if you join text box text into SQL |
| **Parameterized query** | Use `@Name` instead of string glue |

### In detail — always use parameters

**Unsafe (do not write this in real projects)**

```csharp
// BAD: if name is  '; DROP TABLE Students; --
string sql = "SELECT * FROM Students WHERE Name = '" + txtName.Text + "'";
```

**Safe**

```csharp
cmd.CommandText = "SELECT * FROM Students WHERE Name = @Name";
cmd.Parameters.AddWithValue("@Name", txtName.Text);
```

### Practical example — complete lab page (code-behind)

**`StudentDB.aspx`** — TextBoxes: RollNo, Name, Course, Marks + Buttons Insert, Update, Delete, View + GridView `gvStudents`

```csharp
using System;
using System.Data;
using System.Data.SqlClient;

public partial class StudentDB : System.Web.UI.Page
{
    string cs = @"Data Source=(localdb)\MSSQLLocalDB;Initial Catalog=CollegeDB;Integrated Security=True";

    void BindGrid()
    {
        using (SqlConnection con = new SqlConnection(cs))
        {
            SqlDataAdapter da = new SqlDataAdapter("SELECT * FROM Students", con);
            DataTable dt = new DataTable();
            da.Fill(dt);
            gvStudents.DataSource = dt;
            gvStudents.DataBind();
        }
    }

    protected void Page_Load(object sender, EventArgs e)
    {
        if (!IsPostBack) BindGrid();
    }

    protected void btnInsert_Click(object sender, EventArgs e)
    {
        using (SqlConnection con = new SqlConnection(cs))
        {
            string sql = "INSERT INTO Students(RollNo, Name, Course, Marks) VALUES (@r,@n,@c,@m)";
            SqlCommand cmd = new SqlCommand(sql, con);
            cmd.Parameters.AddWithValue("@r", Convert.ToInt32(txtRoll.Text));
            cmd.Parameters.AddWithValue("@n", txtName.Text);
            cmd.Parameters.AddWithValue("@c", txtCourse.Text);
            cmd.Parameters.AddWithValue("@m", Convert.ToInt32(txtMarks.Text));
            con.Open();
            cmd.ExecuteNonQuery();
        }
        BindGrid();
        lblMsg.Text = "Record inserted.";
    }

    protected void btnUpdate_Click(object sender, EventArgs e)
    {
        using (SqlConnection con = new SqlConnection(cs))
        {
            string sql = "UPDATE Students SET Name=@n, Course=@c, Marks=@m WHERE RollNo=@r";
            SqlCommand cmd = new SqlCommand(sql, con);
            cmd.Parameters.AddWithValue("@r", Convert.ToInt32(txtRoll.Text));
            cmd.Parameters.AddWithValue("@n", txtName.Text);
            cmd.Parameters.AddWithValue("@c", txtCourse.Text);
            cmd.Parameters.AddWithValue("@m", Convert.ToInt32(txtMarks.Text));
            con.Open();
            int n = cmd.ExecuteNonQuery();
            lblMsg.Text = n == 0 ? "Roll number not found." : "Record updated.";
        }
        BindGrid();
    }

    protected void btnDelete_Click(object sender, EventArgs e)
    {
        using (SqlConnection con = new SqlConnection(cs))
        {
            SqlCommand cmd = new SqlCommand("DELETE FROM Students WHERE RollNo=@r", con);
            cmd.Parameters.AddWithValue("@r", Convert.ToInt32(txtRoll.Text));
            con.Open();
            cmd.ExecuteNonQuery();
        }
        BindGrid();
        lblMsg.Text = "Record deleted.";
    }
}
```

**Need this:** `UPDATE` and `DELETE` **must** have `WHERE`. Without `WHERE`, you change or wipe **all rows**. That is a common viva question.

**Try-catch** for database errors is in Unit 5 (error handling in database). You may already wrap `con.Open()` in try-catch in lab.

**Say it your way:**  
*“We open SqlConnection, put SQL in SqlCommand with parameters, ExecuteNonQuery for insert/update/delete, and use DataAdapter.Fill to show rows in a GridView.”*

---

# 8. Unit Summary Cheat Sheet

| Topic | One line |
|---|---|
| ADO.NET | .NET database API |
| Provider | SqlClient for SQL Server |
| Connected | DataReader, connection stays open |
| Disconnected | DataAdapter + DataSet, connection can close |
| ExecuteReader | SELECT many rows |
| ExecuteNonQuery | INSERT/UPDATE/DELETE |
| ExecuteScalar | One value |
| CommandBuilder | Auto INSERT/UPDATE/DELETE from SELECT |
| Parameters | `@Name` — safe from SQL injection |
| CRUD | Insert, Select, Update, Delete |

**Full forms**

- ADO.NET — ActiveX Data Objects .NET  
- SQL — Structured Query Language  
- CRUD — Create, Read, Update, Delete  
- ODBC — Open Database Connectivity  
- OLE DB — Object Linking and Embedding Database  

---

# 9. Exam Practice

### 2 marks

1. What is ADO.NET?  
2. What is a data provider?  
3. What is DataReader?  
4. What is DataAdapter?  
5. What is a DataSet?  
6. What is CommandBuilder?  
7. What is a connection string?  
8. ExecuteNonQuery vs ExecuteScalar.

### 3–4 marks

1. Connected vs disconnected architecture.  
2. DataReader vs DataAdapter (any four points).  
3. Why use parameters in SQL commands?  
4. List SqlClient objects and one use of each.

### 5–7 marks

1. Write C# to insert a student using parameterized SQL.  
2. Explain CommandBuilder with a small example.  
3. Write steps + code to display `Students` table in a GridView.  
4. Why is `WHERE` compulsory in UPDATE/DELETE? Show a safe delete snippet.

---

**Prev:** [Unit 2](./Unit2-Server-Controls.md) · **Next:** [Unit 4 — Client–Server Communication](./Unit4-Client-Server-Communication.md)
