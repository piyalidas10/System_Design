# Global Image Delivery with Amazon S3 and CloudFront

Let's understand this using a real-world scenario: **Dream11 stores cricket player images in Amazon S3 in Mumbai, but users access the application from India, Europe, and America.**

The important concept is that **Amazon S3 and CloudFront have different responsibilities.**

- Amazon S3 stores the original image files.
- Amazon CloudFront distributes and caches copies of those images around the world.
- Users generally download images from CloudFront, not directly from the S3 bucket.

You do not need to create a separate CDN for Asia, Europe, and America when using CloudFront. CloudFront is already a global CDN.

## 1. First, understand three different geographical concepts

| Concept                  | Meaning                                             |
| ------------------------ | --------------------------------------------------- |
| AWS Region               | Geographical area, e.g. Mumbai, Frankfurt, Virginia |
| Availability Zone (AZ)   | Isolated data-centre location within an AWS Region  |
| CloudFront Edge Location | Location from which CDN content is served to users  |

For example:

- Asia Pacific (Mumbai) is an AWS Region.
- Mumbai has multiple Availability Zones.
- CloudFront has edge locations across many geographical locations, including Asia, Europe and America.

**Important:** CloudFront edge locations are not the same as AWS Availability Zones.

## 2. Where are images stored in Amazon S3?

Let's assume Dream11 stores all its original player images in one S3 bucket in Mumbai.

```mermaid
flowchart TD
    A[Dream11 Backend<br/>Uploads player images] --> B
    subgraph B[Amazon S3 - Asia Pacific, Mumbai Region ap-south-1]
        F1[virat-kohli.webp]
        F2[rohit-sharma.webp]
        F3[ms-dhoni.webp]
    end
```

Original image files are stored in Mumbai. S3 itself maintains data durability across multiple facilities in the region.

At this point, we have only one S3 bucket in Mumbai.

What happens when a user from Europe requests Virat Kohli's image?

## 3. How CloudFront delivers images to Asia, Europe and America

You configure **one CloudFront distribution** with your Mumbai S3 bucket as its origin.

```mermaid
flowchart TD
    S3[(Amazon S3 - Mumbai<br/>Original images: virat.webp, rohit.webp, dhoni.webp<br/>Configured as CloudFront origin)] --> CF
    subgraph CF[One Global CloudFront Distribution - one CDN service, globally distributed]
        AS[Asia<br/>Edge locations]
        EU[Europe<br/>Edge locations]
        AM[America<br/>Edge locations]
    end
```

Each geographical area has CloudFront edge locations that can serve users.

CloudFront uses DNS and its global network to route each user to an appropriate edge location, typically based on latency.

## 4. What happens when a European user requests an image stored in Mumbai?

Let's walk through an actual example.

Suppose:

- Original image: `virat.webp`
- S3 bucket: Mumbai (`ap-south-1`)
- User: London, Europe
- CDN: Amazon CloudFront

### Scenario A: Cache HIT

Suppose another European user has already requested the same image.

1. The London user requests `virat.webp`.
2. DNS routes the request to an appropriate CloudFront edge location.
3. CloudFront checks its cache.
4. The image is already cached.
5. CloudFront sends the image directly to the London user.

```mermaid
flowchart LR
    U[London user] -->|1. Request virat.webp| E[CloudFront edge location, Europe]
    E -->|Cache HIT: image sent directly| U
```

**Result:** The request does not need to reach the original S3 bucket in Mumbai.

### Scenario B: Cache MISS

Now suppose nobody has requested that image from this edge location before, and it is not available in the relevant regional cache either.

1. London user requests `virat.webp`.
2. Request reaches a CloudFront edge location in Europe.
3. Edge cache checks for the image.
4. Image is not available.
5. CloudFront checks the regional edge cache.
6. If that also misses, CloudFront fetches the original image from the Mumbai S3 bucket.
7. The image travels back through CloudFront to the user.
8. CloudFront caches the image for subsequent requests.

```mermaid
flowchart LR
    U[London user] -->|Request| E[CloudFront edge location, Europe]
    E -->|Miss| R[Regional edge cache]
    R -->|Miss| S[(S3 origin, Mumbai)]
    S -->|Original image| R
    R --> E
    E -->|Image, cached for next time| U
```

**Result:** The image travels from Mumbai to Europe on the first uncached request. Subsequent requests can be served from CloudFront's cache.

## 5. How does the image travel from Mumbai to Europe or America?

Suppose the original image exists only in Mumbai.

| User location | Cache status | Where does the image come from?  |
| ------------- | ------------ | -------------------------------- |
| London        | Hit          | European CloudFront cache        |
| London        | Miss         | Mumbai S3 origin, via CloudFront |
| New York      | Hit          | American CloudFront cache        |
| New York      | Miss         | Mumbai S3 origin, via CloudFront |
| Singapore     | Hit          | Asian CloudFront cache           |
| Singapore     | Miss         | Mumbai S3 origin, via CloudFront |

The important thing is that **CloudFront does not need a separate S3 bucket in every continent to serve users globally.**

It can fetch the original file from Mumbai when necessary.

CloudFront's global network connects its edge locations to AWS Regions through AWS's network backbone, helping with origin fetches.

## 6. Do we need separate S3 buckets in Asia, Europe and America?

Not necessarily. But there are two possible architectures.

### Option A: One S3 bucket + one global CloudFront distribution

Simpler architecture:

