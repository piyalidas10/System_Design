# CDN vs HTTP Request Reduction

A CDN speeds up asset delivery by serving files from nearby edge servers, rather than reducing the total number of HTTP requests.

The important distinction is that **a CDN reduces origin-server load and image delivery latency, but does not automatically reduce the number of HTTP requests.**

## Step-by-step request flow

Here is the flow of how a user's request works in this scenario:

### 1. Client requests data

The user opens your application, and the client makes **1 HTTP request** to your main API server to fetch the player list.

### 2. API returns metadata (JSON)

Your backend responds with lightweight JSON containing the player names and their CDN image URLs, not the actual image files:

```json
{
  "players": [
    { "name": "Player 1", "image": "https://cdn.example.com/player1.webp" },
    { "name": "Player 2", "image": "https://cdn.example.com/player2.webp" },
    { "name": "Player 3", "image": "https://cdn.example.com/player3.webp" }
  ]
}
```

### 3. Client requests each image

The application parses the JSON and sees three separate image URLs. To display them, the client makes **3 separate HTTP requests** directly to the CDN (`player1.webp`, `player2.webp` and `player3.webp`).

### 4. CDN serves the images

- **Cache hit:** The CDN edge server closest to the user already has the images cached and delivers them immediately with low latency.
- **Cache miss:** The CDN fetches the images from your origin storage once, caches them on the edge server, and delivers them to the user.

But **a CDN does not automatically reduce the number of HTTP requests.**

## Example with 50 player stickers

Suppose the API returns 50 CDN image URLs. The application then downloads each image from the CDN.

```mermaid
flowchart LR
    M[Mobile application] -->|1 API request| B[Backend API<br/>Returns JSON containing 50 CDN URLs]
    M -->|50 image requests| C[CDN<br/>Delivers 50 cached images]
```

Total:

- 1 API request.
- 50 image requests.
- 51 HTTP requests (assuming each image requires a request).

The CDN helps because it serves cached images from geographically distributed edge locations instead of repeatedly fetching them from your origin server. But the number of image requests remains 50.

## 1. CDN caching vs HTTP request reduction

Imagine an IPL application displaying 50 cricket players' stickers.

**Scenario A: Images served through CDN**

| Step                  | Detail                                          |
| --------------------- | ----------------------------------------------- |
| API requests          | **1**                                           |
| Image requests        | **50**                                          |
| Total HTTP requests   | **51**                                          |
| Benefit               | Origin load reduced through caching             |

The CDN may serve all 50 images from its edge cache, without fetching each image again from S3. But the browser still makes 50 image requests.

## 2. What actually reduces HTTP requests?

There are different optimization techniques.

| Technique                     | Reduces HTTP requests?   | Main benefit                             |
| ----------------------------- | ------------------------ | ---------------------------------------- |
| CDN caching                   | No                       | Reduces origin requests                  |
| Image compression (WebP/AVIF) | No                       | Reduces transfer size                    |
| Lazy loading                  | Reduces initial requests | Loads images when needed                 |
| Image sprites                 | Yes                      | Combines multiple images                 |
| Base64 bundling               | Potentially              | Embeds images in another resource        |
| HTTP/2 multiplexing           | No                       | Makes concurrent requests more efficient |

## 3. CDN vs Base64 bundling

### Approach A: CDN

- API returns 50 image URLs.
- Browser downloads 50 images.
- CDN serves cached copies.
- 51 total requests.

### Approach B: Bundling images

- Backend returns one combined image resource or bundle.
- Browser downloads one resource.
- Application displays the individual images from that resource, if the bundle format supports it.
- Potentially 2 total requests: 1 API + 1 bundle.

One important distinction: Base64 encoding alone does not reduce requests. It must actually combine the image data into a single response or resource.

## 4. Real-world enterprise architecture

For an Angular + Node.js + PostgreSQL application:

```mermaid
flowchart LR
    A[Mobile / Angular Application] -->|1. API request| N[Node.js Backend]
    N -->|2. Fetch metadata| P[(PostgreSQL<br/>Image URLs / Object Keys)]
    P --> N
    N -->|3. JSON response| A
    A -->|4. Image requests| C[CloudFront CDN]
    C -->|Cache MISS| S[(AWS S3)]
    C -->|Cache HIT: serve cached image| A
```

The responsibilities are:

- **PostgreSQL:** Stores image URLs or object keys.
- **S3:** Stores actual image binary data.
- **CloudFront:** Caches and distributes images.
- **Node.js:** Handles API requests and image metadata.
- **Angular:** Downloads and displays images.

## 5. The key interview takeaway

Remember these three different performance problems:

1. **Too many origin requests?** Use CDN caching.
2. **Too much image data transferred?** Use WebP/AVIF compression.
3. **Too many individual HTTP requests?** Consider sprites, bundling, or lazy loading.

**CDN optimizes where content is delivered from. Bundling optimizes how many separate resources the browser requests.**

These are complementary techniques, not replacements for each other.
