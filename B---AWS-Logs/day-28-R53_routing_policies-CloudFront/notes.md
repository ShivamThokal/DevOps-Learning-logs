# AWS Route 53 Routing Policies and Amazon CloudFront

## 1. Amazon Route 53 Routing Policies

Amazon Route 53 is a highly available and scalable **DNS (Domain Name System) web service**. It translates domain names (for example, `example.com`) into the IP addresses or other endpoints used to reach an application.

Route 53 supports different routing policies to decide which resource or endpoint should be returned in a DNS response.

### 1.1 Simple Routing

- Routes traffic to a **single resource**.
- Use it when an application is hosted on one endpoint and does not require advanced routing.
- A simple record can also contain multiple values; in that case, Route 53 can return all the values in a response. It does not provide health-check-based failover for a simple record.

**Example:** `www.example.com` points to one EC2 instance or one load balancer.

### 1.2 Weighted Routing

- Distributes DNS responses across multiple resources according to the weights assigned to them.
- The weight determines the relative proportion of traffic sent to each resource.
- Useful for gradual deployments, A/B testing, and splitting traffic between environments.
- Weights are relative, not percentages that must add up to 100.

**Example:**

| Resource | Weight | Approximate share |
|---|---:|---:|
| Server A | 70 | 70% |
| Server B | 30 | 30% |

Route 53 returns Server A more frequently than Server B, approximately in the 70:30 ratio over many DNS queries. Actual client traffic may vary because of DNS caching.

### 1.3 Latency-Based Routing

- Routes users to the AWS Region that provides the **lowest network latency** from the user's location.
- Useful for applications deployed in multiple AWS Regions.
- Route 53 uses latency information to select the appropriate endpoint.
- It does not necessarily select the geographically closest Region; network latency is what matters.

**Example:** An application runs in both the `ap-south-1` (Mumbai) and `us-east-1` (N. Virginia) Regions. A user is directed to the Region expected to provide lower latency.

### 1.4 Failover Routing

- Used to configure **active-passive disaster recovery**.
- Route 53 returns the primary resource while it is considered healthy.
- If the primary resource fails its configured health check, Route 53 can return the secondary resource.
- Configure health checks and associate them with the relevant records to enable health-based failover.

**Example:**
- Primary: application hosted in the Mumbai Region.
- Secondary: backup application hosted in another Region.
- If the primary endpoint becomes unhealthy, Route 53 responds with the secondary endpoint.

### 1.5 Geolocation Routing

- Routes users based on the **geographic location of the DNS query**.
- You can create records for locations such as continents, countries, or US states.
- Useful when content or application behavior must differ by user location, such as language, compliance, or regional content.
- Configure a default (or `*`) record for users whose locations do not match a more specific location record.

**Example:**
- Users in India → India-specific endpoint.
- Users in Germany → Europe/Germany-specific endpoint.
- Other users → default endpoint.

### 1.6 Geoproximity Routing

- Routes traffic based on the geographic location of users and resources.
- You can optionally use a **bias** value to expand or shrink the geographic area served by a resource.
- This policy uses Route 53 Traffic Flow and requires the relevant configuration.
- Unlike geolocation routing, geoproximity routing can shift traffic boundaries using bias.

### 1.7 Multivalue Answer Routing

- Returns multiple healthy resource values in response to DNS queries.
- Route 53 can perform health checks and omit unhealthy resources from responses.
- Useful when you want DNS to return several healthy endpoints.
- It is **not a replacement for a load balancer** and does not guarantee equal traffic distribution.

### Quick Comparison

| Routing policy | Main purpose | Example use case |
|---|---|---|
| Simple | Route to one resource | Single website endpoint |
| Weighted | Split responses by assigned weights | Gradual deployment |
| Latency-based | Choose the lowest-latency Region | Multi-Region application |
| Failover | Switch from primary to secondary | Disaster recovery |
| Geolocation | Route based on user location | Region-specific content |
| Geoproximity | Route based on proximity, adjustable with bias | Shift traffic between Regions |
| Multivalue answer | Return multiple healthy values | Several healthy endpoints |

> **Important:** Route 53 is a DNS service. DNS caching by browsers, operating systems, and DNS resolvers means that routing changes may not affect every user immediately.

---

## 2. Amazon CloudFront

Amazon CloudFront is AWS's **Content Delivery Network (CDN)**. It delivers content to users through a worldwide network of edge locations.

CloudFront helps:
- Reduce latency by serving cached content closer to users.
- Reduce the number of requests that reach the origin server.
- Improve application performance and content delivery.
- Handle traffic efficiently using AWS's global network.
- Add security features such as HTTPS, AWS WAF integration, and access controls.

### 2.1 Basic CloudFront Architecture

```text
                 User
                   |
                   v
          CloudFront Distribution
                   |
                   v
             Edge Location
              /        \
             /          \
        Cache HIT     Cache MISS
           |              |
           v              v
        Return         Origin Server
        content       (EC2 / S3 /
                       ALB / API)
                           |
                           v
                    Return content
                           |
                           v
                  CloudFront caches
                    eligible content
                           |
                           v
                         User
```

**Important correction:** A user request is handled by CloudFront's distribution and routed to an appropriate edge location. The edge location checks its cache. The origin is contacted when the requested content is not available in that cache or must be revalidated.

