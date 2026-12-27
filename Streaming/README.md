# Streaming

The hardest system design problem in India is IRCTC at 10 AM.

Ask most engineers why Tatkal struggles when Flipkart survives Big Billion Days, and they'll say "more servers". That's not it.

Flipkart knows its biggest day months in advance. Millions of people browse millions of products, so most of that traffic can be cached, spread out and rehearsed.

Tatkal is the opposite. Lakhs of people want the same few seats on the same train at the same second. That's not a traffic problem. It's everyone trying to write to the same row at once.

You won't learn that from a course built around Netflix and Uber. You learn it from the engineers who kept India's biggest apps alive on their worst day.

Here are 10 of their talks. All free:

1. Scaling Hotstar for 25 million concurrent viewers by Gaurav Kamboj (46 min)
Why normal autoscaling fails during a cricket match, and the "game days" they run before the real one.
[youtu.be/QjvyiyH4rr0](https://youtu.be/QjvyiyH4rr0)

2. How JioCinema streams IPL to 20 million devices, with Prachi Sharma and Arpit Bhayani (45 min)
The IPL streaming setup, explained by an engineer from the JioCinema team.
[youtu.be/36N1Bz7qW0A](https://youtu.be/36N1Bz7qW0A)

3. Live streaming at world-record scale with Ashutosh Agrawal, ex-Chief Architect of JioCinema (1 hr)
The system behind 32 million people watching one IPL final.
[youtu.be/qXJ3S3T3xJY](https://youtu.be/qXJ3S3T3xJY)

4. How Flipkart built hybrid cloud for scale by Sudhir Reddy (32 min)
Big Billion Days traffic, and why Flipkart runs on both its own servers and the public cloud.
[youtu.be/juKG07jL8fY](https://youtu.be/juKG07jL8fY)

5. Why PhonePe still bets on data centres, with three of its heads of engineering (53 min)
Cost, latency and compliance at UPI scale, and when the cloud still wins.
[youtu.be/F7SHH47sWAY](https://youtu.be/F7SHH47sWAY)

6. If UPI is free, who pays for it? Nikhil Kamath with PhonePe, Razorpay and NPCI (4 hrs)
One payment followed from the QR scan to the bank, and why "payment successful" and settlement are two different things.
[youtu.be/hBvInWQWpZ0](https://youtu.be/hBvInWQWpZ0)

7. Razorpay's journey to microservices, with Arjun Tomer and Arpit Bhayani (50 min)
How you break up a monolith while payments keep flowing through it.
[youtu.be/yqkyq8TPWbg](https://youtu.be/yqkyq8TPWbg)

8. 7+ million Postgres tables by Kailash Nadh, CTO of Zerodha (20 min)
How heavy reports get queued in the background instead of slowing down the main database.
[youtu.be/xhi5Q_wL9i0](https://youtu.be/xhi5Q_wL9i0)

9. Scaling Kafka at Blinkit and Zomato by Pradeep Khileri (41 min)
What changed when they separated compute from storage.
[youtu.be/kjGP_kBQdVc](https://youtu.be/kjGP_kBQdVc)

10. IRCTC System Design, Gaurav Sen interviewed by Keerti Purswani (59 min)
Watch an expert answer the Tatkal problem live, then try it yourself before he does.
[youtu.be/j3etJx7M0Sc](https://youtu.be/j3etJx7M0Sc)

11. JioHostar IPL Streaming by Prachi Sharma (18 min)
Prachi Sharma - When Millions Tune In: Server-Guided Ad Insertion for Live Sports Streaming
[https://www.youtube.com/watch?v=SlLD-gvX7nM](https://www.youtube.com/watch?v=SlLD-gvX7nM)

---

## High-level takeaways from the JioCinema IPL streaming podcast.

### **Core takeaways**

1. **Keep all features behind a feature flag.** This helps when you need to turn something off that's breaking production without doing a code release.
2. **Wherever possible, have a standby setup like a static API** that can keep your most business-critical services up, so there is no customer or business impact if a disaster strikes your system.
3. **Run-time auto scaling of DB capacity doesn't necessarily work for use cases like live streaming.** You need to scale up before traffic surges.
4. **Do careful planning and back-of-the-envelope calculations for all system components likely to be hit by traffic surges,** such as DBs, Kafka and CDN.

### **Additional high-level takeaways**

**5. Design for graceful degradation, not just availability.**

When the system is under extreme load, every feature doesn't need to remain available.

- Keep the core business journey working — in this case, live video playback.
- Temporarily disable non-essential features such as stickers, additional statistics or personalization.
- Prioritize features according to business impact: P0, P1 and P2.

**Lesson:** A partially functional system is often better than a completely unavailable system.

**6. Avoid making every operation synchronous.**

Not every user action needs to be processed immediately.

For example, during a live match:

- Video playback is critical and should remain responsive.
- Reactions, chat messages and view counters can be processed asynchronously.
- Kafka can absorb events and allow background consumers to process them.

If Kafka becomes unavailable, temporary buffering and prioritization can help protect the main application flow.

**Lesson:** Separate critical user-facing operations from background processing.

**7. CDN strategy is more than just caching — think about CDN failover.**

Don't depend on a single CDN provider.

- Use multiple CDN providers.
- Monitor their health and performance.
- Route traffic to a healthy CDN.
- Fail over when a CDN experiences problems.

**Lesson:** Avoid single points of failure, including external infrastructure providers.

**8. Test failures deliberately before production.**

Don't only test whether your application works when everything is healthy.

Simulate:

- API returning HTTP 500 errors.
- Slow network responses.
- DNS resolution failures.
- CDN unavailability.
- Backend timeouts.

The podcast discussed using Charles Proxy to simulate network failures and test application behaviour.

**Lesson:** Reliability comes from testing how the system behaves when things go wrong.

**9. Monitor the entire system, not just application servers.**

A system can have healthy application servers and still be unavailable to customers.

The podcast's DNS incident illustrates this: users couldn't access the application because of a DNS resolution problem, even though the CDN, load balancer and backend were healthy.

Monitor:

- DNS resolution.
- CDN health and cache-hit ratio.
- API latency and error rates.
- Database connections and query performance.
- Kafka lag and processing throughput.
- CPU, memory and network bandwidth.

**Lesson:** Monitor the complete customer request journey, including dependencies outside your application.

**10. Scaling down is as important as scaling up.**

After a major traffic spike, don't immediately terminate additional infrastructure. Traffic can suddenly increase again because of an important match event.

- Scale down gradually.
- Monitor traffic and resource utilization.
- Maintain sufficient capacity during critical periods.

**Lesson:** Scaling decisions should consider traffic patterns, not just current CPU utilization.

### **Consolidated system design lessons**

| Area                    | Key architectural lesson                  |
| ----------------------- | ----------------------------------------- |
| Feature management      | Feature flags and runtime controls        |
| Disaster recovery       | Static fallback for critical APIs         |
| Database                | Pre-scaling and capacity planning         |
| Capacity planning       | Back-of-the-envelope calculations         |
| Resilience              | Graceful degradation                      |
| Asynchronous processing | Kafka and background processing           |
| CDN                     | Multi-CDN and failover                    |
| Testing                 | Failure simulation and resilience testing |
| Observability           | End-to-end monitoring                     |
| Autoscaling             | Controlled scale-out and scale-in         |

### **The biggest takeaway**

There is one overarching architectural principle connecting all these lessons:

**Don't design a system assuming that every component will always work perfectly. Design it so that the business can continue operating even when individual components fail.**

For example, in an IPL streaming platform:

- If the database struggles → serve cached or pre-generated data.
- If Kafka struggles → buffer and prioritize events.
- If a CDN fails → route traffic through another CDN.
- If optional features overload the backend → disable them using feature flags.
- If traffic suddenly increases → use pre-planned capacity and autoscaling.

That is the difference between simply building a scalable application and engineering a resilient, large-scale production system.

For system design interviews, remember this phrase:

**"Predict the bottleneck, prepare for the failure, and protect the critical business journey."**

---

