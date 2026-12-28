# Base64 Does NOT Reduce Image Size. So Why Did Dream11 Use It?

Let's understand an interesting system design optimization from Dream11 during high-traffic IPL matches.

<img src="./imgs/Dream11 Base64 Request Strategy Infographic.png" />

### 1. The Problem

Imagine a cricket application displaying 50 player stickers on a user's screen.

Traditionally, the application makes separate HTTP requests to download each image.

For example:

```text
GET /images/player1.png
GET /images/player2.png
GET /images/player3.png
...
GET /images/player50.png
```

That's approximately 50 image requests for one user interaction.

At massive scale, this can create enormous pressure on the image CDN.

In Dream11's case study, a particular set of 30–50 images generated approximately 1 million requests per second, pushing CDN CPU utilization to around 90%.

### 2. An Important Question: Why Base64?

First, let's clear up a common misconception.

**Base64 does NOT reduce image size.**

In fact, Base64 encoding increases the data size by approximately 33%.

So, what problem does it solve?

It helps consolidate multiple images into a single API response, reducing the number of separate HTTP requests.

### 3. Before: Downloading Images Individually

```text
Mobile Application
       |
       |---- GET player1.png
       |---- GET player2.png
       |---- GET player3.png
       |---- GET player4.png
       |
       ...
       |
       |---- GET player50.png
       |
       v
      CDN
```

**Result: 50 separate image requests.**

### 4. After: Bundling Images Using Base64

Instead of returning 50 individual image URLs, the backend returns all 50 images as Base64 strings inside a single JSON response.

Example:

```json
{
  "players": [
    {
      "name": "Player 1",
      "image": "iVBORw0KGgoAAAANSUhEUg..."
    },
    {
      "name": "Player 2",
      "image": "iVBORw0KGgoAAAANSUhEUg..."
    },
    {
      "name": "Player 3",
      "image": "iVBORw0KGgoAAAANSUhEUg..."
    }
  ]
}
```

The mobile application receives the entire payload through one API request and decodes the Base64 strings to display the images.

```text
Mobile Application
       |
       |---- GET /api/player-stickers
       |
       v
   Backend API
       |
       |---- One JSON response
       |       |
       |       |-- Player 1 (Base64)
       |       |-- Player 2 (Base64)
       |       |-- Player 3 (Base64)
       |       |-- ...
       |       |-- Player 50 (Base64)
       |
       v
Mobile Application
```

**Result: 1 HTTP request instead of 50 separate image requests.**

### 5. What About Image Size?

Let's compare:

| Approach | Approximate size |
|---|---:|
| Original image | 100 KB |
| Base64 encoded image | 133 KB |

Base64 increases the payload size by approximately 33%.

However, the main optimization is reducing the number of network requests, not reducing image size.

### 6. What Are the Trade-offs?

**Advantages:**
- Fewer HTTP requests.
- Less request-processing overhead.
- One API response can deliver multiple images.
- Useful when many small images are needed together.

**Disadvantages:**
- Base64 increases payload size by approximately 33%.
- Additional memory and decoding overhead on the client.
- Individual image caching becomes more difficult.
- Updating one image may require updating the entire bundle.

### 7. Key System Design Lesson

Never assume that reducing payload size and reducing HTTP requests are the same optimization.

They solve different problems:

| Technique | What it optimizes |
|---|---|
| Base64 bundling | Number of HTTP requests |
| Gzip / Brotli | Data transfer size |
| WebP / AVIF | Image file size |
| CDN | Image delivery and origin load |
| Sprite sheets | Number of image requests |
| Lazy loading | Unnecessary image downloads |

**Final takeaway:**

Base64 is not an image compression technique. In this case, it was used as a request-consolidation strategy.

At extreme scale, sometimes reducing the number of network operations is more valuable than optimizing individual file sizes.

That's the interesting system design lesson from this case study!

#SystemDesign #SystemDesignInterview #BackendEngineering #Scalability #Base64 #CDN #Dream11 #SoftwareArchitecture #HighTrafficSystems
