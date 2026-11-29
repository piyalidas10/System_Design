# Database Schema Discovery – How Metadata Is Automatically Collected

How tools automatically scan PostgreSQL, MySQL and other databases to identify tables, columns, primary keys, foreign keys and relationships, and then populate a Metadata Repository without manual entry.

Think about an enterprise with 50 databases, 2,000 tables and 20,000 columns. Would a developer manually enter every table name, column name, data type, primary key and foreign key into a Metadata Repository?

No. That would take a lot of time and become outdated whenever the database changes.

Instead, enterprises use **Database Schema Discovery** (also called *metadata harvesting* or *schema crawling*).

A discovery tool connects to databases, reads their system catalogs, identifies the database structure, and automatically stores the discovered information in a central Metadata Repository.

> **Key concept:** The discovery tool reads the database's existing *structural* information. It does not need to read every business record.

---

## 1. Complete architecture – how automatic discovery works

Imagine this enterprise environment:

- PostgreSQL – Customer Database
- MySQL – Employee Database
- SQL Server – Banking Database
- Oracle – Loan Database

A metadata discovery tool connects to each database and scans its schema.

```mermaid
flowchart TD
    PG[(PostgreSQL<br/>Customer DB)]
    MY[(MySQL<br/>Employee DB)]
    MS[(SQL Server<br/>Banking DB)]
    OR[(Oracle<br/>Loan DB)]

    TOOL[Schema Discovery Tool / Metadata Crawler<br/>Connects, scans, extracts and transforms metadata]
    REPO[(Metadata Repository – PostgreSQL<br/>Databases, schemas, tables, columns, keys, relationships)]

    PG --> TOOL
    MY --> TOOL
    MS --> TOOL
    OR --> TOOL
    TOOL --> REPO
```

---

## 2. Step-by-step: what happens inside the discovery tool?

There are six main steps.

### Step 1 – Connect to the database

The tool receives connection information:

- Host and port
- Database name
- Username and password (preferably from a secrets manager)
- Database type

Example: PostgreSQL at `localhost:5432`, database `customer_db`.

It uses a database driver or connector to establish a connection.

### Step 2 – Discover schemas and tables

The tool asks the database's system catalog which schemas and tables exist.

| Schema | Table |
|--------|-------|
| public | customers |
| public | accounts |
| public | transactions |
| public | branches |

### Step 3 – Discover columns and data types

It reads each table's column definitions.

| Table | Column | Data type |
|-------|--------|-----------|
| customers | customer_id | INTEGER |
| customers | customer_name | VARCHAR |
| customers | email | VARCHAR |
| accounts | account_id | INTEGER |
| accounts | customer_id | INTEGER |
| accounts | balance | DECIMAL |

This is **technical metadata**.

### Step 4 – Discover primary keys and foreign keys

The tool checks database constraints. Example:

- `customers.customer_id` → Primary Key
- `accounts.account_id` → Primary Key
- `accounts.customer_id` → Foreign Key referencing `customers.customer_id`

The tool can identify these because the database already stores constraint definitions.

### Step 5 – Discover relationships

From the foreign-key definitions, the tool can determine:

```text
customers (1) → accounts (many)
```

One customer can have multiple accounts.

It stores the source table, source column, target table, target column and relationship type in the Metadata Repository.

### Step 6 – Populate the Metadata Repository

The tool inserts or updates the discovered metadata in tables such as:

- `data_sources`
- `schemas`
- `tables`
- `columns`
- `constraints`
- `relationships`

It can repeat the scan periodically to detect new tables, changed columns or removed objects.

---

## 3. Implementing this with PostgreSQL

Suppose your PostgreSQL customer database contains these tables.

**customers**

| Column | Type | Key |
|--------|------|-----|
| customer_id | INTEGER | PK |
| customer_name | VARCHAR | |
| email | VARCHAR | |

**accounts**

