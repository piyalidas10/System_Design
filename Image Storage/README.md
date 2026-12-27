# Image Handling in System Design: BLOB, Base64 Bundling, Sprite Images and CDN

These four concepts are related to image handling, but they solve different problems.

First, an important clarification: they are not four competing types of image storage. They belong to different categories.

- **BLOB**: How to store image data.
- **Base64**: How to encode image data.
- **Sprite**: How to combine multiple images into one file.
- **CDN**: How to distribute and deliver images.

<img src="./imgs/Image Handling in System Design.png" />

Let's understand each using a Dream11 IPL example.

## 1. BLOB (Binary Large Object)

**Purpose: Store actual image data inside a database.**

Suppose Dream11 wants to store images of Virat Kohli, Rohit Sharma and MS Dhoni.

There are two ways:

- Store the actual image bytes in a database.
- Store the image file in external storage and keep its URL in the database.

Example PostgreSQL table:

```sql
CREATE TABLE players (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100),
    image BYTEA
);
```

Here, `BYTEA` stores the actual binary image data.

**Architecture:**

```mermaid
flowchart TD
    A[Application] <-->|Read / write| B[(PostgreSQL Database<br/>Player details + actual image binary data)]
```

**When to use:** Small applications, document management, or situations where keeping binary data transactionally associated with database records is useful.

## 2. Base64 Bundling

**Purpose: Encode images as text and bundle multiple images into a single API response.**

Normally, your API might return:

```json
{
  "players": [
    {
      "name": "Virat Kohli",
      "image": "https://cdn.example.com/virat.webp"
    },
    {
      "name": "Rohit Sharma",
      "image": "https://cdn.example.com/rohit.webp"
    }
  ]
}
```

The browser downloads two separate images.

Instead, you can convert the image bytes into Base64 strings and return them directly.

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

**Architecture:**

```mermaid
flowchart TD
    A[Backend API] -->|Encodes images as Base64| B[Single JSON Response<br/>Player details + 50 Base64 image strings]
    B --> C[Mobile Application<br/>Decodes and displays images]
```

**Advantages:**

- Can reduce the number of HTTP requests.
- No separate image download requests are required for bundled images.
- Useful when images are small and requested together.

**Disadvantages:**

- Base64 increases raw data size by approximately 33%.
- Larger JSON responses.
- Additional decoding and memory overhead.
- Individual image caching becomes harder.

**When to use:** Small icons, thumbnails, or a fixed set of small images that are always requested together.

## 3. Sprite Images

**Purpose: Combine multiple images into one larger image file.**

Imagine Dream11 has 50 player stickers.

Instead of downloading 50 individual images, you combine all 50 into one large image called a sprite sheet.

<img src="https://images.openai.com/static-rsc-4/gLaus6In5Ma_VdeAI3AINoujfTFtmV1e_Z0Mv6LcyyATjGQqF7YkhMezSBS4Uowc534GBud6s3ZmB_-dIbVkbBUOg6mCzbD2yFR6wQzVzxOgNUsXlUQGVIn6jIFr-NsGbW9NIgY27bz7SFc36zmnUU_QN2aafzO1MXWF4ahzTcYzoykvS2HdNEQnJIngblp5?purpose=fullsize" />

For example:

- Image 1: Virat Kohli
- Image 2: Rohit Sharma
- Image 3: MS Dhoni
- ...
- Image 50: Another player

All are arranged in one image.

The frontend uses CSS background positioning to display the required portion.

Example:

```css
.player-virat {
    width: 100px;
    height: 100px;

    background-image: url('/players-sprite.webp');

    background-position: 0 0;
}

.player-rohit {
    width: 100px;
    height: 100px;

    background-image: url('/players-sprite.webp');

    background-position: -100px 0;
}
```

**Architecture:**

```mermaid
flowchart TD
    A[One Sprite Image<br/>50 player stickers combined into one file] -->|Single download| B[Frontend CSS<br/>Uses background-position to select individual stickers]
    B --> C[Displays 50 Stickers]
```

**Advantages:**

