# Metadata Repository and Relationship Metadata – Complete Explanation

Since you already understand SQL JOINs, Primary Keys (PK), Foreign Keys (FK), INNER JOIN and LEFT JOIN, this note connects those concepts to modern enterprise architecture.

Two terms first:

1. **Metadata Repository** – A centralized place where information describing databases, tables, columns, files, APIs, and other data assets is stored.
2. **Relationship Metadata** – Information describing how different data assets are related to each other.

Think of it this way:

- **Metadata Repository** = a central library containing information about all your databases.
- **Relationship Metadata** = a map showing how the tables inside those databases are connected.

---

## 1. What is a Metadata Repository?

Imagine your company has five different databases.

| Enterprise database   | Tables               |
|-----------------------|----------------------|
| HR_DB                 | Employees, Departments |
| PAYROLL_DB            | Salaries, Bonuses    |
| BANKING_DB            | Customers, Accounts  |
| LOAN_DB               | Loans, EMI           |
| CUSTOMER_SUPPORT_DB   | Tickets, Complaints  |

```mermaid
flowchart TD
    A[HR_DB] --> M
    B[PAYROLL_DB] --> M
    C[BANKING_DB] --> M
    D[LOAN_DB] --> M
    E[CUSTOMER_SUPPORT_DB] --> M
    M[METADATA REPOSITORY<br/>Database names, table names, column names,<br/>data types, primary keys, foreign keys,<br/>owners, relationships]
```

Instead of manually opening every database to understand its structure, developers and data engineers can use the Metadata Repository.

### Example: what information is stored?

Imagine a table named `employees` in `HR_DB`. The Metadata Repository stores:

| Metadata field | Value                       |
|----------------|-----------------------------|
| Database       | HR_DB                       |
| Schema         | public                      |
| Table          | employees                   |
| Column         | employee_id                 |
| Data type      | INTEGER                     |
| Primary key    | Yes                         |
| Owner          | HR Department               |
| Description    | Unique employee identifier  |

It stores information **describing** the `employees` table, not necessarily the actual employee records.

---

## 2. What is Relationship Metadata?

This part connects directly to your previous SQL experience.

**Table 1: `employees`**

| employee_id (PK) | name  | department_id (FK) |
|------------------|-------|--------------------|
| 101              | Rahul | 10                 |
| 102              | Priya | 20                 |
| 103              | Amit  | 10                 |

**Table 2: `departments`**

| department_id (PK) | department_name |
|--------------------|-----------------|
| 10                 | IT              |
| 20                 | HR              |

**Table 3: `salaries`**

| salary_id (PK) | employee_id (FK) | salary |
|----------------|------------------|--------|
| 1              | 101              | 80000  |
| 2              | 102              | 60000  |
| 3              | 103              | 75000  |

### Relationship diagram

| Table       | Keys                                   | Relationship                  |
|-------------|----------------------------------------|-------------------------------|
| Departments | PK: `department_id`                    | 1 to many with Employees      |
| Employees   | PK: `employee_id`, FK: `department_id` | 1 to 1 with Salaries (in this sample) |
| Salaries    | PK: `salary_id`, FK: `employee_id`     |                               |

```mermaid
erDiagram
    DEPARTMENTS ||--o{ EMPLOYEES : "department_id"
    EMPLOYEES ||--|| SALARIES : "employee_id"
```

**Relationship Metadata** stores descriptions of these connections:

| Source table | Source column | Target table | Target column |
|--------------|---------------|--------------|---------------|
| employees    | department_id | departments  | department_id |
| salaries     | employee_id   | employees    | employee_id   |

In simple words: it remembers **which table is connected to which other table, and through which columns**.

---

## 3. How do we store Relationship Metadata in a database?

A practical PostgreSQL design, using a database called `metadata_db`.

First, a table for database assets:

```sql
CREATE TABLE data_assets (
    asset_id SERIAL PRIMARY KEY,
    database_name VARCHAR(100),
    table_name VARCHAR(100)
);
```

Insert the table information:

```sql
INSERT INTO data_assets
(database_name, table_name)
VALUES
('HR_DB', 'employees'),
('HR_DB', 'departments'),
('PAYROLL_DB', 'salaries');
```

Now the relationship metadata table:

```sql
CREATE TABLE relationship_metadata (
    relationship_id SERIAL PRIMARY KEY,

    source_asset_id INT,
    source_column VARCHAR(100),

    target_asset_id INT,
    target_column VARCHAR(100),

    relationship_type VARCHAR(50)
);
```

Insert the relationships:

```sql
INSERT INTO relationship_metadata
(
    source_asset_id,
    source_column,
    target_asset_id,
    target_column,
    relationship_type
)
VALUES
(1, 'department_id', 2, 'department_id', 'MANY_TO_ONE'),

(3, 'employee_id', 1, 'employee_id', 'MANY_TO_ONE');
```