| Column | Type | Key |
|--------|------|-----|
| account_id | INTEGER | PK |
| customer_id | INTEGER | FK |
| balance | DECIMAL | |

**transactions**

| Column | Type | Key |
|--------|------|-----|
| transaction_id | INTEGER | PK |
| account_id | INTEGER | FK |
| amount | DECIMAL | |

The developer does not have to enter this structure manually. The discovery tool can query PostgreSQL's built-in metadata views.

### A. Discover all tables

```sql
SELECT
    table_schema,
    table_name,
    table_type
FROM information_schema.tables
WHERE table_schema NOT IN (
    'information_schema',
    'pg_catalog'
)
AND table_type = 'BASE TABLE'
ORDER BY table_schema, table_name;
```

This discovers the tables available to the connected database user.

### B. Discover all columns and data types

```sql
SELECT
    table_schema,
    table_name,
    column_name,
    data_type,
    is_nullable,
    ordinal_position
FROM information_schema.columns
WHERE table_schema = 'public'
ORDER BY table_name, ordinal_position;
```

Example output:

| Table | Column | Data type |
|-------|--------|-----------|
| customers | customer_id | integer |
| customers | customer_name | character varying |
| accounts | account_id | integer |
| accounts | customer_id | integer |
| accounts | balance | numeric |

### C. Discover primary keys

```sql
SELECT
    tc.table_name,
    kcu.column_name,
    tc.constraint_name
FROM information_schema.table_constraints tc
JOIN information_schema.key_column_usage kcu
    ON tc.constraint_name = kcu.constraint_name
    AND tc.table_schema = kcu.table_schema
    AND tc.table_name = kcu.table_name
WHERE tc.constraint_type = 'PRIMARY KEY'
  AND tc.table_schema = 'public';
```

This identifies which columns are primary keys.

### D. Discover foreign keys and relationships

This is particularly important because it connects to SQL JOINs.

```sql
SELECT
    tc.table_name AS source_table,
    kcu.column_name AS source_column,
    ccu.table_name AS target_table,
    ccu.column_name AS target_column,
    tc.constraint_name
FROM information_schema.table_constraints tc
JOIN information_schema.key_column_usage kcu
    ON tc.constraint_name = kcu.constraint_name
    AND tc.constraint_schema = kcu.constraint_schema
JOIN information_schema.constraint_column_usage ccu
    ON ccu.constraint_name = tc.constraint_name
    AND ccu.constraint_schema = tc.constraint_schema
WHERE tc.constraint_type = 'FOREIGN KEY'
  AND tc.constraint_schema = 'public';
```

Example output:

| Source table | Source column | Target table | Target column |
|--------------|---------------|--------------|---------------|
| accounts | customer_id | customers | customer_id |
| transactions | account_id | accounts | account_id |

The discovery tool now knows the relationships without a developer manually entering them.

> **Note:** These queries discover *declared* constraints. If a database has no foreign-key constraint, the tool cannot guarantee that a relationship exists just by looking at column names. It may *suggest* a relationship based on matching columns, but that needs validation.

---

## 4. What happens after discovery? How is the Metadata Repository populated?

Suppose the tool has discovered the following:

```text
Database: customer_db

Table: customers
    customer_id INTEGER (PK)
    customer_name VARCHAR
    email VARCHAR

Table: accounts
    account_id INTEGER (PK)
    customer_id INTEGER (FK)
    balance DECIMAL

Relationship:
    accounts.customer_id
        |
        v
    customers.customer_id
```

It converts this into records in the Metadata Repository. A simplified structure:

**1. `data_sources`**

| source_id | database_name | database_type |
|-----------|---------------|---------------|
| 1 | customer_db | PostgreSQL |
| 2 | employee_db | MySQL |

**2. `tables_metadata`**

| table_id | source_id | table_name |
|----------|-----------|------------|
| 101 | 1 | customers |
| 102 | 1 | accounts |
| 103 | 1 | transactions |

**3. `columns_metadata`**

