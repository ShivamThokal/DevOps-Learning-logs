# AWS NAT Gateway – Providing Internet Access to Private Subnet

# 1. Introduction

A NAT Gateway (Network Address Translation Gateway) allows instances in a private subnet to access the internet without allowing unsolicited inbound internet connections.

**Example:**
- Public Subnet → Internet access through Internet Gateway (IGW).
- Private Subnet → Internet access through NAT Gateway.
- NAT Gateway → Deployed inside the public subnet.

# 2. Create NAT Gateway

## Step 1: Open NAT Gateways

1. Open AWS Console.
2. Search for **VPC**.
3. Select **NAT Gateways**.
4. Click **Create NAT Gateway**.

## Step 2: Configure NAT Gateway

| Setting | Value |
|---|---|
| Name | my-nat-gateway |
| Availability Type | Zonal |
| Subnet | public-sub |
| Connectivity Type | Public |
| Elastic IP Allocation | Allocate Elastic IP |

1. Click **Create NAT Gateway**.
2. Wait until the NAT Gateway status becomes `Available`.

> **Important:** A public NAT Gateway must be deployed in a public subnet and requires an Elastic IP address.

# 3. Configure Route Table for Private Subnet

The private subnet needs a route to the NAT Gateway to access the internet.

## Step 1: Create a Route Table

1. Open VPC Dashboard.
2. Select **Route Tables**.
3. Click **Create route table**.

| Setting | Value |
|---|---|
| Name | my-private-routeTB |
| VPC | my-vpc |

4. Click **Create route table**.

## Step 2: Configure Routes

1. Select `my-private-routeTB`.
2. Open the **Routes** tab.
3. Click **Edit routes**.
4. Click **Add route**.

| Destination | Target |
|---|---|
| 0.0.0.0/0 | NAT Gateway (my-nat-gateway) |

5. Save changes.

## Step 3: Associate Private Subnet

1. Select `my-private-routeTB`.
2. Open **Subnet associations**.
3. Click **Edit subnet associations**.
4. Select `private-sub`.
5. Save associations.

Now the private subnet uses the route table that directs internet-bound traffic to the NAT Gateway.

# 4. Launch EC2 Instance in Private Subnet

## Step 1: Launch Instance

1. Open EC2 Dashboard.
2. Click **Launch Instance**.
3. Enter the instance name.
4. Select Ubuntu AMI.
5. Choose an instance type.
6. Select your existing key pair.

## Step 2: Configure Network Settings

Click **Edit** under Network Settings.

| Setting | Value |
|---|---|
| VPC | my-vpc |
| Subnet | private-sub |
| Auto-assign Public IP | Disable |
| Security Group | Select or create an appropriate security group |

7. Click **Launch Instance**.

The EC2 instance will now be launched inside the private subnet without a public IPv4 address.

# 5. Connect to Private EC2 Instance Using SSH (Bastion Host)

A private EC2 instance does not have a public IP address. Therefore, we cannot directly access it from our local desktop over the internet.

To access the private instance, we use a **Bastion Host (Jump Server)** deployed in the public subnet.

## Step 1: Connect to Public EC2 Instance

From your local desktop terminal, connect to the public EC2 instance.

```bash
ssh -i "cloudblitz.pem" ubuntu@<PUBLIC-IP>
```

Replace `<PUBLIC-IP>` with the public IPv4 address of the public EC2 instance.

## Step 2: Create a Directory for PEM File

After connecting to the public EC2 instance, create a directory to store the PEM file.

```bash
mkdir -p /home/ubuntu/keys
```

Here:
- `mkdir` creates a directory.
- `-p` creates parent directories if they do not exist.
- `/home/ubuntu/keys` is the directory where we will store the PEM file.

## Step 3: Copy PEM File to Public EC2 Instance

From your local desktop terminal, execute:

```bash
scp -i "cloudblitz.pem" cloudblitz.pem ubuntu@<PUBLIC-IP>:/home/ubuntu/keys/
```

This copies the PEM file from your local desktop to the public EC2 instance.

**PEM File Location:**

`/home/ubuntu/keys/cloudblitz.pem`

## Step 4: Set PEM File Permissions

After connecting to the public EC2 instance, execute:

```bash
chmod 400 /home/ubuntu/keys/cloudblitz.pem
```

**What does chmod 400 mean?**

| Permission | Meaning |
|---|---|
| 4 | Read permission |
| 0 | No write permission |
| 0 | No execute permission |

Therefore:
- Owner → Read only.
- Group → No permission.
- Others → No permission.

This ensures that the private key is accessible only to its owner for reading.

## Step 5: Connect to Private EC2 Instance

From the public EC2 instance, execute:

```bash
ssh -i "/home/ubuntu/keys/cloudblitz.pem" ubuntu@<PRIVATE-IP>
```

Replace `<PRIVATE-IP>` with the private IPv4 address of your private EC2 instance.

You are now connected to the private EC2 instance.

## Important: SSH Connection Details

| Connection | IP Address | PEM File |
|---|---|---|
| Local Desktop → Public EC2 | Public IP | Local PEM file |
| Public EC2 → Private EC2 | Private IP | PEM file stored on Public EC2 |

**Remember:**
- Both EC2 instances must have network connectivity within the VPC.
- The PEM file must be present on the public EC2 instance.
- Both instances must use the corresponding key pair.
- The private EC2 security group must allow SSH (TCP port 22) from the public EC2 security group.
- The public EC2 security group must allow SSH from your desktop's public IP.

