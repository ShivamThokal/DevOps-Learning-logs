# IP Addressing and CIDR Notes

# 1. Classes of IP Address

IP addresses are traditionally divided into five classes: A, B, C, D and E.

| Class | 1st Octet of IP Address | Default Subnet Mask | Network/Host | Number of Networks | Maximum Hosts in a Network |
|:---:|:---:|:---:|:---:|---:|---:|
| A | 1–126 | 255.0.0.0 (/8) | N.H.H.H | 126 | 16,777,214 |
| B | 128–191 | 255.255.0.0 (/16) | N.N.H.H | 16,384 | 65,534 |
| C | 192–223 | 255.255.255.0 (/24) | N.N.N.H | 2,097,152 | 254 |
| D | 224–239 | Not applicable | Multicast | - | - |
| E | 240–255 | Not applicable | Reserved / Experimental | - | - |

**Important Points:**
- 127.0.0.0/8 is reserved for loopback addresses (localhost).
- Class A, B and C are traditionally used for unicast addressing.
- Class D is used for multicast communication.
- Class E is reserved for experimental purposes.
- N = Network portion.
- H = Host portion.

> Note: Classful addressing is an older addressing system. Modern networks use CIDR (Classless Inter-Domain Routing).

# 2. IP to Binary Conversion

Every IPv4 address contains 4 octets.

- Each octet contains 8 bits.
- Each bit can be either 0 or 1.
- Each octet can represent values from 0 to 255.
- Therefore, an IPv4 address contains 32 bits.

## Binary Place Values

| 2⁷ | 2⁶ | 2⁵ | 2⁴ | 2³ | 2² | 2¹ | 2⁰ |
|---|---|---|---|---|---|---|---|
| 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |

## Example 1: Convert 114 into Binary

| Place Value | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
|---|---|---|---|---|---|---|---|---|
| Binary | 0 | 1 | 1 | 1 | 0 | 0 | 1 | 0 |

Therefore:

114 = **01110010**

## Example 2: Convert an IP Address into Binary

IP Address: 121.21.64.8

- 121 = 01111001
- 21 = 00010101
- 64 = 01000000
- 8 = 00001000

Therefore:

`121.21.64.8`

`01111001.00010101.01000000.00001000`

# 3. Binary to Decimal Conversion

To convert binary into decimal:

1. Write the binary digits.
2. Assign the corresponding place values.
3. Multiply each bit by its place value.
4. Add the values where the bit is 1.

## Example: Convert 10101101 into Decimal

| Binary | 1 | 0 | 1 | 0 | 1 | 1 | 0 | 1 |
|---|---|---|---|---|---|---|---|---|
| Place Value | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |

Calculation:

128 + 32 + 8 + 4 + 1 = **173**

Therefore:

`10101101 = 173`

# 4. CIDR (Classless Inter-Domain Routing)

CIDR stands for **Classless Inter-Domain Routing**.

CIDR is a method of allocating IP addresses using a variable-length network prefix instead of fixed Class A, B or C boundaries.

It helps in:
- Efficient utilization of IP addresses.
- Dividing a large network into smaller subnets.
- Reducing IP address wastage.
- Creating flexible network configurations.
- Aggregating IP routes.

## CIDR Notation

CIDR is represented using a slash (/) followed by a number.

Example:

`192.168.1.0/24`

Here:
- `192.168.1.0` = Network address.
- `/24` = Number of network bits.
- Remaining 8 bits = Host bits.

An IPv4 address contains 32 bits.

Therefore:

- Network bits = 24
- Host bits = 32 - 24 = 8

## CIDR and Subnet Mask Relationship

| CIDR | Subnet Mask |
|:---:|---|
| /8 | 255.0.0.0 |
| /16 | 255.255.0.0 |
| /20 | 255.255.240.0 |
| /24 | 255.255.255.0 |
| /25 | 255.255.255.128 |
| /26 | 255.255.255.192 |
| /27 | 255.255.255.224 |
| /28 | 255.255.255.240 |
| /29 | 255.255.255.248 |
| /30 | 255.255.255.252 |

# 5. CIDR Calculation

To calculate the number of IP addresses in a CIDR block, use the following formula:

**Total IP Addresses = 2^(32 - CIDR Prefix)**

**Usable IP Addresses = Total IP Addresses - 2**

The subtraction of 2 is the traditional IPv4 subnet calculation:
- One address is reserved for the Network ID.
- One address is reserved for the Broadcast ID.

> AWS VPC subnets have a special reservation rule: AWS reserves 5 IPv4 addresses in every subnet, rather than 2.

## Example 1: Calculate CIDR /19

Given:

