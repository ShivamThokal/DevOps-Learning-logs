# AWS VPC Peering, ENI, Elastic IP, NACL and Bastion Host

## 1. VPC Peering

### What is VPC Peering?

VPC Peering is a networking connection that allows two VPCs to communicate privately using their private IP addresses.

- Connects two VPCs through a private network connection.
- VPCs can be in the same AWS Region or different AWS Regions.
- VPCs can belong to the same AWS account or different AWS accounts.
- The IPv4 CIDR ranges of the two VPCs must not overlap.
- Traffic between peered VPCs does not travel through the public internet.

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

Both VPCs will be created in the same Region for this example.

> CIDR note: Both ranges above belong to RFC 1918 private IPv4 address space. Use these ranges consistently throughout the practical.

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
3. Enter:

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

> Important: A subnet uses the main route table automatically if it does not have an explicit association. For this practical, explicitly associate `subnet1` with `public-rt1`.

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
11. Keep the default outbound rule allowing all traffic for this learning exercise.
12. Click **Launch instance**.

---

### Part B: Create and Configure VPC 2

#### Step 7: Create VPC 2

1. Open the AWS Management Console.
2. Navigate to **VPC → Your VPCs**.
3. Click **Create VPC**.
4. Enter:

| Configuration | Value |
|---|---|
| Name | `vpc2` |
| IPv4 CIDR | `172.16.0.0/16` |
| IPv6 CIDR | No IPv6 CIDR block |
| Tenancy | Default |

5. Click **Create VPC**.

> Important: `172.16.0.0/16` is an RFC 1918 private IPv4 range. It does not overlap with VPC 1 (`192.168.0.0/16`).

#### Step 8: Create a subnet in VPC 2

1. Navigate to **VPC → Subnets**.
2. Click **Create subnet**.
3. Select `vpc2`.
4. Enter:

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
3. Enter:

| Configuration | Value |
|---|---|
| Name | `public-rt2` |
| VPC | `vpc2` |

4. Click **Create route table**.
5. Select `public-rt2`.
6. Open the **Routes** tab.
7. Click **Edit routes**.
8. Add:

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
11. Keep the default outbound rule allowing all traffic for this learning exercise.
12. Click **Launch instance**.

#### Step 13: Verify independent EC2 connectivity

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

> Important: The route must exist in the route table actually associated with the subnet where each EC2 instance is running. If a subnet has no explicit association, it uses the VPC's main route table.

#### Step 18: Configure Security Groups (IMPORTANT)

Security Groups are stateful virtual firewalls associated with EC2 network interfaces.

For this practical, use separate Security Groups:

- `sg-vpc1` for EC2 in VPC 1.
- `sg-vpc2` for EC2 in VPC 2.

Both Security Groups belong to their respective VPCs. They do not need to be the same Security Group, and no manual association with the VPC Peering connection is required.

**A. Security Group of EC2 in VPC 1**

Inbound rules:

| Type | Protocol | Port | Source |
|---|---|---|---|
| SSH | TCP | 22 | Your public IP/CIDR |
| All ICMP - IPv4 | ICMP | All | `172.16.0.0/16` |

Outbound rules:

| Type | Destination |
|---|---|
| All traffic | `0.0.0.0/0` |

**B. Security Group of EC2 in VPC 2**

Inbound rules:

| Type | Protocol | Port | Source |
|---|---|---|---|
| SSH | TCP | 22 | Your public IP/CIDR |
| All ICMP - IPv4 | ICMP | All | `192.168.0.0/16` |

Outbound rules:

| Type | Destination |
|---|---|
| All traffic | `0.0.0.0/0` |

**Why do we need All ICMP - IPv4?**

SSH and Ping use different protocols.

| Feature | SSH | Ping |
|---|---|---|
| Protocol | TCP | ICMP |
| Port | 22 | No port |
| Purpose | Remotely access an EC2 instance | Check network reachability |
| Security Group rule | SSH | All ICMP - IPv4 |

If you allow only SSH (TCP port 22), SSH can work while Ping fails.

For two-way Ping, add an inbound All ICMP - IPv4 rule to both Security Groups, using the other VPC's CIDR as the source.

For one-way Ping, the destination Security Group must permit the incoming ICMP request. The source Security Group's outbound rules must also permit the traffic.

