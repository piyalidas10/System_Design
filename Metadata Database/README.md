# Metadata Database – Complete Explanation from Beginner to Enterprise Architecture

Let's understand Metadata Database step by step, starting with a simple real-world example and then moving towards how companies use it in enterprise applications, cloud platforms, Big Data, and AI Agent systems.

The most important thing to understand first is:

> A Metadata Database stores information that describes other data. It generally does not store the actual business content; it stores information about that content.

For example, imagine you have 10,000 PDF documents in a document management system.

- The actual PDF files contain business information.
- The metadata database stores information about those PDFs, such as their names, sizes, owners, upload dates, file locations, permissions, and document categories.

---

## Table of Contents

1. [What is Metadata?](#1-what-is-metadata)
2. [Real-world examples of Metadata](#2-real-world-examples-of-metadata)
3. [What exactly is a Metadata Database?](#3-what-exactly-is-a-metadata-database)
4. [Three major types of Metadata](#4-three-major-types-of-metadata)
5. [How does a Metadata Database work?](#5-how-does-a-metadata-database-work)
6. [How do we design a Metadata Database?](#6-how-do-we-design-a-metadata-database)
7. [Metadata Database vs Traditional Database](#7-metadata-database-vs-traditional-database)
8. [Which database technologies are used for Metadata?](#8-which-database-technologies-are-used-for-metadata)
9. [Metadata Database vs Data Catalog vs Data Dictionary](#9-metadata-database-vs-data-catalog-vs-data-dictionary)
10. [What is Data Lineage?](#10-what-is-data-lineage)
11. [Metadata Database in AI, RAG and AI Agents](#11-metadata-database-in-ai-rag-and-ai-agents)
12. [Metadata Database for AI Agent Systems](#12-metadata-database-for-ai-agent-systems)
13. [Metadata Database and Security](#13-metadata-database-and-security)
14. [Important Metadata Database concepts](#14-important-metadata-database-concepts)
15. [Where should you store metadata?](#15-where-should-you-store-metadata)
16. [Complete Enterprise Architecture – How everything connects](#16-complete-enterprise-architecture--how-everything-connects)
17. [Common mistakes developers make](#17-common-mistakes-developers-make)
18. [Practical project you can build](#18-practical-project-you-can-build)
19. [Final revision – Remember these differences](#19-final-revision--remember-these-differences)
20. [How many types of metadata are saved inside a Metadata Database?](#20-how-many-types-of-metadata-are-saved-inside-a-metadata-database)
21. [Is metadata stored in a database?](#21-is-metadata-stored-in-a-database)

---

## 1. What is Metadata?

Let's first understand the word itself.

**Metadata = Data about Data**

Consider an employee record:

### Actual employee data

| Field | Value |
|---|---|
| Employee ID | EMP101 |
| Name | Rahul |
| Department | IT |
| Salary | ₹80,000 |
| Location | Kolkata |

### Metadata describing this record

| Metadata field | Value |
|---|---|
| Table name | Employees |
| Database name | HR_DB |
| Column type of Salary | DECIMAL |
| Record created | 2026-11-20 |
| Last updated | 2026-11-25 |
| Data owner | HR Department |
| Access classification | Confidential |

Notice the difference:

- Employee data tells us about Rahul.
- Metadata tells us about how Rahul's information is stored, managed, classified, and accessed.

### What does a Metadata Database do differently?

Imagine your enterprise has 100 databases, 5,000 tables, and millions of records.

You don't know:

- Which database contains employee information?
- Which table contains salary?
- Which column connects employees and departments?
- What is the relationship between two tables?
- What does a particular column mean?

You would have to investigate database schemas and documentation.

A Metadata Database can maintain this information centrally.

**Example – Metadata Database: `metadata_db`**

**Table: `data_assets`**

| asset_id | asset_name | database |
|---|---|---|
| 1 | employees | HR_DB |
| 2 | departments | HR_DB |
| 3 | salaries | PAYROLL_DB |

**Table: `column_metadata`**

| table_name | column_name | data_type |
|---|---|---|
| employees | employee_id | INTEGER |
| employees | department_id | INTEGER |
| departments | department_id | INTEGER |
| salaries | employee_id | INTEGER |

**Table: `relationship_metadata`**

| source | target | relationship |
|---|---|---|
| employees.department_id | departments.department_id | FK |
| employees.employee_id | salaries.employee_id | FK |

Now an application can discover the relationships between tables without manually inspecting every database.

---

## 2. Real-world examples of Metadata

Metadata is everywhere in technology.

### A. Image Metadata (EXIF)

- Image name: `employee.jpg`
- Image size: 2 MB
- Resolution: 1920 × 1080
- Camera model
- Date captured
- GPS location (if present)

### B. PDF Metadata

- File name
- Author
- Creation date
- Modification date
- Page count
- File size

### C. Database Metadata

- Database name
- Table names
- Column names
- Data types
- Primary keys
- Foreign keys
- Index definitions

### D. Cloud Storage Metadata

- Object ID
- Bucket name
- File location
- Storage class
- Access permissions
- Version number

---

## 3. What exactly is a Metadata Database?

A Metadata Database is a database designed to maintain and manage metadata about data assets.

For example, suppose an organization has these storage systems:

- PostgreSQL database
- MongoDB database
- Amazon S3 object storage
- Qdrant vector database
- Elasticsearch / OpenSearch
- Data warehouse

Instead of searching every storage system to discover what data exists, an organization can maintain a **central metadata repository**.

The central metadata repository can tell applications:

- What data is available?
- Where is the data stored?
- Who owns the data?
- What format is it in?
- Who can access it?
- When was it last updated?
- How was it created?
- Which other datasets depend on it?

This is particularly useful in large enterprise systems.

```mermaid
flowchart TD
    PG[(PostgreSQL)] --> MR
    MG[(MongoDB)] --> MR
    S3[(Amazon S3)] --> MR
    QD[(Qdrant)] --> MR
    ES[(Elasticsearch / OpenSearch)] --> MR
    DW[(Data Warehouse)] --> MR
    MR[(Central Metadata Repository)] --> APP[Applications / Users]
```

---

## 4. Three major types of Metadata

In enterprise applications, metadata is commonly classified into three categories.

### Type 1: Technical Metadata

Describes the technical structure of data.

Examples:

- Database name
- Table name
- Column name
- Data type
- Schema
- Index
- API endpoint
- File format

Example: `employee_salary` is a `DECIMAL` column in the `employees` table.

### Type 2: Business Metadata

Describes the business meaning of data.

Examples:

- Business owner
- Business definition
- Department
- Business rules
- Data classification
- Business glossary

Example: `employee_salary` means the monthly gross salary paid to an employee.

### Type 3: Operational Metadata

Describes how data is processed and maintained.

Examples:

- Data creation timestamp
- Last updated timestamp
- Data ingestion status
- Processing duration
- Job execution status
- Error details
- Data refresh frequency

Example: Employee data was last synchronized from the HR system at 10:30 AM.

There are also specialized metadata categories, such as **security metadata**, **provenance metadata**, and **statistical metadata**.

---

## 5. How does a Metadata Database work?

Let's understand using a practical example.

Suppose you are developing an enterprise document management application.

Your company uploads these files:

| Document | Type | Size |
|---|---|---|
| Employee.pdf | PDF | 2 MB |
| Banking.docx | DOCX | 5 MB |
| Invoice.xlsx | XLSX | 1 MB |

**Where do you store the actual files?** You could use:

- AWS S3
- Azure Blob Storage
- MinIO
- Local file storage

**Where do you store the metadata?** You could use PostgreSQL or MySQL.

### Workflow

1. User uploads `Employee.pdf`.
2. Backend receives the file.
3. Backend stores the actual file in object storage.
4. Backend collects its metadata.
5. Backend saves metadata in PostgreSQL.
6. When a user searches for a document, the application searches the metadata database.
7. The metadata database returns the document's storage location.
8. Backend retrieves the actual file from object storage.

```mermaid
sequenceDiagram
    participant U as User
    participant B as Backend
    participant O as Object Storage (S3 / MinIO)
    participant M as Metadata DB (PostgreSQL)
    U->>B: Upload Employee.pdf
    B->>O: Store actual file
    B->>B: Collect metadata
    B->>M: Save metadata (name, size, path, owner)
    U->>B: Search document
    B->>M: Query metadata
    M-->>B: Return storage location
    B->>O: Retrieve actual file
    O-->>B: File
    B-->>U: Document
```

> **Important:** The metadata database and the actual file storage are two different things.

---

## 6. How do we design a Metadata Database?

Let's design a small database using PostgreSQL.

Imagine that you want to maintain metadata for all documents uploaded by employees.

We can create the following tables in the database `metadata_db`.

### `documents` (main table)

| Column | Data type |
|---|---|
| document_id | UUID (PK) |
| file_name | VARCHAR |
| file_type | VARCHAR |
| file_size | BIGINT |
| storage_path | TEXT |
| owner_id | UUID |
| created_at | TIMESTAMP |
| updated_at | TIMESTAMP |

### `document_permissions`

| Column | Data type |
|---|---|
| permission_id | UUID (PK) |
| document_id | UUID (FK) |
| user_id | UUID |
| permission | VARCHAR |

### `document_tags`

| Column | Data type |
|---|---|
| tag_id | UUID (PK) |
| document_id | UUID (FK) |
| tag_name | VARCHAR |

These tables describe the files, their permissions, and their classification.

### Sample SQL

Create the database:

```sql
CREATE DATABASE metadata_db;
```

Create the `documents` table:

```sql
CREATE TABLE documents (
    document_id UUID PRIMARY KEY,
    file_name VARCHAR(255),
    file_type VARCHAR(50),
    file_size BIGINT,
    storage_path TEXT,
    owner_id UUID,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

Insert metadata:

```sql
INSERT INTO documents (
    document_id,
    file_name,
    file_type,
    file_size,
    storage_path,
    owner_id
)
VALUES (
    gen_random_uuid(),
    'Employee.pdf',
    'application/pdf',
    2097152,
    's3://company-docs/Employee.pdf',
    gen_random_uuid()
);
```

Search metadata:

```sql
SELECT *
FROM documents
WHERE file_name = 'Employee.pdf';
```

Find all PDF documents:

```sql
SELECT file_name, storage_path
FROM documents
WHERE file_type = 'application/pdf';
```

Notice that we are storing the file's **location**, not the complete PDF content.

---

## 7. Metadata Database vs Traditional Database

This is an important distinction.

| Feature | Traditional business DB | Metadata DB |
|---|---|---|
| Primary purpose | Store business data | Describe and manage data assets |
| Stores | Transactions, customers, orders | Schemas, owners, locations, attributes |
| Example | Banking DB | Data Catalog |
| Data | Account balance | Account table description |
| Main users | Business applications | Data engineers, administrators, platforms |

However, this distinction is about **purpose**, not necessarily database technology.

> **Important:** A metadata database can itself be a traditional relational database such as PostgreSQL.

For example, PostgreSQL can store:

- Customer transactions.
- Document metadata.
- Database schemas.
- Data catalog information.

The database technology does not determine whether the information is metadata. Its **purpose and content** do.

---

## 8. Which database technologies are used for Metadata?

There is no single mandatory technology.

| Database | Why it may be used |
|---|---|
| PostgreSQL | Relational metadata, relationships, transactions |
| MySQL | Structured metadata |
| MongoDB | Flexible, document-oriented metadata |
| Redis | Temporary metadata and caching |
| Elasticsearch | Metadata search and filtering |
| Neo4j | Relationships and data lineage |

For a typical enterprise application, **PostgreSQL is an excellent starting point**.

For large data platforms, you may also encounter specialized metadata management platforms such as:

- **Apache Atlas** – Metadata management and governance.
- **DataHub** – Metadata platform and data discovery.
- **OpenMetadata** – Data discovery, governance and observability.
- **AWS Glue Data Catalog** – Central metadata catalog for AWS data assets.

These are metadata management/catalog solutions, not simply interchangeable names for a database.

---

## 9. Metadata Database vs Data Catalog vs Data Dictionary

These three terms are related but not identical.

| Term | Meaning |
|---|---|
| Metadata Database | Stores metadata records |
| Data Catalog | Helps discover, search, understand, and govern data assets |
| Data Dictionary | Explains the structure and meaning of database fields |

Example: Suppose you have a banking database with an `accounts` table.

- **Metadata database** stores information about the `accounts` table.
- **Data catalog** helps employees discover the `accounts` table.
- **Data dictionary** explains what `account_number`, `balance`, and `status` mean.

---

## 10. What is Data Lineage?

Data lineage is another important concept associated with metadata.

It tells you **where data originated, how it moved, and how it was transformed**.

For example:

```mermaid
flowchart LR
    A["HR PostgreSQL Database<br/>Original employee records"] --> B["ETL Pipeline<br/>Extract, transform, load"]
    B --> C["Data Warehouse<br/>Cleaned employee information"]
    C --> D["Power BI Dashboard<br/>Employee analytics"]
```

Metadata records the relationships and transformations between these systems.

### Why is lineage important?

Suppose an employee dashboard shows an incorrect salary. Using lineage, an engineer can investigate:

- Which source table supplied the salary?
- Which ETL job transformed it?
- Which warehouse table contains it?
- Which dashboard uses it?

Without lineage, investigating these problems becomes difficult.

---

## 11. Metadata Database in AI, RAG and AI Agents

This is especially important when building enterprise AI systems.

Let's take an **Enterprise RAG Platform** as an example.

The architecture uses:

- Angular frontend
- FastAPI backend
- Ollama LLM
- Qdrant vector database
- Document upload
- Embeddings
- RAG retrieval

Suppose a user uploads three documents:

- `Banking_Policy.pdf`
- `Employee_Handbook.pdf`
- `Security_Guidelines.pdf`

Your RAG application needs to maintain information about these documents.

### What information should be stored?

| Metadata | Example |
|---|---|
| document_id | DOC101 |
| file_name | Banking_Policy.pdf |
| department | Banking |
| uploaded_by | EMP101 |
| uploaded_at | 2026-11-28 |
| document_type | PDF |
| version | 1.0 |
| classification | Confidential |
| storage_location | /uploads/DOC101.pdf |
| embedding_model | nomic-embed-text |
| vector_collection | rag_collection |
| processing_status | Completed |

### How does the architecture work?

Let's understand the complete process.

**Step 1: Document upload** – User uploads `Banking_Policy.pdf`.

**Step 2: Actual document storage** – FastAPI stores the original document in file storage.

**Step 3: Extract document content** – The backend extracts text from the PDF.

**Step 4: Generate chunks** – The extracted content is divided into smaller chunks. For example:

```text
Banking_Policy.pdf

Chunk 1: Account opening rules
Chunk 2: KYC requirements
Chunk 3: Transaction limits
Chunk 4: Security requirements
```

**Step 5: Generate embeddings** – Ollama's embedding model converts each chunk into a vector.

**Step 6: Store vectors in Qdrant** – Qdrant stores:

- Vector embeddings
- Chunk text or associated payload
- Document identifiers
- Other filtering metadata

**Step 7: Store document metadata** – PostgreSQL stores the document's lifecycle and management information. For example:

```json
{
  "document_id": "DOC101",
  "file_name": "Banking_Policy.pdf",
  "department": "Banking",
  "version": "1.0",
  "status": "COMPLETED",
  "vector_collection": "rag_collection"
}
```

```mermaid
flowchart TD
    U[User uploads Banking_Policy.pdf] --> F[FastAPI backend]
    F --> FS[(File storage - original document)]
    F --> T[Extract text]
    T --> C[Generate chunks]
    C --> E[Ollama embedding model]
    E --> Q[(Qdrant - vectors + payload)]
    F --> P[(PostgreSQL - document metadata)]
```

### What happens when a user asks a question?

User asks: *"Show me the KYC requirements from Banking Policy."*

The application:

1. Checks the user's permissions.
2. Uses metadata to identify accessible documents.
3. Searches Qdrant for relevant vectors.
4. Retrieves matching document chunks.
5. Sends those chunks to the LLM.
6. LLM generates the answer.
7. Application returns the answer with document references.

### Why do we need both PostgreSQL and Qdrant?

| PostgreSQL – Metadata | Qdrant – Vector Database |
|---|---|
| Document information | Vector embeddings |
| Document ownership | Similarity search |
| Version information | Chunk-level retrieval |
| Processing status | Vector payload |
| Access-control relationships | Metadata filtering |
| Document lifecycle | Semantic retrieval |

> **One important architectural detail:** Qdrant can also store metadata in its payload. You do not need to duplicate every field in PostgreSQL. Keep PostgreSQL as the **authoritative source** for document management and permissions, and use Qdrant payload for retrieval and filtering.

---

## 12. Metadata Database for AI Agent Systems

Now imagine you are building a banking AI Agent.

The agent has access to:

- Customer database
- Banking documents
- Payment APIs
- Account APIs
- MCP servers
- Multiple LLM models

How will the agent know which resources exist and how to use them? This is where metadata becomes useful.

An enterprise AI platform can maintain metadata about:

| Metadata category | Example |
|---|---|
| Agent metadata | Agent ID, name, description |
| Model metadata | Model name, version, provider |
| Tool metadata | Tool name, description, input schema |
| MCP metadata | Server name, available tools |
| API metadata | Endpoint, HTTP method, authentication requirements |
| RAG metadata | Document ID, collection, embedding model |
| Security metadata | Permissions, trust level, approval status |
| Execution metadata | Execution ID, status, duration |

For example, consider an MCP tool:

```json
{
  "tool_id": "TOOL101",
  "tool_name": "get_customer_balance",
  "description": "Retrieve customer account balance",
  "server": "banking-mcp-server",
  "input_schema": {
    "customer_id": "string"
  },
  "authentication": "OAuth2",
  "permission": "ACCOUNT_READ",
  "status": "APPROVED"
}
```

The metadata tells the AI platform what the tool does and how it is described.

> However, **metadata alone does not authorize execution**. The backend must independently enforce authentication, authorization, input validation, and approval policies.

> **Important enterprise concept:** A Metadata Database can act as a central **registry** for discovering agents, tools, models, APIs, and data assets. It is not itself the AI agent or the tool execution engine.

---

## 13. Metadata Database and Security

Metadata is also extremely important for enterprise security.

Consider a banking application. Your organization has three documents:

| Document | Classification |
|---|---|
| Public_FAQ.pdf | Public |
| Employee_Policy.pdf | Internal |
| Customer_Account_Data.pdf | Restricted |

The metadata database can maintain their classifications and ownership.

When a user asks a question, the application checks the user's access rights before retrieving information.

Example:

```text
User: Rahul
Role: Customer Support

Requested document:
Customer_Account_Data.pdf

Classification:
Restricted

Access:
Not authorized

Result:
Access denied
```

Metadata helps the system determine what policies apply, but **actual access must be enforced by trusted authorization services**.

Other security-related metadata includes:

- Data classification
- Data owner
- User permissions
- Retention period
- Encryption status
- Audit information
- Data residency
- Compliance requirements

---

## 14. Important Metadata Database concepts

As you move towards enterprise architecture, you should understand these concepts.

| Concept | Simple explanation |
|---|---|
| Schema Registry | Stores and manages data structure definitions |
| Metadata Catalog | Searchable inventory of data assets |
| Data Lineage | Tracks where data comes from and where it goes |
| Data Governance | Defines how data should be managed |
| Data Discovery | Helps users find relevant data |
| Data Classification | Identifies sensitive and non-sensitive data |
| Data Provenance | Records origin and history of data |
| Data Quality Metadata | Stores quality measurements |
| Versioning | Tracks changes to schemas and data assets |
| Data Retention | Defines how long data should be stored |

---

## 15. Where should you store metadata?

This depends on the application.

| Requirement | Recommended technology |
|---|---|
| Document metadata | PostgreSQL |
| Flexible JSON metadata | PostgreSQL JSONB / MongoDB |
| Vector chunk metadata | Qdrant payload |
| Metadata search | Elasticsearch / OpenSearch |
| Metadata caching | Redis |
| Enterprise data catalog | DataHub / OpenMetadata |
| Database schema definitions | Schema Registry / database catalog |

> Do not automatically create a separate metadata database for every application.

For example, your RAG application can use a **single PostgreSQL database** with separate tables for documents, permissions, ingestion jobs, and model configurations.

---

## 16. Complete Enterprise Architecture – How everything connects

Let's put everything together. An enterprise metadata management platform generally works like this:

1. **Data Sources**: PostgreSQL, MySQL, MongoDB, S3, APIs, Qdrant.
2. **Metadata Collectors**: Discover database schemas, tables, files, and other resources.
3. **Metadata Processing**: Extract, validate, and normalize metadata.
4. **Metadata Repository**: Store metadata in a database.
5. **Metadata Catalog**: Allow employees and applications to discover data.
6. **Governance Engine**: Apply ownership, classification, and policies.
7. **Lineage Engine**: Track data dependencies and transformations.
8. **Monitoring**: Track metadata changes, synchronization failures, and quality.

```mermaid
flowchart TD
    DS["Data Sources<br/>PostgreSQL, MySQL, MongoDB, S3, APIs, Qdrant"] --> MC[Metadata Collectors]
    MC --> MP["Metadata Processing<br/>extract, validate, normalize"]
    MP --> MR[(Metadata Repository)]
    MR --> CAT[Metadata Catalog]
    MR --> GOV[Governance Engine]
    MR --> LIN[Lineage Engine]
    MR --> MON[Monitoring]
    CAT --> USERS[Employees / Applications]
```

> One important distinction: a metadata repository, metadata catalog, and governance engine are **logical components**. They might be implemented by one platform or several different services.

---

## 17. Common mistakes developers make

Here are eight mistakes worth avoiding.

1. Storing actual business documents and metadata together without a clear reason.
2. Treating metadata as only file names and file sizes.
3. Not maintaining document versions.
4. Not maintaining metadata ownership.
5. Forgetting access-control metadata.
6. Not updating metadata when the original data changes.
7. Duplicating metadata across PostgreSQL, Redis, and Qdrant without defining which system is authoritative.
8. Assuming metadata is always trustworthy. Metadata can also be incorrect or maliciously manipulated.

---

## 18. Practical project you can build

I recommend building a small **Enterprise Metadata Management System** using the familiar Angular and FastAPI stack.

### Enterprise Metadata Management System – Practical learning project

#### Technology stack

| Component | Technology |
|---|---|
| Frontend | Angular 19 |
| Backend | FastAPI |
| Metadata database | PostgreSQL |
| Flexible metadata | PostgreSQL JSONB |
| Search | OpenSearch |
| Cache | Redis |
| File storage | MinIO |
| Vector database | Qdrant |
| AI | Ollama |

#### Features to implement (Implementation checklist – 0/12 completed)

- [ ] Register databases and data sources
- [ ] Register documents and files
- [ ] Store technical metadata
- [ ] Store business metadata
- [ ] Store operational metadata
- [ ] Implement metadata search and filtering
- [ ] Implement document ownership and permissions
- [ ] Implement version management
- [ ] Implement data lineage
- [ ] Build metadata dashboard
- [ ] Integrate metadata with RAG
- [ ] Build an AI agent tool registry

---

## 19. Final revision – Remember these differences

| Question | Answer |
|---|---|
| What is metadata? | Data about data |
| What is a metadata database? | A database that stores metadata |
| Does it store actual files? | Usually no |
| Can PostgreSQL be a metadata database? | Yes |
| Can MongoDB be a metadata database? | Yes |
| Can Qdrant store metadata? | Yes, through payloads |
| What is a data catalog? | A searchable inventory of data assets |
| What is data lineage? | History of data movement and transformation |
| Why do AI agents need metadata? | To discover and understand available resources and their descriptions |
| Does metadata automatically provide security? | No, security policies must be enforced separately |

### Recommended learning order

1. Metadata fundamentals.
2. Technical, business, and operational metadata.
3. Metadata database design using PostgreSQL.
4. Data catalog and data lineage.
5. Metadata in RAG architecture.
6. Metadata in MCP and AI Agent architecture.
7. Enterprise metadata governance and security.

The most important architectural idea is that **business data, metadata, and vector embeddings serve different purposes**, even though they can be stored in related systems.

This separation will help you design scalable enterprise RAG platforms and secure AI Agent architectures.

---

## 20. How many types of metadata are saved inside a Metadata Database?

### Is a Metadata Database like a Table of Contents (TOC)?

Yes! The understanding is almost correct. Think of a Metadata Database as an **advanced digital Table of Contents (TOC)** for an organization's data.

But there is one important difference:

- A Table of Contents tells you what chapters exist and where they are.
- A Metadata Database tells you **what data exists, where it is stored, what it means, who owns it, how it is structured, and how it is managed**.

#### 20.1 Table of Contents vs Metadata Database

**Book: Banking Technology – Table of Contents**

| Chapter | Page |
|---|---|
| Introduction | 1 |
| Banking Database | 20 |
| Security | 45 |
| AI Architecture | 80 |

**Metadata Database equivalent**

| Data asset | Location |
|---|---|
| Banking DB | PostgreSQL |
| Security documents | S3 |
| AI vectors | Qdrant |
| Employee records | HR Database |

The Metadata Database works like a TOC, but it contains much more information than just names and locations. For example, it can also tell you:

- Who owns the data.
- What format it uses.
- Who can access it.
- When it was updated.
- What other data depends on it.

### 20.2 How many types of metadata can be saved?

There is **no fixed number**. Organizations can define many metadata categories depending on their requirements. However, here are 10 important categories you should understand.

| # | Metadata type | What it describes | Example |
|---|---|---|---|
| 1 | Technical Metadata | Technical structure | Database name, table name, column name, data type, schema, indexes |
| 2 | Business Metadata | Business meaning | Business definitions, department, business owner, business rules |
| 3 | Operational Metadata | Processing and operations | Last updated date, job status, processing time, error details |
| 4 | Security Metadata | Security and access requirements | Access permissions, data classification, encryption requirements |
| 5 | Data Lineage Metadata | Where data comes from and where it goes | PostgreSQL → ETL → Data Warehouse → Dashboard |
| 6 | Structural Metadata | How data is organized | Relationships between tables, folders, document sections, columns |
| 7 | Descriptive Metadata | Helps users identify and discover data | File title, description, keywords, tags, author |
| 8 | Statistical Metadata | Statistical properties of data | Minimum, maximum, average, null count, number of records |
| 9 | Version Metadata | Changes to data structures and assets | Document version 1.0 → 2.0, schema version, modification history |
| 10 | Provenance Metadata | Origin and history of data | Who created the document, which system generated it, how it was obtained |

These are useful categories, **not ten mandatory database tables**. Some categories overlap, and different organizations use different classifications.

### 20.3 How are these types actually saved inside a Metadata Database?

Let's take an example of an enterprise banking application. Suppose the company has:

- Customer Database
- Employee Database
- Banking Policy PDF
- Transaction Database

The metadata database maintains records describing these assets. For example, imagine a metadata record for the **Customer Database**:

| Metadata category | Stored information |
|---|---|
| Technical | PostgreSQL, `customers` table, `customer_id` UUID |
| Business | Stores customer information |
| Operational | Last synchronized at 10:30 |
| Security | Confidential |
| Lineage | CRM → Customer DB |
| Structural | `customer_id` is primary key |
| Descriptive | Customer master records |
| Statistical | 100,000 customer records |
| Version | Schema v2 |
| Provenance | Created by CRM integration |

All these details describe the **same data asset**.

### 20.4 Does each metadata type require a separate table?

No. You have different database design options. For example, you could create:

**PostgreSQL: `metadata_db`**

| Table | Purpose |
|---|---|
| `data_assets` | Main information about databases, tables, files, and APIs |
| `technical_metadata` | Schema, columns, types, indexes |
| `business_metadata` | Definitions, owners, departments |
| `operational_metadata` | Processing status, timestamps, errors |
| `security_metadata` | Classification, policies, access requirements |
| `lineage_metadata` | Source, destination, transformations |

Other categories can be stored in additional tables or flexible **JSONB** columns.

This is **one possible relational design, not a mandatory schema**.

### 20.5 Knowledge check

**1. What does a Metadata Database primarily store?**

- Actual PDF files
- **Information describing data** ✅
- Only user passwords

It stores descriptions, structure, ownership, location, and other information about data assets.

**2. Is a Metadata Database similar to a Table of Contents?**

- **Yes, but it contains much more information** ✅
- No, they have nothing in common
- It stores only page numbers

Both help you discover and locate information. A metadata database also stores technical, business, security, and operational details.

**3. Is there a fixed number of metadata types?**

- Exactly 3
- Exactly 10
- **No, categories depend on requirements** ✅

The ten categories above are common examples, not a universal fixed standard.

**Score: 3/3**

### Suggested next learning step

Understand the difference between a **Metadata Database, Metadata Repository, Metadata Catalog, and Data Catalog**. These terms are closely related, but they represent different architectural concepts in enterprise systems.

---

## 21. Is metadata stored in a database?

Yes! Metadata is stored in a database, just like normal business data. But remember, metadata can be stored in **different places** depending on the application architecture.

### 21.1 Simple example

Suppose your company has a PostgreSQL database containing employee information.

**Database 1: `employee_db`** (actual business data)

| employee_id | name | department |
|---|---|---|
| 101 | Rahul | IT |
| 102 | Priya | HR |

Now suppose you create another PostgreSQL database.

**Database 2: `metadata_db`** (metadata describing the employee database)

| metadata_id | table_name | column_name | data_type |
|---|---|---|---|
| 1 | employees | employee_id | INTEGER |
| 2 | employees | name | VARCHAR |
| 3 | employees | department | VARCHAR |

### 21.2 Architecture

```mermaid
flowchart TD
    APP["Application / Backend<br/>FastAPI"] --> EDB[("Employee DB<br/>Business data: employee records, salary, department")]
    APP --> MDB[("Metadata DB<br/>Metadata: table names, columns, types, owners")]
```

### 21.3 Which databases can store metadata?

| Technology | Can store metadata? |
|---|---|
| PostgreSQL | Yes |
| MySQL | Yes |
| MongoDB | Yes |
| SQL Server | Yes |
| Oracle | Yes |
| Redis | Yes |
| Qdrant | Yes, through payloads |

### 21.4 Important: Metadata doesn't always need a separate database

PostgreSQL already maintains its own internal metadata. It knows:

- Which tables exist.
- Which columns exist.
- Their data types.
- Which indexes exist.
- Which constraints exist.

This information is available through PostgreSQL's system catalogs, such as `pg_catalog` and `information_schema`.

So you can have:

1. Metadata stored **inside the same database** as business data.
2. Metadata stored in a **separate metadata database**.
3. Metadata stored in a **specialized metadata catalog platform**.

Remember this simple concept:

- **Business Database** → Stores actual business information.
- **Metadata Database** → Stores information describing data.

Both can use the same database technology, such as PostgreSQL.

For your Enterprise RAG project, **PostgreSQL can store document metadata, while Qdrant stores embeddings and retrieval-related payloads**.
