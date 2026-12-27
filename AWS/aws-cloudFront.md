# Amazon CloudFront

Amazon CloudFront is a content delivery network (CDN) service operated by Amazon Web Services (AWS).

It caches and delivers static and dynamic content (like images, video, APIs, and web pages) through worldwide edge locations to cut latency and boost reliability.

- **Tight AWS integration:** Works natively with Amazon S3, EC2, Elastic Load Balancing, Route 53, and AWS Elemental services, with free data transfer from AWS origins to CloudFront.
- **Security & edge compute:** Supports TLS certificates (via ACM), DDoS protection/WAF, signed URLs/cookies, and running code at the edge with CloudFront Functions or Lambda@Edge.
- **Pricing options:** Offers pay-as-you-go billing and bundled flat-rate plans (starting with a free tier). See the Amazon CloudFront Developer Guide or AWS CloudFront Pricing for setup and plan specifics.

## What is the difference between CDN and CloudFront?

Amazon CloudFront is a specific CDN. A CDN (Content Delivery Network) is the broader category of distributed servers that cache and deliver content closer to users, while CloudFront is AWS's managed CDN service.

### How they differ in practice

- **Category vs. product:** Any CDN (like Cloudflare, Fastly, or Akamai) aims to cut latency and offload origin servers. CloudFront is one implementation built on AWS's global network (750+ PoPs).
- **Ecosystem fit:** CloudFront shines when your app already lives on AWS (S3, ALB, API Gateway, Lambda, Route 53, IAM, Shield/WAF), including private origin access via Origin Access Control (OAC) and zero data-transfer-out fees from AWS origins. Independent CDNs are often easier to drop in front of multi-cloud or on-prem setups.
- **Caching & dynamic routing:** Traditional CDNs often focus on single-tier edge caching and pass-throughs, whereas CloudFront pairs multi-tier caching (edge PoPs, regional edge caches, optional Origin Shield) with persistent origin connections and edge compute (CloudFront Functions and Lambda@Edge).
- **Pricing & setup:** Independent CDNs frequently offer simpler flat-rate or free tiers (for example, Cloudflare's free/flat plans). CloudFront supports both pay-as-you-go (where egress rates vary by region — for instance, India/APAC can run higher than U.S./EU) and flat-rate plans bundling security and DNS; see the Amazon CloudFront Pricing & Plans page to model your exact traffic.

### Quick rule of thumb

- Pick **CloudFront** if you're already deep in AWS, need tight IAM/VPC/S3 integration, or want AWS-native edge functions.
- Pick **another CDN** if you want cloud-agnostic routing, simpler billing, or a different security/edge-platform trade-off.

## Is CloudFront a regional service?

No — Amazon CloudFront is a **global** AWS service, not a regional one. You don't pick a single AWS Region to deploy a distribution into; instead, it routes traffic through edge locations worldwide.

A few nuances still tie it to regions in practice:

- **Control plane & us-east-1:** CloudFront's global configuration is tied to us-east-1 (N. Virginia), which is why linked resources like ACM certificates for CloudFront (and WAF integrations) need to live in us-east-1.
- **Regional Edge Caches (RECs):** CloudFront uses intermediate regional edge caches (15 globally) between your origin and edge Points of Presence (POPs) to keep less-frequently requested objects cached longer.
- **Origins & pricing:** Your origin (like an S3 bucket or ALB) still lives in a specific AWS Region, and data-transfer pricing/price classes vary by geographic region.
- **Isolated/sovereign boundaries:** Mainland China operates as a separate/isolated CloudFront footprint rather than sharing the standard global network.

For a deeper breakdown of the caching tiers, check the AWS CloudFront Developer Guide.
