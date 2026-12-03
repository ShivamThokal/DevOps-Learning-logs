# AWS VPC Peering, ENI, Elastic IP and NACL

## 1. VPC Peering

### What is VPC Peering?

VPC Peering is a networking connection that allows two VPCs to communicate with each other privately using their private IP addresses.

- Connects two VPCs through a private network connection.
- VPCs can be in the same AWS Region or different AWS Regions.
- VPCs can belong to the same AWS account or different AWS accounts.
- The CIDR ranges of the two VPCs must not overlap.

### Important concept: VPC Peering is non-transitive

Suppose we have three VPCs:

```text
VPC 1  <------>  VPC 2
                     |
                     |
                  VPC 3
```

- VPC 1 can communicate with VPC 2.
- VPC 2 can communicate with VPC 3.
- VPC 1 cannot communicate with VPC 3 through VPC 2.

This is called **non-transitive peering**.

To enable communication between VPC 1 and VPC 3, we need a separate peering connection between them or an appropriate network architecture using Transit Gateway.

---

### Practical: Create and Configure VPC Peering

We will create two VPCs and connect them using VPC Peering.

**Network architecture:**

| Resource | VPC 1 | VPC 2 |
|---|---|---|
| VPC Name | `vpc1` | `vpc2` |
| CIDR | `192.168.0.0/16` | `172.16.0.0/16` |
| Subnet | `subnet1` | `subnet2` |
| Subnet CIDR | `192.168.1.0/24` | `172.16.1.0/24` |
| Internet Gateway | `my-igw1` | `my-igw2` |
| Route Table | `public-rt1` | `public-rt2` |
| EC2 | `ec2-vpc1` | `ec2-vpc2` |

Both VPCs must be created in the same Region for this example.

### Part A: Create and Configure VPC 1

#### Step 1: Create VPC 1

1. Open the AWS Management Console.
2. Search for **VPC**.
3. Navigate to **Your VPCs**.
4. Click **Create VPC**.
5. Enter the following details:

| Configuration | Value |
|---|---|
| Name | `vpc1` |
| IPv4 CIDR | `192.168.0.0/16` |
| IPv6 CIDR | No IPv6 CIDR block |
| Tenancy | Default |

6. Click **Create VPC**.

#### Step 2: Create a subnet in VPC 1

1. Navigate to **Subnets**.
2. Click **Create subnet**.
3. Select `vpc1`.
4. Enter:

| Configuration | Value |
|---|---|
| Subnet name | `subnet1` |
| IPv4 CIDR | `192.168.1.0/24` |
| Availability Zone | Select any available AZ |

5. Click **Create subnet**.

#### Step 3: Enable Auto-Assign Public IPv4

1. Select `subnet1`.
2. Click **Actions → Edit subnet settings**.
3. Enable **Auto-assign public IPv4 address**.
4. Save the changes.

> Note: Enabling auto-assign public IPv4 does not by itself make a subnet public. A route to an Internet Gateway is also required.

#### Step 4: Create and attach an Internet Gateway

1. Navigate to **Internet Gateways**.
2. Click **Create internet gateway**.
3. Enter the name `my-igw1`.
4. Click **Create internet gateway**.
5. Select the gateway.
6. Click **Actions → Attach to a VPC**.
7. Select `vpc1`.
8. Click **Attach internet gateway**.

#### Step 5: Create and configure the route table of VPC 1

1. Navigate to **Route Tables**.
2. Click **Create route table**.
3. Enter the following details:

| Configuration | Value |
|---|---|
| Name | `public-rt1` |
| VPC | `vpc1` |

4. Click **Create route table**.
5. Select `public-rt1`.
6. Open the **Routes** tab.
7. Click **Edit routes**.
8. Add the following route:

| Destination | Target |
|---|---|
| `192.168.0.0/16` | local (automatically created) |
| `0.0.0.0/0` | Internet Gateway (`my-igw1`) |

9. Click **Save changes**.
10. Open the **Subnet associations** tab.
11. Click **Edit subnet associations**.
12. Select `subnet1`.
13. Save the changes.

