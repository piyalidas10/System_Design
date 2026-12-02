# Database

## Database Types & Classification

Databases are classified into different categories based on how they store, organize, retrieve, and process data.

```
                              DATABASES
                                  │
      ┌───────────────┬───────────┴───────────┬───────────────┬───────────────┐
      ▼               ▼                       ▼               ▼               ▼
Relational (SQL)    NoSQL             Time-Series (TSDB)    Graph         Geospatial
(Tables & Rels)  (Flexible Schemas)   (Time-stamped data)  (Nodes & Edges) (Location/GPS)
                      │                                       ▲
        ┌─────────────┼─────────────┬─────────────┐           │
        ▼             ▼             ▼             ▼           ▼
    Document      Key-Value    Wide-Column      Ledger      Vector & Search
     (JSON)      (Key → Value)  (Col Families) (Immutable)   (Embeddings/Text)
```

---

### 1. Relational Database (SQL)

**Meaning:** A relational database stores structured data in tables consisting of rows and columns. Different tables are connected to each other through relationships.

#### Core Concepts:
- **Primary Key:** Uniquely identifies each record in a table.
- **Foreign Key:** Connects one table with a record in another table.
- **SQL (Structured Query Language):** Standard language used to query, update, and manage data.
- **ACID Compliance:** Guarantees reliable transactions (Atomicity, Consistency, Isolation, Durability).

#### Example: Banking Application

**Customers Table**
| customer_id (PK) | name  | city    |
| :--------------- | :---- | :------ |
| 101              | Rahul | Kolkata |
| 102              | Priya | Delhi   |

**Accounts Table**
| account_id (PK) | customer_id (FK) | balance |
| :-------------- | :--------------- | :------ |
| A101            | 101              | 50,000  |
| A102            | 102              | 75,000  |

*Here, `customer_id` acts as the Foreign Key connecting the `Accounts` table to the `Customers` table.*

#### Popular Databases:
- **PostgreSQL** (Advanced open-source object-relational DB)
- **MySQL** (Widely used open-source relational DB)
- **Oracle Database** (Enterprise-grade relational DB)
- **Microsoft SQL Server** (Enterprise DB by Microsoft)

#### Where is it used?
- Banking and financial transaction systems
- E-commerce order management and checkout
- Employee and payroll management (ERP / HRMS)
- Payment processing gateways
- Inventory management

---

### 2. NoSQL Database

**Meaning:** NoSQL ("Not Only SQL") databases store data using models other than traditional relational tables. They support dynamic/flexible schemas and scale out horizontally across distributed clusters.

There are four primary NoSQL models:

#### A. Document Database
Stores data as semi-structured, self-describing JSON/BSON-like documents.

```json
{
  "customerId": 101,
  "name": "Rahul",
  "address": {
    "city": "Kolkata",
    "country": "India"
  },
  "orders": [
    { "orderId": "ORD-1", "product": "Laptop", "amount": 80000 }
  ]
}
```

- **Popular Technologies:** MongoDB, Couchbase, Amazon DocumentDB, Google Cloud Firestore
- **Best Use Cases:** Product catalogs, user profiles, content management systems (CMS), blogging platforms.

#### B. Key-Value Database
Stores information as simple associative key-value pairs (`KEY → VALUE`). Offers ultra-low latency sub-millisecond lookups.

| Key | Value |
| :--- | :--- |
| `user:101` | `{"name": "Rahul", "role": "admin"}` |
| `user:102` | `{"name": "Priya", "role": "user"}` |
| `session:xyz123` | `{"userId": 101, "authenticated": true}` |

- **Popular Technologies:** Redis, Amazon DynamoDB, Memcached, Aerospike
- **Best Use Cases:** High-speed caching, user session management, rate limiting, leaderboards, real-time transient data.

#### C. Wide-Column Database
Stores data in column families (dynamic columns grouped by row key) rather than rigid relational tables. Designed for massive distributed write throughput and horizontal scaling.

