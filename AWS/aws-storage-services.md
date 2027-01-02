# AWS Storage Services: Amazon RDS and Amazon S3 Storage Classes

AWS offers different storage services for different kinds of data. This guide covers:

- **Amazon RDS**: managed relational database (structured data, SQL)
- **Amazon S3**: object storage (files, images, backups, logs)
- **S3 storage classes**: Standard, Standard-IA, Glacier Instant Retrieval, Glacier Deep Archive. These trade cost against access speed.

```mermaid
flowchart TD
    A[AWS Storage] --> B[Database storage]
    A --> C[Object storage]
    B --> RDS[Amazon RDS<br/>MySQL, PostgreSQL, Oracle, SQL Server, MariaDB, Aurora]
    C --> S3[Amazon S3]
    S3 --> S1[S3 Standard]
    S3 --> S2[S3 Standard-IA]
    S3 --> S3G[S3 Glacier Instant Retrieval]
    S3 --> S4[S3 Glacier Deep Archive]
```

---

## 0. Background: classifying data in a banking application

Before choosing an AWS storage service, classify the data in two separate ways:

1. **By structure:** what type of data is it? (structured, semi-structured, unstructured)
2. **By access frequency:** how often is it accessed? (hot, warm, cold)

There is no single fixed number of data types. These are the most useful classifications for understanding enterprise storage architecture.

```mermaid
flowchart TD
    D[Banking application data] --> S[By structure]
    D --> T[By access frequency]
    S --> S1[Structured]
    S --> S2[Semi-structured]
    S --> S3[Unstructured]
    T --> T1[Hot]
    T --> T2[Warm]
    T --> T3[Cold]
```

### 0.1 Classification by data structure

| Type | Description | Banking examples | AWS storage |
| --- | --- | --- | --- |
| **Structured** | Organized in rows and columns with a fixed schema | Customer ID, account number, transaction amount, account balance | **Amazon RDS** (PostgreSQL, MySQL) |
| **Semi-structured** | Some organization, but no fixed table structure | JSON, XML, application events, API responses | **Amazon S3**, Amazon DynamoDB or DocumentDB (MongoDB-compatible), Amazon OpenSearch Service (Elasticsearch) |
| **Unstructured** | No predefined structure | PDF statements, customer photos, KYC documents, audio recordings, videos | **Amazon S3** |

```mermaid
flowchart LR
    subgraph Structured
        A1[Account balance]
        A2[Transactions]
    end
    subgraph Semi[Semi-structured]
        B1[Customer profile JSON]
        B2[Application logs / events]
    end
    subgraph Unstructured
        C1[Statement PDFs]
        C2[KYC images]
        C3[Call recordings]
    end
    A1 & A2 --> RDS[(Amazon RDS)]
    B1 --> DOC[(DynamoDB / DocumentDB / S3)]
    B2 --> CW[CloudWatch Logs / S3]
    C1 & C2 & C3 --> S3[(Amazon S3)]
```

> MongoDB and Azure Blob Storage are the non-AWS equivalents. On AWS, the closest services are Amazon DocumentDB (MongoDB-compatible) and Amazon S3.

### 0.2 Classification by access frequency

This is particularly important in banking, because it drives cost.

| Temperature | Access | Banking examples | Typical storage | AWS service |
| --- | --- | --- | --- | --- |
| **Hot** | Frequent | Current balance, today's transactions, active customer sessions | High-performance databases, SSD storage | Amazon RDS (SSD-backed storage), S3 Standard |
| **Warm** | Occasional | Last 6 months' statements, previous transaction history, recently completed loan documents | Standard object storage, lower-cost tiers | S3 Standard / **S3 Standard-IA** |
| **Cold** | Rare | 2015 statements, old audit records, historical KYC documents | Archive storage | **S3 Glacier Instant Retrieval** / **S3 Glacier Deep Archive** |

```mermaid
flowchart LR
    HOT[Hot<br/>Fast access] --> WARM[Warm<br/>Moderate access] --> COLD[Cold<br/>Archive]
    HOT -.-> H1[RDS / S3 Standard]
    WARM -.-> W1[S3 Standard-IA]
    COLD -.-> C1[Glacier Instant Retrieval<br/>Glacier Deep Archive]
```

### 0.3 Mapping banking data to storage (example: customer Rahul)