Now `subnet1` has a route to the Internet Gateway and is configured as a public subnet.

#### Step 6: Launch EC2 in VPC 1

1. Navigate to **EC2 → Instances**.
2. Click **Launch instances**.
3. Enter the instance name `ec2-vpc1`.
4. Select Ubuntu as the AMI.
5. Select the required instance type.
6. Choose an existing key pair or create a new one.
7. Under **Network settings**, click **Edit**.
8. Configure:

| Configuration | Value |
|---|---|
| VPC | `vpc1` |
| Subnet | `subnet1` |
| Auto-assign public IP | Enable |
| Security Group | Create or select a Security Group |

9. Configure the Security Group.
10. Allow SSH (TCP 22) from your own public IP.
11. Click **Launch instance**.

---

### Part B: Create and Configure VPC 2

#### Step 7: Create VPC 2

1. Open the AWS Management Console.
2. Navigate to **VPC → Your VPCs**.
3. Click **Create VPC**.
4. Enter the following details:

| Configuration | Value |
|---|---|
| Name | `vpc2` |
| IPv4 CIDR | `172.16.0.0/16` |
| IPv6 CIDR | No IPv6 CIDR block |
| Tenancy | Default |

5. Click **Create VPC**.

> Important: `172.16.0.0/16` is an RFC1918 private IPv4 range. It does not overlap with VPC 1 (`192.168.0.0/16`).

#### Step 8: Create a subnet in VPC 2

1. Navigate to **VPC → Subnets**.
2. Click **Create subnet**.
3. Select `vpc2`.
4. Enter the following details:

| Configuration | Value |
|---|---|
| Subnet name | `subnet2` |
| IPv4 CIDR | `172.16.1.0/24` |
| Availability Zone | Select any available AZ |

5. Click **Create subnet**.

#### Step 9: Enable Auto-Assign Public IPv4 in VPC 2

1. Navigate to **VPC → Subnets**.
2. Select `subnet2`.
3. Click **Actions → Edit subnet settings**.
4. Enable **Auto-assign public IPv4 address**.
5. Save the changes.

> Note: Auto-assigning a public IPv4 address does not make a subnet public by itself. A route to an Internet Gateway is also required.

#### Step 10: Create and attach an Internet Gateway to VPC 2

1. Navigate to **VPC → Internet Gateways**.
2. Click **Create internet gateway**.
3. Enter the name `my-igw2`.
4. Click **Create internet gateway**.
5. Select `my-igw2`.
6. Click **Actions → Attach to a VPC**.
7. Select `vpc2`.
8. Click **Attach internet gateway**.

#### Step 11: Create and configure the route table of VPC 2

1. Navigate to **VPC → Route Tables**.
2. Click **Create route table**.
3. Enter the following details:

| Configuration | Value |
|---|---|
| Name | `public-rt2` |
| VPC | `vpc2` |

4. Click **Create route table**.
5. Select `public-rt2`.
6. Open the **Routes** tab.
7. Click **Edit routes**.
8. Add the following route:

| Destination | Target |
|---|---|
| `172.16.0.0/16` | local (automatically created) |
| `0.0.0.0/0` | Internet Gateway (`my-igw2`) |

9. Click **Save changes**.
10. Open the **Subnet associations** tab.
11. Click **Edit subnet associations**.
12. Select `subnet2`.
13. Save the changes.

Now `subnet2` has a route to the Internet Gateway and is configured as a public subnet.

#### Step 12: Launch EC2 in VPC 2

1. Navigate to **EC2 → Instances**.
2. Click **Launch instances**.
3. Enter the instance name `ec2-vpc2`.
4. Select Ubuntu as the AMI.
5. Select the required instance type.
6. Choose an existing key pair or create a new one.
7. Under **Network settings**, click **Edit**.
8. Configure:

| Configuration | Value |
|---|---|
| VPC | `vpc2` |
| Subnet | `subnet2` |
| Auto-assign public IP | Enable |
| Security Group | Create or select a Security Group |

