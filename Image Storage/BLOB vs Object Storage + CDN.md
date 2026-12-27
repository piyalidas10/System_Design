# **Image Storage: BLOB vs Object Storage + CDN**

## **1. Are images just binary data? How should they be stored?**

At the lowest level, an image is just a sequence of binary data (zeros and ones, grouped into bytes) representing pixel colors, compression instructions, and metadata (like JPEG or PNG headers).

However, in real-world software architecture, there is a big distinction between how an image *can* be stored in a database versus how it *should* be stored.

### **A. Storing the raw bytes directly (BLOB)**

You can store the actual binary data inside a database column using a **BLOB** (Binary Large Object) or `BYTEA` data type.

- **Pros:** Keeps data in one place, enforces strict transactional integrity (if you delete a user record, their profile picture is deleted at the exact same time), and simplifies database backups.
- **Cons:** Bloats the database size rapidly, slows down queries and backups, consumes heavy database RAM/CPU when serving files, and cannot easily leverage Content Delivery Networks (CDNs) for fast loading.

### **B. Storing a reference / URL (industry standard)**

Most modern applications do **not** store the image bytes inside the database. Instead, they upload the binary file to dedicated object storage (like AWS S3, Google Cloud Storage, or Cloudflare R2) and store only the **file path or URL** as a simple text string (`VARCHAR`) in the database.

- **Pros:** Much cheaper storage, keeps the database fast and lightweight, and allows images to be cached and served globally via a CDN.
- **Cons:** Requires managing two separate systems (the database and the file storage), meaning you have to handle cleanup manually if a database record is deleted.

### **When to use which?**

- **Use BLOBs** for very small images (like tiny icons or thumbnails under a few kilobytes), low-traffic internal tools, or strict compliance scenarios where files cannot leave the database environment.
- **Use Object Storage + URLs** for almost everything else, especially user-uploaded photos, high-resolution media, or any public-facing web/mobile app.

When designing a system, two things decide the approach:

- **Which database** is used (PostgreSQL, MySQL, MongoDB, etc.)
- The **average size and volume** of the images

## **2. Images are kept in a CDN and CDN URLs are saved in the database — is that right?**

This understanding is aligned with how most modern, high-traffic applications manage images. There is one small architectural distinction:

**Images are stored in Object Storage, distributed through a CDN, and their URLs or keys are stored in the database.**

A CDN is generally not the permanent storage location. It is the delivery and caching layer.

### **A. Real-world architecture**

For example, imagine an e-commerce application where users upload product images.

```mermaid
flowchart TD
    U["User uploads an image<br/>product-image.jpg"] --> API["Backend API (Node.js)<br/>Validates the image and uploads it"]
    API --> S3["Object Storage (AWS S3)<br/>Permanent image storage<br/>Stores actual binary image data"]
    API --> DB["PostgreSQL Database<br/>Stores image URL / object key,<br/>not image bytes"]
    S3 -.->|"Origin"| CDN["CDN (Amazon CloudFront)<br/>Caching and global delivery"]
```

Example database record:

```plaintext
product_id: 101
image_url:
https://cdn.example.com/products/101.jpg
```

*Note: The database URL is saved by the backend as part of the upload workflow. It does not have to be saved after the CDN has cached the image.*

### **B. What happens when a user views the image?**

Suppose another user opens the product page.

1. Angular requests product information from Node.js.
2. Node.js retrieves product details and the image URL from PostgreSQL.
3. Angular receives the image URL.
4. The browser requests the image from CloudFront.
5. If the image is already cached at the CDN edge, CloudFront returns it directly.
6. Otherwise, CloudFront fetches it from S3, caches it, and returns it.

**The important distinction**

| Component  | Responsibility                                        |
| ---------- | ----------------------------------------------------- |
| PostgreSQL | Image URL / object key                                |
| S3         | Actual image bytes                                    |
| CloudFront | Delivers cached copies of the images closer to users  |

### **C. Relation to CDN image bundling**

Consider the case where 30–50 images generated millions of CDN requests (see the IPL stickers incident in [`Streaming`](../Streaming/IPL%20Live%20Streaming%20Architecture%20&%20Engineering.md)).

There are two different optimization strategies:

| Strategy                | Purpose                                              |
| ----------------------- | ---------------------------------------------------- |
| CDN caching             | Avoid repeatedly fetching images from origin storage |
| Image bundling / Base64 | Reduce the number of individual image requests       |

