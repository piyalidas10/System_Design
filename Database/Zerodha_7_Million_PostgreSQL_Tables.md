# **7 Million PostgreSQL Tables at Zerodha**

Source: Conference transcript | Speaker: Kailash Nadh, CTO of Zerodha | Duration: ~20 minutes

## **1. What is the talk about?**

The speaker explains how Zerodha built a reporting architecture capable of serving millions of users using:

- A massive financial database containing approximately **500 billion rows**.
- A single PostgreSQL results database.
- Approximately **7 million tables per day** in the results database.
- An asynchronous report-generation system called **DungBeetle**.

The central idea is to avoid running expensive reporting queries directly whenever users request reports.

## **2. The main problem: large database reporting**

Imagine a banking or stock-brokerage application.

Users request:

- Last week's transactions.
- Last year's financial statements.
- Historical account statements.
- Complex financial reports.

Some SQL queries are simple and return results instantly. Others involve:

- Hundreds of lines of SQL.
- Multiple JOIN operations.
- Cross-database JOINs.
- Hundreds of billions of underlying records.

Some queries take 10–30 seconds.

**The scaling problem:**

Imagine 2 million users requesting their financial statements simultaneously.

If every request executes a complex SQL query directly against the main database:

1. Thousands of database connections are opened.
2. Queries consume CPU, memory and I/O.
3. Connections remain occupied while queries execute.
4. Database performance degrades.
5. Eventually, the application becomes unavailable.

## **3. Solution: asynchronous report generation**

Instead of executing every report request immediately, requests are placed into queues.

The process:

1. User requests a report.
2. Application sends the request to middleware.
3. Middleware puts the job into a queue.
4. Workers execute queries according to database capacity.
5. Query results are stored in a separate results database.
6. Application retrieves the results when ready.

The user might see:

> "Your report is being generated. Please come back later."

This prevents the main database from being overloaded.

## **4. DungBeetle: the interesting architecture**

DungBeetle is the core innovation discussed in the talk. It is the middleware developed by Zerodha.

Important characteristics:

- Written in Go.
- Approximately 1,700 lines of code.
- Lightweight, single-binary application.
- Distributed and concurrent architecture.
- Multiple instances can run independently.
- Handles traffic control and asynchronous job processing.
- Separates reporting workloads from application logic.

### **Architecture diagram**

```mermaid
flowchart LR
    Users["Millions of Users"] --> App["Financial Application"]
    App -->|"HTTP API: Submit Report"| DB["DungBeetle Middleware"]
    DB --> Q["Job Queues"]
    Q --> W["Workers / DungBeetle Instances"]
    W -->|"Query"| FD["Large Financial Databases"]
    FD -->|"Results"| W
    W -->|"Store results"| RDB["PostgreSQL Results Database"]
    App -->|"Poll Job Status"| DB
    App -->|"Fetch Completed Results"| RDB
```

The most important architectural decision is that applications no longer need to directly execute expensive reporting queries against the large databases.

## **5. Tasks, Jobs and Results**

The speaker explains three important concepts.

| Concept | Meaning                          | Example                               |
| ------- | -------------------------------- | ------------------------------------- |
| Task    | Predefined SQL query             | Get profit entries by date            |
| Job     | Execution request for a task     | Generate report for a particular user |
| Result  | Output of the executed SQL query | Financial report rows                 |

### **How it works**

**Step 1: Define a task**

Every report is defined using an SQL query and a name.

Example:

```sql
SELECT *
FROM transactions
WHERE transaction_date BETWEEN
      '2026-01-01' AND '2026-01-31';
```

**Step 2: Create a job**

The application sends an HTTP request containing:

- Report name.
- Required parameters.
- Database identifier.

**Step 3: Check job status**

The application polls DungBeetle.

Possible statuses:

- Pending
- Completed

**Step 4: Store results**

After SQL execution finishes, the results are written into a newly created PostgreSQL table.

**Step 5: Retrieve results**

The application executes:

```sql
SELECT * FROM report_result_table;
```

The retrieval is fast because it reads the already-generated report rather than scanning the original massive database again.

## **6. The most interesting hack: 7 million PostgreSQL tables**

This is the most unusual part of the presentation.

Instead of storing all users' report results in one shared table, Zerodha creates a completely separate table for every completed report.

For example:

| User   | Requested report    | Result table |
| ------ | ------------------- | ------------ |
| User A | January statement   | report_001   |
| User B | January statement   | report_002   |
| User C | February statement  | report_003   |
| User D | Transaction history | report_004   |

Even when two users request the same report, each gets a separate result table.

Why?

- Results are generally small compared with the original dataset.
- Retrieving results becomes simple.
- Users can sort and filter cached results.
- Subsequent operations do not burden the original database.

**Important:** These tables are temporary report caches, not permanent financial records.

## **7. PostgreSQL infrastructure and performance**

The speaker shares some impressive infrastructure details.

