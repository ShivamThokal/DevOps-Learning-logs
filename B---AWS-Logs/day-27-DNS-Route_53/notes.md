import pypandoc

md = r"""# DNS and Amazon Route 53

## 1. What is DNS?

**DNS (Domain Name System)** is like the phonebook of the internet. It translates human-readable domain names into IP addresses so browsers can find the correct server.

For example:

- You enter `www.amazon.in` in a browser.
- DNS helps find the IP address associated with that name.
- Your browser uses the IP address to connect to the website.

### Parts of a domain name

Example: `www.amazon.in`

| Part | Meaning |
|---|---|
| `www` | Subdomain |
| `amazon` | Second-level domain (the registered domain label) |
| `.in` | Top-level domain (TLD), specifically a country-code TLD (ccTLD) |

Other examples of TLDs: `.com`, `.org`, `.net`, `.ai`, `.in`.

> Note: `amazon.in` is the registered domain in this example. `amazon` alone is not the complete domain name.

## 2. What is Amazon Route 53?

**Amazon Route 53** is AWS's highly available and scalable DNS web service. It can register domain names, host DNS records, and route users to applications and AWS resources.

Common uses:

- Translate domain names into IP addresses or other DNS names.
- Route users to websites and applications.
- Route traffic to AWS services such as an Application Load Balancer, CloudFront distribution, or S3 website endpoint (where supported).
- Perform health checks and DNS failover.

## 3. Hosted Zone

A **hosted zone** is a container in Route 53 that stores DNS records for a domain or a subdomain. Route 53 uses those records to answer DNS queries for that name.

For example, a hosted zone for `example.com` can contain records such as:

- `example.com`
- `www.example.com`
- `api.example.com`

### Types of hosted zones

#### A. Public hosted zone

- Used to route traffic from the internet.
- Its DNS records can be queried publicly.
- Example: making `www.example.com` available to internet users.
- To use it for a registered domain, configure the domain's registrar to use the hosted zone's Route 53 name servers.

#### B. Private hosted zone

- Used for DNS within one or more associated Amazon VPCs.
- Its records are resolvable from those VPCs, subject to the VPC's DNS settings and connectivity.
- It is not intended to provide public DNS resolution.
- Example: resolving `database.internal.example.com` to a private IP address inside a VPC.

### Public vs. private hosted zone

| Feature | Public hosted zone | Private hosted zone |
|---|---|---|
| Main purpose | Public internet DNS | Internal DNS |
| Who can resolve records? | Public DNS clients | Resources/clients in associated VPCs |
| Example | `www.example.com` | `db.internal.example.com` |
| Typical use | Public website | Internal application or database |

## 4. DNS Records in Route 53

A **DNS record** is an instruction that tells DNS how to handle a query for a domain name. Records are created inside a hosted zone.

A record commonly contains:

- **Record name:** The domain or subdomain, such as `www.example.com`.
- **Record type:** The kind of information, such as A or CNAME.
- **Value:** The destination or data, such as an IP address.
- **TTL (Time to Live):** How long DNS resolvers may cache the answer, where applicable.
- **Routing policy:** How Route 53 responds when routing policies are used.

### Common record types

#### 1. A record (Address)

- Maps a domain name to an **IPv4 address**.
- Example: `www.example.com` → `192.0.2.10`.
- Used when the destination has an IPv4 address.

#### 2. AAAA record

- Maps a domain name to an **IPv6 address**.
- Example: `www.example.com` → `2001:db8::10`.
- Used when the destination has an IPv6 address.

#### 3. CNAME record (Canonical Name)

- Maps one domain name to another domain name (not directly to an IP address).
- Example: `www.example.com` → `example.net`.
- The DNS resolver then looks up the destination name to find its address.
- A CNAME generally cannot be created at the zone apex (the root name, such as `example.com`).

#### 4. Alias record (Route 53 feature)

- An AWS-specific Route 53 feature that points a record to selected AWS resources or another supported Route 53 record.
- Common targets include Application/Network Load Balancers, CloudFront distributions, and S3 website endpoints, subject to supported target requirements.
- Can be used at the zone apex, unlike a standard CNAME.
- Route 53 does not charge for Alias queries to supported AWS resources.
- An Alias record is not a separate DNS record type in the DNS standard; it is a Route 53 feature available with supported record types such as A and AAAA.

**Example:** `example.com` → an Application Load Balancer.

#### 5. NS record (Name Server)

- Identifies the authoritative name servers for a hosted zone.
- These servers provide authoritative DNS answers for the domain.
- Route 53 creates NS records when a hosted zone is created.
- When using Route 53 for a public domain, the registrar's name-server delegation must point to the correct Route 53 name servers.

#### 6. SOA record (Start of Authority)

- Contains administrative information about a DNS zone.
- Includes information such as the primary name server, responsible party, serial number, and refresh/retry/expiry values.
- Route 53 creates an SOA record automatically for a hosted zone.

#### 7. MX record (Mail Exchange)

- Specifies the mail servers responsible for receiving email for a domain.
- Includes a priority value; lower numbers indicate higher priority.
- Example: configuring a domain to use an email hosting provider.

#### 8. TXT record (Text)

- Stores text associated with a domain.
- Commonly used for domain ownership verification and email security settings such as SPF, DKIM, and DMARC.

#### 9. SRV record (Service)

- Specifies the hostname and port for a particular service.
- Often used by services such as VoIP and messaging systems.

#### 10. PTR record (Pointer)

- Used for reverse DNS lookup: mapping an IP address back to a domain name.
- Commonly managed in the reverse DNS zone for the relevant IP address range.

### Quick record-type revision

| Record | Main purpose | Example value |
|---|---|---|
| A | Domain to IPv4 | `192.0.2.10` |
| AAAA | Domain to IPv6 | `2001:db8::10` |
| CNAME | Name to another name | `example.net` |
| Alias | Route 53 pointer to a supported AWS resource/record | ALB or CloudFront target |
| NS | Authoritative name servers | `ns-123.awsdns-xx.com` |
| SOA | Zone administrative information | Created automatically |
| MX | Email server | `10 mail.example.com` |
| TXT | Verification or text data | Verification token |
| SRV | Service host and port | Priority, weight, port, target |
| PTR | IP address to name | `host.example.com` |

## 5. Important: CNAME vs. Alias

| Feature | CNAME | Alias |
|---|---|---|
| Standard DNS record type? | Yes | No; Route 53 feature |
| Points to | Another domain name | Supported AWS resource or another supported record |
| Works at zone apex? | No | Yes, for supported configurations |
| AWS-resource integration | Not the same native integration | Yes |
| Route 53 query charge | Standard DNS pricing applies | No query charge for supported AWS-resource Alias targets |

## 6. Practical: Create a Hosted Zone in Route 53

1. Sign in to the **AWS Management Console**.
2. Search for and open **Route 53**.
3. Select **Hosted zones** from the left navigation.
4. Click **Create hosted zone**.
5. Enter your domain name, for example `example.com`.
6. Choose the hosted-zone type:
   - **Public hosted zone** for internet-facing DNS.
   - **Private hosted zone** for DNS inside selected VPCs. If private, select the VPC and Region.
7. Add an optional comment if required.
8. Click **Create hosted zone**.

For a public hosted zone, Route 53 provides NS and SOA records automatically. If the domain is registered elsewhere, update the registrar's name-server settings to the four Route 53 name servers shown in the hosted zone. Creating a hosted zone alone does not transfer domain registration or automatically make the domain point to it.

## 7. Practical: Create a DNS Record

1. Open **Route 53 → Hosted zones**.
2. Select the hosted zone (for example, `example.com`).
3. Click **Create record**.
4. Enter the record name:
   - Leave it blank (or use the console's root-domain option) for the zone apex, `example.com`.
   - Enter `www` for `www.example.com`.
5. Select the record type, such as A, AAAA, CNAME, or TXT.
6. Enter the value or choose an Alias target if applicable.
7. Configure the routing policy and TTL if the selected record type and policy require them.
8. Click **Create records**.

**Example A record**

| Setting | Value |
|---|---|
| Record name | `www` |
| Record type | A |
| Value | `192.0.2.10` |
| Routing policy | Simple |

`192.0.2.10` is an example/documentation IP address. Replace it with the actual public IPv4 address of your server.

## 8. Route 53 Routing Policies

Routing policies control how Route 53 responds to DNS queries when multiple possible destinations are configured.

- **Simple routing:** Routes to a single resource or returns multiple values without choosing based on health.
- **Weighted routing:** Distributes traffic according to assigned weights.
- **Latency-based routing:** Routes users to the Region that provides the lowest network latency.
- **Failover routing:** Uses a primary resource and a secondary resource for disaster recovery.
- **Geolocation routing:** Routes based on the geographic location of the user.
- **Geoproximity routing:** Routes based on the geographic location of users and resources, with optional bias.
- **Multivalue answer routing:** Returns multiple healthy records, helping distribute responses across resources.

## 9. Important Points to Remember

- DNS translates domain names into information such as IP addresses.
- A hosted zone is a container for DNS records.
- A public hosted zone is for public DNS; a private hosted zone is for DNS in associated VPCs.
- Records define how a domain or subdomain should resolve.
- A maps a name to IPv4; AAAA maps a name to IPv6.
- CNAME maps one name to another name and cannot normally be used at the zone apex.
- Route 53 Alias can point to supported AWS resources and can be used at the zone apex.
- NS identifies authoritative name servers; SOA stores zone administration details.
- Creating a public hosted zone does not, by itself, configure the domain registrar's name-server delegation.

## Practice Questions

1. What is a hosted zone in Amazon Route 53?
2. What are the two types of hosted zones? Explain each with an example.
3. What are DNS records in Route 53?
4. Explain the purpose of A, AAAA, CNAME, Alias, NS, and SOA records.
5. What is the difference between a CNAME record and an Alias record?
6. Why can't a standard CNAME record normally be created at the zone apex?
7. What is the purpose of an NS record?
8. What information does an SOA record contain?
9. What is the difference between a public and private hosted zone?
10. What are the different routing policies available in Route 53?

---
**Dated:** 22 December 2026