> Security Groups are stateful. When an inbound request is allowed, its response traffic is automatically allowed. You do not need a separate inbound rule for the response on the source instance.

#### Step 19: Check Network ACLs (NACLs)

NACLs work at the subnet level and are stateless.

For the initial connectivity test, verify the NACL associated with each EC2 subnet.

If using the default NACL, its default inbound and outbound rules normally allow all traffic.

If using a custom NACL, ensure that it permits the required ICMP traffic.

For two-way Ping:

**VPC 1 subnet NACL**

| Direction | Protocol | Source/Destination | Action |
|---|---|---|---|
| Inbound | All ICMP - IPv4 | `172.16.0.0/16` | ALLOW |
| Outbound | All ICMP - IPv4 | `172.16.0.0/16` | ALLOW |

**VPC 2 subnet NACL**

| Direction | Protocol | Source/Destination | Action |
|---|---|---|---|
| Inbound | All ICMP - IPv4 | `192.168.0.0/16` | ALLOW |
| Outbound | All ICMP - IPv4 | `192.168.0.0/16` | ALLOW |

> Important: NACL rules are evaluated in ascending order. A lower-numbered matching DENY rule can block traffic even if a later ALLOW rule exists.

For SSH and other TCP connections, also allow the appropriate ephemeral return ports in the NACL rules. Do not assume that allowing only TCP port 22 in both directions is sufficient.

#### Step 20: Check the operating system firewall

Security Groups and NACLs are not the only security layers. The operating system running on EC2 can also block traffic.

For Ubuntu:

```bash
sudo ufw status verbose
```

For Amazon Linux, check firewalld:

```bash
sudo systemctl status firewalld
```

If a firewall is enabled, inspect its rules and ensure that the required traffic is permitted.

Do not disable the firewall blindly.

#### Step 21: Test VPC Peering

**A. Check the private IP addresses**

Connect to both EC2 instances and run:

```bash
ip -br addr
```

Identify the actual private IP address of each instance.

**B. Test Ping from VPC 1 to VPC 2**

Connect to EC2 in VPC 1 and execute:

```bash
ping -c 4 <PRIVATE-IP-OF-EC2-VPC2>
```

Example:

```bash
ping -c 4 172.16.1.10
```

**C. Test Ping from VPC 2 to VPC 1**

Connect to EC2 in VPC 2 and execute:

```bash
ping -c 4 <PRIVATE-IP-OF-EC2-VPC1>
```

Example:

```bash
ping -c 4 192.168.1.10
```

**D. Test SSH using the private IP**

From EC2 in VPC 1:

```bash
ssh ubuntu@<PRIVATE-IP-OF-EC2-VPC2>
```

For SSH authentication, the appropriate private key must be available securely on the source instance or an approved authentication method must be configured.

Avoid copying private keys onto EC2 instances. Consider AWS Systems Manager Session Manager or SSH agent forwarding for safer access.

> For SSH testing over VPC Peering, the destination Security Group must allow TCP port 22 from the source VPC CIDR or an appropriate source security group reference.

---

### Part D: Troubleshoot VPC Peering

If the instances cannot communicate, troubleshoot in this order.

#### Step 1: Verify VPC Peering status

Navigate to **VPC → Peering Connections**.

Check:

- Status must be `Active`.
- Requester VPC must be correct.
- Accepter VPC must be correct.
- VPC CIDRs must not overlap.

#### Step 2: Verify route tables

**VPC 1 route table**

| Destination | Target |
|---|---|
| `192.168.0.0/16` | local |
| `0.0.0.0/0` | Internet Gateway |
| `172.16.0.0/16` | VPC Peering Connection |

**VPC 2 route table**

| Destination | Target |
|---|---|
| `172.16.0.0/16` | local |
| `0.0.0.0/0` | Internet Gateway |
| `192.168.0.0/16` | VPC Peering Connection |

Check that each route table is associated with the subnet containing the relevant EC2 instance.

#### Step 3: Verify Security Groups

For two-way Ping:

- VPC 1 Security Group inbound: All ICMP - IPv4 from `172.16.0.0/16`.
- VPC 2 Security Group inbound: All ICMP - IPv4 from `192.168.0.0/16`.
- Both outbound configurations must permit the required traffic.