| Metric                            | Value                          |
| --------------------------------- | ------------------------------ |
| Average tables in results DB/day  | **7 million**                  |
| vCPUs                             | **64**                         |
| RAM                               | **128 GB**                     |
| `pg_attribute` metadata table     | **48 GB**                      |
| Total metadata mentioned          | **60 GB**                      |
| Infrastructure                    | One PostgreSQL node on one EC2 instance |

An interesting observation:

PostgreSQL's internal `pg_attribute` catalog stores metadata about table columns. With millions of tables, the metadata itself becomes enormous.

The speaker mentions:

- `pg_attribute` grows to approximately 48 GB.
- Total metadata reaches approximately 60 GB.
- PostgreSQL restarts in approximately 3 seconds.

This demonstrates PostgreSQL's ability to handle an unusually large catalog in their particular architecture.

## **8. How do they clean up 7 million tables?**

This is another unusual engineering decision.

Normally, you might consider:

```sql
DROP TABLE report_001;
DROP TABLE report_002;
```

But with millions of tables, scanning and dropping them individually becomes impractical.

Their solution:

1. Stop PostgreSQL.
2. Detach the existing disk.
3. Attach a fresh disk.
4. Start PostgreSQL again.
5. Reset the results database overnight.

**Important concept:** The results database is disposable because it contains temporary report results, not the original financial records.

## **9. Distributed processing and multiple queues**

DungBeetle supports multiple instances and different queues for different workloads.

For example:

```mermaid
flowchart TD
    R["Incoming Report Requests"] --> HQ["Heavy Report Queue"]
    R --> LQ["Light Report Queue"]
    HQ --> HW["10 DungBeetle Instances"]
    LQ --> LW["2 DungBeetle Instances"]
    HW --> FD["Financial Database"]
    LW --> FD
    FD --> RC["PostgreSQL Results Cache"]
```

Why separate queues?

| Heavy reports            | Lightweight reports            |
| ------------------------ | ------------------------------ |
| Complex SQL queries      | Simple SQL queries             |
| More processing capacity | Less processing capacity       |
| Longer execution time    | Millisecond execution possible |
| More workers             | Fewer workers                  |

This helps control database load and isolate different workloads.

## **10. Type mapping between databases**

Another important implementation detail:

Reports can originate from different database systems, such as:

- PostgreSQL
- ClickHouse
- MariaDB

The middleware reads the output column types from the source database driver and maps them to compatible types in the PostgreSQL results database.

This allows different source databases to use a common results-storage layer.

## **11. Key architectural lessons**

| Lesson                   | Why it matters                                              |
| ------------------------ | ----------------------------------------------------------- |
| Asynchronous processing  | Prevents long-running requests from overwhelming databases. |
| Queue-based architecture | Controls how quickly database queries execute.              |
| Middleware separation    | Applications and reporting workloads scale independently.   |
| Results caching          | Avoids repeating expensive SQL queries.                     |
| Distributed workers      | Allows horizontal scaling of report processing.             |
| Workload isolation       | Heavy and lightweight queries can use separate queues.      |
| Disposable storage       | Temporary results can be cleaned up efficiently.            |
| PostgreSQL catalogs      | Database metadata can itself become a scaling challenge.    |

## **12. How this relates to the Enterprise Text-to-SQL project**

There is a useful architectural connection to the Angular + Node.js + PostgreSQL + Ollama enterprise Text-to-SQL project.

The current architecture executes read-only SQL queries through the backend. For simple queries, synchronous execution is reasonable.

However, consider a future requirement: a banking help desk executive requests a 10-year transaction statement containing millions of records.

Instead of keeping the HTTP request open while the database processes the query, you could introduce an asynchronous reporting layer.

```mermaid
flowchart TD
    A["Angular Application"] --> B["Node.js Express API"]
    B --> C["JWT / RBAC"]
    C --> D["SQL Validation and<br/>Read-only Policy"]
    D -->|"Simple Query"| E["PostgreSQL Banking DB"]
    D -->|"Heavy Report"| F["Report Job Queue"]
    F --> G["Report Workers"]
    G --> E
    G --> H["PostgreSQL Results Store"]
    B --> I["Job Status API"]
    B --> J["Report Results API"]
    J --> H
```

**What you could learn and implement from this architecture:**

1. Keep Ollama responsible for SQL generation, not report execution.
2. Keep Node.js responsible for authorization and SQL validation.
3. Introduce a queue for expensive report requests.
4. Use workers to control database query concurrency.
5. Store completed report results separately.
6. Allow Angular to poll job status and download completed reports.

For a 16 GB RAM local learning environment, you don't need to implement the full Zerodha architecture. Start with a lightweight queue and a small results table. Millions of PostgreSQL tables and dedicated EC2 infrastructure are unnecessary for an MVP.

## **Final takeaway**

The most important idea from this talk is:

**Don't make your main database repeatedly perform expensive work for every user request. Generate reports asynchronously, control database load, store the results separately, and let users retrieve those results independently.**

This is a powerful enterprise architecture pattern for banking, financial reporting, analytics and large-scale data platforms.