Here:

- Asset 1 = `employees`
- Asset 2 = `departments`
- Asset 3 = `salaries`

Now the Metadata Repository knows the relationships between these tables.

> **Note:** This is a simplified metadata schema. A production implementation should also store schemas, database connection identifiers, constraints, relationship validation status, and cross-system identifiers. The metadata records do **not** themselves create database foreign-key constraints.

---

## 4. How does this help when writing SQL JOIN queries?

A developer asks: *"Get employee names, department names, and salaries."*

Without a Metadata Repository, the developer may need to investigate:

- Which database contains employees?
- Which table contains salaries?
- Which column connects employees and salaries?
- Which column connects employees and departments?

With relationship metadata, an application can discover these connections.

### Step-by-step process

1. **User request** – Get employee names, department names, and salaries.
2. **Metadata Repository lookup** – Find `employees`, `departments`, `salaries` and their relationships.
3. **Relationship discovery**
   - `employees.department_id` → `departments.department_id`
   - `salaries.employee_id` → `employees.employee_id`
4. **Query generation** – Construct SQL JOIN statements.
5. **Query execution** – Execute the SQL against the appropriate database or query engine.
6. **Return results** – e.g. Rahul – IT – ₹80,000.

The generated SQL could be:

```sql
SELECT
    e.name,
    d.department_name,
    s.salary
FROM employees e
INNER JOIN departments d
    ON e.department_id = d.department_id
INNER JOIN salaries s
    ON e.employee_id = s.employee_id;
```

> **Important:** The Metadata Repository helps discover *how* to write the JOIN. The SQL engine still performs the JOIN.

---

## 5. What happens when tables are in different databases?

This is where enterprise Metadata Repositories become particularly useful.

| Database   | Table    | Join column   |
|------------|----------|---------------|
| HR_DB      | employees | employee_id  |
| PAYROLL_DB | salaries  | employee_id  |

```mermaid
flowchart TD
    M[Metadata Repository<br/>knows both databases and their logical relationship] --> F
    F[Federated Query Engine<br/>connects to both databases and combines records] --> R[Combined employee + salary results]
    H[HR_DB.employees] --> F
    P[PAYROLL_DB.salaries] --> F
```

Technologies such as **Trino** or **Denodo** can help with data federation.

The metadata repository tells the query engine about the data assets and their relationships. The federation engine handles the actual data access and joining.

---

## 6. How is Relationship Metadata useful in AI Agents?

Imagine a banking AI Agent. A user asks:

*"Find customers who have active loans and show their outstanding EMI."*

The AI Agent needs to understand:

- Which database stores customers?
- Which table stores loans?
- Which table stores EMI information?
- Which columns connect these tables?

The Metadata Repository can provide this information. An LLM can use the metadata to generate an SQL query, but it **should not execute arbitrary SQL without validation**.

### AI Agent + Metadata Repository

```mermaid
flowchart TD
    U[User Question<br/>Find customers with active loans] --> A[AI Agent<br/>understands the question]
    A --> M[Metadata Repository<br/>discovers tables, columns, definitions, relationships]
    M --> S[SQL Generation + Validation<br/>builds a query using discovered relationships]
    S --> Q[Database Query Engine<br/>executes an authorized, validated query]
    Q --> R[AI Agent returns results]
```

This is one of the foundations of enterprise **Text-to-SQL** systems.

For a banking environment, you should additionally enforce:

- Read-only access where possible
- Approved table/column allowlists
- Row-level permissions
- Query limits
- Audit logging

---

## 7. Difference between these three concepts

| Concept               | What it does                                      |
|-----------------------|---------------------------------------------------|
| Metadata Repository   | Stores information about data assets              |
| Relationship Metadata | Describes connections between data assets         |
| SQL JOIN              | Combines actual records using matching columns    |

---

## 8. Check your understanding

**1. Where is the relationship between `employees.department_id` and `departments.department_id` stored?**

- Relationship Metadata ✅
- Employee salary table
- Vector embeddings

Relationship Metadata describes the connection between the two columns.

**2. Who actually executes the INNER JOIN?**

- Metadata Repository
- SQL Database Engine ✅
- Data Catalog

The SQL engine executes the JOIN. Metadata can help discover the relationship and construct the query.

**3. Can Relationship Metadata describe a relationship across two different databases?**

- Yes ✅
- No

A repository can describe logical relationships across systems, provided the relationship is known or discovered.

**Score: 3/3**

---

## What to learn next

**Database Schema Discovery** – how tools automatically scan PostgreSQL, MySQL and other databases to identify tables, columns, primary keys, foreign keys, and relationships, and then populate a Metadata Repository without manually entering everything.