They solve different performance problems.

**One important correction:** Even if images are served through a CDN, the CDN does not necessarily own the original files. S3 (or another object storage service) typically remains the source of truth.

This is the architecture to generally understand for enterprise Angular + Node.js + PostgreSQL applications.

## **3. What does BLOB storage mean? Two alternative architectures**

**BLOB means storing the actual image binary data inside the database instead of storing the image in S3/Object Storage.**

### **A. Architecture A: store images as BLOBs in PostgreSQL**

```mermaid
flowchart TD
    U["User uploads image"] --> N["Node.js Backend<br/>Receives image bytes"]
    N --> P["PostgreSQL Database<br/>BYTEA / BLOB<br/>Stores actual image binary data"]
    P --> R["Node.js retrieves image bytes"]
    R --> A["Angular Browser<br/>Displays the image"]
```

```plaintext
product_id: 101
image_data: [binary bytes]
```

Here, PostgreSQL stores the actual image, not just its URL.

For PostgreSQL, the relevant data type is `BYTEA`. PostgreSQL also supports Large Objects for larger binary data.

```sql
CREATE TABLE products (
    id SERIAL PRIMARY KEY,
    product_name VARCHAR(100),
    image_data BYTEA
);
```

### **B. Architecture B: store images in S3 + CDN**

```mermaid
flowchart TD
    U["User uploads image"] --> N["Node.js Backend"]
    N --> S3["AWS S3<br/>Actual image binary data"]
    N --> P["PostgreSQL<br/>Stores only image URL / object key"]
    S3 --> CF["CloudFront CDN<br/>Image caching and delivery"]
```

```plaintext
product_id: 101
image_key: products/101.jpg
```

### **C. BLOB vs Object Storage + CDN**

| Comparison         | BLOB in PostgreSQL                  | S3 + CDN                |
| ------------------ | ----------------------------------- | ----------------------- |
| Actual image       | Database                            | S3                      |
| Database stores    | Image bytes                         | URL/object key          |
| CDN integration    | Requires additional setup           | Straightforward         |
| Database size      | Increases significantly             | Remains smaller         |
| Image delivery     | Usually through backend             | Direct CDN delivery     |
| Global scalability | Less convenient                     | Excellent               |
| Backup             | Database backup includes image data | Separate storage backup |

### **D. Can we use a CDN even with BLOB storage?**

**Yes. This is an important distinction.**

You can technically build this architecture:

```plaintext
Angular
   |
   v
CloudFront CDN
   |
   v
Node.js Backend
   |
   v
PostgreSQL (BYTEA)
```

The backend retrieves the image bytes from PostgreSQL and returns them. CloudFront can cache the HTTP response.

However, this does not eliminate the database workload when CloudFront needs to fetch an uncached image.

### **E. Real-world recommendation**

For an enterprise application architecture:

- Angular: Displays images.
- Node.js: Handles uploads and authorization.
- PostgreSQL: Stores image metadata and object keys.
- AWS S3: Stores actual image bytes.
- CloudFront: Caches and delivers images.

**Recommendation:** Use BLOB when binary data must participate in database transactions or when the files are small and the workload is limited. Use S3 + CDN for typical enterprise image and media delivery.

The key concept to remember:

> BLOB is a way to store binary data inside a database. CDN is a way to deliver content efficiently. They solve two different problems.

## **4. When do companies deliberately choose BLOB storage?**

First, remember:

- **BLOB:** The database stores the actual file bytes.
- **Object Storage:** S3 stores the actual file bytes.
- **CDN:** Caches and delivers files closer to users.

BLOB is not obsolete. It is useful when the relationship between binary data and database transactions, security, or data consistency is important.

### **A. Real-world scenarios where BLOB makes sense**

#### **Scenario 1: Banking – customer KYC documents**

Imagine a banking application where customers upload:

- PAN card scans.
- Aadhaar document scans.
- Passport copies.
- Signed account-opening forms.

Suppose a customer submits an account-opening application. The application must save:

1. Customer details.
2. KYC document.
3. Application status.

With BLOB storage:

```plaintext
Customer Application
        |
        v
Node.js Banking API
        |
        v
PostgreSQL
   |
   +---- customer_details
   |
   +---- kyc_documents
           |
           +---- document_id
           +---- customer_id
           +---- document_type
           +---- document_data (BYTEA)
```