> Security recommendation: Copying private keys to a bastion host is suitable for a basic learning lab. For production, prefer AWS Systems Manager Session Manager or SSH agent forwarding.

# 6. Understand Internet Traffic Flow

When an EC2 instance in a private subnet tries to access the internet, the traffic follows this path:

```text
          Internet
              |
              |
     Internet Gateway (IGW)
              |
              |
       Public Subnet
              |
              |
        NAT Gateway
              |
              |
       Private Subnet
              |
              |
          EC2 Instance
```

## Traffic Flow

1. The private EC2 instance initiates an internet connection.
2. The private subnet route table forwards traffic to the NAT Gateway.
3. The NAT Gateway translates the private source IP address.
4. The NAT Gateway forwards the traffic through the Internet Gateway.
5. The response comes back through the NAT Gateway.
6. The NAT Gateway forwards the response to the private EC2 instance.

**Important:** NAT Gateway allows outbound-initiated connections. It does not allow unsolicited inbound connections from the internet to private instances.

# 7. Test Internet Connectivity

After connecting to the private EC2 instance, test internet connectivity.

## Test 1: Ping

```bash
ping -c 4 8.8.8.8
```

Here:
- `ping` sends ICMP packets to the destination.
- `-c 4` sends 4 packets.
- `8.8.8.8` is Google's public DNS IP address.

## Test 2: Check DNS Resolution

```bash
ping -c 4 google.com
```

This checks whether DNS resolution is working along with network connectivity.

## Test 3: Using curl

```bash
curl -I https://www.google.com
```

If you receive an HTTP response, outbound internet connectivity is working.

> Note: Ping can fail if ICMP traffic is blocked. A failed ping alone does not always mean there is no internet connectivity.

# 8. Public Subnet vs Private Subnet

| Public Subnet | Private Subnet |
|---|---|
| Has a route to an Internet Gateway | Does not have a direct route to an Internet Gateway |
| Can host internet-facing resources | Used for internal resources |
| EC2 can have a public IP | EC2 normally does not need a public IP |
| Internet access through IGW | Outbound internet access can be provided through NAT Gateway |

**Important:** A subnet is considered public when its route table has a route to an Internet Gateway. Assigning a public IP alone does not make a subnet public.

# 9. Important Routing Configuration

## Public Subnet Route Table

| Destination | Target |
|---|---|
| VPC CIDR | Local |
| 0.0.0.0/0 | Internet Gateway |

## Private Subnet Route Table

| Destination | Target |
|---|---|
| VPC CIDR | Local |
| 0.0.0.0/0 | NAT Gateway |

# 10. Important AWS Networking Components

| Component | Purpose |
|---|---|
| VPC | Creates an isolated virtual network |
| Subnet | Divides the VPC into smaller networks |
| Internet Gateway | Provides internet connectivity to public resources |
| NAT Gateway | Allows private instances to access the internet |
| Elastic IP | Public static IPv4 address assigned to a public NAT Gateway |
| Route Table | Controls where network traffic is directed |
| Security Group | Acts as a stateful virtual firewall |
| Network ACL | Acts as a stateless firewall at the subnet level |
| Bastion Host | Provides controlled SSH access to private instances |

# 11. Deletion Process (Cleanup)

To avoid unnecessary AWS charges, delete the resources after completing the practical.

Follow this order:

## Step 1: Terminate EC2 Instances

1. Open EC2 Dashboard.
2. Select the private EC2 instance.
3. Instance state → Terminate instance.
4. Also terminate the public EC2 instance if it was created only for this practical.

## Step 2: Delete NAT Gateway

1. Open VPC → NAT Gateways.
2. Select `my-nat-gateway`.
3. Click Actions → Delete NAT Gateway.
4. Confirm deletion.
5. Wait until the NAT Gateway is deleted.

## Step 3: Release Elastic IP

1. Open EC2 → Elastic IPs.
2. Select the Elastic IP associated with the deleted NAT Gateway.
3. Actions → Release Elastic IP address.
4. Confirm release.

## Step 4: Delete Private Route Table

1. Open VPC → Route Tables.
2. Select `my-private-routeTB`.
3. Delete the route table.

If the route table is still associated with a subnet, remove the association first.

## Step 5: Detach Internet Gateway

1. Open VPC → Internet Gateways.
2. Select `my-gateway`.
3. Actions → Detach from VPC.
4. Confirm detachment.

## Step 6: Delete Internet Gateway

1. Select `my-gateway`.
2. Actions → Delete internet gateway.

## Step 7: Delete Subnets

1. Open VPC → Subnets.
2. Select `public-sub` and `private-sub`.
3. Delete both subnets.

## Step 8: Delete VPC

1. Open VPC → Your VPCs.
2. Select `my-vpc`.
3. Actions → Delete VPC.
4. Confirm deletion.

> **Note:** AWS may prevent VPC deletion while dependent resources are still attached. Remove those dependencies first.

# 12. Quick Revision

| Concept | Important Point |
|---|---|
| NAT | Network Address Translation |
| NAT Gateway | Allows private instances to access the internet |
| NAT Gateway Placement | Public Subnet |
| Elastic IP | Required for a public NAT Gateway |
| Public Subnet | Has a route to IGW |
| Private Subnet | Uses NAT Gateway for outbound internet access |
| Bastion Host | Used to access private EC2 through SSH |
| SSH Port | 22 |
| PEM Permission | chmod 400 |
| Public EC2 Connection | Uses Public IP |
| Private EC2 Connection | Uses Private IP |
| Private Route Table | Default route points to NAT Gateway |
| Public Route Table | Default route points to IGW |

---

**Dated:** 2 December 2026