# Four Layers of Image Handling in System Design

**Storage → Encoding → Packaging → Delivery**

<img src="./imgs/Four Layers of Image Handling.png" />

Think of image handling in system design as a four-stage pipeline.

Whenever a user opens an application like Dream11 and requests 50 cricket player stickers, the system needs to answer four questions:

1. Where will we store the images?
2. How will we represent or encode the images?
3. How will we package the images for the client?
4. How will we deliver the images efficiently?

These are the four layers.

## 1. Storage Layer — Where do we store images?

**Question: Where?**

This layer deals with physically storing the actual image files or binary data.

There are two common approaches.

### Option A: Database BLOB

Store actual image binary data inside PostgreSQL or MySQL.

Example: PostgreSQL `BYTEA`.

```sql
CREATE TABLE players (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100),
  image BYTEA
);
```

### Option B: Object Storage

Store actual image files in external storage such as Amazon S3.

The database stores only metadata and the image URL/key.

```json
{
  "name": "Virat Kohli",
  "image_url": "players/virat.webp"
}
```

**Key takeaway:** Storage determines where the actual image data lives.

## 2. Encoding Layer — How do we represent images?

**Question: How?**

An image is fundamentally binary data (bytes). But different formats and encoding techniques determine how that data is represented.

Two important examples:

### A. WebP / AVIF

These are image formats that use compression to reduce image size.

- JPEG
- PNG
- WebP
- AVIF

<img src="./imgs/image formats.jpg" />

WebP and AVIF can reduce bandwidth requirements while maintaining good visual quality.

### B. Base64 Encoding

Converts binary image bytes into text characters.

```text
Binary image → Base64 text
```

This allows images to be embedded directly inside JSON or HTML.

<img src="./imgs/BASE64-Encoding.jpg" />

**Key takeaway:** Encoding determines how image data is represented. WebP/AVIF compress image content; Base64 converts binary bytes into text.

## 3. Packaging Layer — How do we bundle images?

**Question: How many requests?**

This layer determines how multiple images are grouped and sent to the client.

Let's say Dream11 needs to display 50 player stickers. Instead of downloading 50 separate images, we can package them differently.

### Option A: Base64 Bundling

Embed multiple Base64-encoded images inside one JSON response.

```json
{
  "players": [
    {
      "name": "Virat Kohli",
      "image": "data:image/webp;base64,UklGR..."
    },
    {
      "name": "Rohit Sharma",
      "image": "data:image/webp;base64,UklGR..."
    }
  ]
}
```

**Result:** One API request can deliver all 50 images.

<img src="./imgs/Base64 Bundling.jpg" />

### Option B: Sprite Images

Combine 50 individual images into one larger image file. The frontend uses CSS `background-position` to display the required portion.

<img src="./imgs/Sprite Images.jpg" />

**Result:** One image download can provide all 50 stickers.

**Key takeaway:** Packaging determines how multiple images are grouped for transmission.

## 4. Delivery Layer — How do we deliver images faster?

**Question: How fast and where?**

Now imagine:

- Dream11 has millions of users.
- Images are stored in Amazon S3.
- Users are distributed across India and other countries.

If every image request reaches the original storage server, the origin can become overloaded. This is where a **CDN** comes into the picture.

<img src="./imgs/Amazon CloudFront images.jpg" />

Example: Amazon CloudFront.

**How it works:**

1. Original images are stored in S3.
2. User requests an image.
3. CDN checks its cache.
4. If cache hit, it serves the image from the edge location.
5. If cache miss, it fetches the image from the origin and can cache it for subsequent requests.

```mermaid
flowchart TD
    A[User / Mobile Application] -->|Request image| B[CDN Edge Cache<br/>CloudFront]
    B -->|Cache hit: cached image| A
    B -.->|Cache miss| C[(Origin: Amazon S3)]
    C -.->|Original image| B
```

**Key takeaway:** CDN improves image delivery through caching and geographically distributed edge locations.

## 5. How all four layers work together

Let's combine everything using the Dream11 example.

```mermaid
flowchart TD
    U[User requests 50 cricket stickers] --> S
    S["1. STORAGE<br/>Amazon S3 / PostgreSQL BLOB<br/>Where are the actual images stored?"] --> E
    E["2. ENCODING<br/>WebP / AVIF / Base64<br/>How are the image bytes represented and compressed?"] --> P
    P["3. PACKAGING<br/>Base64 JSON Bundle / Sprite Sheet<br/>How are multiple images grouped for the client?"] --> D
    D["4. DELIVERY<br/>CloudFront CDN<br/>How are images delivered efficiently to users?"] --> R
    R[50 stickers displayed in the application]
```

> **Note:** This is a conceptual pipeline. A real application might use separate image URLs through a CDN without Base64 or sprite packaging. These techniques are alternatives that can also be combined where appropriate.

## 6. Quick revision table

| Layer     | Question        | Technologies      |
| --------- | --------------- | ----------------- |
| Storage   | Where?          | BLOB, S3          |
| Encoding  | How represented? | WebP, AVIF, Base64 |
| Packaging | How grouped?    | Base64 JSON, Sprite |
| Delivery  | How distributed? | CDN, CloudFront   |

## 7. Remember this real-world analogy

Imagine you are sending 50 photographs to someone.

| Layer     | Real-world analogy                                 |
| --------- | -------------------------------------------------- |
| Storage   | Where do you keep the photographs?                 |
| Encoding  | What format are the photographs in?                |
| Packaging | Do you put them in one album or 50 envelopes?      |
| Delivery  | Which courier network delivers them fastest?       |

The most important distinction for system design interviews:

- **BLOB and S3** solve storage.
- **WebP, AVIF and Base64** deal with representation and encoding.
- **Sprite and Base64 bundling** solve packaging.
- **CDN** solves distribution and delivery.

Once you understand these four layers, you can apply the same thinking to images in e-commerce, social media, gaming, banking applications and large-scale sports platforms.
