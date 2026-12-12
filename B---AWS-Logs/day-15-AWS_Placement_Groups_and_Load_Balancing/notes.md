# AWS Placement Groups and Elastic Load Balancing (ELB)

## Table of Contents

### PART 1: EC2 Placement Groups
1. [What is a Placement Group?](#1-what-is-a-placement-group)
2. [Why do we need Placement Groups?](#2-why-do-we-need-placement-groups)
3. [Placement Group Strategies](#3-placement-group-strategies)
   - [Cluster Placement Group](#a-cluster-placement-group)
   - [Partition Placement Group](#b-partition-placement-group)
   - [Spread Placement Group](#c-spread-placement-group)
   - [Precision Time Placement Group](#d-precision-time-placement-group)
4. [Placement Group Comparison](#4-placement-group-comparison)
5. [How to Create a Placement Group](#5-how-to-create-a-placement-group)

### PART 2: Elastic Load Balancing
6. [What is Load Balancing?](#6-what-is-load-balancing)
7. [What is Elastic Load Balancing (ELB)?](#7-what-is-elastic-load-balancing-elb)
8. [Benefits of Load Balancing](#8-benefits-of-load-balancing)
9. [Types of AWS Load Balancers](#9-types-of-aws-load-balancers)
   - [Classic Load Balancer (CLB)](#a-classic-load-balancer-clb)
   - [Application Load Balancer (ALB)](#b-application-load-balancer-alb)
   - [Network Load Balancer (NLB)](#c-network-load-balancer-nlb)
   - [Gateway Load Balancer (GWLB)](#d-gateway-load-balancer-gwlb)

### PART 3: Content-Based Routing
10. [What is Content-Based Routing?](#10-what-is-content-based-routing)
    - [Host-Based Routing](#a-host-based-routing)
    - [Path-Based Routing](#b-path-based-routing)
    - [Other Routing Conditions](#c-other-routing-conditions)

### PART 4: Load Balancing Algorithms
11. [What is a Load Balancing Algorithm?](#11-what-is-a-load-balancing-algorithm)
12. [Static Load Balancing Algorithms](#12-static-load-balancing-algorithms)
    - [Round Robin](#a-round-robin)
    - [Weighted Round Robin](#b-weighted-round-robin)
    - [IP Hash](#c-ip-hash)
13. [Dynamic Load Balancing Algorithms](#13-dynamic-load-balancing-algorithms)
    - [Least Connections](#a-least-connections)
    - [Least Time](#b-least-time)

### PART 5: Traffic Management and Scaling
14. [What if Traffic Increases on a Particular Application Section?](#14-what-if-traffic-increases-on-a-particular-application-section)
15. [ALB vs NLB](#15-application-load-balancer-vs-network-load-balancer)
16. [Load Balancer Components](#16-important-load-balancer-components)
17. [Load Balancer vs Auto Scaling Group](#17-load-balancer-vs-auto-scaling-group)

### PART 6: Practical Architecture
18. [Complete E-commerce Architecture](#18-practical-example-complete-architecture)

### PART 7: Interview Preparation
19. [Important Interview Questions](#19-important-interview-questions)
20. [Quick Revision](#20-quick-revision)

---

# PART 1: EC2 PLACEMENT GROUPS

## 1. What is a Placement Group?

A Placement Group is a logical grouping of EC2 instances that allows AWS to control how instances are placed on the underlying physical hardware.

In simple words, Placement Groups determine how EC2 instances are positioned relative to each other within AWS infrastructure.

## 2. Why do we need Placement Groups?

Placement Groups help us achieve:

- **Low Latency:** Reduce communication delays between instances.
- **High Network Throughput:** Improve data transfer between instances.
- **High Availability:** Separate instances across different physical hardware.
- **Fault Isolation:** Reduce the chances of multiple instances failing together.
- **Accurate Time Synchronization:** Provide access to high-precision time sources.

## 3. Placement Group Strategies

AWS provides four Placement Group strategies:

1. Cluster
2. Partition
3. Spread
4. Precision Time

### A. Cluster Placement Group

**Definition:** Places EC2 instances physically close together within a single Availability Zone.

**Purpose:**
- Low network latency.
- High network throughput.
- Faster communication between instances.

**Architecture:**

    Availability Zone
    |
    |---- Cluster Placement Group
            |
            |---- EC2-1
            |---- EC2-2
            |---- EC2-3
            |---- EC2-4

**Example:** A Machine Learning application uses multiple EC2 instances to process large datasets. These instances communicate frequently, so placing them close together reduces network latency.

**Use Cases:**
- High Performance Computing (HPC).
- Big Data processing.
- Machine Learning.
- Distributed computing.
- Applications requiring high network throughput.

**Important Points:**
- Instances must be in the same Availability Zone.
- Instances are packed close together.
- Provides low latency and high network throughput.
- Capacity availability can become a challenge when adding instances later.

### B. Partition Placement Group

**Definition:** Distributes EC2 instances across multiple logical partitions. Each partition has its own separate underlying hardware racks.

Instances belonging to different partitions do not share the same underlying racks.

**Purpose:**
- Fault isolation.
- High availability.
- Protection against correlated hardware failures.

**Architecture:**

    Availability Zone
    |
    |---- Partition Placement Group
            |
            |---- Partition 1
            |       |---- EC2-1
            |       |---- EC2-2
            |
            |---- Partition 2
            |       |---- EC2-3
            |       |---- EC2-4
            |
            |---- Partition 3
                    |---- EC2-5
                    |---- EC2-6

**Example:** A Cassandra database runs on six EC2 instances distributed across three partitions. If the hardware supporting Partition 1 fails, instances in the other partitions can continue operating.

**Use Cases:**
- Apache Cassandra.
- Apache Kafka.
- Hadoop.
- HDFS.
- Large distributed databases.

**Important Points:**
- Maximum seven partitions per Availability Zone.
- Each partition has separate underlying racks.
- Supports multiple Availability Zones within the same Region.
- The number of EC2 instances is subject to account and instance-type limits, not the seven-partition limit.

### C. Spread Placement Group

**Definition:** Places each EC2 instance on separate underlying hardware to reduce the possibility of simultaneous failures.

**Purpose:**
- High availability.
- Fault isolation.
- Reduced risk of correlated failures.

**Architecture:**

    Availability Zone
    |
    |---- Spread Placement Group
            |
            |---- Rack 1 ---- EC2-1
            |
            |---- Rack 2 ---- EC2-2
            |
            |---- Rack 3 ---- EC2-3
            |
            |---- Rack 4 ---- EC2-4

Each instance is placed on a different rack.

**Example:** An organization has three critical EC2 instances:
- Database Server.
- Application Server.
- Backup Server.

If all instances are placed on the same physical rack, a rack failure could affect all of them. Spread Placement Groups help isolate these instances across separate racks.

**Use Cases:**
- Critical application servers.
- Important database instances.
- Domain controllers.
- Infrastructure requiring high availability.

**Important Points:**
- Each instance is placed on separate underlying hardware.
- Maximum seven running instances per Availability Zone for rack-level Spread Placement Groups.
- Can span multiple Availability Zones in the same Region.
- Host-level spread is supported on AWS Outposts.

### D. Precision Time Placement Group

**Definition:** Places EC2 instances on supported hardware that provides access to high-precision time sources in AWS infrastructure.

**Purpose:**
- Accurate clock synchronization.
- Precise timestamps.
- Better coordination between distributed systems.

**Example:** A financial transaction system has multiple servers processing transactions. Accurate timestamps help determine the correct ordering of transactions.

**AWS Time Sync Service:**

AWS provides Amazon Time Sync Service, which offers:
- Enhanced local NTP time source.
- PTP Hardware Clock (PHC) access on supported Linux instances.
- Hardware packet timestamping on supported Linux instances.

**Use Cases:**
- Financial trading systems.
- Distributed databases.
- Transaction processing systems.
- Applications requiring precise timestamps.

**Important Points:**
- Requires supported EC2 hardware.
- Supports high-precision clock synchronization.
- No additional charge for using Precision Time Placement Groups.
- A Precision Time Placement Group can be used as a parent for a Cluster Placement Group.

## 4. Placement Group Comparison

| Feature | Cluster | Partition | Spread | Precision Time |
|---|---|---|---|---|
| Main purpose | Low latency | Fault isolation | High availability | Accurate time |
| Placement | Close together | Separate partitions | Separate hardware | Time-capable hardware |
| AZ support | Single AZ | Multiple AZs | Multiple AZs | Depends on supported hardware |
| Maximum instances | Capacity dependent | Account limits | 7 per AZ (rack-level) | Capacity dependent |
| Example | HPC | Cassandra | Critical servers | Financial systems |

### Quick Revision

- **Cluster:** Keep instances close together.
- **Partition:** Divide instances into logical partitions.
- **Spread:** Keep instances on separate hardware.
- **Precision Time:** Provide high-precision time synchronization.

## 5. How to Create a Placement Group

1. Open AWS Management Console.
2. Navigate to EC2.
3. Select Placement Groups from the left navigation panel.
4. Click Create Placement Group.
5. Enter the Placement Group name.
6. Select the required strategy:
   - Cluster.
   - Partition.
   - Spread.
   - Precision Time.
7. For Partition, specify the number of partitions.
8. For Spread, select the spread level where applicable.
9. Click Create Placement Group.
10. Launch a new EC2 instance.
11. During instance configuration, select Advanced Details.
12. Select the created Placement Group.
13. Launch the instance.

**Note:** Creating a Placement Group does not automatically move existing EC2 instances into it. You must launch instances with the Placement Group or use a supported modification procedure.

---

# PART 2: ELASTIC LOAD BALANCING (ELB)

## 6. What is Load Balancing?

Load Balancing is the process of distributing incoming traffic across multiple servers to prevent a single server from becoming overloaded.

A Load Balancer acts as an entry point between clients and backend servers.

### Without Load Balancer

    Users
      |
      v
    EC2 Instance

If thousands of users access the same EC2 instance simultaneously, the server may become overloaded.

Possible problems:
- High CPU utilization.
- High memory utilization.
- Slow response time.
- Application failure.
- Downtime.

### With Load Balancer

    Users
      |
      v
    Load Balancer
      |
      |-----------|-----------|
      v           v           v
    EC2-1       EC2-2       EC2-3

The Load Balancer distributes incoming requests across healthy backend servers.

## 7. What is Elastic Load Balancing (ELB)?

Elastic Load Balancing (ELB) is an AWS service that automatically distributes incoming application or network traffic across multiple targets.

**Supported targets include:**
- EC2 instances.
- IP addresses.
- Containers.
- Lambda functions (Application Load Balancer).

## 8. Benefits of Load Balancing

### A. Performance
- Distributes traffic across multiple servers.
- Prevents a single server from becoming overloaded.
- Improves response time and resource utilization.

### B. Reliability
- Performs health checks on registered targets.
- Stops forwarding new traffic to unhealthy targets.
- Helps maintain application reliability.

### C. Availability
- Supports multiple Availability Zones.
- Continues serving traffic through healthy targets when an individual target fails.
- Reduces application downtime.

### D. Single Point of Contact
- Users access the application through one Load Balancer DNS name.
- Users do not need to know individual backend server IP addresses.
- Backend servers can be added or removed without changing the client-facing endpoint.

**Other Benefits:**
- Automatic scaling of load balancer capacity.
- SSL/TLS termination on supported load balancers.
- Integration with Auto Scaling Groups.
- Better resource utilization.

**Note:** A Load Balancer provides a single logical entry point, but AWS manages its underlying infrastructure across multiple nodes. It is not intended to be a single physical server whose failure brings down the entire application.

## 9. Types of AWS Load Balancers

AWS provides four types of Load Balancers:

1. Classic Load Balancer (CLB).
2. Application Load Balancer (ALB).
3. Network Load Balancer (NLB).
4. Gateway Load Balancer (GWLB).

**ELB is the name of the AWS service, not a fifth Load Balancer type.**

### A. Classic Load Balancer (CLB)

**Definition:** The older generation of AWS Load Balancer.

**OSI Layer:**
- Layer 4 (Transport Layer).
- Layer 7 (Application Layer) for HTTP/HTTPS listeners.

**Features:**
- Distributes traffic across EC2 instances.
- Supports TCP, SSL, HTTP and HTTPS listeners.
- Performs health checks.
- Provides basic load-balancing functionality.

**Use Cases:**
- Legacy applications.
- Existing infrastructure using Classic Load Balancer.

**Note:** For new applications, ALB or NLB is generally preferred.

### B. Application Load Balancer (ALB)

**Definition:** Application Load Balancer operates at Layer 7 (Application Layer) of the OSI model.

It understands HTTP/HTTPS requests and can route traffic based on application-level information.

**Features:**
- Host-based routing.
- Path-based routing.
- HTTP header-based routing.
- Query string-based routing.
- HTTP method-based routing.
- Source IP-based routing.
- Supports WebSockets.
- Supports HTTP/2.
- Supports Lambda targets.
- Integrates with AWS WAF.

**Use Cases:**
- Web applications.
- REST APIs.
- Microservices.
- E-commerce applications.
- Applications requiring content-based routing.

### C. Network Load Balancer (NLB)

**Definition:** Network Load Balancer operates at Layer 4 (Transport Layer) of the OSI model.

It distributes network connections based on connection and flow information rather than inspecting HTTP URL paths or hostnames.

**Supported Protocols:**
- TCP.
- UDP.
- TLS.
- TCP_UDP.
- QUIC.
- TCP_QUIC.

**Features:**
- Handles very high volumes of network traffic.
- Provides ultra-low latency.
- Supports static IP addresses.
- Supports Elastic IP addresses.
- Supports high network throughput.
- Performs health checks.

**Use Cases:**
- Gaming applications.
- Real-time communication.
- TCP/UDP applications.
- High-performance network services.
- Applications requiring static IP addresses.

### D. Gateway Load Balancer (GWLB)

**Definition:** Gateway Load Balancer operates at Layer 3 (Network Layer) of the OSI model.

It is used to deploy, scale and manage virtual network appliances.

**What are Network Appliances?**

Network appliances are systems that inspect, monitor or control network traffic.

Examples:
- Firewalls.
- Intrusion Detection Systems (IDS).
- Intrusion Prevention Systems (IPS).
- Deep Packet Inspection systems.

**Features:**
- Distributes traffic across virtual security appliances.
- Supports scalable security inspection.
- Uses GENEVE protocol for encapsulation.
- Uses port 6081 for GENEVE traffic.

**Use Cases:**
- Firewall deployment.
- Network traffic inspection.
- Security monitoring.
- Intrusion detection and prevention.

---

# PART 3: CONTENT-BASED ROUTING

## 10. What is Content-Based Routing?

Content-Based Routing means forwarding incoming requests to different backend Target Groups based on information present in the request.

Application Load Balancer (ALB) supports content-based routing.

### A. Host-Based Routing

**Definition:** Routes requests based on the hostname or domain name.

**Example:**

Suppose we have three domains:

- www.example.com
- admin.example.com
- api.example.com

All three domains point to the same Application Load Balancer.

| Hostname | Target Group |
|---|---|
| www.example.com | Website-TG |
| admin.example.com | Admin-TG |
| api.example.com | API-TG |

**Architecture:**

    Users
      |
      v
    Application Load Balancer
      |
      |-----------------------------|
      |              |              |
      v              v              v
    www.           admin.          api.
    example.com    example.com     example.com
      |              |              |
      v              v              v
    Website-TG     Admin-TG       API-TG

**Use Case:** An organization has a main website, admin portal and API service. All can use the same ALB with different hostname-based rules.

### B. Path-Based Routing

**Definition:** Routes incoming requests based on the URL path.

**Example:**

Suppose we have one domain:

    www.example.com

But the application contains multiple sections:

- /users
- /products
- /payments
- /admin

We configure ALB rules:

| URL Path | Target Group |
|---|---|
| /users/* | User-TG |
| /products/* | Product-TG |
| /payments/* | Payment-TG |
| /admin/* | Admin-TG |

**Architecture:**

    Users
      |
      v
    Application Load Balancer
      |
      |--------------------------------|
      |          |          |          |
      v          v          v          v
    /users    /products  /payments   /admin
      |          |          |          |
      v          v          v          v
    User-TG   Product-TG Payment-TG Admin-TG

**Use Case:** An e-commerce website uses different backend servers for users, products, payments and administration.

### C. Other Routing Conditions

| Routing Condition | Purpose |
|---|---|
| Host-Based | Based on domain name |
| Path-Based | Based on URL path |
| HTTP Header | Based on HTTP headers |
| Query String | Based on URL query parameters |
| HTTP Method | Based on GET, POST, PUT, DELETE, etc. |
| Source IP | Based on client source IP address |

---

# PART 4: LOAD BALANCING ALGORITHMS

## 11. What is a Load Balancing Algorithm?

A Load Balancing Algorithm is a method used by a Load Balancer to decide which backend server should receive an incoming request or network connection.

Load Balancing Algorithms are generally classified into two categories:

1. Static Load Balancing Algorithms.
2. Dynamic Load Balancing Algorithms.

## 12. Static Load Balancing Algorithms

**Definition:** Static algorithms distribute requests according to predefined rules without considering the current workload or real-time server conditions.

### A. Round Robin

Distributes incoming requests sequentially across available servers.

**Example:**

    Request 1 ---> EC2-1
    Request 2 ---> EC2-2
    Request 3 ---> EC2-3
    Request 4 ---> EC2-1
    Request 5 ---> EC2-2
    Request 6 ---> EC2-3

**Use Case:** Suitable when all servers have similar processing capacity and requests have similar complexity.

### B. Weighted Round Robin

Distributes requests based on predefined weights assigned to each server.

A server with a higher weight receives more requests.

**Example:**

    EC2-1 ---> Weight 5
    EC2-2 ---> Weight 3
    EC2-3 ---> Weight 2

Total weight = 10

Approximate request distribution:

    EC2-1 ---> 50%
    EC2-2 ---> 30%
    EC2-3 ---> 20%

**Use Case:** When backend servers have different processing capacities.

### C. IP Hash

Uses the client's IP address to determine which backend server should receive the request.

**Example:**

    Client IP: 192.168.1.10
                |
                v
              Hash
                |
                v
              EC2-1

The same client IP generally maps to the same server when the backend pool remains unchanged.

**Use Case:**
- Maintaining client-to-server affinity.
- Applications requiring consistent routing based on client IP.

**Note:** IP Hash is a general load-balancing algorithm. AWS NLB uses a flow hash based on connection information, not simply the client's IP address.

## 13. Dynamic Load Balancing Algorithms

**Definition:** Dynamic algorithms consider the current workload or performance of backend servers before selecting a target.

### A. Least Connections

Forwards a new request or connection to the server having the fewest active connections.

**Example:**

    EC2-1 ---> 20 active connections
    EC2-2 --->  5 active connections
    EC2-3 ---> 12 active connections

    New connection ---> EC2-2

**Use Case:**
- Applications with long-running connections.
- Servers receiving requests with different processing durations.

### B. Least Time

Selects the server expected to provide the lowest response time.

Depending on the implementation, this can consider response latency and current workload.

**Example:**

    EC2-1 ---> Average response time: 500 ms
    EC2-2 ---> Average response time: 100 ms
    EC2-3 ---> Average response time: 300 ms

    New request ---> EC2-2

**Use Case:**
- Applications where response time is important.
- Workloads where servers have different processing speeds.

**Important AWS Note:**

Do not confuse general load-balancing algorithms with the exact algorithms supported by AWS ELB.

- ALB supports Round Robin, Least Outstanding Requests and Weighted Random routing algorithms, subject to target group configuration.
- NLB uses a flow hash algorithm.
- Classic Load Balancer uses Round Robin for TCP listeners and Least Outstanding Requests for HTTP/HTTPS listeners.
- GWLB uses flow hashing to select security appliances.

---

# PART 5: TRAFFIC MANAGEMENT AND SCALING

## 14. What if Traffic Increases on a Particular Application Section?

This is an important real-world scenario.

Suppose an e-commerce application has three sections:

1. Users.
2. Products.
3. Payments.

Each section has its own Target Group and Auto Scaling Group.

### Initial Architecture

    Users
      |
      v
    Application Load Balancer
      |
      |------------|------------|
      |            |            |
      v            v            v
    User-TG     Product-TG   Payment-TG
      |            |            |
      v            v            v
    2 EC2        2 EC2        2 EC2

### Problem

Suppose a sale starts and traffic on the Product section increases significantly.

The Product EC2 instances start receiving excessive requests, while the User and Payment sections have comparatively less traffic.

### Solution: Auto Scaling Group + Target Group

Attach a separate Auto Scaling Group to each Target Group.

Configure independent scaling policies.

| Target Group | Initial EC2 | Maximum EC2 |
|---|---:|---:|
| User-TG | 2 | 5 |
| Product-TG | 2 | 10 |
| Payment-TG | 2 | 6 |

### How does it work?

1. ALB forwards requests to the appropriate Target Group.
2. CloudWatch monitors metrics such as CPU utilization or request count.
3. Product EC2 instances experience increased workload.
4. CloudWatch alarms or target tracking policies trigger scaling.
5. Product Auto Scaling Group launches additional EC2 instances.
6. New instances register with Product-TG.
7. ALB performs health checks on the new instances.
8. Once healthy, ALB starts forwarding requests to them.

### Before Scaling

    Product-TG
       |
       |---- EC2-1
       |---- EC2-2

### After Scaling

    Product-TG
       |
       |---- EC2-1
       |---- EC2-2
       |---- EC2-3
       |---- EC2-4
       |---- EC2-5

Only the Product section scales up.

The User and Payment sections remain unchanged unless their own workload increases.

### Important Concepts

| Component | Responsibility |
|---|---|
| ALB | Distributes incoming requests |
| Listener | Receives traffic and evaluates rules |
| Target Group | Groups backend targets |
| Auto Scaling Group | Adds or removes EC2 instances |
| CloudWatch | Monitors metrics and triggers alarms |
| Health Check | Checks whether backend targets are healthy |

**Remember:**

- Load Balancer distributes traffic.
- Auto Scaling Group increases or decreases EC2 capacity.
- CloudWatch monitors workload and helps trigger scaling.
- Target Group connects the Load Balancer to backend targets.

## 15. Application Load Balancer vs Network Load Balancer

This is one of the most commonly asked AWS interview questions.

| Feature | Application Load Balancer (ALB) | Network Load Balancer (NLB) |
|---|---|---|
| OSI Layer | Layer 7 | Layer 4 |
| Layer Name | Application | Transport |
| Routing | Content-based | Connection/flow-based |
| Protocols | HTTP, HTTPS | TCP, UDP, TLS and supported QUIC protocols |
| Host-Based Routing | Yes | No |
| Path-Based Routing | Yes | No |
| HTTP Header Routing | Yes | No |
| Static IP | No fixed frontend IP guarantee | Yes |
| Elastic IP | Not directly associated | Supported |
| Latency | Application-level processing | Ultra-low latency |
| Best For | Web applications and APIs | High-performance network traffic |
| Lambda Targets | Supported | Not supported |
| WebSockets | Supported | Supported through TCP listeners |

### ALB

ALB understands HTTP/HTTPS requests.

It can inspect:
- Domain name.
- URL path.
- HTTP headers.
- Query strings.
- HTTP methods.

**Example:**

    https://shop.com/products

ALB identifies `/products` and forwards the request to Product-TG.

### NLB

NLB works at the transport layer.

It handles network connections and forwards traffic using flow-based target selection.

It does not inspect URL paths or HTTP hostnames for routing.

**Example:**

    Client
      |
      | TCP Connection
      v
    Network Load Balancer
      |
      v
    EC2 Instance

### When should we use ALB?

Use ALB when:
- Hosting websites.
- Hosting REST APIs.
- Using microservices.
- Requiring host-based routing.
- Requiring path-based routing.
- Routing HTTP/HTTPS requests based on content.

### When should we use NLB?

Use NLB when:
- Requiring very low latency.
- Handling high network traffic.
- Supporting TCP or UDP applications.
- Requiring static IP addresses.
- Running gaming or real-time communication applications.

### Interview Question

**Q. Why would you choose NLB instead of ALB?**

Answer:

I would choose NLB when an application requires high network performance, ultra-low latency, static IP addresses or support for protocols such as TCP and UDP.

For HTTP/HTTPS applications requiring host-based or path-based routing, I would prefer ALB.

## 16. Important Load Balancer Components

### A. Listener

A Listener checks incoming connection requests on a specified protocol and port.

Example:

    HTTP  ---> Port 80
    HTTPS ---> Port 443

When a request reaches the listener, it evaluates configured rules and forwards traffic accordingly.

### B. Target Group

A Target Group is a logical collection of backend targets to which the Load Balancer forwards traffic.

Targets can include:
- EC2 instances.
- IP addresses.
- Lambda functions (ALB).
- Other supported target types.

Example:

    ALB
     |
     |---- User-TG
     |       |---- EC2-1
     |       |---- EC2-2
     |
     |---- Product-TG
             |---- EC2-3
             |---- EC2-4

### C. Health Check

A Health Check verifies whether a registered target is healthy and able to receive traffic.

Example:

    ALB
     |
     |---- EC2-1 (Healthy)
     |
     |---- EC2-2 (Unhealthy)
     |
     |---- EC2-3 (Healthy)

The Load Balancer stops forwarding new traffic to unhealthy targets.

Once a target becomes healthy again, it can receive traffic.

### D. Listener Rules

Listener Rules determine how incoming requests should be routed.

Example:

    IF path = /users/*
        Forward to User-TG

    IF path = /products/*
        Forward to Product-TG

    IF path = /payments/*
        Forward to Payment-TG

Rules contain conditions and actions.

## 17. Load Balancer vs Auto Scaling Group

| Feature | Load Balancer | Auto Scaling Group |
|---|---|---|
| Main purpose | Distributes traffic | Adjusts EC2 capacity |
| Distributes requests | Yes | No |
| Launches EC2 | No | Yes |
| Terminates EC2 | No | Yes |
| Health monitoring | Yes | Yes, through configured health checks |
| Improves availability | Yes | Yes |

---

# PART 6: PRACTICAL ARCHITECTURE

## 18. Practical Example: Complete E-commerce Architecture

Consider an e-commerce application hosted on AWS.

The application has three sections:

- User Management.
- Product Management.
- Payment Management.

### Architecture

    Users
      |
      v
    Route 53
      |
      v
    Application Load Balancer
      |
      |--------------------------------|
      |               |                |
      v               v                v
    User-TG        Product-TG       Payment-TG
      |               |                |
      v               v                v
    User-ASG       Product-ASG      Payment-ASG
      |               |                |
      v               v                v
    EC2 Servers    EC2 Servers     EC2 Servers
      |               |                |
      |---------------|----------------|
                      |
                      v
                   Database

### How the architecture works

1. Users access the application using its domain name.
2. Route 53 resolves the domain to the Load Balancer.
3. ALB receives the incoming requests.
4. Listener rules check the hostname or URL path.
5. ALB forwards requests to the respective Target Group.
6. Each Target Group contains its own backend EC2 instances.
7. Each application section has an independent Auto Scaling Group.
8. CloudWatch monitors resource utilization and application metrics.
9. If Product traffic increases, only Product-ASG scales up.
10. ALB performs health checks and distributes traffic to healthy instances.

### Benefits of this architecture

- Independent scaling of application sections.
- Better resource utilization.
- High availability.
- Improved performance.
- Centralized traffic management.
- Fault isolation between application components.

---

# PART 7: INTERVIEW PREPARATION

## 19. Important Interview Questions

### Placement Groups

**Q1. What is a Placement Group?**

A logical grouping of EC2 instances that controls their placement on underlying AWS hardware.

**Q2. What are the four Placement Group strategies?**

Cluster, Partition, Spread and Precision Time.

**Q3. Which Placement Group provides low latency?**

Cluster Placement Group.

**Q4. Which Placement Group is suitable for Cassandra and Kafka?**

Partition Placement Group.

**Q5. Which Placement Group separates individual instances across hardware?**

Spread Placement Group.

**Q6. What is the purpose of Precision Time Placement Group?**

To provide supported EC2 instances with access to high-precision time sources.

### Load Balancing

**Q7. What is Elastic Load Balancing?**

An AWS service that distributes incoming traffic across multiple healthy targets.

**Q8. What are the four types of AWS Load Balancers?**

CLB, ALB, NLB and GWLB.

**Q9. Which Load Balancer operates at Layer 7?**

Application Load Balancer.

**Q10. Which Load Balancer operates at Layer 4?**

Network Load Balancer.

**Q11. Which Load Balancer supports content-based routing?**

Application Load Balancer.

**Q12. Which Load Balancer supports static IP addresses?**

Network Load Balancer.

**Q13. What is Host-Based Routing?**

Routing requests based on the hostname or domain name.

**Q14. What is Path-Based Routing?**

Routing requests based on the URL path.

**Q15. What happens when an EC2 instance becomes unhealthy?**

The Load Balancer stops forwarding new traffic to that unhealthy target.

**Q16. Does a Load Balancer launch new EC2 instances automatically?**

No. Auto Scaling Groups launch and terminate EC2 instances based on configured scaling policies.

**Q17. What happens if traffic increases on only one application section?**

If that section has its own Target Group and Auto Scaling Group, only the corresponding EC2 fleet can scale independently.

**Q18. What is the difference between a Listener and a Target Group?**

A Listener receives traffic and evaluates routing rules, whereas a Target Group contains the backend targets receiving forwarded traffic.

**Q19. What is the difference between ALB and NLB?**

ALB operates at Layer 7 and supports content-based routing. NLB operates at Layer 4 and distributes network connections with high performance and low latency.

**Q20. What is the purpose of a Health Check?**

To identify unhealthy backend targets and prevent new traffic from being forwarded to them.

---

## 20. Quick Revision

<details>
<summary>Placement Groups</summary>

- Cluster = Low latency.
- Partition = Logical partitions and fault isolation.
- Spread = Separate underlying hardware.
- Precision Time = High-precision clock synchronization.

</details>

<details>
<summary>Load Balancer Types</summary>

| Type | OSI Layer | Main Purpose |
|---|---|---|
| CLB | Layer 4 and 7 | Legacy load balancing |
| ALB | Layer 7 | HTTP/HTTPS routing |
| NLB | Layer 4 | High-performance network traffic |
| GWLB | Layer 3 | Security appliance inspection |

</details>

<details>
<summary>Load Balancing Algorithms</summary>

**Static:**
- Round Robin.
- Weighted Round Robin.
- IP Hash.

**Dynamic:**
- Least Connections.
- Weighted least connection
- Least Time.

AWS-specific algorithms and behavior should be distinguished from these general algorithm categories.

</details>

<details>
<summary>Content-Based Routing</summary>

- Host-Based = Domain name.
- Path-Based = URL path.
- Header-Based = HTTP headers.
- Query String = URL query parameters.
- HTTP Method = GET, POST, PUT, DELETE, etc.

</details>

<details>
<summary>Traffic Increase Scenario</summary>

1. ALB distributes incoming traffic.
2. CloudWatch monitors metrics.
3. Auto Scaling Group detects increased workload.
4. ASG launches additional EC2 instances.
5. Instances register with the respective Target Group.
6. Health checks verify the instances.
7. ALB forwards traffic to healthy instances.

</details>

---

**Dated:** 4 December 2026