| Banking data | Data structure | Typical storage (AWS) |
| --- | --- | --- |
| Account balance | Structured | Amazon RDS (PostgreSQL) |
| Transaction records | Structured | Amazon RDS (PostgreSQL) |
| Customer profile JSON | Semi-structured | DocumentDB (MongoDB-compatible) / S3 |
| Application logs | Semi-structured | CloudWatch Logs / S3 |
| Bank statement PDF | Unstructured | Amazon S3 |
| Customer KYC image | Unstructured | Amazon S3 |
| Call recording | Unstructured | Amazon S3 |

> **Important:** data structure and storage temperature are two different concepts. A PDF is always unstructured, but it can be hot, warm, or cold depending on how often it is accessed. For example, this month's statement sits in S3 Standard, while a 2015 statement belongs in Glacier.

```mermaid
flowchart TD
    subgraph Structure[Axis 1: structure]
        ST[Structured]
        SE[Semi-structured]
        UN[Unstructured]
    end
    subgraph Temp[Axis 2: temperature]
        H[Hot]
        W[Warm]
        C[Cold]
    end
    Structure --> SEL{Storage selection}
    Temp --> SEL
    SEL -->|performance, cost,<br/>access frequency, retention| RESULT[RDS, S3 Standard, S3 Standard-IA, Glacier IR, Glacier Deep Archive]
```

### 0.4 What an enterprise architect should remember

Ask two questions when designing storage:

1. **What type of data am I storing?** Structured, semi-structured, or unstructured?
2. **How frequently will my application access it?** Hot, warm, or cold?

Also consider security, encryption, backup, durability, retention policies, and regulatory requirements.

Learn these two classifications separately before moving on to the AWS services below: Amazon RDS, Amazon S3, S3 Standard, S3 Standard-IA, S3 Glacier Instant Retrieval, and S3 Glacier Deep Archive.

---


## 1. Amazon RDS (Relational Database Service)

Amazon RDS is a **managed relational database service**. AWS handles provisioning, patching, backups, failover and monitoring. You manage the schema, queries and data.

**Supported engines:** MySQL, PostgreSQL, MariaDB, Oracle, SQL Server, and Amazon Aurora.

**Use it for:** structured data with tables, relationships and transactions (ACID), such as banking transactions, orders and user accounts.

### Key features

| Feature | Description |
| --- | --- |
| **Multi-AZ deployment** | A synchronous standby copy in another Availability Zone. If the primary fails, RDS fails over automatically. This is for high availability. |
| **Read Replicas** | Asynchronous copies used to scale read traffic. This is for performance. |
| **Automated backups** | Daily snapshots plus transaction logs, with point-in-time recovery. |
| **Manual snapshots** | User-initiated backups that are kept until you delete them. |
| **Encryption** | At rest (KMS) and in transit (SSL/TLS). |
| **Storage auto scaling** | Storage grows automatically as data increases. |

### Architecture: RDS in a VPC (Multi-AZ + Read Replica)

RDS should sit in **private subnets**. Only the application tier can reach it, through a security group.

```mermaid
flowchart TD
    U[Users] --> ALB[Application Load Balancer<br/>Public Subnet]
    ALB --> EC2A[EC2 App Server<br/>AZ-1 Private Subnet]
    ALB --> EC2B[EC2 App Server<br/>AZ-2 Private Subnet]

    subgraph AZ1[Availability Zone 1 - Private DB Subnet]
        PRIMARY[(RDS Primary<br/>Read / Write)]
    end
    subgraph AZ2[Availability Zone 2 - Private DB Subnet]
        STANDBY[(RDS Standby<br/>Multi-AZ)]
        REPLICA[(Read Replica)]
    end

    EC2A -->|writes + reads| PRIMARY
    EC2B -->|writes + reads| PRIMARY
    EC2B -.->|read-only queries| REPLICA
    PRIMARY ==>|synchronous replication| STANDBY
    PRIMARY -->|asynchronous replication| REPLICA
```

### Failover sequence

```mermaid
sequenceDiagram
    participant App as Application
    participant DNS as RDS Endpoint (DNS)
    participant P as Primary (AZ-1)
    participant S as Standby (AZ-2)

    App->>DNS: Connect to db.xxxx.rds.amazonaws.com
    DNS->>P: Route to Primary
    P--)S: Synchronous replication
    Note over P: Primary fails
    DNS->>S: Standby promoted to Primary (about 60-120s)
    App->>DNS: Reconnect (same endpoint)
    DNS->>S: Route to new Primary
```

### Multi-AZ vs Read Replica

| | Multi-AZ | Read Replica |
| --- | --- | --- |
| **Purpose** | High availability / disaster recovery | Read scaling |
| **Replication** | Synchronous | Asynchronous |
| **Serves traffic?** | No, it is standby only | Yes, for reads |
| **Failover** | Automatic | Manual promotion |
| **Location** | Different AZ, same Region | Same AZ, other AZ, or other Region |

