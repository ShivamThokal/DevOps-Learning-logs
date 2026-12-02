# AWS VPC, CIDR Calculation and Implementation

# 1. CIDR Calculation

## Example 1: 198.162.0.0/20

Given:

`198.162.0.0/20`

### Step 1: Convert Subnet Mask into Binary

`11111111.11111111.11110000.00000000`

- ON bits (1's) = 20
- OFF bits (0's) = 12

### Step 2: Calculate Total IP Addresses

Formula:

`Total IPs = 2^(OFF Bits)`

`= 2^12 = 4096`

Traditional usable IP addresses:

`4096 - 2 = 4094`

- First IP = Network IP
- Last IP = Broadcast IP
- Remaining IPs = Usable IPs

### Step 3: Calculate Number of Subnets

Considering the Class B parent network `/16`:

- Unstable ON bits (borrowed bits) = 20 - 16 = 4
- Unstable OFF bits in the third octet = 8 - 4 = 4

Formula:

`Total Subnets = 2^(Unstable ON Bits)`

`= 2^4 = 16`

Therefore, **16 subnets** can be created from the parent `/16` network.

### Step 4: Calculate Magic Number

`Magic Number = 2^(Unstable OFF Bits)`

`= 2^4 = 16`

Therefore, the subnet block size in the third octet is 16.

### Step 5: Calculate Subnet Ranges

| Subnet | Network IP | Broadcast IP |
|---|---|---|
| 1 | 198.162.0.0 | 198.162.15.255 |
| 2 | 198.162.16.0 | 198.162.31.255 |
| 3 | 198.162.32.0 | 198.162.47.255 |
| 4 | 198.162.48.0 | 198.162.63.255 |
| 5 | 198.162.64.0 | 198.162.79.255 |
| 6 | 198.162.80.0 | 198.162.95.255 |
| 7 | 198.162.96.0 | 198.162.111.255 |
| 8 | 198.162.112.0 | 198.162.127.255 |
| ... | ... | ... |
| 16 | 198.162.240.0 | 198.162.255.255 |

**Important:** These are the 16 `/20` subnet blocks inside the `/16` parent network. The given `198.162.0.0/20` is just the first of those subnets.

# 2. CIDR Calculation Examples

## Example 1: 198.162.0.0/17

### Step 1: Convert into Binary

`11111111.11111111.10000000.00000000`

- ON bits = 17
- OFF bits = 15

### Step 2: Calculate Total IP Addresses

`Total IPs = 2^15 = 32768`

Traditional usable IPs:

`32768 - 2 = 32766`

### Step 3: Calculate Number of Subnets

Considering the `/16` parent network:

- Unstable ON bits = 17 - 16 = 1
- Unstable OFF bits in the third octet = 7

`Subnets = 2^1 = 2`

### Step 4: Calculate Magic Number

`Magic Number = 2^7 = 128`

### Step 5: Subnet Ranges

| Subnet | Network IP | Broadcast IP |
|---|---|---|
| 1 | 198.162.0.0 | 198.162.127.255 |
| 2 | 198.162.128.0 | 198.162.255.255 |

## Example 2: 198.162.0.0/19

### Step 1: Convert into Binary

`11111111.11111111.11100000.00000000`

- ON bits = 19
- OFF bits = 13

### Step 2: Calculate Total IP Addresses

`Total IPs = 2^13 = 8192`

Traditional usable IPs:

`8192 - 2 = 8190`

### Step 3: Calculate Number of Subnets

Considering the `/16` parent network:

- Unstable ON bits = 19 - 16 = 3
- Unstable OFF bits = 5

`Subnets = 2^3 = 8`

### Step 4: Calculate Magic Number

`Magic Number = 2^5 = 32`

### Step 5: Subnet Ranges

| Subnet | Network IP | Broadcast IP |
|---|---|---|
| 1 | 198.162.0.0 | 198.162.31.255 |
| 2 | 198.162.32.0 | 198.162.63.255 |
| 3 | 198.162.64.0 | 198.162.95.255 |
| 4 | 198.162.96.0 | 198.162.127.255 |
| 5 | 198.162.128.0 | 198.162.159.255 |
| 6 | 198.162.160.0 | 198.162.191.255 |
| 7 | 198.162.192.0 | 198.162.223.255 |
| 8 | 198.162.224.0 | 198.162.255.255 |

# 3. Creating a Resource Map

Install **draw.io (diagrams.net)** to create network architecture diagrams and resource maps.

Use it to represent:
- VPC
- Public and Private Subnets
- Availability Zones
- Internet Gateway
- NAT Gateway
- Route Tables
- EC2 Instances

AWS also provides a VPC Resource Map in the VPC console to visualize VPC resources.

# 4. Practical: Create a VPC in AWS

## Step 1: Create a VPC

1. Open AWS Console.
2. Search for **VPC**.
3. Select **Your VPCs**.
4. Click **Create VPC**.
5. Select **VPC only**.

Enter the following details:

| Setting | Value |
|---|---|
| Name tag | my-vpc |
| IPv4 CIDR | 192.168.0.0/20 |
| IPv6 CIDR | No IPv6 CIDR block |
| Tenancy | Default |

6. Leave other settings as default.
7. Click **Create VPC**.

## Step 2: Create Subnets

1. Open the VPC Dashboard.
2. Select **Subnets**.
3. Click **Create subnet**.
4. Select the VPC created earlier (`my-vpc`).

### Create Public Subnet

| Setting | Value |
|---|---|
| VPC ID | my-vpc |
| Subnet name | public-sub |
| Availability Zone | Choose your preferred AZ |
| IPv4 subnet CIDR | 192.168.0.0/24 |

Click **Create subnet**.

### Create Private Subnet

Create another subnet using the same VPC.

| Setting | Value |
|---|---|
| VPC ID | my-vpc |
| Subnet name | private-sub |
| Availability Zone | Choose your preferred AZ |
| IPv4 subnet CIDR | 192.168.1.0/24 |

Click **Create subnet**.

**Important:** Both subnet CIDR blocks must be within the VPC CIDR and must not overlap.

### Enable Auto-Assign Public IPv4 Address

1. Select `public-sub`.
2. Click **Actions**.
3. Select **Edit subnet settings**.
4. Under Auto-assign IP settings, enable **Enable auto-assign public IPv4 address**.
5. Save changes.

This allows newly launched EC2 instances in this subnet to receive a public IPv4 address automatically.

## Step 3: Create an Internet Gateway (IGW)

1. Open **Internet Gateways**.
2. Click **Create internet gateway**.
3. Enter the following details:

| Setting | Value |
|---|---|
| Name tag | my-gateway |

4. Click **Create internet gateway**.

### Attach Internet Gateway to VPC

1. Select `my-gateway`.
2. Go to **Actions**.
3. Select **Attach to a VPC**.
4. Select `my-vpc` from the dropdown.
5. Click **Attach internet gateway**.

Now the Internet Gateway is attached to your VPC.

## Step 4: Configure Route Tables

A route table controls where network traffic is directed.

To provide internet connectivity to the public subnet, we need to add a route to the Internet Gateway.

### Step 4.1: Add an Internet Route

1. Open **Route Tables**.
2. Select the route table associated with `my-vpc` (the main route table, if using the default setup).
3. Open the **Routes** tab.
4. Click **Edit routes**.
5. Click **Add route**.

Enter:

| Destination | Target |
|---|---|
| 0.0.0.0/0 | Internet Gateway (my-gateway) |

6. Save changes.

`0.0.0.0/0` represents all IPv4 destinations.

### Step 4.2: Associate Public Subnet with Route Table

1. Select the route table.
2. Open **Subnet associations**.
3. Click **Edit subnet associations**.
4. Select `public-sub`.
5. Save associations.

Now the public subnet uses the route table containing the Internet Gateway route.

**Important:** If the private subnet is not associated with a separate route table, it may also inherit the public route table's internet route. For proper public/private separation, create a separate route table for the private subnet without an Internet Gateway route.

# 5. Launch an EC2 Instance Inside the VPC

## Step 1: Launch Instance

1. Open AWS Console.
2. Search for **EC2**.
3. Click **Launch Instance**.

Configure the instance:

| Setting | Value |
|---|---|
| Name | web |
| AMI | Ubuntu |
| Instance type | Choose an eligible instance type |
| Key pair | Select your existing key pair |

### Configure Network Settings

Click **Edit** under Network Settings.

| Setting | Value |
|---|---|
| VPC | my-vpc |
| Subnet | public-sub |
| Auto-assign public IP | Enable |
| Security Group | Create or select a security group |

### Configure Security Group

For SSH access:

| Type | Protocol | Port | Source |
|---|---|---|---|
| SSH | TCP | 22 | My IP |

For a web server, add HTTP (TCP port 80) when required.

3. Click **Launch Instance**.

Your EC2 instance will now be launched inside your custom VPC and public subnet.

# 6. Connect to the EC2 Instance

1. Open EC2 Dashboard.
2. Select your running instance.
3. Click **Connect**.
4. Select the SSH client tab.
5. Follow the provided SSH command.

Example:

```bash
ssh -i "cloudblitz.pem" ubuntu@<PUBLIC-IP>
```

Replace `<PUBLIC-IP>` with your EC2 instance's public IPv4 address.

# 7. Test Internet Connectivity

After connecting to the EC2 instance, test internet connectivity.

### Test 1: Check Internet Connectivity Using Ping

```bash
ping -c 4 8.8.8.8
```

Here:
- `ping` sends ICMP packets to the destination.
- `-c 4` sends 4 packets.
- `8.8.8.8` is Google's public DNS IP address.

If packets are successfully transmitted and received, network connectivity is working.

### Test 2: Check DNS Resolution

```bash
ping -c 4 google.com
```

This checks whether DNS resolution is working along with network connectivity.

**Note:** Ping can fail if ICMP traffic is blocked. A failed ping alone does not always mean there is no internet connectivity.

Alternative test:

```bash
curl -I https://www.google.com
```

If you receive an HTTP response, outbound internet connectivity is working.

# 8. Public Subnet vs Private Subnet

| Public Subnet | Private Subnet |
|---|---|
| Has a route to an Internet Gateway | Does not have a direct route to an Internet Gateway |
| Can host internet-facing resources | Used for internal resources |
| EC2 can have a public IP | EC2 normally does not need a public IP |
| Internet access through IGW | Outbound internet access can be provided through NAT Gateway |

**Important:** A subnet is considered public when its route table has a route to an Internet Gateway. Assigning a public IP alone does not make a subnet public.

# 9. Deletion Process (Cleanup)

To avoid unnecessary AWS charges, delete the resources after completing the practical.

Follow this order:

1. **Terminate EC2 Instance**
   - Open EC2 Dashboard.
   - Select the instance.
   - Instance state → Terminate instance.

2. **Delete NAT Gateway (if created)**
   - Open NAT Gateways.
   - Select the NAT Gateway.
   - Delete it.
   - Release its associated Elastic IP after deletion, if no longer needed.

3. **Detach Internet Gateway**
   - Open Internet Gateways.
   - Select `my-gateway`.
   - Actions → Detach from VPC.
   - Confirm detachment.

4. **Delete Internet Gateway**
   - Select `my-gateway`.
   - Actions → Delete internet gateway.

5. **Delete Subnets**
   - Open Subnets.
   - Select `public-sub` and `private-sub`.
   - Delete subnets.

6. **Delete Custom Route Tables**
   - Delete any custom route tables created for the practical.
   - The main route table is removed automatically when the VPC is deleted.

7. **Delete VPC**
   - Open Your VPCs.
   - Select `my-vpc`.
   - Actions → Delete VPC.
   - Confirm deletion.

**Note:** AWS may prevent VPC deletion while dependent resources are still attached. Remove those dependencies first.

# 10. Quick Revision

| Concept | Important Point |
|---|---|
| CIDR | Classless Inter-Domain Routing |
| IPv4 bits | 32 bits |
| Network bits | Number after `/` |
| Host bits | 32 - Network bits |
| Total IPs | 2^(Host Bits) |
| Traditional usable IPs | Total IPs - 2 |
| AWS usable IPs per subnet | Total IPs - 5 |
| Magic Number | 256 - Interesting Octet's Subnet Mask Value |
| VPC | Logically isolated virtual network |
| Subnet | Smaller network inside a VPC |
| IGW | Provides internet connectivity through routing |
| NAT Gateway | Provides outbound internet access to private resources |
| Route Table | Controls network traffic routes |
| Public Subnet | Has a route to IGW |
| Private Subnet | Does not have a direct route to IGW |
| Security Group | Stateful firewall |
| Network ACL | Stateless firewall |


---
**Dated:** 1 December 2026