```
Row Key (UserId) ─── Column Family (Profile) ──── [Name: "Rahul", Age: 30, City: "Kolkata"]
                 └── Column Family (Activity) ─── [LastLogin: "2026-11-30", Device: "Mobile"]
```

- **Popular Technologies:** Apache Cassandra, ScyllaDB, Apache HBase, Google Bigtable
- **Best Use Cases:** High-volume event logging, IoT telemetry, large-scale distributed analytics, messaging history.

#### D. Graph Database
Stores entities as nodes and connections as edges/relationships *(detailed in Section 4)*.

---

### 3. Time-Series Database (TSDB)

**Meaning:** A time-series database is purpose-built to ingest, index, compress, and query high-volume data associated with precise timestamps.

#### Example: Server Resource Monitoring
| Timestamp | CPU Usage | Memory Usage | Requests/sec |
| :--- | :--- | :--- | :--- |
| 10:00:01 | 30% | 4.2 GB | 120 |
| 10:00:02 | 45% | 4.4 GB | 180 |
| 10:00:03 | 60% | 4.8 GB | 250 |
| 10:00:04 | 75% | 5.1 GB | 340 |
| 10:00:05 | 40% | 4.5 GB | 160 |

*Every entry is uniquely indexed by time, allowing efficient downsampling, aggregation, and time-window queries.*

#### Popular Databases:
- **InfluxDB**
- **TimescaleDB** (PostgreSQL extension for time-series)
- **Prometheus**
- **QuestDB**
- **VictoriaMetrics**

#### Where is it used?
- Application Performance Monitoring (APM) and infrastructure telemetry (CPU/RAM/Disk/Network)
- Stock market ticker data and financial market price histories
- Industrial IoT sensor telemetry and weather/temperature monitoring
- Network traffic and bandwidth analytics

#### Real-World Example: Enterprise RAG / AI Platform
In an Enterprise RAG Platform, a TSDB monitors:
- Number of API requests per minute
- Average LLM response time & token generation rate
- Ollama / vLLM model inference latency
- Qdrant / Vector DB retrieval latency
- GPU, CPU, and RAM consumption trends over time

---

### 4. Graph Database

**Meaning:** A graph database represents data as:
- **Nodes:** Entities (e.g., Person, Account, Place, Product).
- **Edges:** Directed relationships connecting nodes (e.g., `FRIEND_OF`, `TRANSFERRED_TO`, `PURCHASED`).
- **Properties:** Key-value attributes attached to nodes and edges.

```
       [Rahul]
       /     \
  FRIEND    FOLLOWS
     /         \
    ▼           ▼
 [Priya] ───► [Amit]
        FRIEND
```

Instead of expensive, deeply nested SQL `JOIN` operations across multiple tables, graph databases traverse relationships via pointer hopping in constant or sub-linear time.

#### Popular Databases:
- **Neo4j** (Cypher query language)
- **Amazon Neptune**
- **ArangoDB**
- **Memgraph**

#### Where is it used?
- Social networking graphs (connections, followers, mutual friends)
- Fraud detection and anti-money laundering (AML)
- Real-time recommendation engines (collaborative filtering)
- Enterprise knowledge graphs and ontology modeling
- Identity and Access Management (IAM) role hierarchy mapping

#### Real-World Banking Example: Fraud Ring Detection
Suppose **Rahul** transfers ₹5,00,000 to **Priya**, and **Priya** immediately transfers ₹4,80,000 to **Amit**, who then disperses smaller amounts to multiple new accounts. A graph database enables investigators to traverse account transaction pathways instantly to uncover circular payments and money laundering networks.

---

### 5. Geospatial Database

**Meaning:** A geospatial database specializes in storing, indexing, and executing geometric and geographic spatial calculations (latitude, longitude, points, lines, polygons, spatial boundaries, and distance metrics).

#### Example: Spatial Coordinate Query
```
Restaurant (Point A):
Latitude:  22.5726° N
Longitude: 88.3639° E

Customer (Point B):
Latitude:  22.5958° N
Longitude: 88.2636° E
```

Query: *"Find all restaurants within a 5-kilometer radius of customer location Point B."*