9. Configure the Security Group.
10. Allow SSH (TCP 22) from your own public IP.
11. Click **Launch instance**.

#### Step 13: Verify EC2 connectivity in both VPCs

1. Wait until both EC2 instances are running.
2. Select `ec2-vpc1` and copy its public IPv4 address.
3. Connect using SSH:

```bash
ssh -i "cloudblitz.pem" ubuntu@<PUBLIC-IP-OF-EC2-VPC1>
```

4. Repeat the process for `ec2-vpc2`:

```bash
ssh -i "cloudblitz.pem" ubuntu@<PUBLIC-IP-OF-EC2-VPC2>
```

5. Verify the network configuration:

```bash
ip addr
```

```bash
ip route
```

At this stage, both EC2 instances should be independently accessible through their public IP addresses, provided the Security Groups and network configuration allow SSH.

---

### Part C: Configure VPC Peering

#### Step 14: Create VPC Peering Connection

1. Navigate to **VPC → Peering Connections**.
2. Click **Create peering connection**.
3. Enter:

| Configuration | Value |
|---|---|
| Name | `vpc1-to-vpc2` |
| Requester VPC | `vpc1` |
| Account | My account |
| Region | Select the Region containing VPC 2 |
| Accepter VPC | `vpc2` |

4. Click **Create peering connection**.

If the VPCs are in different accounts, enter the accepter account ID and select its Region and VPC.

#### Step 15: Accept the Peering Connection

1. Navigate to **VPC → Peering Connections**.
2. Select the newly created connection.
3. Click **Actions → Accept request**.
4. Confirm the request.

The peering connection status should become **Active**.

> Important: An active peering connection alone does not enable communication. You must also configure the route tables and Security Groups.

#### Step 16: Configure Route Table of VPC 1

1. Navigate to **VPC → Route Tables**.
2. Select `public-rt1`, associated with `subnet1`.
3. Open the **Routes** tab.
4. Click **Edit routes**.
5. Add:

| Destination | Target |
|---|---|
| `172.16.0.0/16` | VPC Peering Connection (`pcx-...`) |

6. Click **Save changes**.

This route tells VPC 1 to send traffic destined for VPC 2 through the peering connection.

#### Step 17: Configure Route Table of VPC 2

1. Navigate to **VPC → Route Tables**.
2. Select `public-rt2`, associated with `subnet2`.
3. Open the **Routes** tab.
4. Click **Edit routes**.
5. Add:

| Destination | Target |
|---|---|
| `192.168.0.0/16` | VPC Peering Connection (`pcx-...`) |

6. Click **Save changes**.

Both VPCs now have routes to each other through the peering connection.

#### Step 18: Configure Security Groups

Security Groups must allow the required traffic.

**Security Group of EC2 in VPC 1:**

Add an inbound rule:

| Type | Protocol | Port | Source |
|---|---|---|---|
| SSH | TCP | 22 | `172.16.0.0/16` |

**Security Group of EC2 in VPC 2:**

Add an inbound rule:

| Type | Protocol | Port | Source |
|---|---|---|---|
| SSH | TCP | 22 | `192.168.0.0/16` |

For testing, you can also allow ICMP (IPv4) from the other VPC's CIDR to test connectivity using `ping`.

> Use only the required ports and protocols. Do not open all traffic unnecessarily.

#### Step 19: Test VPC Peering

1. Connect to EC2 in VPC 1 using SSH.
2. Copy the **private IPv4 address** of EC2 in VPC 2.
3. Run:

```bash
ping <PRIVATE-IP-OF-EC2-IN-VPC-2>
```

Example:

```bash
ping 172.16.1.10
```

You can also test SSH connectivity using the private IP:

```bash
ssh -i "cloudblitz.pem" ubuntu@<PRIVATE-IP-OF-EC2-IN-VPC-2>
```

> For SSH from one EC2 instance to another, the private key must be made available securely to the source instance. Avoid copying private keys onto EC2 instances. Consider AWS Systems Manager Session Manager or SSH agent forwarding for safer access.