For SSH:

- Destination Security Group must allow TCP port 22 from the source IP/CIDR.
- Source outbound rules must permit TCP port 22.

#### Step 4: Verify NACLs

- Check the NACL associated with each subnet.
- Allow the required inbound and outbound ICMP traffic.
- Check for earlier DENY rules.
- For TCP connections, allow the required ephemeral return ports.

#### Step 5: Verify private IP addresses

On both instances:

```bash
ip -br addr
```

Make sure you are using the actual private IP addresses.

#### Step 6: Check the operating system firewall

Ubuntu:

```bash
sudo ufw status verbose
```

Amazon Linux:

```bash
sudo systemctl status firewalld
```

#### Step 7: Check the route selected by Linux

From EC2 in VPC 1:

```bash
ip route get 172.16.1.10
```

Replace the example with the actual private IP of EC2 in VPC 2.

This command shows which local interface and route Linux will use to reach the destination.

#### Step 8: Use AWS Reachability Analyzer

1. Navigate to **VPC → Reachability Analyzer**.
2. Click **Create and analyze path**.
3. Select the source EC2 network interface.
4. Select the destination EC2 network interface.
5. Choose the supported protocol and path settings.
6. Analyze the path.

Reachability Analyzer helps identify network configuration problems involving route tables, Security Groups and NACLs.

It analyzes the configured network path; it does not send an actual Ping packet.

### Important: Why SSH can work while Ping fails

Suppose SSH is allowed but ICMP is not.

- SSH uses TCP port 22.
- Ping uses ICMP Echo Request and Echo Reply.
- Allowing TCP port 22 does not automatically allow ICMP.
- Therefore, SSH may work while Ping fails.

**Remember:** For two-way Ping, configure inbound All ICMP - IPv4 in both Security Groups, using the other VPC's CIDR as the source.

**Important term:** Bastion host / Jump server (see Section 6)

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

1. **Network failover:** Move a secondary interface between compatible EC2 instances in the same Availability Zone.
2. **Multiple network interfaces:** Attach additional ENIs to an instance when supported.
3. **Multiple private IP addresses:** Assign additional private IP addresses.
4. **Network separation:** Use different interfaces for different network purposes.

### Practical: Create an ENI

1. Open AWS Console.
2. Navigate to **EC2 → Network Interfaces** or **VPC → Network Interfaces**.
3. Click **Create network interface**.
4. Enter:

| Configuration | Value |
|---|---|
| Description | `my-eni` |
| Subnet | Select the required subnet |
| Private IPv4 address | Automatic or manually specified |
| Security Group | Select the required Security Group |

5. Click **Create network interface**.

### Attach ENI to EC2

1. Select the newly created ENI.
2. Click **Actions → Attach**.
3. Select the EC2 instance.
4. Attach the network interface.

> Important:
> - The ENI and EC2 instance must be in the same Availability Zone.
> - The instance type must support the number of network interfaces being attached.
> - A primary network interface cannot be detached from an instance.
> - A secondary ENI can be detached and attached to another compatible instance in the same Availability Zone.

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
2. Navigate to **EC2**.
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

> Important:
> - Disassociating an Elastic IP does not release it.
> - You must release it separately to return the address to AWS.
> - AWS charges for public IPv4 addresses, including Elastic IPs, according to current public IPv4 pricing.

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
2. Navigate to **VPC**.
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

> A subnet is associated with exactly one NACL at a time. When a custom NACL is associated with a subnet, it replaces the previous NACL association.

### Step 2: Configure inbound rules

1. Select the NACL.
2. Open the **Inbound rules** tab.
3. Click **Edit inbound rules**.
4. Add the required rules.

Example:

| Rule Number | Type | Protocol | Port | Source | Action |
|---:|---|---|---|---|---|
| 100 | SSH | TCP | 22 | Your IP/CIDR | ALLOW |
| 110 | HTTP | TCP | 80 | `0.0.0.0/0` | ALLOW |
| 120 | HTTPS | TCP | 443 | `0.0.0.0/0` | ALLOW |
| 130 | All ICMP - IPv4 | ICMP | All | Required source CIDR | ALLOW |
| `*` | All traffic | All | All | `0.0.0.0/0` | DENY |