#### Popular Databases:
- **PostgreSQL with PostGIS** (Industry standard for spatial data)
- **MongoDB** (Built-in 2dsphere / GeoJSON indexing)
- **Oracle Spatial and Graph**
- **Elasticsearch** (Geo-point and geo-shape queries)

#### Where is it used?
- Mapping and navigation systems (Google Maps, OpenStreetMap)
- Ride-hailing driver tracking and rider dispatch (Uber, Ola)
- Food and grocery delivery route optimization (Swiggy, Zomato, DoorDash)
- Location-based recommendations and geofencing marketing
- Logistics, fleet tracking, and geographical boundary analytics

#### Real-World Example: Durga Puja AI Companion Application
In an AI travel/event companion app, PostgreSQL + PostGIS can:
1. Store Durga Puja pandal locations with geo-coordinates (latitude/longitude).
2. Store user location upon GPS check-in.
3. Perform spatial bounding-box / radius queries to find pandals within 2 km.
4. Calculate walking or driving distances between pandals.
5. Compute optimized pandal-hopping tour routes.

---

### 6. Ledger Database

**Meaning:** A ledger database maintains a centralized, immutable, cryptographically verifiable, and append-only record of all data transactions. Once written, records cannot be altered, mutated, or deleted, ensuring complete auditability and non-repudiation.

<img src=".\Ledger Database Explained Visually.png" />

#### Example: Tamper-Evident Transaction Log
| Transaction ID | From Account | To Account | Amount | Cryptographic Hash |
| :--- | :--- | :--- | :--- | :--- |
| `T101` | Rahul | Priya | ₹5,000 | `e3b0c442...` |
| `T102` | Priya | Amit | ₹2,000 | `7f83b165...` |
| `T103` | Amit | Rahul | ₹1,000 | `1b8a215e...` |

#### Core Idea
A Ledger Database is designed so that once a transaction record is committed, it cannot be silently or easily modified or deleted without detection.

#### Simple Example: Bank Transactions
Suppose Rahul transfers ₹5,000 to Priya.

**Original ledger record (Verified):**

| Transaction | Amount |
| :--- | :--- |
| Rahul → Priya | ₹5,000 |

The record is protected against undetected changes.

Now suppose someone tries to change ₹5,000 to ₹50,000:
- The system's integrity verification can detect the modification.
- The original record remains verifiable.
- An authorized correction can be added as a new transaction, rather than silently rewriting history.

#### Important Distinction
| Database Type | Can Records Be Changed? |
| :--- | :--- |
| Traditional relational DB | Yes, with permission |
| Ledger database | Designed to prevent or detect unauthorized changes |
| Blockchain | Uses distributed consensus and cryptographic mechanisms to make history difficult to alter |

> **Remember:** Ledger does not mean absolutely nobody can ever change anything. It means maintaining a trustworthy, tamper-evident history.

Think of it like a bank's audit register: you don't erase an old transaction; you record a correcting entry so the history remains traceable.

#### Popular Technologies:
- **Hyperledger Fabric** (Private distributed ledger framework)
- **Azure Confidential Ledger**
- **Amazon QLDB** (*Quantum Ledger Database - historical example*)

#### Where is it used?
- Financial audit trails and regulatory compliance accounting
- Supply chain provenance (tracking goods from manufacturer to consumer)
- Critical transaction history and ownership titles
- Healthcare and legal compliance record keeping
- Cross-organizational trust verification

> **Note:** A ledger database is not necessarily a blockchain. Blockchains are decentralized, peer-to-peer distributed ledgers using consensus algorithms (e.g., Proof of Stake), whereas ledger databases can be centralized while still providing cryptographic tamper-evidence.

---

### 7. Vector Databases

**Meaning:** Vector databases store high-dimensional mathematical representations (embeddings) of unstructured data (text, images, audio) and perform ultra-fast approximate nearest neighbor (ANN) vector similarity searches.

```
"How do I reset my password?"
          ↓ (Embedding Model)
[0.12, -0.45, 0.78, 0.05, ...]  (768 / 1536-dimensional vector)
          ↓
   Vector Database (Cosine / Dot Product / Euclidean Distance)
          ↓
Top-K Most Semantically Similar Knowledge Base Articles
```