If connectivity fails, verify:

- Peering connection status is Active.
- Both route tables have the correct routes.
- Security Groups allow the required traffic.
- NACL rules allow the traffic in both directions.
- The destination instance is running.
- The operating system firewall permits the traffic.
- The destination private IP is correct.

---

## 2. ENI (Elastic Network Interface)

### What is ENI?

ENI stands for **Elastic Network Interface**.

It is a virtual network interface that provides network connectivity to an EC2 instance inside a VPC.

Think of it as a virtual network card attached to an EC2 instance.

### Important features

- Contains a private IPv4 address.
- Can have one or more secondary private IPv4 addresses.
- Can have an associated Elastic IP.
- Has a MAC address.
- Can be associated with one or more Security Groups.
- Can be attached to and detached from EC2 instances, subject to instance and ENI limitations.

### Uses of ENI

1. **Network failover:** Move an interface between compatible EC2 instances to maintain network identity.
2. **Multiple network interfaces:** Attach additional ENIs to an instance when supported.
3. **Multiple private IP addresses:** Assign additional private IP addresses.
4. **Network separation:** Use different interfaces for different network purposes.

### Practical: Create an ENI

1. Open AWS Console.
2. Navigate to VPC.
3. Select **Network Interfaces**.
4. Click **Create network interface**.
5. Enter the following details:

| Configuration | Value |
|---|---|
| Description | `my-eni` |
| Subnet | Select the required subnet |
| Private IPv4 address | Automatic or manually specified |
| Security Group | Select the required Security Group |

6. Click **Create network interface**.

### Attach ENI to EC2

1. Select the newly created ENI.
2. Click **Actions → Attach**.
3. Select the EC2 instance.
4. Attach the network interface.

> Important: The ENI and EC2 instance must be in the same Availability Zone. The instance type must support the number of network interfaces being attached.

---

## 3. Elastic IP (EIP)

### What is Elastic IP?

An Elastic IP is a static public IPv4 address allocated to your AWS account.

It can be associated with an EC2 instance or a supported network interface.

### Why do we use Elastic IP?

An automatically assigned public IPv4 address can change when an EC2 instance is stopped and started.

An Elastic IP provides a fixed public IPv4 address that you can retain and remap to another supported resource.

### Practical: Allocate an Elastic IP

1. Open AWS Console.
2. Navigate to EC2.
3. Under **Network & Security**, select **Elastic IPs**.
4. Click **Allocate Elastic IP address**.
5. Select the required network border group and allocation settings.
6. Click **Allocate**.

### Associate Elastic IP with EC2

1. Select the allocated Elastic IP.
2. Click **Actions → Associate Elastic IP address**.
3. Select the resource type: Instance or Network Interface.
4. Select the required EC2 instance or ENI.
5. Select the private IP address if prompted.
6. Click **Associate**.

### Disassociate and Release Elastic IP

When you no longer need an Elastic IP:

1. Select the Elastic IP.
2. Click **Actions → Disassociate Elastic IP address**.
3. Confirm disassociation.
4. Select the Elastic IP again.
5. Click **Actions → Release Elastic IP address**.
6. Confirm release.

> Important: Disassociating an Elastic IP does not release it. You must release it separately to stop charges associated with the allocated address.

---

## 4. NACL (Network Access Control List)

### What is NACL?

NACL stands for **Network Access Control List**.

It is a security layer in AWS that controls incoming and outgoing network traffic at the subnet level.

It acts like a firewall for a subnet.

### Important characteristics

- Works at the subnet level.
- Is stateless.
- Supports both ALLOW and DENY rules.
- Has separate inbound and outbound rules.
- Rules are evaluated in ascending order of rule number.
- The first matching rule is applied.
- Each subnet is associated with one NACL at a time.
- One NACL can be associated with multiple subnets.

### Types of NACL

| Type | Description |
|---|---|
| Default NACL | Allows all inbound and outbound traffic by default |
| Custom NACL | Denies all inbound and outbound traffic by default |