---

## 2. Amazon S3 (Simple Storage Service)

Amazon S3 is **object storage**. You store files (objects) in containers called **buckets**. Each object has a key (name), data, and metadata.

- Designed for **99.999999999% (11 nines) durability**.
- Virtually unlimited capacity. Objects can be up to 5 TB each.
- Accessed over HTTP(S) through an API, not mounted like a disk.
- Buckets are created in a **Region**, and data is replicated across multiple AZs (except One Zone classes).

**Use it for:** images, videos, static websites, backups, logs, data lakes, and archives.

```mermaid
flowchart LR
    Client[App / User] -->|PUT / GET via HTTPS| Bucket
    subgraph Region[AWS Region]
        Bucket[(S3 Bucket)]
        Bucket --> Obj1[Object: key + data + metadata]
        Bucket --> Obj2[Object: key + data + metadata]
    end
    Bucket -. replicated across .-> AZs[Multiple Availability Zones]
```

### RDS vs S3

| | Amazon RDS | Amazon S3 |
| --- | --- | --- |
| **Type** | Relational database | Object storage |
| **Data** | Structured rows and tables | Files and blobs |
| **Access** | SQL queries | REST API / SDK |
| **Best for** | Transactions, joins | Media, backups, archives |
| **Scaling** | Instance size / replicas | Virtually unlimited |

---

## 3. S3 Storage Classes

S3 storage classes let you pay less for data that is accessed less often. **Durability is the same (11 nines) for all of them.** Cost, retrieval time and retrieval fees differ.

```mermaid
flowchart LR
    A[S3 Standard<br/>Frequent access<br/>Highest storage cost] --> B[S3 Standard-IA<br/>Infrequent access<br/>Retrieval fee]
    B --> C[S3 Glacier Instant Retrieval<br/>Rare access, millisecond retrieval]
    C --> D[S3 Glacier Deep Archive<br/>Long-term archive<br/>Lowest cost, hours to retrieve]
```

### 3.1 S3 Standard

- For **frequently accessed** data.
- Low latency (milliseconds), high throughput.
- Stored across at least 3 AZs. 99.99% availability.
- No retrieval fee and no minimum storage duration.
- **Examples:** website assets, mobile app content, active data for analytics.

### 3.2 S3 Standard-IA (Infrequent Access)

- For data accessed **less often** but needed **immediately** when requested.
- Millisecond access, like Standard.
- **Lower storage price** than Standard, but with a **per-GB retrieval fee**.
- Minimum storage duration is 30 days. Minimum billable object size is 128 KB.
- 99.9% availability.
- **Examples:** monthly reports, disaster-recovery copies, older backups.

### 3.3 S3 Glacier Instant Retrieval

- For **archive data that is rarely accessed (about once a quarter)** but must be available in **milliseconds**.
- Cheaper storage than Standard-IA, with higher retrieval fees.
- Minimum storage duration is 90 days.
- **Examples:** medical images, news media archives, user-generated content archives.

### 3.4 S3 Glacier Deep Archive

- The **lowest-cost** storage class, for **long-term retention** (7 to 10+ years).
- Data is accessed **very rarely**, perhaps once or twice a year.
- Retrieval takes hours: **Standard is about 12 hours and Bulk is about 48 hours**.
- Minimum storage duration is 180 days.
- **Examples:** compliance and regulatory records, financial archives, tape replacement.

### Comparison table

| Feature | S3 Standard | S3 Standard-IA | Glacier Instant Retrieval | Glacier Deep Archive |
| --- | --- | --- | --- | --- |
| **Access pattern** | Frequent | Infrequent (monthly) | Rare (quarterly) | Very rare (1-2 times/year) |
| **Retrieval time** | Milliseconds | Milliseconds | Milliseconds | Hours (12-48 h) |
| **Durability** | 11 nines | 11 nines | 11 nines | 11 nines |
| **Availability** | 99.99% | 99.9% | 99.9% | 99.99% |
| **AZs** | 3 or more | 3 or more | 3 or more | 3 or more |
| **Min. storage duration** | None | 30 days | 90 days | 180 days |
| **Retrieval fee** | None | Yes | Higher | Highest |
| **Storage cost** | Highest | Lower | Lower still | Lowest |