- **Popular Technologies:** Qdrant, Pinecone, Milvus, Weaviate, pgvector (PostgreSQL extension), Chroma
- **Best Use Cases:** Retrieval-Augmented Generation (RAG), semantic search, AI recommendation systems, image/audio duplicate detection.

---

### 8. Search Databases / Search Engines

**Meaning:** Specialized databases optimized for fast inverted-index full-text search, fuzzy matching, language tokenization, stemming, and complex faceted filtering.

```
Search Query: "Angular authentication best practices"
                      ↓
               Inverted Index
                      ↓
Ranked and highlighted matching document results in milliseconds
```

- **Popular Technologies:** Elasticsearch, OpenSearch, Apache Solr, Meilisearch
- **Best Use Cases:** E-commerce product search with typo tolerance, application log aggregation (ELK stack), document text search.

---

## 8. Summary Comparison of Database Types

| Database Category | Primary Data Structure | Key Strength | Best Suited For | Popular Examples |
| :--- | :--- | :--- | :--- | :--- |
| **Relational (SQL)** | Tables (Rows & Columns) | ACID transactions, strict schema | Core business transactions & relations | PostgreSQL, MySQL, Oracle, SQL Server |
| **NoSQL Document** | JSON / BSON Documents | Flexible schema, nested entities | Product catalogs, user profiles, CMS | MongoDB, Couchbase, Firestore |
| **NoSQL Key-Value** | Key → Value pairs | Ultra-low latency lookups | Caching, sessions, rate limiting | Redis, Memcached, DynamoDB |
| **NoSQL Wide-Column** | Column families per row | Massive write scalability | IoT metrics, event streams, high-volume data | Apache Cassandra, ScyllaDB, HBase |
| **Time-Series (TSDB)** | Timestamp + Metric values | High-speed time-indexed queries | Infrastructure monitoring, APM, IoT telemetry | InfluxDB, TimescaleDB, Prometheus |
| **Graph** | Nodes + Edges + Properties | Fast relationship traversal | Social networks, fraud rings, recommendation | Neo4j, Amazon Neptune, ArangoDB |
| **Geospatial** | Coordinates, Polygons, Geometry | Spatial calculations & radius search | Maps, driver tracking, delivery routing | PostGIS (PostgreSQL), MongoDB Geo |
| **Ledger** | Cryptographic append-only log | Immutable, tamper-evident audit trail | Banking audits, supply chain, compliance | Hyperledger Fabric, Azure Confidential Ledger |
| **Vector** | High-dimensional Embeddings | Semantic similarity search (ANN) | RAG, GenAI assistants, similarity search | Qdrant, Pinecone, Milvus, Weaviate |
| **Search Engine** | Inverted Indexes | Full-text search & text analytics | Product search, log analytics, filtering | Elasticsearch, OpenSearch, Meilisearch |

---

## 9. Polyglot Persistence: Choosing Databases for Enterprise Systems

In modern enterprise architectures, a single application rarely relies on just one database type. Instead, systems apply **Polyglot Persistence**—choosing the right database technology for each specific workload.

### Real-World Enterprise Banking Application Architecture

| Application Capability | Recommended Database | Reason for Choice |
| :--- | :--- | :--- |
| **Customer Accounts & Balances** | **PostgreSQL** | Strict ACID guarantees prevent dirty reads or balance inconsistencies. |
| **Money Transfers & Payments** | **PostgreSQL** | Atomic transactions ensure double-entry accounting integrity. |
| **User Session & Auth Token Cache** | **Redis** | In-memory key-value store provides sub-millisecond authentication verification. |
| **KYC / Flexible Customer Documents** | **MongoDB** | JSON documents accommodate varying document types and changing schemas. |
| **Fraud & Suspicious Network Analysis** | **Neo4j** | Traverses relationships between accounts and transfers in real time. |
| **API & Server Metrics Monitoring** | **Prometheus / TimescaleDB** | Optimized for time-stamped metric rollups and performance alerts. |
| **ATM & Branch Locator** | **PostgreSQL + PostGIS** | Executes spatial distance and nearest-branch queries. |
| **Immutable Compliance & Audit Trail** | **Ledger Technology** | Tamper-proof, cryptographically verifiable history for regulators. |
| **Customer Support Knowledge Base / RAG** | **Qdrant** | Vector similarity retrieval for LLM-powered virtual assistants. |
| **Transaction & Statement Search** | **Elasticsearch** | Fast full-text and filtered historical transaction search. |