`198.162.0.0/19`

Step 1: Calculate network and host bits.

- Total bits = 32
- Network bits = 19
- Host bits = 32 - 19 = 13

Step 2: Calculate total IP addresses.

Total IPs = 2¹³ = 8192

Step 3: Calculate traditional usable IP addresses.

Usable IPs = 8192 - 2 = 8190

Step 4: Convert the subnet mask into binary.

`11111111.11111111.11100000.00000000`

Subnet Mask:

`255.255.224.0`

## Example 2: Calculate CIDR /20

Given:

`198.168.0.0/20`

Step 1: Calculate network and host bits.

- Network bits = 20
- Host bits = 32 - 20 = 12

Step 2: Calculate total IP addresses.

Total IPs = 2¹² = 4096

Step 3: Calculate traditional usable IP addresses.

Usable IPs = 4096 - 2 = 4094

Step 4: Convert the subnet mask into binary.

`11111111.11111111.11110000.00000000`

Subnet Mask:

`255.255.240.0`

## Important CIDR Calculation Formulas

| Calculation | Formula |
|---|---|
| Total IP bits | 32 |
| Host bits | 32 - CIDR Prefix |
| Total IPs | 2^(Host Bits) |
| Traditional usable IPs | Total IPs - 2 |
| AWS usable IPs per subnet | Total IPs - 5 |
| Subnets created | 2^(Borrowed Bits) |

## Understanding the Magic Number

Magic Number = 256 - Subnet Mask Value (in the interesting octet)

Example: `/20`

Subnet Mask = `255.255.240.0`

Interesting octet = Third octet.

Magic Number = 256 - 240 = **16**

Therefore, the third octet increases in blocks of 16.

For `198.168.0.0/20`, the address range is:

- Network Address: 198.168.0.0
- First Address: 198.168.0.1
- Last Address: 198.168.15.254
- Broadcast Address: 198.168.15.255

# 6. VPC (Virtual Private Cloud)

A VPC is a logically isolated virtual network within AWS that allows you to create and manage your own private network environment, separate from other AWS customers.

## Important Points

- A VPC is created within a specific AWS Region.
- Default VPC quota: 5 VPCs per Region (adjustable).
- Default subnet quota: 200 subnets per VPC (adjustable).
- A VPC can contain multiple subnets.
- Subnets are associated with an Availability Zone.
- A subnet can be public or private depending on its routing configuration.
- NAT Gateway is used to allow resources in a private subnet to access the internet without allowing unsolicited inbound internet connections.

## VPC CIDR Block

When creating a VPC, we assign a CIDR block to define its IP address range.

Example:

`192.168.0.0/20`

This VPC contains 4096 IPv4 addresses.

Its IP address range is:

`192.168.0.0 - 192.168.15.255`

## Subnet Creation Inside a VPC

Suppose we have the following VPC:

VPC CIDR: `192.168.0.0/20`

We can divide it into smaller subnets using `/24`.

| Subnet | CIDR Block | IP Address Range |
|---|---|---|
| Subnet 1 | 192.168.0.0/24 | 192.168.0.0 - 192.168.0.255 |
| Subnet 2 | 192.168.1.0/24 | 192.168.1.0 - 192.168.1.255 |
| Subnet 3 | 192.168.2.0/24 | 192.168.2.0 - 192.168.2.255 |
| Subnet 4 | 192.168.3.0/24 | 192.168.3.0 - 192.168.3.255 |
| ... | ... | ... |
| Subnet 16 | 192.168.15.0/24 | 192.168.15.0 - 192.168.15.255 |

**Important:** Every subnet CIDR must be within the VPC CIDR range, and subnet CIDR blocks within the same VPC must not overlap.

## Important AWS Networking Components

| Component | Purpose |
|---|---|
| VPC | Creates an isolated virtual network. |
| Subnet | Divides the VPC into smaller networks. |
| Internet Gateway (IGW) | Provides internet connectivity to resources through appropriate routing and public IP addressing. |
| Route Table | Controls where network traffic is directed. |
| NAT Gateway | Allows private subnet resources to initiate outbound internet connections. |
| Security Group | Acts as a stateful virtual firewall for network interfaces. |
| Network ACL | Acts as a stateless firewall at the subnet level. |

## Important AWS Networking Note

For private IPv4 networking, the recommended RFC 1918 address ranges are:

- 10.0.0.0/8
- 172.16.0.0/12
- 192.168.0.0/16

Example of a private VPC CIDR:

`192.168.0.0/20`

Avoid using `198.168.0.0/20` as a private VPC range. It is not part of the RFC 1918 private address ranges.

--- 
**Dated:** 30 November 2026