```sql
CREATE TABLE kyc_documents (
    document_id SERIAL PRIMARY KEY,
    customer_id INTEGER,
    document_type VARCHAR(50),
    document_data BYTEA,
    uploaded_at TIMESTAMP DEFAULT NOW()
);
```

**Why BLOB might be selected:**

- Document data and its metadata can participate in one database transaction.
- Database permissions can control access to document records.
- Backups can include the document bytes and related records.

Note: For large-scale banking document management, encrypted object storage with strict access controls is also very common. BLOB is not automatically more secure or compliant.

#### **Scenario 2: Healthcare – patient medical reports**

Imagine a hospital management system. Patients have:

- Blood test reports.
- Prescriptions.
- Doctor-signed documents.
- Small scanned medical reports.

A hospital may store small documents as BLOBs alongside patient and report metadata.

```plaintext
Patient
   |
   v
Medical Reports
   |
   +---- report_id
   +---- patient_id
   +---- report_type
   +---- report_date
   +---- report_data (BYTEA)
```

**Why BLOB might be selected:** A report and its associated database record can be saved transactionally.

For large radiology images, CT scans, MRI files and medical imaging archives, specialized imaging storage or object storage is generally more appropriate.

#### **Scenario 3: Enterprise application – digital signatures**

Imagine an enterprise contract-management application. An employee uploads a signed PDF contract.

The application stores:

- Contract ID.
- Employee ID.
- Contract status.
- Actual signed PDF bytes.

Why BLOB?

The signed document may need to be associated closely with its contract record and version history. It can also be useful for preserving a document and its metadata in a single transaction.

#### **Scenario 4: Internal enterprise application – small icons and thumbnails**

Imagine an internal employee-management application. It contains:

- Employee profile pictures.
- Department icons.
- Small status icons.
- Tiny thumbnails.

If the application has only 100–500 employees, storing small images in PostgreSQL can be perfectly reasonable.

Why introduce S3, CDN, upload workflows and additional infrastructure for a small internal application if the database can comfortably handle the workload?

#### **Scenario 5: Financial transaction evidence**

Imagine a financial application that stores transaction-related evidence:

- Small payment receipts.
- Transaction confirmation documents.
- Signed authorization files.

BLOB storage can help keep evidence and transaction metadata together transactionally.

However, large volumes of receipts and long-term archival data are often better suited to object storage.

### **B. Which industries use which approach?**

| Industry / use case                      | Possible storage approach   |
| ---------------------------------------- | --------------------------- |
| Banking – small KYC documents            | BLOB or Object Storage      |
| Healthcare – small reports               | BLOB or Object Storage      |
| Healthcare – MRI/CT images               | Specialized imaging storage |
| E-commerce – product photos              | S3 + CDN                    |
| Social media – user photos/videos        | Object Storage + CDN        |
| Enterprise – small employee icons        | BLOB                        |
| Contract management – signed PDFs        | BLOB or Object Storage      |
| Financial systems – small evidence files | BLOB or Object Storage      |

### **C. What happens to performance when BLOB grows?**

Imagine a PostgreSQL database with:

| Data                        | Size                  |
| --------------------------- | --------------------- |
| Customer records            | Small                 |
| Transaction records         | Manageable            |
| Image and document BLOBs    | Potentially large     |

This is an illustrative storage distribution, not measured data.

For example:

- 100,000 images.
- Average image size = 2 MB.
- Total image storage = approximately 200 GB.

Now imagine PostgreSQL backups, replication, database storage and maintenance all dealing with that additional binary data.

This is where separating object storage becomes attractive.

### **D. How to decide: BLOB or S3?**

**Do you need to store binary files?**

| BLOB candidate                    | S3 candidate            |
| --------------------------------- | ----------------------- |
| Small files                       | Large-scale media       |
| Limited volume                    | Large files             |
| Transactional consistency         | High traffic            |
| Internal application              | Global delivery         |
| Database-centric access           | CDN caching             |
|                                   | Independent scaling     |

### **E. Important interview concept**

There are three different architectural responsibilities:

| Technology       | Responsibility                 |
| ---------------- | ------------------------------ |
| PostgreSQL BYTEA | Stores actual binary data      |
| AWS S3           | Stores objects/files           |
| CloudFront CDN   | Caches and distributes content |