> **Architectural Principle:** Do not over-engineer by introducing every database type on day one. Select databases based on actual workload characteristics, data consistency requirements, query patterns, and operational team expertise.

---

## 10. Database Learning Roadmap

For mastering system design and software engineering, follow this progressive database learning path:

```
Step 1: PostgreSQL  ──► Master relational modeling, ACID, indexes, constraints, and SQL.
   │
Step 2: Redis       ──► Understand caching strategies, eviction policies, sessions, and pub/sub.
   │
Step 3: MongoDB     ──► Learn document modeling, aggregation pipelines, and flexible schemas.
   │
Step 4: PostGIS     ──► Learn spatial indexing (R-Tree/GiST) and geographic coordinate queries.
   │
Step 5: TimescaleDB ──► Learn time-series hypertables, chunking, and continuous aggregations.
   │
Step 6: Neo4j       ──► Master graph modeling, Cypher syntax, and relationship traversal.
   │
Step 7: Qdrant      ──► Learn vector embeddings, HNSW indexing, and RAG retrieval pipelines.
```

---

## Structured, Unstructured, Semi Structured data

### 1. Structured Data

Data has a fixed schema and follows a well-defined format.

Think: rows + columns.

Example:
|  ID | Name  | Age | City    |
| --: | ----- | --: | ------- |
| 101 | John  |  30 | Kolkata |
| 102 | Alice |  28 | Mumbai  |

```
User
----------------
id       INTEGER
name     VARCHAR
age      INTEGER
city     VARCHAR
```

Characteristics:
- Fixed schema
- Easy to query
- Highly organized
- Usually stored in relational databases

Examples:
- Customer records
- Bank transactions
- Employee information
- Product inventory
- Orders

Databases: PostgreSQL, MySQL, Oracle, SQL Server

### 2. Semi-Structured Data

Data doesn't follow a strict table structure, but it contains tags, keys, metadata, or hierarchy that provide structure.

Think: JSON / XML.

Example:
```
{
  "id": 101,
  "name": "John",
  "skills": [
    "Angular",
    "Python",
    "PostgreSQL"
  ],
  "address": {
    "city": "Kolkata",
    "country": "India"
  }
}
```
Notice that another user could have completely different fields:
```
{
  "id": 102,
  "name": "Alice",
  "experience": 5
}
```
There isn't necessarily a fixed set of columns.

Characteristics:
- Flexible schema
- Self-describing
- Hierarchical/nested
- Easier to evolve than structured data

Examples:
- JSON
- XML
- YAML
- Application API responses
- Configuration files
- Event messages

Databases: MongoDB, Couchbase, DynamoDB

### 3. Unstructured Data

Data doesn't have a predefined data model or organized structure that a traditional database can easily represent.

Examples:   
📄 PDF documents  
🖼️ Images   
🎥 Videos   
🎵 Audio 
📧 Emails   
📝 Word documents 
📑 Scanned documents 

For example, a resume PDF might contain:
```
John Doe

Senior Software Engineer

Experience:
8 years

Skills:
Angular
Python
AWS
PostgreSQL
```
The content is meaningful to humans, but it isn't naturally organized into rows and columns.

Characteristics:
- No fixed schema
- Large and varied
- Requires specialized processing
- Often processed using search, AI, OCR, or embeddings

Storage: Object storage such as S3/Azure Blob/GCS, file systems, document stores, etc.