- Store original images in Mumbai S3.
- Configure one CloudFront distribution.
- CloudFront caches images around the world.
- Users in Europe and America receive images from their nearest suitable CDN cache.
- On a cache miss, CloudFront fetches from Mumbai.

This is generally sufficient for images that are read frequently but updated infrequently.

### Option B: Multiple S3 buckets across geographical regions

Suppose Dream11 wants copies of images in multiple AWS Regions.

You can configure:

| Region  | S3 bucket   |
| ------- | ----------- |
| Asia    | Mumbai      |
| Europe  | Frankfurt   |
| America | N. Virginia |

You can use **Amazon S3 Cross-Region Replication (CRR)** to automatically copy objects from the Mumbai bucket to the European and American buckets.

For example:

- Dream11 uploads `virat.webp` to Mumbai.
- S3 replicates it to Frankfurt.
- S3 replicates it to N. Virginia.
- Each region now has a copy of the image.

Why do this?

- Regional data availability.
- Disaster recovery.
- Compliance requirements.
- Lower origin-fetch latency for regional workloads.

However, replication is asynchronous. A newly uploaded image might not immediately be available in every destination bucket.

**Important:** Creating multiple S3 buckets does not automatically make CloudFront choose the nearest bucket. You must configure origin selection or routing logic.

## 7. What about multiple CDNs in different geographical zones?

There is an important terminology difference here.

You mentioned multiple CDNs for Asia, Europe and America. There are two possible meanings.

### A. One CDN with multiple geographical edge locations

Example:

- One Amazon CloudFront distribution.
- Asian edge locations.
- European edge locations.
- American edge locations.

This is the normal CloudFront architecture. You do not manage a separate CDN for every continent.

### B. Multiple CDN providers (Multi-CDN architecture)

For example:

| Geography | CDN provider |
| --------- | ------------ |
| Asia      | CloudFront   |
| Europe    | Cloudflare   |
| America   | Akamai       |

These are genuinely different CDN providers. A DNS-based traffic management service or another routing mechanism can direct users to different CDN providers.

This architecture is called **Multi-CDN**.

It can help with availability, performance and provider redundancy, but adds operational complexity, cache synchronization and cost.

## 8. What if we want both global CDN caching and multiple regional S3 copies?

You can combine these approaches.

```mermaid
flowchart TD
    A[Dream11 Backend<br/>Uploads original player images] --> M[(Amazon S3 - Mumbai<br/>Primary bucket)]
    M -->|S3 Cross-Region Replication| F[(S3 replica - Frankfurt)]
    M -->|S3 Cross-Region Replication| V[(S3 replica - Virginia)]
    M --> CF
    F --> CF
    V --> CF
    subgraph CF[CloudFront Global Distribution<br/>Configured to use an appropriate origin for requests]
        AS[Asia<br/>Edge cache]
        EU[Europe<br/>Edge cache]
        AM[America<br/>Edge cache]
    end
```

This is a conceptual multi-region storage architecture. Regional origin selection needs additional CloudFront configuration.

For a more advanced setup, AWS also supports [S3 Multi-Region Access Points](https://docs.aws.amazon.com/AmazonS3/latest/userguide/MultiRegionAccessPoints.html), which provide a global endpoint for accessing multiple regional S3 buckets. This is useful for multi-region applications.

## 9. What is Regional Edge Cache and Origin Shield?

Two additional CloudFront concepts are worth knowing.

### Regional Edge Cache (REC)

CloudFront has an additional caching layer between its regular edge locations and the origin.

For example:

- A user in London requests an image.
- The London edge location does not have it.
- The regional edge cache in Frankfurt might have it.
- CloudFront serves it from Frankfurt without going to Mumbai.

This reduces repeated requests to the original S3 bucket. Regional edge caches are part of CloudFront's architecture.

### Origin Shield

Origin Shield adds another centralized caching layer before requests reach your origin.

It helps consolidate requests from different geographical regions, reducing duplicate origin requests.

For a globally distributed application with high traffic, this can be useful.

## 10. Final comparison: Which architecture should you choose?

| Requirement                     | Recommended approach                 |
| ------------------------------- | ------------------------------------ |
| Global image delivery           | One S3 + CloudFront                  |
| Millions of image requests      | CloudFront + appropriate caching     |
| Reduce repeated origin requests | Regional Edge Cache / Origin Shield  |
| Regional image copies           | S3 Cross-Region Replication          |
| Regional origin availability    | Multiple S3 buckets + origin routing |
| CDN provider redundancy         | Multi-CDN architecture               |

**Recommendation for a Dream11-like application:**

Start with:

1. One S3 bucket in Mumbai.
2. One global CloudFront distribution.
3. Long cache TTL for versioned player images.
4. CloudFront regional edge caching.
5. Origin Shield if origin-request consolidation is needed.

Introduce multiple S3 regional copies only when latency, availability, compliance or disaster-recovery requirements justify the extra complexity.

## The most important interview takeaway

Remember this distinction:

- **S3 Region:** Where the original image is stored.
- **CloudFront Edge Location:** Where a cached copy can be served.
- **Regional Edge Cache:** An intermediate caching layer.
- **Origin Shield:** An additional centralized caching layer protecting the origin.
- **S3 Cross-Region Replication:** Copies original images into other AWS Regions.
- **Multi-CDN:** Uses multiple CDN providers, not merely multiple CloudFront locations.

For further reading: [How CloudFront delivers content](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/HowCloudFrontWorks.html) and [S3 Cross-Region Replication](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication.html).