### Step 3: Configure outbound rules

1. Open the **Outbound rules** tab.
2. Click **Edit outbound rules**.
3. Add the required outbound rules.

Example:

| Rule Number | Type | Protocol | Port | Destination | Action |
|---:|---|---|---|---|---|
| 100 | All traffic | All | All | `0.0.0.0/0` | ALLOW |
| `*` | All traffic | All | All | `0.0.0.0/0` | DENY |

> Note: The above is an illustrative configuration. For a restrictive custom NACL, explicitly allow the required return traffic and ephemeral ports. Otherwise, connections may fail even when the initial request is allowed.

### Important: NACL is Stateless

Suppose an EC2 instance receives an SSH request on port 22.

- The inbound NACL rule must allow the SSH request on port 22.
- The outbound NACL rule must allow the response traffic to the client's ephemeral port.
- The NACL on the other side must also allow the corresponding traffic in both directions.

This is because NACL does not automatically allow return traffic.

For ICMP Ping, allow the required ICMP traffic in both inbound and outbound directions on both subnet NACLs.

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

1. Navigate to **VPC → Transit Gateways**.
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

## 6. Bastion Host / Jump Host

### What is a Bastion Host?

A **bastion host** is a hardened server placed at the edge of a private network, usually in a public subnet. It acts as the single, tightly secured entry point into resources in private subnets.

The word "bastion" comes from fortress design: a strong point built to take attacks.

**Typical characteristics**

- Minimal software installed and a locked-down OS.
- Strict Security Group rules (for example, SSH only from your office or home IP).
- Heavy logging and monitoring.
- No other services running on it.

### What is a Jump Host?

A **jump host** (jump server / jump box) is a server you SSH into first, and then "jump" from it to other machines that are not directly reachable.

The focus is on the **access pattern**, not on how hardened the server is.

### Bastion Host vs Jump Host

The two terms are often used interchangeably.

- **Bastion host** → emphasis on security and hardening.
- **Jump host** → emphasis on the hop-through access pattern.

> A bastion host *is* a jump host, but a jump host is not necessarily hardened enough to be called a bastion host.

### Architecture

```text
You → Bastion Host (public subnet) → Private Servers (private subnet)
```

- Private servers have **no public IP**.
- The only way in is through the bastion host.
- The bastion host has a public IP (or Elastic IP) and sits in a public subnet with a route to an Internet Gateway.

### Practical: Bastion Host with a Private EC2

This can be built inside a VPC like `vpc1` from the VPC Peering practical.

| Resource | Example |
|---|---|
| Public subnet | `subnet1` (route to Internet Gateway) |
| Private subnet | `private-subnet1` (no route to Internet Gateway) |
| Bastion EC2 | `bastion-host` (public subnet, public IP) |
| Private EC2 | `private-ec2` (private subnet, no public IP) |
| Bastion Security Group | `sg-bastion` |
| Private Security Group | `sg-private` |

**Steps**

1. Create a private subnet in the VPC (for example `192.168.2.0/24`).
2. Make sure the private subnet's route table has **no** `0.0.0.0/0 → Internet Gateway` route.
3. Launch `bastion-host` in the public subnet with auto-assign public IPv4 enabled.
4. Launch `private-ec2` in the private subnet with auto-assign public IPv4 disabled.
5. Configure the Security Groups as shown below.
6. SSH to the bastion host, then to the private EC2 (or use `ProxyJump`).

**Security Group of the bastion host (`sg-bastion`)**

Inbound rules:

| Type | Protocol | Port | Source |
|---|---|---|---|
| SSH | TCP | 22 | Your public IP/CIDR only |

**Security Group of the private EC2 (`sg-private`)**

Inbound rules:

| Type | Protocol | Port | Source |
|---|---|---|---|
| SSH | TCP | 22 | `sg-bastion` (or the bastion's private IP/CIDR) |

> Referencing `sg-bastion` as the source means only instances in that Security Group can reach the private EC2 over SSH.

### Connecting through the Bastion Host

**Option 1: `ProxyJump` one-liner (recommended)**

```bash
ssh -i "mykey.pem" -J ubuntu@<BASTION-PUBLIC-IP> ubuntu@<PRIVATE-EC2-PRIVATE-IP>
```

**Option 2: `~/.ssh/config`**

```text
Host bastion
    HostName <BASTION-PUBLIC-IP>
    User ubuntu
    IdentityFile ~/.ssh/mykey.pem

Host private-ec2
    HostName <PRIVATE-EC2-PRIVATE-IP>
    User ubuntu
    IdentityFile ~/.ssh/mykey.pem
    ProxyJump bastion
```

Then connect with:

```bash
ssh private-ec2
```

**Option 3: Agent forwarding (use cautiously)**

```bash
ssh -A ubuntu@<BASTION-PUBLIC-IP>
```

> `ProxyJump` is safer than agent forwarding (`-A`) because your private key never sits on the bastion host and no agent socket is exposed on it.

### Best Practices

- Use **SSH keys**, not passwords.
- Never copy private key files onto the bastion host.
- Restrict inbound SSH on the bastion to **known IPs only**.
- Prefer `ProxyJump` over agent forwarding.
- Enable logging and monitoring on the bastion host.
- Keep the bastion host patched and run nothing else on it.
- Stop the bastion when it is not needed.
- Consider managed alternatives such as **AWS Systems Manager Session Manager**, which does not require an open SSH port or a public IP.

### Bastion Host and VPC Peering

A bastion host can also be used to reach private instances in a peered VPC, as long as:

- The VPC Peering connection is Active.
- Route tables on both sides have routes to the other VPC's CIDR.
- The destination Security Group allows SSH from the bastion's private IP or Security Group (a Security Group reference works across peered VPCs in the same Region).
- NACLs allow the required TCP traffic and ephemeral return ports.

---

# 7. Differences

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

If inbound SSH (port 22) is allowed, the outbound rules must also permit the response traffic, typically using the relevant ephemeral port range.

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

## D. Bastion Host vs Jump Host

| Feature | Bastion Host | Jump Host |
|---|---|---|
| Emphasis | Security and hardening | Access pattern (hop through one server) |
| Hardening | Always hardened and locked down | Not necessarily hardened |
| Typical location | Public subnet at the network edge | Any reachable server |
| Purpose | Single secure entry point to a private network | Reach machines that are not directly accessible |
| Relationship | Every bastion host is a jump host | Not every jump host is a bastion host |

---

# 8. Important Notes

1. **VPC Peering is non-transitive.** If VPC 1 peers with VPC 2, and VPC 2 peers with VPC 3, VPC 1 cannot automatically communicate with VPC 3.

2. **VPC CIDRs must not overlap** when creating a VPC Peering connection.

3. **Route tables must be configured on both sides** of a peering connection.

4. **The route table associated with the actual EC2 subnet must contain the peering route.** A route in an unrelated route table does not enable that subnet's traffic.

5. **Security Groups must allow the required traffic** from the other VPC's private CIDR or an appropriate supported Security Group reference.

6. **NACL is stateless**, whereas Security Groups are stateful.

7. **NACL is attached to a subnet**, whereas Security Groups are associated with network interfaces.

8. **ENI is a virtual network card** that provides network connectivity to an EC2 instance.

9. **Elastic IP is a static public IPv4 address** that can be reassociated with another supported resource.

10. **Disassociate and release are different operations.** Disassociation removes the association; release returns the address to AWS.

11. **Transit Gateway is useful for connecting multiple VPCs** through a central network hub.

12. **Auto-assign public IPv4 does not make a subnet public by itself.** A route to an Internet Gateway is also required.

13. **A public subnet needs an Internet Gateway route** (`0.0.0.0/0 → IGW`) to provide internet routing.

14. **A private subnet does not require a public IP** to communicate with another VPC through VPC Peering.

15. **VPC Peering traffic uses private IP addresses** for communication between the connected VPCs.

16. **NACL rules should account for ephemeral ports** when allowing TCP return traffic.

17. **AWS public IPv4 addresses, including Elastic IPs, may incur charges.** Release unused Elastic IPs to avoid unnecessary charges.

18. **Use least-privilege rules** in Security Groups and NACLs. Allow only the required source IP ranges, protocols and ports.

19. **Both VPCs need their own network configuration.** Each VPC requires its own subnet, route table and EC2 configuration. An Internet Gateway is required only if that VPC needs internet connectivity through it.

20. **VPC Peering does not automatically provide internet access.** Internet connectivity and VPC-to-VPC communication use separate routes.

21. **Use private IP addresses for communication over VPC Peering.** Public IP addresses are not required for private communication between peered VPCs.

22. **An EC2 instance must have a route to the destination VPC and the destination must have a return route.** Both directions are required.

23. **For SSH between EC2 instances,** the destination Security Group must allow TCP port 22 from the source VPC or source instance as appropriate.

24. **For two-way Ping between EC2 instances,** both destination Security Groups must permit inbound All ICMP - IPv4 from the opposite VPC CIDR.

25. **SSH and Ping use different protocols.** Allowing TCP port 22 does not automatically permit ICMP traffic.

26. **A Security Group is associated with a VPC through its network interfaces.** Separate Security Groups can be used in separate VPCs; they do not need to be shared.

27. **VPC Peering can be used across different AWS Regions and accounts**, provided the required conditions and permissions are satisfied.

28. **An ENI cannot be moved to another subnet after creation.** It must be created in the required subnet.

29. **An ENI and the EC2 instance to which it is attached must be in the same Availability Zone.**

30. **A primary ENI cannot be detached from an EC2 instance.** Secondary ENIs can be detached, subject to AWS restrictions.

31. **A bastion host is a hardened jump host** placed in a public subnet to act as the single secure entry point to private servers.

32. **Private servers behind a bastion host should have no public IP.** Access to them goes only through the bastion.

33. **Restrict SSH on the bastion host to known IPs only,** and allow SSH on the private servers only from the bastion's Security Group or private IP.

34. **Prefer `ProxyJump` (`ssh -J`) over agent forwarding (`-A`)** because your private key never sits on the bastion.

35. **Never copy private key files onto a bastion host.**

36. **AWS Systems Manager Session Manager is a managed alternative** to a bastion host that avoids an open SSH port and a public IP.

---

# 9. Quick Revision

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
| Bastion Host | Hardened public entry point used to reach private servers |
| Jump Host | Intermediate server used to hop to machines that are not directly reachable |
| Session Manager | AWS managed access to instances without an open SSH port |

<details>
<summary><strong>Quick Revision: VPC Peering Connectivity Checklist</strong></summary>

- [ ] Both VPC CIDRs are non-overlapping.
- [ ] Peering connection status is Active.
- [ ] Source subnet route table has a route to the destination VPC through the peering connection.
- [ ] Destination subnet route table has a return route to the source VPC through the peering connection.
- [ ] Route tables are correctly associated with the EC2 subnets.
- [ ] Destination Security Group allows the required inbound protocol.
- [ ] Source Security Group outbound rules allow the required traffic.
- [ ] NACLs allow the required inbound and outbound traffic.
- [ ] Linux firewall permits the required traffic.
- [ ] Correct private IP addresses are used.
- [ ] For two-way Ping, both Security Groups have the appropriate inbound ICMP rule.

</details>

<details>
<summary><strong>Quick Revision: SSH vs Ping</strong></summary>

| Feature | SSH | Ping |
|---|---|---|
| Protocol | TCP | ICMP |
| Port | 22 | No port |
| Security Group rule | SSH | All ICMP - IPv4 |
| Purpose | Remote login | Test reachability |

**Remember:** SSH working does not mean Ping will work. Both protocols require their own permissions.

</details>

<details>
<summary><strong>Quick Revision: Bastion Host Checklist</strong></summary>

- [ ] Bastion host is in a public subnet with a route to the Internet Gateway.
- [ ] Bastion host has a public IPv4 address (or Elastic IP).
- [ ] Private EC2 is in a private subnet with no public IP.
- [ ] `sg-bastion` allows SSH (TCP 22) only from your IP/CIDR.
- [ ] `sg-private` allows SSH (TCP 22) only from `sg-bastion` or the bastion's private IP.
- [ ] NACLs allow SSH and the ephemeral return ports.
- [ ] Connecting with `ProxyJump` instead of copying keys to the bastion.
- [ ] Bastion host is patched, logged and runs nothing else.

</details>

---

**Dated:** 3 December 2026