> Figures are approximate and may change. Check the [AWS S3 pricing page](https://aws.amazon.com/s3/pricing/) for current values.

### Cost vs. retrieval speed

```mermaid
quadrantChart
    title Storage cost vs. retrieval speed
    x-axis Slow retrieval --> Fast retrieval
    y-axis Low storage cost --> High storage cost
    quadrant-1 Hot data
    quadrant-2 Costly and slow
    quadrant-3 Cold archive
    quadrant-4 Cheap and fast
    S3 Standard: [0.9, 0.9]
    S3 Standard-IA: [0.85, 0.6]
    Glacier Instant Retrieval: [0.8, 0.35]
    Glacier Deep Archive: [0.1, 0.1]
```

### Lifecycle policies: automatic tiering

Use an **S3 Lifecycle policy** to move objects between classes as they age, so you don't have to move them by hand.

```mermaid
flowchart LR
    N[Object uploaded] --> STD[S3 Standard]
    STD -->|after 30 days| IA[S3 Standard-IA]
    IA -->|after 90 days| GIR[Glacier Instant Retrieval]
    GIR -->|after 180 days| DA[Glacier Deep Archive]
    DA -->|after 7 years| DEL[Expire / Delete]
```

Example lifecycle rule (JSON):

```json
{
  "Rules": [
    {
      "ID": "ArchiveOldData",
      "Status": "Enabled",
      "Filter": { "Prefix": "logs/" },
      "Transitions": [
        { "Days": 30,  "StorageClass": "STANDARD_IA" },
        { "Days": 90,  "StorageClass": "GLACIER_IR" },
        { "Days": 180, "StorageClass": "DEEP_ARCHIVE" }
      ],
      "Expiration": { "Days": 2555 }
    }
  ]
}
```

> **S3 Intelligent-Tiering** (not covered above) can move objects between access tiers automatically based on usage, if you don't know the access pattern.

### Choosing a class

```mermaid
flowchart TD
    Q1{How often is the data accessed?}
    Q1 -->|Frequently / daily| STD[S3 Standard]
    Q1 -->|Monthly| IA[S3 Standard-IA]
    Q1 -->|Quarterly, need instant access| GIR[S3 Glacier Instant Retrieval]
    Q1 -->|1-2 times a year or less| Q2{Can you wait hours?}
    Q2 -->|Yes| DA[S3 Glacier Deep Archive]
    Q2 -->|No| GIR
```

---

## 4. Putting it together: banking application example

```mermaid
flowchart TD
    User[Customer] --> ALB[ALB - Public Subnet]
    ALB --> APP[EC2 App Servers - Private Subnet]
    APP -->|transactions, accounts| RDS[(Amazon RDS<br/>Multi-AZ PostgreSQL)]
    APP -->|statement PDFs, KYC docs| S3STD[S3 Standard]

    S3STD -->|30 days| S3IA[S3 Standard-IA<br/>Last year's statements]
    S3IA -->|90 days| S3GIR[S3 Glacier Instant Retrieval<br/>Audit documents]
    S3GIR -->|180 days| S3DA[S3 Glacier Deep Archive<br/>7-year regulatory records]

    RDS -->|automated snapshots, exports| S3STD
```

| Data | Where it lives | Why |
| --- | --- | --- |
| Account balances, transactions | **RDS (Multi-AZ)** | Needs ACID, SQL and high availability |
| Current-month statements | **S3 Standard** | Customers open them often |
| Statements from the past year | **S3 Standard-IA** | Occasionally requested, needs instant access |
| Audit and dispute documents | **Glacier Instant Retrieval** | Rare access, but must be instant when needed |
| 7-year regulatory records | **Glacier Deep Archive** | Almost never read, cheapest to keep |

---

## 5. Quick summary

- **RDS** is for structured, transactional data. Use **Multi-AZ** for availability and **Read Replicas** for read scaling.
- **S3** is for unstructured objects with 11-nines durability.
- Pick the S3 class by **how often and how quickly** you need the data:
  - **Standard** for hot data.
  - **Standard-IA** for infrequent data that needs instant access.
  - **Glacier Instant Retrieval** for rare data that needs instant access.
  - **Glacier Deep Archive** for long-term cold archives that can wait hours.
- Use **Lifecycle policies** to automate moving data to cheaper tiers.

## 6. Interview questions

1. What is the difference between RDS Multi-AZ and Read Replicas?
2. Why would you put RDS in a private subnet?
3. When would you choose Standard-IA over Glacier Instant Retrieval?
4. How long does a Glacier Deep Archive retrieval take?
5. What does an S3 Lifecycle policy do, and why is it useful?
6. Is S3 durability different across storage classes?