**One final point:** BLOB does not mean the image is automatically loaded into RAM whenever you query the database. PostgreSQL can retrieve binary data selectively. The performance impact depends on file size, query patterns, concurrency, caching, and database configuration.

For an Angular + Node.js + PostgreSQL enterprise architecture, use BLOB for small, database-centric binary documents where transactional consistency matters, and S3 + CloudFront for user-uploaded photos, larger documents, and high-volume media.

## **5. CDN does not automatically reduce the number of HTTP requests**

A CDN reduces origin-server load and image delivery latency, but **it does not automatically reduce the number of HTTP requests.**

Suppose the API returns:

```json
{
  "players": [
    {
      "name": "Player 1",
      "image": "https://cdn.example.com/player1.webp"
    },
    {
      "name": "Player 2",
      "image": "https://cdn.example.com/player2.webp"
    },
    {
      "name": "Player 3",
      "image": "https://cdn.example.com/player3.webp"
    }
  ]
}
```

The application then downloads each image from the CDN.

### **A. CDN caching vs HTTP request reduction**

Imagine an IPL application that displays 50 cricket players' stickers.

**Scenario: images served through a CDN**

```mermaid
flowchart TD
    M["Angular / Mobile Application"] -->|"1 API request"| B["Node.js Backend API<br/>Returns JSON containing 50 CDN image URLs"]
    M -->|"50 image requests"| C["CDN (CloudFront)<br/>Delivers 50 cached images"]
```

| Request type        | Count  |
| ------------------- | ------ |
| API requests        | **1**  |
| Image requests      | **50** |
| Total HTTP requests | **51** (assuming each image requires a request) |

The CDN helps because it serves cached images from geographically distributed edge locations instead of repeatedly fetching them from the origin server. It may serve all 50 images from its edge cache, without fetching each image again from S3. Origin load is reduced through caching.

But the browser still makes 50 image requests.

### **B. What actually reduces HTTP requests?**

There are different optimization techniques.

| Technique                     | Reduces HTTP requests?   | Main benefit                             |
| ----------------------------- | ------------------------ | ---------------------------------------- |
| CDN caching                   | No                       | Reduces origin requests                  |
| Image compression (WebP/AVIF) | No                       | Reduces transfer size                    |
| Lazy loading                  | Reduces initial requests | Loads images when needed                 |
| Image sprites                 | Yes                      | Combines multiple images                 |
| Base64 bundling               | Potentially              | Embeds images in another resource        |
| HTTP/2 multiplexing           | No                       | Makes concurrent requests more efficient |

### **C. CDN vs Base64 bundling**

**Approach A: CDN**

- API returns 50 image URLs.
- Browser downloads 50 images.
- CDN serves cached copies.
- 51 total requests.

**Approach B: bundling images**

- Backend returns one combined image resource or bundle.
- Browser downloads one resource.
- Application displays the individual images from that resource, if the bundle format supports it.
- Potentially 2 total requests: 1 API + 1 bundle.

One important distinction: Base64 encoding alone does not reduce requests. It must actually combine the image data into a single response or resource.

### **D. Real-world enterprise architecture**

For an Angular + Node.js + PostgreSQL application:

```mermaid
sequenceDiagram
    participant A as Mobile / Angular Application
    participant N as Node.js Backend
    participant P as PostgreSQL
    participant C as CloudFront CDN
    participant S as AWS S3

    A->>N: 1. API request
    N->>P: 2. Fetch metadata
    P-->>N: Image URLs / Object Keys
    N-->>A: 3. JSON response
    A->>C: 4. Image requests
    alt Cache MISS
        C->>S: Fetch image from origin
        S-->>C: Image bytes
        C-->>A: Image (now cached)
    else Cache HIT
        C-->>A: Serve cached image
    end
```

The responsibilities are:

- **PostgreSQL:** Stores image URLs or object keys.
- **S3:** Stores actual image binary data.
- **CloudFront:** Caches and distributes images.
- **Node.js:** Handles API requests and image metadata.
- **Angular:** Downloads and displays images.

### **E. The key interview takeaway**

Remember these three different performance problems:

1. **Too many origin requests?** Use CDN caching.
2. **Too much image data transferred?** Use WebP/AVIF compression.
3. **Too many individual HTTP requests?** Consider sprites, bundling, or lazy loading.

**CDN optimizes where content is delivered from. Bundling optimizes how many separate resources the browser requests.**

These are complementary techniques, not replacements for each other.