### The easiest way to remember
```
STRUCTURED
    ↓
Fixed schema
    ↓
Tables
    ↓
PostgreSQL / MySQL


SEMI-STRUCTURED
    ↓
Flexible schema
    ↓
JSON / XML
    ↓
MongoDB / DynamoDB


UNSTRUCTURED
    ↓
No predefined schema
    ↓
PDF / Image / Video / Audio
    ↓
Object Storage + Search / AI
```

### Real-world example: IT Helpdesk

Suppose you build an IT Helpdesk system.

**Structured:**
```
Ticket
--------------------------------
id | user_id | status | priority
1  | 101     | OPEN   | HIGH
2  | 102     | CLOSED | LOW
```
→ PostgreSQL

**Semi-structured:**
```
{
  "ticketId": 101,
  "metadata": {
    "browser": "Chrome",
    "os": "Windows 11",
    "device": "Laptop"
  }
}
```
→ PostgreSQL JSONB / MongoDB

**Unstructured:**
```
incident-report.pdf
screenshot.png
error-log.txt
voice-recording.mp3
```
→ Object storage

And if you want an AI/RAG system to understand those documents:
```
PDF / DOCX / TXT
       ↓
   Text Extraction
       ↓
     Chunking
       ↓
    Embeddings
       ↓
      Qdrant
       ↓
    RAG / LLM
```
So, in modern systems, structured + semi-structured + unstructured data often coexist rather than using only one type.


## Database Performance/Scaling Techniques
Yes — these are four major database performance/scaling techniques, but they solve different bottlenecks. The easiest way to understand them is as a progression:
```
Scale → Replicate → Partition → Shard
```
> Scaling increases database capacity, either vertically by adding CPU/RAM or horizontally by adding nodes. Replication creates copies of data, typically primary and read replicas, to improve read scalability and availability. Partitioning divides a large table into smaller logical partitions based on a key such as date or customer ID, improving query and maintenance efficiency. Sharding distributes those partitions across multiple database servers, allowing the system to scale datasets and workloads beyond the limits of a single database server.

```
Replication = copy the same data
Partitioning = split data logically
Sharding = split data across machines
Scaling = increase overall capacity
```

### 1. Scaling

Scaling means increasing the database's ability to handle more workload.

There are two types:

**Vertical Scaling (Scale Up)**

Increase resources of the same database server:
```
Before
Database Server
CPU: 4 cores
RAM: 16 GB
Disk: 500 GB

        ↓ Scale Up

After
Database Server
CPU: 16 cores
RAM: 64 GB
Disk: 2 TB
```

Good when:
- Traffic is moderate
- Database is still relatively simple
- You need a quick improvement
- The database supports larger machines

Limitation: there is a physical/resource ceiling.

**Horizontal Scaling (Scale Out)**

Add more database servers.
```
                Application
                     |
          +----------+----------+
          |          |          |
       DB Node 1  DB Node 2  DB Node 3
```
Horizontal scaling commonly leads to replication and sharding.

### 2. Replicas

Replication means maintaining copies of the database on multiple servers.

A common pattern is Primary + Read Replicas:
```
                  Application
                      |
                +-----+-----+
                |           |
             WRITE        READ
                |           |
           +----v----+  +----v----+
           | Primary |  | Replica |
           +----+----+  +---------+
                |
          Replication
                |
           +----v----+
           | Replica |
           +---------+
```
Example:
```
INSERT / UPDATE / DELETE
          ↓
       Primary

SELECT → Replica 1
SELECT → Replica 2
SELECT → Replica 3
```

**Why replicas improve performance**

Suppose you have:
```
10,000 requests/sec

9,000 READ
1,000 WRITE
```

Instead of making one database handle everything:
```
              DB
        10,000 req/sec
```

you can distribute reads:
```
              Primary
             1,000 writes
                  |
        +---------+---------+
        ↓         ↓         ↓
     Replica 1 Replica 2 Replica 3
      3,000      3,000      3,000
       reads      reads      reads
```
Important: Replicas primarily help with read scalability, not write scalability.

They can also improve availability/failover.

### 3. Partitioning

Partitioning divides one logical database/table into smaller pieces, usually while keeping them within the same database system.