### Practical: Create a Custom NACL

1. Open AWS Console.
2. Navigate to VPC.
3. Under Security, select **Network ACLs**.
4. Click **Create network ACL**.
5. Enter:
   - Name: `my-nacl`
   - VPC: Select `vpc1`
6. Click **Create network ACL**.

### Step 1: Associate NACL with a subnet

1. Select `my-nacl`.
2. Open the **Subnet associations** tab.
3. Click **Edit subnet associations**.
4. Select the subnet you want to protect.
5. Save the changes.

### Step 2: Configure inbound rules

1. Select the NACL.
2. Open the **Inbound rules** tab.
3. Click **Edit inbound rules**.
4. Add the required rules.

Example:

| Rule Number | Type | Protocol | Port | Source | Action |
|---:|---|---|---|---|---|
| 100 | SSH | TCP | 22 | Your IP/CIDR | ALLOW |
| 110 | HTTP | TCP | 80 | 0.0.0.0/0 | ALLOW |
| 120 | HTTPS | TCP | 443 | 0.0.0.0/0 | ALLOW |
| `*` | All traffic | All | All | 0.0.0.0/0 | DENY |

### Step 3: Configure outbound rules

1. Open the **Outbound rules** tab.
2. Click **Edit outbound rules**.
3. Add the required outbound rules.

Example:

| Rule Number | Type | Protocol | Port | Destination | Action |
|---:|---|---|---|---|---|
| 100 | All traffic | All | All | 0.0.0.0/0 | ALLOW |
| `*` | All traffic | All | All | 0.0.0.0/0 | DENY |

> Note: The above is an illustrative configuration. For a restrictive custom NACL, explicitly allow the required return traffic and ephemeral ports. Otherwise, connections may fail even when the initial request is allowed.

### Important: NACL is Stateless

Suppose an EC2 instance receives an SSH request on port 22.

The inbound rule must allow port 22.

The response traffic must also be allowed by the outbound rules, typically using the relevant ephemeral destination port range.

This is because NACL does not automatically allow return traffic.

---

## 5. Transit Gateway

### What is Transit Gateway?

AWS Transit Gateway is a networking service that connects multiple VPCs and on-premises networks through a central hub.

It is useful when an organization has many VPCs that need to communicate with one another.

### Architecture

```text
             VPC 1
                |
                |
VPC 2 ------ Transit Gateway ------ VPC 3
                |
                |
             VPC 4
```

### Why use Transit Gateway?

Suppose we have four VPCs.

With VPC Peering, we may need multiple individual peering connections to achieve full connectivity.

With Transit Gateway, each VPC can connect to the central gateway, simplifying the network architecture.

### Basic steps

1. Navigate to VPC → Transit Gateways.
2. Click **Create transit gateway**.
3. Enter a name, such as `my-transit-gateway`.
4. Configure the required options.
5. Create the Transit Gateway.
6. Create a Transit Gateway attachment for each VPC.
7. Select the required VPC and subnets for each attachment.
8. Configure Transit Gateway route tables and associations/propagations.
9. Add routes in the VPC route tables pointing to the Transit Gateway.
10. Configure Security Groups and NACLs to permit the required traffic.

> Transit Gateway is a hub-and-spoke networking service. It supports routing between connected networks when the appropriate attachments and routes are configured.

---

# 6. Differences

## A. Security Group vs NACL

| Feature | Security Group | NACL |
|---|---|---|
| Level | EC2 network interface | Subnet |
| Type | Stateful | Stateless |
| Rules | Allow only | Allow and Deny |
| Rule evaluation | All applicable rules are evaluated | Lowest rule number first |
| Return traffic | Automatically allowed | Must be explicitly allowed |
| Association | Network interface | Subnet |
| Default behaviour | Denies inbound, allows outbound by default | Default NACL allows all; custom NACL denies all by default |

### Example

**Security Group:**

If inbound SSH (port 22) is allowed, response traffic is automatically allowed.