| table_id | column_name | data_type |
|----------|-------------|-----------|
| 101 | customer_id | INTEGER |
| 101 | customer_name | VARCHAR |
| 102 | account_id | INTEGER |
| 102 | customer_id | INTEGER |

**4. `relationships_metadata`**

| source | target |
|--------|--------|
| accounts.customer_id | customers.customer_id |
| transactions.account_id | accounts.account_id |

The discovery tool performs `INSERT` or `UPDATE` operations to populate these tables. For example:

```sql
INSERT INTO tables_metadata
    (source_id, table_name)
VALUES
    (1, 'customers'),
    (1, 'accounts');
```

A production implementation would also maintain stable object identifiers, schema names, constraint details, timestamps and change history.

> **Important:** The Metadata Repository is **not** copying your customer records, account balances or transaction records. It stores descriptions of the database *structure*.

---

## 5. How does the same process work for MySQL and other databases?

Most relational databases maintain their own system catalogs or metadata views. The discovery tool uses a database-specific connector and reads the relevant catalog.

| Database | Where schema metadata is discovered |
|----------|-------------------------------------|
| PostgreSQL | `information_schema`, `pg_catalog` |
| MySQL | `information_schema` |
| SQL Server | `INFORMATION_SCHEMA`, `sys` catalog views |
| Oracle | `ALL_TABLES`, `ALL_TAB_COLUMNS`, `ALL_CONSTRAINTS` |
| Snowflake | `INFORMATION_SCHEMA`, account usage views |

**MySQL – discover tables:**

```sql
SELECT
    table_schema,
    table_name
FROM information_schema.tables
WHERE table_schema = 'employee_db'
  AND table_type = 'BASE TABLE';
```

**MySQL – discover columns:**

```sql
SELECT
    table_name,
    column_name,
    data_type,
    is_nullable
FROM information_schema.columns
WHERE table_schema = 'employee_db';
```

**MySQL – discover foreign keys:**

```sql
SELECT
    table_name AS source_table,
    column_name AS source_column,
    referenced_table_name AS target_table,
    referenced_column_name AS target_column
FROM information_schema.key_column_usage
WHERE table_schema = 'employee_db'
  AND referenced_table_name IS NOT NULL;
```

The SQL differs slightly between database engines, but the discovery process is conceptually the same.

---

## 6. Which tools automatically perform this work?

You don't necessarily need to build the entire discovery engine yourself. Existing tools include:

1. **[OpenMetadata](https://github.com/open-metadata/OpenMetadata)**
   - Connects to databases such as PostgreSQL and MySQL.
   - Discovers databases, schemas, tables and columns.
   - Collects primary-key and foreign-key information where supported.
   - Provides a central metadata catalog and lineage capabilities.
2. **DataHub**
   - Uses ingestion connectors to collect metadata.
   - Supports database schema discovery.
   - Maintains relationships between data assets.
   - Supports search, ownership, lineage and governance.
3. **Apache Atlas**
   - Provides metadata management and governance.
   - Tracks data assets and their relationships.
   - Supports lineage and classification.
4. **AWS Glue Data Catalog**
   - Uses crawlers to discover supported data sources.
   - Infers schemas and creates catalog tables.
   - Commonly used in AWS analytics and data lake architectures.

---

## 7. How does automatic discovery handle future database changes?

Imagine a developer creates a new table next month:

```sql
CREATE TABLE loans (
    loan_id INT PRIMARY KEY,
    customer_id INT,
    loan_amount DECIMAL(12,2)
);
```

A discovery tool can run again and detect:

- New table: `loans`
- New columns: `loan_id`, `customer_id`, `loan_amount`
- New primary key: `loan_id`

It then updates the Metadata Repository.

**Example: scheduled metadata discovery**

| Time | Action |
|------|--------|
| Monday, 9:00 AM | Scan database and discover 10 tables. |
| Tuesday, 9:00 AM | Scan again. Discover a new `loans` table. |
| Tuesday, 9:01 AM | Update the Metadata Repository with the new table and columns. |
| Tuesday, 9:02 AM | Record the schema change in metadata history and make it searchable. |

The schedule is configurable. Some systems use scheduled scans; others use event-driven or incremental ingestion. This is called **metadata synchronization** or **metadata ingestion**.

> **Production detail:** Tools should also detect deleted tables, renamed columns, changed data types and changed constraints. They should not blindly delete historical metadata; they need to preserve change history and handle failed or partial scans.

---

## 8. How does this help SQL JOIN and AI Agent use cases?

Suppose you ask an AI Agent:

> Find the customer name, account balance and transaction amount for customer 101.

The agent does not need to guess table names or column relationships. It can first search the Metadata Repository.

```mermaid
flowchart TD
    Q[User question<br/>Find customer name, account balance and transaction amount for customer 101]
    M[1. Metadata Repository<br/>customers.customer_id, accounts.customer_id, transactions.account_id<br/>and their PK/FK relationships]
    A[2. AI Agent generates SQL]
    D[3. SQL Database executes the query<br/>and returns matching business records]

    Q --> M --> A --> D
```

Generated SQL:

```sql
SELECT
    c.customer_name,
    a.balance,
    t.amount
FROM customers c
JOIN accounts a
    ON c.customer_id = a.customer_id
JOIN transactions t
    ON a.account_id = t.account_id
WHERE c.customer_id = 101;
```

Notice the division of responsibility:

- The **Metadata Repository** tells the AI Agent which tables, columns and relationships exist.
- The **AI Agent** generates the SQL.
- The **Database** executes the SQL and returns actual records.

For an enterprise banking system, you must also validate generated SQL, enforce user permissions, restrict access to sensitive columns, use read-only access where appropriate, and audit executions.

---

## 9. Implementation in an Enterprise RAG / AI Agent learning project

You could build a small Schema Discovery Service using FastAPI and PostgreSQL.

```mermaid
flowchart TD
    UI[Angular 19 Dashboard<br/>Add database connection, start scan, view discovered metadata]
    API[FastAPI – Schema Discovery Service<br/>PostgreSQL connector, MySQL connector, schema scanner, metadata mapper]
    REPO[(Metadata Repository – PostgreSQL<br/>Sources, schemas, tables, columns, constraints, relationships)]
    AI[AI Agent / Text-to-SQL / RAG<br/>Uses discovered metadata to understand and search enterprise data]

    UI --> API --> REPO --> AI
```

Suggested FastAPI endpoints:

| Endpoint | Responsibility |
|----------|----------------|
| `POST /connections` | Register a database connection |
| `POST /discovery/scan/{id}` | Start schema discovery |
| `GET /metadata/tables` | List discovered tables |
| `GET /metadata/columns/{table}` | List table columns |
| `GET /metadata/relationships` | List PK/FK relationships |
| `GET /discovery/history` | View previous scan results |

For implementation, use **SQLAlchemy inspection** for database-independent schema inspection, with database-specific queries when you need richer constraint information.

**Recommendation:** Start with PostgreSQL only. Automatically discover tables, columns, primary keys and foreign keys, and save the results into a separate Metadata Repository. Then add MySQL as the second connector.

---

## 10. Check your understanding

**1. Which component actually discovers tables and columns?**
- Metadata Repository
- **Schema Discovery Tool** ✅
- AI Agent

The Schema Discovery Tool connects to the database and reads its system catalogs.

**2. Where does PostgreSQL store information about its own tables and columns?**
- Only in Qdrant
- **System catalogs and `information_schema`** ✅
- Only in the Metadata Repository

PostgreSQL exposes its structural metadata through `information_schema` and `pg_catalog`.

**3. Who executes the SQL JOIN generated by an AI Agent?**
- Metadata Repository
- Schema Discovery Tool
- **Database engine** ✅

The database engine executes the SQL and returns actual business records.

**Score: 3 / 3**
