# AWS Auto Scaling  – Practical Project

## 📚 Table of Contents

1. [What is a Microservice?](#1-what-is-a-microservice)
2. [Project Overview](#2-project-overview)
3. [Project Architecture](#3-project-architecture)
4. [Launch Templates](#4-launch-templates)
   - [Home Launch Template](#41-home-launch-template)
   - [Clothes Launch Template](#42-clothes-launch-template)
   - [Electronics Launch Template](#43-electronics-launch-template)
5. [Auto Scaling Groups (ASG)](#5-auto-scaling-groups-asg)
6. [Target Groups](#6-target-groups)
7. [Application Load Balancer Configuration](#7-application-load-balancer-configuration)
   - [Path-Based Routing](#71-path-based-routing)
   - [Listener Rules](#72-listener-rules)
8. [How the Project Works](#8-how-the-project-works)
9. [Important Concepts](#9-important-concepts)
10. [Common HTTP Error Codes](#10-common-http-error-codes)
11. [Quick Revision](#11-quick-revision)
12. [Homework](#12-homework)

---

# 1. What is a Microservice?

A microservice is a small, independent application component that performs a specific business function.

Instead of developing one large application (Monolithic Architecture), we divide the application into smaller independent services.

Each service can be developed, deployed, maintained, and scaled independently.

### Example: E-commerce Application

Consider an online shopping website.

We can divide it into three microservices:

1. **Home Service:** Displays the home page.
2. **Clothes Service:** Displays clothes and offers.
3. **Electronics Service:** Displays electronic products and offers.

Each service operates independently.

### Monolithic vs Microservices Architecture

| Monolithic Architecture | Microservices Architecture |
|---|---|
| Single large application | Multiple independent services |
| Usually deployed together | Services deployed independently |
| Scaling generally affects the application as a whole | Individual services can be scaled |
| Changes can affect the entire application | Changes can be isolated to a service |
| More tightly coupled | Services communicate through defined interfaces |

### Advantages of Microservices

- Independent deployment.
- Independent scaling.
- Better fault isolation.
- Easier maintenance of individual services.
- Different technologies can be used for different services.

### Disadvantages

- More infrastructure management.
- Communication between services becomes important.
- Monitoring and debugging become more complex.
- Requires proper networking and security configuration.

---

# 2. Project Overview

## Project: E-commerce Website Using AWS Microservices

In this project, we will create three independent services using AWS EC2.

| Microservice | Responsibility | Webpage Content |
|---|---|---|
| Home | Home page | Welcome to home page |
| Clothes | Clothes section | 50% off on kids wear |
| Electronics | Electronics section | 10% off on laptops above ₹70,000 |

### AWS Services Used

| AWS Service | Purpose |
|---|---|
| EC2 | Hosts the microservices |
| Launch Templates | Define EC2 instance configurations |
| Auto Scaling Groups | Scale each service independently |
| Target Groups | Group instances belonging to each service |
| Application Load Balancer | Distributes incoming requests |
| Listener Rules | Route requests based on URL paths |
| Security Groups | Control network traffic |
| CloudWatch | Monitor resource utilization and scaling |

### Project Configuration

We will create:

- 3 Launch Templates.
- 3 Auto Scaling Groups.
- 3 Target Groups.
- 1 Application Load Balancer.
- Multiple EC2 instances depending on scaling requirements.

**Important:** Each microservice has its own infrastructure configuration so that it can scale independently.

---

# 3. Project Architecture

The following architecture illustrates how incoming user requests reach the appropriate microservice.

![Project Architecture](images/project_architecture.png)

**Architecture Flow:**

Users → Application Load Balancer → Listener Rules → Target Groups → Auto Scaling Groups → EC2 Instances.

### Architecture Components

1. Users send HTTP requests to the Application Load Balancer.
2. The ALB checks the requested URL path.
3. Listener rules determine which Target Group should receive the request.
4. Each Target Group forwards requests to healthy EC2 instances.
5. Auto Scaling Groups manage the EC2 instances for each service.

### Architecture Mapping

| Component | Home | Clothes | Electronics |
|---|---|---|---|
| Launch Template | home-temp | clothes-temp | electronics-temp |
| Auto Scaling Group | home-asg | clothes-asg | electronics-asg |
| Target Group | home-tg | clothes-tg | electronics-tg |
| URL Path | `/` | `/clothes/*` | `/electronics/*` |

---

# 4. Launch Templates

A Launch Template is a configuration blueprint that defines how EC2 instances should be launched.

It contains:

- AMI (Amazon Machine Image).
- Instance Type.
- Key Pair.
- Security Group.
- Storage configuration.
- User Data.

We will create three separate Launch Templates because each microservice serves different content.

## 4.1 Home Launch Template

**Launch Template Name:** `home-temp`

| Configuration | Value |
|---|---|
| AMI | Ubuntu |
| Instance Type | t3.micro |
| Key Pair | Select existing key pair |
| Security Group | Web security group |
| User Data | Install Nginx and create home page |

### User Data Script

```bash
#!/bin/bash

apt update -y
apt install nginx -y

echo "<h1>Welcome to home page</h1>" > /var/www/html/index.html

systemctl enable nginx
systemctl start nginx
```

**Explanation:**

- Installs Nginx.
- Creates the home page.
- Starts Nginx.
- Enables Nginx at system startup.

Expected output:

`Welcome to home page`

## 4.2 Clothes Launch Template

**Launch Template Name:** `clothes-temp`

| Configuration | Value |
|---|---|
| AMI | Ubuntu |
| Instance Type | t3.micro |
| Key Pair | Select existing key pair |
| Security Group | Web security group |
| User Data | Install Nginx and create clothes page |

### User Data Script

```bash
#!/bin/bash

apt update -y
apt install nginx -y

mkdir -p /var/www/html/clothes

echo "<h1>50% off on kids wear</h1>" > /var/www/html/clothes/index.html

systemctl enable nginx
systemctl start nginx
```

**Correction:** The original script used `/var/www/html/cloth` for the directory but `/var/www/html/clothes/index.html` for the file. Both paths must match.

Expected output:

`50% off on kids wear`

Access path:

`/clothes/`

## 4.3 Electronics Launch Template

**Launch Template Name:** `electronics-temp`

| Configuration | Value |
|---|---|
| AMI | Ubuntu |
| Instance Type | t3.micro |
| Key Pair | Select existing key pair |
| Security Group | Web security group |
| User Data | Install Nginx and create electronics page |

### User Data Script

```bash
#!/bin/bash

apt update -y
apt install nginx -y

mkdir -p /var/www/html/electronics

echo "<h1>10% off on Laptops above 70,000</h1>" > /var/www/html/electronics/index.html

systemctl enable nginx
systemctl start nginx
```

**Correction:** In the original script, the HTML file was written to `/var/www/html/index.html`, which is the root home page location.

We have corrected it to:

`/var/www/html/electronics/index.html`

Expected output:

`10% off on Laptops above 70,000`

Access path:

`/electronics/`

---

# 5. Auto Scaling Groups (ASG)

An Auto Scaling Group manages a collection of EC2 instances.

It automatically launches or terminates instances depending on scaling policies and configured capacity.

We create three separate Auto Scaling Groups because each microservice must scale independently.

### ASG 1: Home Service

| Configuration | Value |
|---|---|
| ASG Name | home-asg |
| Launch Template | home-temp |
| Tag Key | Name |
| Tag Value | home |

### ASG 2: Clothes Service

| Configuration | Value |
|---|---|
| ASG Name | clothes-asg |
| Launch Template | clothes-temp |
| Tag Key | Name |
| Tag Value | clothes |

### ASG 3: Electronics Service

| Configuration | Value |
|---|---|
| ASG Name | electronics-asg |
| Launch Template | electronics-temp |
| Tag Key | Name |
| Tag Value | electronics |

### Why Three Auto Scaling Groups?

Suppose:

- Home service receives 100 requests.
- Clothes service receives 1,000 requests.
- Electronics service receives 500 requests.

In this situation, the Clothes service may require more EC2 instances than the other services.

With separate Auto Scaling Groups, we can increase only the Clothes service capacity.

This is called **Independent Scaling**.

---

# 6. Target Groups

A Target Group is a collection of registered targets, such as EC2 instances, that receive traffic from a load balancer.

We create three Target Groups, one for each microservice.

### Target Group Configuration

| Target Group | Associated Service |
|---|---|
| home-tg | Home service |
| clothes-tg | Clothes service |
| electronics-tg | Electronics service |

### How Does It Work?

1. A request reaches the Application Load Balancer.
2. The ALB checks its listener rules.
3. The request is forwarded to the corresponding Target Group.
4. The Target Group forwards the request to a healthy EC2 instance.

### Important Configuration

When creating Target Groups:

- Target Type: Instances.
- Protocol: HTTP.
- Port: 80.
- VPC: Same VPC used by the Auto Scaling Groups.

### Health Check Configuration

Configure suitable health check paths:

| Target Group | Health Check Path |
|---|---|
| home-tg | `/` |
| clothes-tg | `/clothes/` |
| electronics-tg | `/electronics/` |

**Important:** Register each Target Group with its corresponding Auto Scaling Group through the ASG's load balancing configuration. AWS will automatically register and deregister instances as they launch and terminate.

---

# 7. Application Load Balancer Configuration

An Application Load Balancer (ALB) distributes incoming application traffic across multiple targets.

It operates at Layer 7 (Application Layer) of the OSI model.

In this project, we use an ALB to route requests based on URL paths.

### Steps to Create an ALB

1. Navigate to EC2.
2. Select Load Balancers.
3. Click Create Load Balancer.
4. Select Application Load Balancer.
5. Enter the load balancer name.
6. Select Internet-facing.
7. Select IPv4.
8. Select the VPC.
9. Select subnets in at least two Availability Zones.
10. Configure the ALB security group to allow HTTP traffic on port 80.
11. Configure an HTTP listener on port 80.
12. Create the load balancer.

### 7.1 Path-Based Routing

Path-based routing means forwarding requests to different Target Groups based on the URL path.

**Example:**

Suppose our website is:

`http://mywebsite.com`

We want to route requests as follows:

| Requested URL | Target Group |
|---|---|
| `http://mywebsite.com/` | home-tg |
| `http://mywebsite.com/clothes/` | clothes-tg |
| `http://mywebsite.com/electronics/` | electronics-tg |

The ALB checks the URL path and forwards traffic to the appropriate Target Group.

### 7.2 Listener Rules

A Listener checks incoming connection requests on a specified port and protocol.

Listener Rules define how requests should be processed.

We configure the following rules:

**Rule 1: Clothes Service**

Condition:

```text
Path = /clothes/*
```

Action:

```text
Forward to clothes-tg
```

**Rule 2: Electronics Service**

Condition:

```text
Path = /electronics/*
```

Action:

```text
Forward to electronics-tg
```

**Default Rule: Home Service**

Action:

```text
Forward to home-tg
```

The default rule handles requests that do not match the other path-based rules.

### Important: URL Path Preservation

The ALB forwards the original URL path to the target instance. It does not automatically remove `/clothes` or `/electronics`.

Therefore, the Nginx directories created in our User Data scripts must match the requested paths.

For example:

```text
/clothes/      → /var/www/html/clothes/index.html
/electronics/  → /var/www/html/electronics/index.html
```

---

# 8. How the Project Works

Let's understand the complete request flow.

### Scenario 1: User Opens the Home Page

Request:

```text
http://mywebsite.com/
```

Flow:

1. User sends a request.
2. ALB receives the request.
3. No specific path rule matches.
4. Default rule forwards traffic to home-tg.
5. home-tg forwards traffic to a healthy Home EC2 instance.
6. Nginx serves the home page.

Output:

```text
Welcome to home page
```

### Scenario 2: User Opens Clothes Section

Request:

```text
http://mywebsite.com/clothes/
```

Flow:

1. User sends a request.
2. ALB receives the request.
3. ALB matches `/clothes/*`.
4. Traffic is forwarded to clothes-tg.
5. clothes-tg forwards traffic to a healthy Clothes EC2 instance.
6. Nginx serves the clothes page.

Output:

```text
50% off on kids wear
```

### Scenario 3: User Opens Electronics Section

Request:

```text
http://mywebsite.com/electronics/
```

Flow:

1. User sends a request.
2. ALB receives the request.
3. ALB matches `/electronics/*`.
4. Traffic is forwarded to electronics-tg.
5. electronics-tg forwards traffic to a healthy Electronics EC2 instance.
6. Nginx serves the electronics page.

Output:

```text
10% off on Laptops above 70,000
```

### Complete Request Flow

```text
                  USERS
                    |
                    v
          APPLICATION LOAD BALANCER
                    |
             LISTENER (PORT 80)
                    |
              PATH-BASED RULES
                    |
        +-----------+-----------+
        |           |           |
        v           v           v
      /            /clothes/   /electronics/
        |           |           |
        v           v           v
     home-tg     clothes-tg  electronics-tg
        |           |           |
        v           v           v
     home-asg    clothes-asg electronics-asg
        |           |           |
        v           v           v
    Home EC2     Clothes EC2  Electronics EC2
    Instances    Instances   Instances
```

---

# 9. Important Concepts

### 9.1 Independent Scaling

Each microservice has a separate Auto Scaling Group.

Therefore, each service can scale independently depending on its workload.

### 9.2 Path-Based Routing

ALB forwards requests based on URL paths.

Example:

- `/clothes/*` → clothes-tg
- `/electronics/*` → electronics-tg
- Default → home-tg

### 9.3 Target Group

A Target Group contains the EC2 instances that receive traffic from the ALB.

### 9.4 Health Checks

Health checks determine whether an EC2 instance is healthy enough to receive traffic.

Unhealthy instances are removed from normal traffic routing. The ASG can replace unhealthy instances when its health-check configuration detects the failure.

### 9.5 Load Balancing

Load balancing distributes incoming requests across multiple healthy EC2 instances.

### 9.6 Launch Template vs Auto Scaling Group

| Launch Template | Auto Scaling Group |
|---|---|
| Defines EC2 configuration | Manages EC2 instances |
| Contains AMI and instance type | Contains min, max and desired capacity |
| Contains User Data | Contains scaling policies |
| Used to launch instances | Maintains instance capacity |

### 9.7 Auto Scaling Group vs Target Group

| Auto Scaling Group | Target Group |
|---|---|
| Manages EC2 instance capacity | Manages traffic destinations |
| Launches and terminates instances | Routes requests to registered targets |
| Handles scaling and instance health | Handles target health and traffic distribution |

---

# 10. Common HTTP Error Codes

| Error Code | Name | Meaning |
|---|---|---|
| 200 | OK | Request successful |
| 301 | Moved Permanently | Resource permanently redirected |
| 302 | Found | Temporary redirect |
| 400 | Bad Request | Invalid request |
| 401 | Unauthorized | Authentication required or failed |
| 403 | Forbidden | Access denied |
| 404 | Not Found | Requested resource does not exist |
| 405 | Method Not Allowed | HTTP method not supported |
| 408 | Request Timeout | Request took too long |
| 429 | Too Many Requests | Too many requests received |
| 500 | Internal Server Error | Server-side error |
| 502 | Bad Gateway | Gateway received an invalid response |
| 503 | Service Unavailable | Service temporarily unavailable |
| 504 | Gateway Timeout | Gateway did not receive a timely response |

### Important AWS ALB Errors

- **502 Bad Gateway:** The load balancer received an invalid response from a target or encountered a connection-related issue.
- **503 Service Unavailable:** No registered targets are available to serve the request, or the service cannot currently handle it.
- **504 Gateway Timeout:** The target did not respond within the required time.

---

# 11. Quick Revision

<details>
<summary><strong>Microservices</strong></summary>

- Microservice = Small, independent application component.
- Each service performs a specific business function.
- Each service can be deployed and scaled independently.
- Example: Home, Clothes, and Electronics services.

</details>

<details>
<summary><strong>Project Architecture</strong></summary>

- 3 Launch Templates.
- 3 Auto Scaling Groups.
- 3 Target Groups.
- 1 Application Load Balancer.
- Listener Rules for path-based routing.
- EC2 instances host Nginx services.

</details>

<details>
<summary><strong>Auto Scaling Groups</strong></summary>

- home-asg → Home service.
- clothes-asg → Clothes service.
- electronics-asg → Electronics service.

Separate ASGs allow independent scaling.

</details>

<details>
<summary><strong>Target Groups</strong></summary>

- home-tg → Home EC2 instances.
- clothes-tg → Clothes EC2 instances.
- electronics-tg → Electronics EC2 instances.

Target Groups receive traffic from the ALB and forward it to healthy targets.

</details>

<details>
<summary><strong>Path-Based Routing</strong></summary>

- `/` → home-tg (default rule).
- `/clothes/*` → clothes-tg.
- `/electronics/*` → electronics-tg.

The ALB uses URL paths to decide where requests should go.

</details>

<details>
<summary><strong>Important Error Codes</strong></summary>

- 400 = Bad Request.
- 401 = Unauthorized.
- 403 = Forbidden.
- 404 = Not Found.
- 500 = Internal Server Error.
- 502 = Bad Gateway.
- 503 = Service Unavailable.
- 504 = Gateway Timeout.

</details>

---

# 12. Homework

### Practical Tasks

1. Create all three Launch Templates.
2. Create three separate Auto Scaling Groups.
3. Create three Target Groups.
4. Associate each Target Group with its corresponding ASG.
5. Create one Application Load Balancer.
6. Configure listener rules for `/clothes/*` and `/electronics/*`.
7. Configure the default rule to forward traffic to home-tg.
8. Verify all three services using the ALB DNS name.
9. Generate CPU stress on the Clothes service.
10. Observe whether only clothes-asg scales.
11. Stop the stress test and observe scale-in behavior.

### Expected Learning Outcome

Understand how to deploy independent application services on AWS using EC2, Auto Scaling Groups, Target Groups, and Application Load Balancers.

---

## Final Summary

In this project, we implemented a basic microservices architecture using AWS.

Each service has:

- Its own Launch Template.
- Its own Auto Scaling Group.
- Its own Target Group.
- Its own Nginx configuration.

The Application Load Balancer acts as the entry point and routes requests based on URL paths.

**Remember this architecture:**

User → ALB → Listener Rules → Target Groups → Auto Scaling Groups → EC2 Instances.

The main advantage is that each microservice can scale independently without affecting the capacity of other services.

---

**Dated:** 9 December 2026