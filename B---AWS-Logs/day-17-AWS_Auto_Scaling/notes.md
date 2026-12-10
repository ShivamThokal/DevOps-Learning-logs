# AWS Auto Scaling 

## Table of Contents

1. [Types of Scaling](#1-types-of-scaling)
   - [Vertical Scaling](#11-vertical-scaling-scaling-up--down)
   - [Horizontal Scaling](#12-horizontal-scaling-scaling-out--in)
2. [What is Auto Scaling?](#2-what-is-auto-scaling)
3. [Practical: Create an AWS Auto Scaling Group](#3-practical-create-an-aws-auto-scaling-group)
   - [Create a Launch Template](#step-1-create-a-launch-template)
   - [Create an Auto Scaling Group](#step-2-create-an-auto-scaling-group)
4. [Important Auto Scaling Concepts](#4-important-auto-scaling-concepts)
   - [Warm Pool](#41-warm-pool)
   - [Instance Warmup Period](#42-instance-warmup-period)
   - [Cooldown Period](#43-cooldown-period)
5. [Testing Auto Scaling Using CPU Stress](#5-testing-auto-scaling-using-cpu-stress)
6. [Dynamic Scaling Policies](#6-dynamic-scaling-policies)
   - [Target Tracking](#61-target-tracking-scaling-policy)
   - [Step Scaling](#62-step-scaling-policy)
   - [Simple Scaling](#63-simple-scaling-policy)
7. [Quick Revision](#7-quick-revision)
8. [Homework](#8-homework)
9. [Final Summary](#9-final-summary)

---

# AWS Auto Scaling – Notes and Practical Guide

## 1. Types of Scaling

Scaling refers to increasing or decreasing computing resources based on application requirements.

There are two major types of scaling:

### 1.1 Vertical Scaling (Scaling Up / Down)

Vertical scaling means increasing or decreasing the resources (hardware configurations) of an existing server.

**Example:**

- Increasing EC2 instance type from `t2.micro` to `t2.large`.
- Increasing CPU, RAM, or storage capacity.

**Advantages:**

- Easy to implement.
- No need to manage multiple instances.
- Suitable for applications that cannot be distributed across multiple servers.

**Disadvantages:**

- Limited by the maximum capacity of a single machine.
- May require downtime during instance resizing.
- Single point of failure.

### 1.2 Horizontal Scaling (Scaling Out / In)

Horizontal scaling means increasing or decreasing the number of identical server instances.

**Example:**

- Initially running 2 EC2 instances.
- Increasing the number of instances to 5 when traffic increases.
- Reducing instances to 1 when traffic decreases.

**Advantages:**

- Better availability and fault tolerance.
- Handles increasing traffic efficiently.
- Supports distributed applications.
- No dependency on a single powerful server.

**Disadvantages:**

- Requires load balancing.
- Application should support distributed architecture.
- Infrastructure management becomes more complex.

| Vertical Scaling             | Horizontal Scaling        |
| ---------------------------- | ------------------------- |
| Increase server resources    | Increase server instances |
| Scaling up/down              | Scaling out/in            |
| Limited capacity             | More flexible capacity    |
| Single server                | Multiple servers          |
| Example: t2.micro → t2.large | Example: 2 EC2 → 5 EC2    |

---

## 2. What is Auto Scaling?

AWS Auto Scaling automatically increases or decreases the number of EC2 instances based on application demand.

It helps maintain application availability while controlling infrastructure costs.

**Example:**

Suppose an application normally requires 2 EC2 instances.

- Normal traffic: 2 instances.
- High traffic: Auto Scaling increases instances to 4.
- Low traffic: Auto Scaling reduces instances to 1.

This process is called automatic horizontal scaling.

### Benefits of Auto Scaling

1. High availability.
2. Automatic capacity management.
3. Improved fault tolerance.
4. Cost optimization.
5. Better application performance.
6. Automatic replacement of unhealthy instances.

### Important AWS Components

- **Launch Template:** Defines the configuration of EC2 instances.
- **Auto Scaling Group (ASG):** Manages the number of EC2 instances.
- **Scaling Policy:** Defines when and how scaling should happen.
- **Health Checks:** Detect unhealthy instances and replace them.
- **Load Balancer:** Distributes incoming traffic across multiple instances (optional but recommended for production applications).

---

# 3. Practical: Create an AWS Auto Scaling Group

## Step 1: Create a Launch Template

A Launch Template contains the configuration required to launch EC2 instances.

Navigate to:

AWS Console → EC2 → Launch Templates → Create Launch Template.

Configure the following:

| Configuration        | Value                               |
| -------------------- | ----------------------------------- |
| Launch Template Name | my-launch-template                  |
| AMI                  | Ubuntu                              |
| Instance Type        | t2.micro (or another eligible type) |
| Key Pair             | Select existing key pair            |
| Security Group       | Select or create security group     |
| User Data            | Nginx installation script           |

### Security Group Configuration

Configure the following inbound rules:

| Type | Port | Source    |
| ---- | ---- | --------- |
| SSH  | 22   | My IP     |
| HTTP | 80   | 0.0.0.0/0 |

**Note:** Restrict SSH access to your IP instead of allowing access from anywhere.

### User Data Script

User Data is a script that runs during the initial boot process of an EC2 instance.

We use it to automatically install and configure Nginx.

```bash
#!/bin/bash

apt update -y
apt install nginx -y

echo "<h1>Hi, This is Autoscaling practical</h1>" > /var/www/html/index.html

systemctl enable nginx
systemctl start nginx
```

**Explanation:**

| Command                  | Purpose                                  |
| ------------------------ | ---------------------------------------- |
| `#!/bin/bash`            | Specifies Bash as the script interpreter |
| `apt update -y`          | Updates package information              |
| `apt install nginx -y`   | Installs Nginx                           |
| `echo`                   | Creates a custom HTML webpage            |
| `systemctl enable nginx` | Enables Nginx at startup                 |
| `systemctl start nginx`  | Starts the Nginx service                 |

Click **Create Launch Template**.

---

## Step 2: Create an Auto Scaling Group

Navigate to:

EC2 → Auto Scaling Groups → Create Auto Scaling Group.

### 2.1 Choose Launch Template

- Auto Scaling Group Name: `my-auto-scaling-group`
- Select the Launch Template created in Step 1.
- Select the desired template version.

### 2.2 Choose Instance Launch Options

- Select the appropriate VPC.
- Select multiple subnets across different Availability Zones.
- Availability Zone Distribution: Balanced best effort.

**Why multiple Availability Zones?**

If one Availability Zone becomes unavailable, instances in other Availability Zones can continue serving traffic.

### 2.3 Configure Additional Settings

For this practical:

| Setting                                           | Configuration    |
| ------------------------------------------------- | ---------------- |
| Load Balancer                                     | No Load Balancer |
| VPC Lattice Integration                           | None             |
| Application Recovery Controller (ARC) Zonal Shift | Disabled         |
| Health Check Type                                 | EC2              |
| Health Check Grace Period                         | 300 seconds      |

**Important:**

EC2 health checks monitor instance status.

ELB health checks can additionally monitor application health through a load balancer.

### 2.4 Configure Group Size and Scaling

Set the following values:

| Configuration    | Value |
| ---------------- | ----: |
| Desired Capacity |     2 |
| Minimum Capacity |     1 |
| Maximum Capacity |     5 |

**Understanding these values:**

- Desired Capacity: Number of instances AWS tries to maintain.
- Minimum Capacity: Minimum number of instances allowed.
- Maximum Capacity: Maximum number of instances allowed.

For example:

If desired capacity is 2, AWS attempts to maintain 2 running instances under normal conditions.

If demand increases, scaling policies can increase the number of instances up to 5.

If demand decreases, instances can be terminated, but the group should not go below 1.

### 2.5 Configure Scaling Policy

Select:

**Target Tracking Scaling Policy**

Configure:

| Setting             | Value                   |
| ------------------- | ----------------------- |
| Scaling Policy Type | Target Tracking         |
| Metric Type         | Average CPU Utilization |
| Target Value        | 70%                     |
| Instance Warmup     | 120 seconds             |

**How it works:**

- If average CPU utilization rises above the target, AWS launches additional instances.
- If average CPU utilization falls below the target, AWS can terminate instances.
- AWS continuously adjusts capacity to maintain the target metric around 70%.

**Note:** Target tracking uses CloudWatch metrics and manages the scaling adjustments automatically.

### 2.6 Instance Maintenance Policy

For this practical:

- Select No Policy.
- Keep the remaining settings at their defaults.

### 2.7 Add Tags

Add the following tag:

| Key  | Value |
| ---- | ----- |
| Name | asg   |

### 2.8 Review and Create

Review all configurations and click:

**Create Auto Scaling Group**

### Expected Result

AWS should launch 2 EC2 instances automatically.

Verify:

1. Navigate to EC2 → Instances.
2. Check whether 2 instances are running.
3. Copy the public IPv4 address of an instance.
4. Open the address in a browser.

Example:

`http://<EC2-PUBLIC-IP>`

Expected webpage:

**Hi, This is Autoscaling practical**

Repeat for the second instance.

---

# 4. Important Auto Scaling Concepts

## 4.1 Warm Pool

A Warm Pool is a collection of pre-initialized EC2 instances maintained by an Auto Scaling Group.

These instances are kept in a stopped, running, or hibernated state depending on the configured warm pool state.

When additional capacity is required, AWS can use these pre-initialized instances instead of launching completely new instances.

**Why do we use Warm Pools?**

Normally, launching a new EC2 instance involves:

1. Launching the EC2 instance.
2. Booting the operating system.
3. Installing required packages.
4. Configuring the application.
5. Making the application ready to serve traffic.

This process can take time.

With a Warm Pool, some initialization work is already completed.

**Example:**

Suppose an application takes 5 minutes to start.

Without a Warm Pool:

- AWS launches a new instance.
- The OS boots.
- Application initialization takes 5 minutes.

With a Warm Pool:

- AWS retrieves a pre-initialized instance.
- Less initialization time is required.
- New capacity becomes available faster.

**Key Points:**

- Reduces scaling-out latency.
- Useful for applications with long initialization times.
- Can help reduce the time required to bring additional capacity online.
- Warm Pool instances are not the same as active instances serving application traffic.

## 4.2 Instance Warmup Period

Instance Warmup is the time required for a newly launched instance to initialize and become ready to contribute reliable CloudWatch metrics.

During this period, the instance is excluded from certain scaling calculations.

**Example:**

Suppose:

- Instance Warmup = 120 seconds.
- A new EC2 instance launches.
- AWS waits for the warmup period before treating its metrics as fully representative for scaling decisions.

**Why is it important?**

Without warmup, AWS might launch additional instances before the newly launched instances have had enough time to start handling traffic.

This can cause unnecessary scaling.

**Important:** Instance warmup does not itself guarantee that the application is ready. Application readiness should also be verified through suitable health checks.

## 4.3 Cooldown Period

Cooldown is a waiting period used by certain Auto Scaling policies after a scaling activity.

It prevents AWS from immediately performing another scaling activity before the previous scaling action has had time to take effect.

**Example:**

Suppose:

- Cooldown Period = 300 seconds.
- AWS launches additional instances.
- During the cooldown period, another scaling action may be delayed under policies that use cooldown behavior.

**Why do we use it?**

- Prevents unnecessary repeated scaling.
- Allows the previous scaling action to take effect.
- Helps avoid excessive instance launching or terminating.

**Important Difference:**

Cooldown and Instance Warmup are not identical.

| Instance Warmup                                    | Cooldown                                                        |
| -------------------------------------------------- | --------------------------------------------------------------- |
| Related to newly launched instances                | Related to waiting after scaling activities                     |
| Helps metric evaluation                            | Helps control repeated scaling actions                          |
| Commonly used with target tracking                 | Commonly associated with simple scaling                         |
| Configured per ASG or policy, depending on context | Can be configured for scaling policies or as a default cooldown |

**Important AWS Note:** Target Tracking and Step Scaling policies generally use instance warmup rather than relying on the old simple-scaling cooldown mechanism. Do not assume cooldown applies identically to every scaling policy.

---

# 5. Testing Auto Scaling Using CPU Stress

We can test Auto Scaling by increasing CPU utilization on EC2 instances.

## Step 1: Connect to EC2

Connect to an Ubuntu EC2 instance using SSH.

```bash
ssh -i your-key.pem ubuntu@<PUBLIC-IP>
```

## Step 2: Install Stress

Execute:

```bash
sudo apt update
sudo apt install stress -y
```

## Step 3: Generate CPU Load

Execute:

```bash
stress --cpu 2 --timeout 600
```

**Explanation:**

| Parameter       | Meaning                              |
| --------------- | ------------------------------------ |
| `stress`        | CPU stress testing utility           |
| `--cpu 2`       | Creates 2 CPU workers                |
| `--timeout 600` | Runs the stress test for 600 seconds |

## Step 4: Monitor CPU Utilization

Navigate to:

AWS Console → CloudWatch → Metrics → EC2 → Per-Instance Metrics.

Monitor:

- CPUUtilization
- Average CPU utilization

You can also check the Auto Scaling Group's Activity tab.

## Step 5: Observe Auto Scaling

If the average CPU utilization increases above the target of 70% for a sufficient period:

1. CloudWatch detects increased CPU utilization.
2. Auto Scaling evaluates the target tracking policy.
3. AWS launches additional EC2 instances.
4. The number of instances increases, subject to the maximum capacity of 5.

**Important:** Target tracking is not an instantaneous trigger at exactly 70%. CloudWatch metric periods, evaluation, instance warmup, and scaling behavior affect the actual timing.

## Step 6: Verify Scale-In

After the stress test finishes:

- CPU utilization should decrease.
- Auto Scaling may terminate unnecessary instances.
- The group should maintain at least the configured minimum capacity of 1.

---

# 6. Dynamic Scaling Policies

Dynamic Scaling automatically adjusts the number of EC2 instances based on CloudWatch metrics.

There are three main types of Dynamic Scaling Policies:

## 6.1 Target Tracking Scaling Policy

Target Tracking maintains a specified metric around a target value.

**Example:**

- Metric: Average CPU Utilization.
- Target: 70%.

If CPU utilization increases, AWS adds instances.

If CPU utilization decreases, AWS removes instances when appropriate.

**Use Case:** Maintaining a consistent level of resource utilization.

## 6.2 Step Scaling Policy

Step Scaling adjusts the number of instances based on the size of the alarm metric's deviation from a threshold.

Different scaling adjustments can be configured for different metric ranges.

**Example:**

| CPU Utilization | Scaling Action  |
| --------------- | --------------- |
| 70%–80%         | Add 1 instance  |
| 80%–90%         | Add 2 instances |
| Above 90%       | Add 3 instances |

For scale-in, separate lower-threshold adjustments can be configured.

**Use Case:** When different levels of load require different scaling adjustments.

## 6.3 Simple Scaling Policy

Simple Scaling performs a single scaling adjustment when a CloudWatch alarm enters the ALARM state.

**Example:**

- CloudWatch alarm: CPU utilization above 70%.
- Scaling adjustment: Add 1 EC2 instance.
- Cooldown: 300 seconds.

After the scaling activity, the cooldown period helps prevent another scaling action immediately.

**Use Case:** Basic scaling requirements with straightforward threshold-based adjustments.

### Comparison of Dynamic Scaling Policies

| Feature    | Target Tracking                | Step Scaling                                     | Simple Scaling                    |
| ---------- | ------------------------------ | ------------------------------------------------ | --------------------------------- |
| Working    | Maintains target metric        | Different adjustments for different alarm ranges | Fixed adjustment per alarm action |
| CloudWatch | Uses metrics automatically     | Requires CloudWatch alarms                       | Requires CloudWatch alarms        |
| Warmup     | Supported                      | Supported                                        | Uses cooldown behavior            |
| Complexity | Easy                           | Moderate                                         | Simple                            |
| Best For   | Maintaining target utilization | Different levels of scaling                      | Basic scaling requirements        |

**Recommendation:** Target Tracking is generally the easiest option for common CPU-based scaling requirements.

---

# 7. Quick Revision

\<details> \<summary>\<strong>Types of Scaling\</strong>\</summary>

- Vertical Scaling = Increase or decrease resources of an existing server.
- Horizontal Scaling = Increase or decrease the number of server instances.
- Scale Out = Add instances.
- Scale In = Remove instances.
- Scale Up = Increase server capacity.
- Scale Down = Decrease server capacity.

\</details>

\<details> \<summary>\<strong>Auto Scaling Group\</strong>\</summary>

- Launch Template defines EC2 configuration.
- ASG maintains the desired number of instances.
- Minimum Capacity = Lowest allowed instance count.
- Maximum Capacity = Highest allowed instance count.
- Desired Capacity = Target instance count.
- Health Checks help identify unhealthy instances.
- Auto Scaling can replace unhealthy instances automatically.

\</details>

\<details>
\<summary>\<strong>Warm Pool vs Warmup vs Cooldown\</strong>\</summary>

- Warm Pool = Pre-initialized EC2 instances kept ready for future scaling.
- Instance Warmup = Time allowed for newly launched instances to initialize and produce useful metrics.
- Cooldown = Waiting period associated with certain scaling policies after a scaling activity.

\</details>

\<details>
\<summary>\<strong>Dynamic Scaling Policies\</strong>\</summary>

1. Target Tracking = Maintain a target metric, such as 70% CPU utilization.
2. Step Scaling = Different scaling adjustments for different alarm ranges.
3. Simple Scaling = A fixed scaling adjustment when an alarm triggers, with cooldown behavior.

\</details>

\<details>
\<summary>\<strong>Important Commands\</strong>\</summary>

Install Nginx:

```bash
sudo apt update
sudo apt install nginx -y
```

Install Stress:

```bash
sudo apt install stress -y
```

Generate CPU load:

```bash
stress --cpu 2 --timeout 600
```

Check Nginx status:

```bash
sudo systemctl status nginx
```

Start Nginx:

```bash
sudo systemctl start nginx
```

Enable Nginx at boot:

```bash
sudo systemctl enable nginx
```

\</details>

---

# 8. Homework

**Practical: Implement Dynamic Scaling Policies in AWS**

Create an Auto Scaling Group and implement all three Dynamic Scaling Policies.

### Tasks

1. Create a Launch Template.
2. Create an Auto Scaling Group.
3. Configure minimum, maximum, and desired capacity.
4. Implement Target Tracking Scaling.
5. Implement Step Scaling.
6. Implement Simple Scaling.
7. Generate CPU load using the `stress` utility.
8. Monitor CPU utilization through CloudWatch.
9. Observe scale-out and scale-in activities.
10. Compare the behavior of all three scaling policies.

**Expected Learning Outcome:**

Understand how AWS dynamically adjusts EC2 instance capacity based on application demand and CloudWatch metrics.

---

# 9. Final Summary

AWS Auto Scaling is used to automatically manage EC2 instance capacity based on application demand.

The important concepts to remember are:

- Launch Template defines how instances are created.
- Auto Scaling Group manages EC2 instances.
- Scaling Policies determine when scaling happens.
- Warm Pool helps reduce the time needed to launch additional capacity.
- Instance Warmup allows newly launched instances to initialize before their metrics are fully considered.
- Cooldown helps prevent repeated scaling actions in policies that use cooldown.
- Target Tracking maintains a target metric.
- Step Scaling uses different scaling adjustments.
- Simple Scaling performs fixed adjustments based on alarms.

**Real-world architecture:**

For a production environment, a common architecture is:

User → Application Load Balancer → Auto Scaling Group → Multiple EC2 Instances across Availability Zones.

This architecture improves availability, scalability, and fault tolerance.

---
**Dated:** * 8 December 2026