### 2.2 What Is an Edge Location?

- An **edge location** is a site in AWS's global network used by CloudFront to deliver content closer to users.
- Edge locations are distributed across many cities and countries.
- They cache eligible content so that repeat requests can be served without contacting the origin every time.
- Edge locations are different from AWS Regions and Availability Zones.

**Example:** Suppose your website's origin server is an EC2 instance in Mumbai, but a user accesses the website from London. CloudFront can serve cached content from an edge location closer to that user instead of fetching every object from Mumbai.

### 2.3 How Does CloudFront Work?

1. A user requests content from a CloudFront distribution's domain name (or your configured domain name).
2. DNS directs the request to an appropriate CloudFront edge location.
3. CloudFront checks whether the requested object is available and fresh in its cache.
4. **Cache hit:** If a valid cached object exists, CloudFront returns it to the user.
5. **Cache miss:** If the object is not cached, or the cached object needs revalidation, CloudFront requests it from the configured origin.
6. The origin sends the response to CloudFront.
7. CloudFront returns the response to the user and caches the object when the cache settings and response allow it.
8. Later requests may be served from the cache until the object expires, is invalidated, or otherwise requires revalidation.

### 2.4 What Is an Origin?

An **origin** is the location from which CloudFront obtains the original content when it cannot serve the request from cache.

Common origins include:

- Amazon S3 bucket — for static files such as images, CSS, JavaScript, and downloads.
- Amazon EC2 instance — for a web application or server.
- Application Load Balancer (ALB) — for applications running behind a load balancer.
- A custom HTTP server — for content hosted outside AWS.

### 2.5 Cache Hit vs. Cache Miss

| Term | Meaning | What happens |
|---|---|---|
| Cache hit | Requested content is present and valid in the edge cache | CloudFront serves it from cache |
| Cache miss | Requested content is not available as a valid cached object | CloudFront fetches it from the origin |

**Why caching matters:** When CloudFront can serve an object from cache, the request does not need to travel to the origin. This can reduce latency and origin-server workload.

### 2.6 What Is Cache Invalidation?

**Cache invalidation** is the process of asking CloudFront to remove specified objects from its edge caches before their normal expiration.

Use invalidation when:
- You update a website file but need users to receive the new version immediately.
- You replace an image, CSS file, or JavaScript file while keeping the same URL.
- Incorrect or outdated content has been cached.

**Example:** You update `index.html` on your origin, but CloudFront continues serving the previously cached version. You can create an invalidation for:

```text
/index.html
```

To invalidate all objects in the distribution, use:

```text
/*
```

### 2.7 How to Create a CloudFront Invalidation

1. Sign in to the AWS Management Console.
2. Open **CloudFront**.
3. Select your CloudFront distribution.
4. Open the **Invalidations** tab.
5. Choose **Create invalidation**.
6. Enter the object paths to invalidate, for example:

   ```text
   /index.html
   /css/style.css
   /images/logo.png
   ```

7. Choose **Create invalidation**.
8. Wait until the invalidation status changes to **Completed**.

> Invalidation paths are relative to the distribution's URL path. Use `/*` to invalidate all objects. AWS may charge for invalidation paths beyond the free monthly allowance, so check current CloudFront pricing.

### 2.8 Cache Invalidation vs. Versioned File Names

A common production best practice is to use **versioned or content-hashed file names** for static assets.

Example:

```text
app.v1.js
app.v2.js
```

Or:

```text
app.a81f3c.js
app.92bd10.js
```

When the file changes, publish it with a new name and update the HTML to reference that name. This reduces the need to invalidate frequently changing assets and works well with long cache lifetimes.

For HTML files that keep the same URL, use an appropriate short cache lifetime or invalidate them after deployment.

---

## 3. Important CloudFront Terms

| Term | Explanation |
|---|---|
| Distribution | CloudFront configuration that tells it how to deliver content |
| Origin | The original source of the content |
| Edge location | Global site where CloudFront can cache and deliver content |
| Cache behavior | Rules that control how requests are handled, including path patterns and cache settings |
| TTL (Time to Live) | How long an object can remain fresh in the cache, based on the cache policy and origin headers |
| Cache hit | CloudFront serves a valid object from cache |
| Cache miss | CloudFront needs to obtain the object from the origin |
| Invalidation | Removes specified cached objects before normal expiration |
| Origin request | Request CloudFront sends to the origin |
| HTTPS | Encrypted communication between the viewer and CloudFront, and optionally between CloudFront and the origin |

## 4. Route 53 vs. CloudFront

| Feature | Amazon Route 53 | Amazon CloudFront |
|---|---|---|
| Main service | DNS and domain routing | Content Delivery Network |
| Main job | Directs DNS queries to endpoints | Delivers content to users |
| Helps reduce | DNS-related routing delays through suitable endpoint selection | Content delivery latency and origin load |
| Example | Select a healthy or low-latency application endpoint | Serve cached images, CSS, JavaScript, and other content |

**Remember:**
- **Route 53** helps decide which endpoint a DNS query should resolve to.
- **CloudFront** helps deliver application content efficiently from its global edge network.
- They can be used together: Route 53 can route a domain to a CloudFront distribution.
---
**Dated:** 24 December 2026