**NACL:**

If inbound SSH (port 22) is allowed, the outbound rules must also permit the response traffic.

## B. VPC Peering vs Transit Gateway

| Feature | VPC Peering | Transit Gateway |
|---|---|---|
| Architecture | Direct connection | Central hub-and-spoke |
| Connectivity | Between two VPCs per peering connection | Connects multiple VPCs and networks |
| Transitive routing | Not supported | Supported through configured routing |
| Management | More connections to manage as VPC count grows | Centralized management |
| Best suited for | A small number of VPC connections | Large multi-VPC networks |

## C. ENI vs Elastic IP

| Feature | ENI | Elastic IP |
|---|---|---|
| Full form | Elastic Network Interface | Elastic IP |
| Purpose | Virtual network interface | Static public IPv4 address |
| Addressing | Has private IP addresses | Public IPv4 address |
| Attachment | Attached to EC2 | Associated with supported network resources |
| Main use | Network connectivity and interface flexibility | Fixed public IP connectivity |

---

# 7. Important Notes

1. **VPC Peering is non-transitive.** If VPC 1 peers with VPC 2, and VPC 2 peers with VPC 3, VPC 1 cannot automatically communicate with VPC 3.

2. **VPC CIDRs must not overlap** when creating a VPC Peering connection.

3. **Route tables must be configured on both sides** of a peering connection.

4. **Security Groups must allow the required traffic** from the other VPC's private CIDR or an appropriate supported Security Group reference.

5. **NACL is stateless**, whereas Security Groups are stateful.

6. **NACL is attached to a subnet**, whereas Security Groups are attached to network interfaces.

7. **ENI is a virtual network card** that provides network connectivity to an EC2 instance.

8. **Elastic IP is a static public IPv4 address** that can be reassociated with another supported resource.

9. **Disassociate and release are different operations.** Disassociation removes the association; release returns the address to AWS.

10. **Transit Gateway is useful for connecting multiple VPCs** through a central network hub.

11. **Auto-assign public IPv4 does not make a subnet public by itself.** A route to an Internet Gateway is also required.

12. **A public subnet needs an Internet Gateway route** (`0.0.0.0/0 → IGW`) to provide internet routing.

13. **A private subnet does not require a public IP** to communicate with another VPC through VPC Peering.

14. **VPC Peering traffic uses private IP addresses** for communication between the connected VPCs.

15. **NACL rules should account for ephemeral ports** when allowing return traffic.

16. **AWS public IPv4 addresses, including Elastic IPs, may incur charges.** Release unused Elastic IPs to avoid unnecessary costs.

17. **Use least-privilege rules** in Security Groups and NACLs. Allow only the required source IP ranges, protocols and ports.

18. **Both VPCs need their own network configuration.** Each VPC requires its own subnet, Internet Gateway, route table and EC2 configuration if independent internet access is required.

19. **VPC Peering does not automatically provide internet access.** Internet connectivity and VPC-to-VPC communication use separate routes.

20. **Use private IP addresses for communication over VPC Peering.** Public IP addresses are not required for private communication between peered VPCs.

21. **An EC2 instance must have a route to the destination VPC and the destination must have a return route.** Both directions are required.

22. **For SSH between EC2 instances,** the destination Security Group must allow TCP port 22 from the source VPC or source instance as appropriate.

---

# 8. Quick Revision

| AWS Component | Main Purpose |
|---|---|
| VPC Peering | Connect two VPCs privately |
| Transit Gateway | Connect multiple VPCs through a central hub |
| ENI | Virtual network interface for EC2 |
| Elastic IP | Static public IPv4 address |
| Security Group | Stateful firewall at network-interface level |
| NACL | Stateless firewall at subnet level |
| Internet Gateway | Provides internet routing for public subnets |
| Route Table | Determines where network traffic is directed |
| Subnet | Divides a VPC into smaller network ranges |
| NAT Gateway | Allows private subnet resources to initiate outbound internet connections |

---

**Dated:** 3 December 2026