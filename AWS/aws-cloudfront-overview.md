# CloudFront

Amazon CloudFront is a Content Delivery Network (CDN) web service that speeds up distribution of your static and dynamic web content, such as `.html`, `.css`, `.js`, and image files, to your users. CloudFront delivers your content through a worldwide network of data centres called **edge locations**. When a user requests content that you're serving with CloudFront, the request is routed to the edge location that provides the lowest latency (time delay), so that content is delivered with the best possible performance.

> **a global AWS service, not a regional one**

- If the content is already in the edge location with the lowest latency, CloudFront delivers it immediately.
- If the content is not in that edge location, CloudFront retrieves it from an **origin** that you've defined, such as an Amazon S3 bucket, a MediaPackage channel, or an HTTP server (for example, a web server) that you have identified as the source for the definitive version of your content.

CloudFront speeds up the distribution of your content by routing each user request through the AWS backbone network to the edge location that can best serve your content. Typically, this is a CloudFront edge server that provides the fastest delivery to the viewer. Using the AWS network dramatically reduces the number of networks that your users' requests must pass through, which improves performance. Users get lower latency (the time it takes to load the first byte of the file) and higher data transfer rates.

You also get increased reliability and availability because copies of your files (also known as objects) are now held (or cached) in multiple edge locations around the world.

<img src="./imgs/CloudFront1.webp" />

## Edge locations and regional edge locations

The correlation between edge and regional edge locations can be shown below:

```mermaid
flowchart LR
    U[Users] --> E[Edge locations]
    E --> R[Regional edge caches]
    R --> O[(Origin<br/>S3 bucket, MediaPackage channel or HTTP server)]
```

<img src="./imgs/CloudFront2.webp" />

CloudFront has edge locations all over the world. Our cost for each edge location varies and, as a result, the price that AWS charges varies depending on which edge location serves the requests. You can choose which regions you can deploy a CloudFront distribution to based on both price and who your target audiences are in a given region.

## Reducing load on the origin

One of the purposes of using CloudFront is to reduce the number of requests that your origin server must respond to directly. With CloudFront caching, more objects are served from CloudFront edge locations, which are closer to your users. This reduces the load on your origin server and reduces latency.

The more requests that CloudFront can serve from edge caches, the fewer viewer requests that CloudFront must forward to your origin to get the latest version or a unique version of an object. To optimise CloudFront to make as few requests to your origin as possible, consider using a CloudFront Origin Shield.

### Cache hit ratio

The proportion of requests that are served directly from the CloudFront cache compared to all requests is called the **cache hit ratio**. You can view the percentage of viewer requests that are hits, misses, and errors in the CloudFront console.

## CloudFront Origin Shield

CloudFront Origin Shield is an additional layer in the CloudFront caching infrastructure that helps to minimise your origin's load, improve its availability, and reduce its operating costs. With CloudFront Origin Shield, you get the following benefits.

### Better cache hit ratio

Origin Shield can help improve the cache hit ratio of your CloudFront distribution because it provides an additional layer of caching in front of your origin. When you use Origin Shield, all requests from all of CloudFront's caching layers to your origin go through Origin Shield, increasing the likelihood of a cache hit. CloudFront can retrieve each object with a single origin request from Origin Shield to your origin, and all other layers of the CloudFront cache (edge locations and regional edge caches) can retrieve the object from Origin Shield.

### Reduced origin load

Origin Shield can further reduce the number of simultaneous requests that are sent to your origin for the same object. Requests for content that is not in Origin Shield's cache are consolidated with other requests for the same object, resulting in as few as one request going to your origin. Handling fewer requests at your origin can preserve your origin's availability during peak loads or unexpected traffic spikes, and can reduce costs for things like just-in-time packaging, image transformations, and data transfer out (DTO).

### Better network performance

When you enable Origin Shield in the AWS Region that has the lowest latency to your origin, you can get better network performance. For origins in an AWS Region, CloudFront network traffic remains on the high throughput CloudFront network all the way to your origin. For origins outside of AWS, CloudFront network traffic remains on the CloudFront network all the way to Origin Shield, which has a low latency connection to your origin.

```mermaid
flowchart LR
    U[Users] --> E[Edge locations]
    E --> R[Regional edge caches]
    R --> OS[Origin Shield]
    OS -->|Single consolidated request| O[(Origin)]
```

### Cost

You incur additional charges for using Origin Shield. However, the additional costs might be outweighed by an improved end-user experience, as well as offset by the need to run fewer and/or smaller instances of the origin data sources.
