# Practical: AWS Application Load Balancer (ALB)


## Table of Contents

1. [Objective](#1-objective)
2. [Prerequisites](#2-prerequisites)
3. [Launch EC2 Instance with Nginx](#3-launch-ec2-instance-with-nginx)
4. [Launch EC2 Instance with Apache](#4-launch-ec2-instance-with-apache)
5. [Configure Security Groups](#5-configure-security-groups)
6. [Create Target Groups](#6-create-target-groups)
7. [Register EC2 Instances](#7-register-ec2-instances)
8. [Create Application Load Balancer](#8-create-application-load-balancer)
9. [Configure Listener Rules](#9-configure-listener-rules)
10. [Test the Load Balancer](#10-test-the-load-balancer)
11. [Target Group Health Checks](#11-target-group-health-checks)
12. [Troubleshooting](#12-troubleshooting)
13. [Important Terms](#13-important-terms)
14. [Architecture](#14-architecture)
15. [Quick Revision](#15-quick-revision)

---

## 1. Objective

To configure an **Application Load Balancer (ALB)** that distributes incoming HTTP traffic to two EC2 instances:

- Instance 1: Nginx web server
- Instance 2: Apache web server

We will create separate target groups for both instances and configure listener rules to route requests to the appropriate target group.

## 2. Prerequisites

- AWS account
- One VPC
- At least two public subnets in different Availability Zones
- Internet Gateway attached to the VPC
- Route tables configured for internet access
- Two EC2 instances running Ubuntu

**Traffic flow:**

```text
                 User / Browser
                       |
                       |
              Application Load Balancer
                       |
              ---------------------
              |                   |
         Nginx TG              Apache TG
              |                   |
          EC2-Instance-1       EC2-Instance-2
          Nginx Server         Apache Server
```

## 3. Launch EC2 Instance with Nginx

Launch the first EC2 instance.

### Configuration

- Name: `Nginx-Server`
- AMI: Ubuntu
- Instance type: As required
- Network: Select your VPC
- Subnet: Select a public subnet
- Auto-assign public IP: Enable
- Security Group: Create or select an appropriate security group

### User Data

Under **Advanced details → User data**, add:

```bash
#!/bin/bash

apt update -y
apt install nginx -y

systemctl enable nginx
systemctl start nginx

echo "<h1>Welcome to Nginx Server</h1>" > /var/www/html/index.html
```

This script automatically:

1. Updates the package repository.
2. Installs Nginx.
3. Enables Nginx at system startup.
4. Starts the Nginx service.
5. Creates a custom web page.

Launch the instance and wait until its status checks pass.

## 4. Launch EC2 Instance with Apache

Launch the second EC2 instance.

### Configuration

- Name: `Apache-Server`
- AMI: Ubuntu
- Instance type: As required
- Network: Same VPC
- Subnet: Select another public subnet, preferably in a different Availability Zone
- Auto-assign public IP: Enable
- Security Group: Create or select an appropriate security group

### User Data

Under **Advanced details → User data**, add:

```bash
#!/bin/bash

apt update -y
apt install apache2 -y

systemctl enable apache2
systemctl start apache2

echo "<h1>Welcome to Apache Server</h1>" > /var/www/html/index.html
```

This script automatically:

1. Updates the package repository.
2. Installs Apache2.
3. Enables Apache2 at system startup.
4. Starts the Apache2 service.
5. Creates a custom web page.

Launch the instance and wait until its status checks pass.

**Important:** User Data normally runs during the first boot of an EC2 instance. Check the installation and service status if the web server does not start.

---

## 5. Configure Security Groups

We need to allow traffic from the Application Load Balancer to both EC2 instances.

It is recommended to use two separate security groups.

### A. ALB Security Group

Example name: `ALB-SG`

| Type | Protocol | Port | Source |
|---|---|---:|---|
| HTTP | TCP | 80 | `0.0.0.0/0` |

This allows users to access the internet-facing ALB over HTTP.

### B. EC2 Security Group

Example name: `Web-Server-SG`

| Type | Protocol | Port | Source |
|---|---|---:|---|
| HTTP | TCP | 80 | ALB-SG |
| SSH | TCP | 22 | Your IP address |

**Important:**

- The EC2 security group should allow HTTP traffic from the ALB security group.
- Do not rely on allowing HTTP from the entire internet when the instances are intended to receive traffic only through the ALB.
- Attach this EC2 security group to both instances.
- The ALB security group must allow outbound traffic to the EC2 instances on the target port.

---

## 6. Create Target Groups

A **Target Group** is a collection of registered targets (such as EC2 instances) to which a load balancer forwards requests.

We will create two target groups:

- `Nginx-TG`
- `Apache-TG`

### A. Create Nginx Target Group

Follow these steps:

1. Open **EC2 Dashboard**.
2. Navigate to **Target Groups** under Load Balancing.
3. Click **Create target group**.
4. Configure the following:

| Setting | Value |
|---|---|
| Target type | Instances |
| Target group name | Nginx-TG |
| Protocol | HTTP |
| Port | 80 |
| IP address type | IPv4 |
| VPC | Select your VPC |
| Protocol version | HTTP1 |

5. Configure the health check:

| Setting | Value |
|---|---|
| Health check protocol | HTTP |
| Health check path | `/` |
| Port | Traffic port |
| Success codes | `200` |

6. Click **Next**.
7. Select the Nginx EC2 instance.
8. Click **Include as pending below**.
9. Review the registered target.
10. Click **Create target group**.

### B. Create Apache Target Group

Repeat the same process with the following changes:

| Setting | Value |
|---|---|
| Target group name | Apache-TG |
| Protocol | HTTP |
| Port | 80 |
| Target type | Instances |
| Health check path | `/` |

Register the Apache EC2 instance in this target group.

**Note:** Each target group should contain the EC2 instance running its respective web server.

---

## 7. Register EC2 Instances

If you did not register an instance while creating the target group, you can register it later.

Steps:

1. Open **EC2 → Target Groups**.
2. Select `Nginx-TG`.
3. Open the **Targets** tab.
4. Click **Register targets**.
5. Select the Nginx instance.
6. Click **Include as pending below**.
7. Click **Register pending targets**.

Repeat the same steps for `Apache-TG`, selecting the Apache instance.

Wait until the target health changes to **Healthy**.

---

## 8. Create Application Load Balancer

Now create the Application Load Balancer.

### Steps

1. Open **EC2 Dashboard**.
2. Navigate to **Load Balancers**.
3. Click **Create load balancer**.
4. Select **Application Load Balancer**.

### A. Basic Configuration

| Setting | Value |
|---|---|
| Load balancer name | My-Application-LB |
| Scheme | Internet-facing |
| IP address type | IPv4 |

### B. Network Mapping

1. Select the VPC where your EC2 instances are running.
2. Select at least two Availability Zones.
3. Select one public subnet in each selected Availability Zone.

**Note:**

- An internet-facing ALB requires public subnets with a route to an Internet Gateway.
- Selecting multiple Availability Zones improves availability.
- The ALB and registered EC2 targets must have network connectivity.

### C. Security Groups

Select the `ALB-SG` security group created earlier.

It should allow:

- HTTP traffic on port 80 from `0.0.0.0/0`.

### D. Listener and Routing

Configure the listener:

| Setting | Value |
|---|---|
| Protocol | HTTP |
| Port | 80 |
| Default action | Forward to Nginx-TG |

For now, select `Nginx-TG` as the default target group.

You can configure additional listener rules after creating the load balancer.

5. Review the configuration.
6. Click **Create load balancer**.

Wait until the load balancer becomes **Active**.

---

## 9. Configure Listener Rules

A listener checks incoming connection requests on a configured protocol and port.

We will configure path-based routing so that:

- `/nginx` requests go to Nginx.
- `/apache` requests go to Apache.

### Steps

1. Open **EC2 → Load Balancers**.
2. Select `My-Application-LB`.
3. Open the **Listeners and rules** tab.
4. Select the HTTP:80 listener.
5. Open **Manage rules** or the listener's rule configuration.
6. Add the following rules.

### Rule 1: Nginx

| Setting | Value |
|---|---|
| Priority | 10 |
| Condition | Path |
| Path pattern | `/nginx*` |
| Action | Forward to Nginx-TG |

### Rule 2: Apache

| Setting | Value |
|---|---|
| Priority | 20 |
| Condition | Path |
| Path pattern | `/apache*` |
| Action | Forward to Apache-TG |

### Default Rule

| Setting | Value |
|---|---|
| Condition | Default |
| Action | Forward to Nginx-TG |

**Important:** Lower numerical priority values are evaluated first. The default rule is evaluated when no other listener rule matches.

**Note:** ALB path-based routing does not automatically remove or rewrite the matched path. Our Nginx and Apache servers both have a default page at `/`, so for a clean demonstration, use the root path as the test or configure the web servers to serve the requested paths.

For example, to make the two path-based URLs work, create the following directories and pages on the respective instances:

On the Nginx instance:

```bash
mkdir -p /var/www/html/nginx
echo "<h1>Nginx Server</h1>" > /var/www/html/nginx/index.html
```

On the Apache instance:

```bash
mkdir -p /var/www/html/apache
echo "<h1>Apache Server</h1>" > /var/www/html/apache/index.html
```

Now `/nginx/` and `/apache/` can return the respective pages.

---

## 10. Test the Load Balancer

After creating the ALB:

1. Open **EC2 → Load Balancers**.
2. Select `My-Application-LB`.
3. Copy its **DNS name**.
4. Open it in a browser.

Example:

```text
http://my-application-lb-123456789.ap-south-1.elb.amazonaws.com/
```

### Test Nginx

```text
http://<ALB-DNS-NAME>/nginx/
```

Expected output:

```text
Nginx Server
```

### Test Apache

```text
http://<ALB-DNS-NAME>/apache/
```

Expected output:

```text
Apache Server
```

The ALB DNS name acts as a single entry point for users. Users do not need to remember the public IP addresses of individual EC2 instances.

---

## 11. Target Group Health Checks

A health check is performed by the load balancer to determine whether a registered target is available to receive traffic.

Example configuration:

| Setting | Value |
|---|---|
| Protocol | HTTP |
| Port | Traffic port |
| Path | `/` |
| Success code | `200` |

### Target Health Status

| Status | Meaning |
|---|---|
| Initial | Target is undergoing initial health checks |
| Healthy | Target passed health checks |
| Unhealthy | Target failed health checks |
| Draining | Target is being deregistered and existing connections are being handled |
| Unused | Target group is not being used by a load balancer or listener rule, or the target is not in an enabled Availability Zone |

**Important:** An unhealthy target is generally not selected for new requests by the load balancer. The ALB checks it again according to the health-check configuration.

---

## 12. Troubleshooting

### A. Target showing Unhealthy

Possible reasons:

1. EC2 instance is stopped or not running correctly.
2. Nginx or Apache service is not running.
3. Security group does not allow traffic from the ALB security group.
4. Network ACL is blocking the required traffic.
5. Incorrect health-check path.
6. Incorrect target port or protocol.
7. Web server is not returning an expected successful HTTP status code.

Useful commands:

Check Nginx:

```bash
sudo systemctl status nginx
```

Check Apache:

```bash
sudo systemctl status apache2
```

Check whether port 80 is listening:

```bash
sudo ss -tlnp | grep :80
```

Test locally:

```bash
curl http://localhost
```

### B. Security Group and NACL

Remember:

- Security Groups are stateful.
- Network ACLs are stateless.
- NACLs must allow both inbound and outbound traffic, including the required return traffic.
- Check the ALB security group as well as the EC2 security group.

### C. User Data not working

Check the User Data execution log:

```bash
sudo cat /var/log/cloud-init-output.log
```

Check whether the package was installed:

```bash
nginx -v
```

or:

```bash
apache2 -v
```

### D. ALB DNS not opening

Check:

- Load balancer state is Active.
- ALB security group allows inbound HTTP on port 80.
- ALB is internet-facing.
- Public subnets have a route to the Internet Gateway.
- Listener is configured on port 80.
- Target group has healthy targets.

---

## 13. Important Terms

### Target Group

A group of registered EC2 instances or other supported targets that receive requests forwarded by a load balancer.

### Listener

A process that checks connection requests using a configured protocol and port.

Example:

```text
HTTP : 80
HTTPS : 443
```

### Listener Rule

Defines how incoming requests should be routed based on conditions such as:

- Host header
- URL path
- HTTP headers
- Query strings
- Source IP address

### Draining

Draining occurs when a target is deregistered from a target group.

- The target stops receiving new requests.
- Existing in-flight requests or connections are allowed time to complete, subject to the configured deregistration delay and connection behavior.
- After the draining period, the target is fully deregistered.

**Example:** When an EC2 instance is removed from a target group, the ALB can use draining to avoid abruptly interrupting existing requests.

### Health Check

A periodic request sent by the load balancer to check whether a target is healthy and able to handle traffic.

---

## 14. Architecture

```text
                         INTERNET
                            |
                            |
                     Application LB
                      HTTP : Port 80
                            |
                  ---------------------
                  |                   |
             Listener Rules       Default Rule
                  |                   |
           ----------------           |
           |              |           |
       /nginx*         /apache*       |
           |              |           |
        Nginx-TG       Apache-TG       |
           |              |           |
       EC2-Instance-1  EC2-Instance-2  |
       Nginx Server    Apache Server  |
           |              |           |
           ----------------------------
```

**Result:**

- One DNS name is used to access both web servers.
- The ALB forwards requests based on listener rules.
- Each target group manages its own registered targets.
- Health checks help the ALB identify available targets.

---

## 15. Quick Revision

<details>
<summary><strong>1. What is a Target Group?</strong></summary>

A collection of registered targets to which a load balancer forwards requests.
</details>

<details>
<summary><strong>2. What is a Listener?</strong></summary>

A component that checks incoming connection requests on a configured protocol and port.
</details>

<details>
<summary><strong>3. What is Draining?</strong></summary>

The process of deregistering a target while allowing existing requests or connections time to complete.
</details>

<details>
<summary><strong>4. Why do we need Health Checks?</strong></summary>

To identify whether registered targets are healthy and available to receive traffic.
</details>

<details>
<summary><strong>5. What is the purpose of an ALB DNS name?</strong></summary>

It provides a single entry point through which users can access applications hosted on multiple targets.
</details>

<details>
<summary><strong>6. Can one ALB have multiple Target Groups?</strong></summary>

Yes. An ALB can forward requests to multiple target groups using listener rules.
</details>

<details>
<summary><strong>7. What happens if a target becomes Unhealthy?</strong></summary>

The ALB stops routing new requests to that unhealthy target while it continues health checks.
</details>

<details>
<summary><strong>8. What is Path-Based Routing?</strong></summary>

Routing requests to different target groups based on URL paths.

Example:

- `/nginx` → Nginx Target Group
- `/apache` → Apache Target Group
</details>

<details>
<summary><strong>9. What is Host-Based Routing?</strong></summary>

Routing requests based on the hostname.

Example:

- `nginx.example.com` → Nginx Target Group
- `apache.example.com` → Apache Target Group
</details>

---

**Dated:** 7 December 2026