- One image download instead of 50.
- Reduces HTTP request overhead.
- Can work well for small, fixed collections of icons.

**Disadvantages:**

- Updating one image may require regenerating the sprite.
- Complex CSS positioning.
- Loading the entire sprite when only one image is needed can waste bandwidth.
- Less convenient for dynamically changing image collections.

**When to use:** Game icons, UI icons, fixed sets of small images.

## 4. CDN (Content Delivery Network)

**Purpose: Distribute images geographically and deliver them efficiently to users.**

Suppose Dream11's image server is located in Mumbai.

A user in Kolkata requests Virat Kohli's image.

Without a CDN, the request may travel to the origin server in Mumbai.

With a CDN such as Amazon CloudFront:

- Image is stored in an origin, such as Amazon S3.
- CDN caches a copy at an edge location.
- Subsequent users can receive the cached image from an appropriate nearby edge location.

**Architecture:**

```mermaid
flowchart TD
    A[User / Mobile Application] -->|Request image| B[CDN Edge Cache<br/>Serves cached images when available]
    B -->|Cache hit: cached image| A
    B -.->|Cache miss| C[(Origin Storage: Amazon S3<br/>Stores original image files)]
    C -.->|Original image| B
```

**Advantages:**

- Lower latency.
- Reduces repeated requests to the origin.
- Handles large-scale image delivery.
- Improves availability and scalability.

**Disadvantages:**

- CDN caching and invalidation need management.
- Cache misses still require fetching from the origin.
- CDN usage has a cost.

**When to use:** Large-scale applications, e-commerce, social media, gaming and sports applications.

## 5. All four concepts compared

| Concept         | Main purpose                 | Reduces HTTP requests?            |
| --------------- | ---------------------------- | --------------------------------- |
| BLOB            | Store binary data in DB      | No, not automatically             |
| Base64 Bundling | Package images in JSON       | Yes, if bundled into one API call |
| Sprite Images   | Combine images into one file | Yes                               |
| CDN             | Distribute and cache images  | No, not inherently                |

## 6. How they can work together

This is the most important system design concept.

You don't necessarily need to choose only one. These techniques can be combined.

For example, a production Dream11-like architecture:

```mermaid
flowchart TD
    A[Mobile Application] -->|1. Request player data| B[Backend API]
    B -->|2. Query| C[(PostgreSQL<br/>Player metadata and image URLs)]
    C -->|3. Metadata + image URLs| B
    B -->|4. API response| A
    A -->|5. Request images| D[CloudFront CDN<br/>Caches and delivers images]
    D -.->|Cache miss| E[(Amazon S3<br/>WebP images or sprite sheets)]
    E -.->|Original image| D
    D -->|6. Cached images| A
    A --> F[Mobile Application displays images]
```

Here, you could use:

- PostgreSQL for player information.
- S3 for image storage.
- WebP for image compression.
- CloudFront for image delivery.
- Sprite sheets for fixed collections of small stickers, if appropriate.
- Base64 for small images that need to be embedded in an API response.

## 7. Test your understanding

**1. Which approach stores the actual image binary data inside PostgreSQL?**

- CDN
- **BLOB / BYTEA** ✅
- Base64 Bundling
- Sprite

`BYTEA` stores binary image data directly in PostgreSQL.

**2. Which approach combines 50 images into one larger image file?**

- BLOB
- CDN
- **Sprite Images** ✅
- Base64

A sprite sheet combines multiple images into one file.

**3. Which approach distributes images through geographically distributed edge locations?**

- **CDN** ✅
- BLOB
- Base64
- Sprite

A CDN caches and delivers content from edge locations.

**4. Does using a CDN automatically reduce 50 image HTTP requests to one?**

- Yes, always
- **No, it reduces latency and origin load, not necessarily request count** ✅

A CDN can serve all 50 requests efficiently, but they are still 50 requests unless you bundle or combine the assets.

## Recommendation for system design preparation

Understand these four as four different layers of image handling: **storage, encoding, packaging and delivery**. This distinction will help you answer follow-up architecture questions much more confidently.
