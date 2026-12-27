# Image Storage using BLOB (Binary Large Object) in a Database

Connecting the Dream11 case study with another important system design concept: **Image Storage using BLOB in a Database.**

## 1. What is BLOB?

BLOB stands for **Binary Large Object**.

It is a database data type used to store binary data, such as:

- Images (JPEG, PNG, WebP)
- PDF documents
- Audio files
- Video files

Instead of storing an image URL in a database, you can store the actual image bytes inside the database.

## 2. Two approaches to storing images

Let's consider Dream11 storing cricket player stickers.

### Approach A: Store images in file storage / object storage

```mermaid
flowchart TD
    %% Define Nodes with HTML formatting for title and subtitle
    App["<b>Application</b><br/><span style='color:#6b7280; font-size:13px'>Requests player information</span>"]
    DB["<b>PostgreSQL Database</b><br/><br/><br/><br/>"]
    S3["<b>Object Storage (S3)</b><br/><span style='color:#6b7280; font-size:13px'>Stores the actual image file</span>"]
    CDN["<b>CDN</b><br/><span style='color:#6b7280; font-size:13px'>Delivers images to users</span>"]

    %% Define Vertical Flow
    App --> DB
    DB --> S3
    S3 --> CDN

    %% Apply Soft Pastel Colors & Borders matching the image
    style App fill:#f1f5fb,stroke:#e2e8f0,stroke-width:1px,color:#111827,rx:8,ry:8
    style DB fill:#eaf7f0,stroke:#d1fae5,stroke-width:1px,color:#111827,rx:8,ry:8
    style S3 fill:#fdf5eb,stroke:#fef3c7,stroke-width:1px,color:#111827,rx:8,ry:8
    style CDN fill:#f3f0fa,stroke:#ede9fe,stroke-width:1px,color:#111827,rx:8,ry:8

    %% Style the connecting arrows
    linkStyle 0,1,2 stroke:#4b5563,stroke-width:1.5px
```

**Application**

Requests player information

**PostgreSQL Database**

```json
{
  "player": "Virat Kohli",
  "image_url": "https://cdn.example.com/kohli.webp"
}
```

**Object Storage (S3)**

Stores the actual image file

**CDN**

Delivers images to users

Here:

- PostgreSQL stores the image URL and metadata.
- Amazon S3 stores the actual image.
- CDN caches and delivers the image.

This is a common architecture for large-scale applications.

### Approach B: Store images directly in the database using BLOB

**Application**

**PostgreSQL Database**

**Players table**

| player_id | name         | image_blob  |
| --------- | ------------ | ----------- |
| 1         | Virat Kohli  | Binary data |
| 2         | Rohit Sharma | Binary data |
| 3         | MS Dhoni     | Binary data |

The actual image bytes are stored inside the database.

Here, the database stores both player information and the actual image data.

Example PostgreSQL table:

```sql
CREATE TABLE players (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100),
    image BYTEA
);
```

PostgreSQL uses `BYTEA` for binary data rather than a type literally named BLOB.

## 3. Comparison: Object Storage vs BLOB

| Factor          | Object Storage (S3)       | Database BLOB                       |
| --------------- | ------------------------- | ----------------------------------- |
| Image storage   | External files            | Inside database                     |
| Scalability     | Excellent                 | Can become expensive                |
| Database size   | Smaller                   | Larger                              |
| CDN integration | Straightforward           | Requires an image-serving layer     |
| Backup          | Separate storage strategy | Database backup includes image data |
| Best suited for | Large image collections   | Smaller binary objects              |

## 4. What happens if Dream11 stores 50 images as BLOB?

Imagine a user requests 50 cricket player stickers.

With BLOB storage:

1. Backend queries PostgreSQL.
2. Database returns player information and image binary data.
3. Backend converts binary data into an appropriate response format.
4. API sends the response to the mobile application.
5. Application renders the images.

**Important:** BLOB storage does not automatically reduce HTTP requests or CDN CPU utilization.

The benefit depends on how the backend delivers the images.

For example, if the backend returns 50 individual image URLs that point to an image-serving API, you could still generate 50 image requests.

If it returns all 50 images in one API response, you reduce the number of client requests, but increase the API response size and database workload.

## 5. What would I recommend for a Dream11-like application?

Recommended architecture

**Mobile Application**

**API / Backend**

**PostgreSQL**

Player information, image keys and metadata

**Amazon S3**

Actual image files

**CloudFront CDN**

Caches and delivers images

**Mobile Application**

Displays cached/downloaded stickers

For a high-traffic application, I would generally choose S3 + CloudFront rather than storing all images as database BLOBs.

## 6. Important system design interview question

Suppose an interviewer asks:

**"If storing images in BLOB is possible, why don't companies store all images directly in PostgreSQL or MySQL?"**

The key reasons:

1. Database storage becomes significantly larger.
2. Database backups and restores become heavier.
3. Image delivery competes with transactional database workloads.
4. Object storage is designed to scale independently for large files.
5. CDN integration is generally easier with object storage.

**One important distinction to remember:**

- BLOB solves the problem of *where to store binary data*.
- Base64 bundling solves the problem of *how to package data into an API response*.
- Sprite images solve the problem of *combining multiple images into fewer downloadable assets*.
- CDN solves the problem of *distributing content efficiently across geographical locations*.

These are four different system design concepts.