For example, an orders table:
```
Orders
------------------------------------------------
id | customer | date       | amount
------------------------------------------------
1  | C101     | 2024-01-10 | 500
2  | C102     | 2024-03-15 | 800
3  | C103     | 2025-01-20 | 200
4  | C104     | 2026-02-10 | 900
...
```
Partition by year:
```
Orders
   |
   +---- orders_2024
   |
   +---- orders_2025
   |
   +---- orders_2026
```
A query like:
```
SELECT *
FROM orders
WHERE order_date >= '2026-01-01';
```
can potentially scan only:
```
orders_2026
```
instead of the entire table.

**Common partitioning strategies**

Range partitioning
```
2024 → Partition 1
2025 → Partition 2
2026 → Partition 3
```
List partitioning
```
India     → Partition 1
USA       → Partition 2
UK        → Partition 3
```
Hash partitioning
```
hash(customer_id)

        ↓

Partition 1
Partition 2
Partition 3
Partition 4
```
Partitioning is particularly useful for very large tables, query performance, maintenance, and data lifecycle management.

### 4. Sharding

Sharding is horizontal partitioning across multiple database servers.

This is the important distinction:
```
Partitioning can divide data within a database system. Sharding distributes those partitions across different database nodes.
```
For example, suppose you have 1 billion users.

Instead of:
```
                    Database
                 1 Billion Users
                       |
              Single DB Server
```
Shard by user_id:
```
                       Application
                            |
                     Shard Router
                            |
             +--------------+--------------+
             |              |              |
             ↓              ↓              ↓
          Shard 1        Shard 2        Shard 3
       user_id 0-99M  user_id 100-199M user_id 200-299M
```
Or using hashing:
```
shard = hash(user_id) % 4
```
So:
```
user 101 → hash → Shard 2
user 202 → hash → Shard 3
user 305 → hash → Shard 1
user 406 → hash → Shard 4
```
Now the workload is distributed across multiple machines.

**Sharding primarily helps with**
- Massive datasets
- Very high traffic
- Write scalability
- Storage limitations
- Distributing CPU/IO workload

But it introduces significant complexity:
- Cross-shard queries
- Transactions across shards
- Rebalancing
- Choosing a good shard key
- Hot shards
- Data migration

### The key difference

| Technique        | What is divided?   | Multiple DB servers? | Main benefit                    |
| ---------------- | ------------------ | -------------------: | ------------------------------- |
| **Scaling Up**   | Hardware resources |                    ❌ | More CPU/RAM/IO                 |
| **Replication**  | Copies of data     |                    ✅ | Read scalability + availability |
| **Partitioning** | Table/data         |            Usually ❌ | Query/maintenance efficiency    |
| **Sharding**     | Data               |                    ✅ | Massive horizontal scalability  |

### Think about it like a library

Imagine one huge library.

**Scaling**
```
Make the library building bigger
```
More CPU/RAM/storage.

**Replication**
```
Create additional copies of the library
```
Readers can go to different copies.

**Partitioning**
```
Organize books into sections
```
Computer Science → Section A    
Finance → Section B     
History → Section C     

**Sharding**
```
Create multiple library buildings
```
Library A → customers 1–1M      
Library B → customers 1M–2M     
Library C → customers 2M–3M     

### How they work together in a real system

A large production architecture may use all four:
```
                         Users
                           |
                           ↓
                    Load Balancer
                           |
                    Application Servers
                           |
                    Database Router
                           |
             +-------------+-------------+
             |             |             |
             ↓             ↓             ↓
          Shard 1       Shard 2       Shard 3
             |             |             |
          Primary       Primary       Primary
             |             |             |
          +--+--+       +--+--+       +--+--+
          ↓     ↓       ↓     ↓       ↓     ↓
        Read   Read   Read   Read   Read   Read
        Rep.   Rep.   Rep.   Rep.   Rep.   Rep.
```

And each shard may itself use partitioning:
```
Shard 1
   |
   +--- orders_2024
   +--- orders_2025
   +--- orders_2026
```
So the concepts are not mutually exclusive.