# Amazon S3 (Simple Storage Service)

## 1. What is Amazon S3?

Amazon S3 is an AWS **object storage service** used to store and retrieve data over the internet.

- It can store **structured data** (such as CSV and JSON files) and **unstructured data** (such as images, videos, documents, and backups).
- It is designed for very high durability and availability.
- S3 is a **regional service**: a bucket is created in a selected AWS Region. The S3 service is available globally, but the data in a bucket is stored in the Region you choose.
- S3 is highly scalable. You can store a very large number of objects without managing storage servers.
- S3 automatically encrypts new uploads at rest by default.
- S3 is not a traditional file system. It stores data as **objects** inside buckets.

> **Remember:** A bucket is like a container, and an object is like a file stored inside that container.

### Important limits and terms

- A general purpose bucket can contain an unlimited number of objects.
- An object can be up to **5 TB** in size. Objects larger than 5 GB should be uploaded using multipart upload.
- A general purpose bucket name must be unique across the S3 namespace (with some namespace options available in the console).

## 2. Common use cases

- Static website hosting
- Backup and disaster recovery
- Storing images, videos, documents, and application uploads
- Data lakes and analytics
- Log storage
- Archiving old data
- Sharing files using controlled access or presigned URLs

## 3. Types of S3 buckets

Amazon S3 provides four bucket types:

| Bucket type | Simple explanation | Common use |
|---|---|---|
| **General purpose bucket** | The standard bucket type. Supports most S3 features and storage classes. | Websites, backups, files, data lakes |
| **Directory bucket** | Designed for very low-latency, high-performance workloads. Uses the S3 Express One Zone storage class. | Applications needing very fast data access |
| **Table bucket** | Designed to store tables using the Apache Iceberg table format. | Analytics and large-scale tabular data |
| **Vector bucket** | Designed to store and query vector data. | AI, machine learning, and similarity search |

> For most beginner labs and everyday S3 tasks, choose a **General purpose bucket**.

## 4. Steps to create a general purpose bucket

1. Open the **AWS Management Console**.
2. Search for **S3** and open the service.
3. Select **Create bucket**.
4. Choose **General purpose** as the bucket type.
5. Choose the bucket namespace option shown in the console. For a normal beginner lab, use the standard global namespace option if available.
6. Select the AWS **Region** where you want the bucket to be created.
7. Enter a globally unique bucket name, for example: `my-first-demo-bucket-2026`.
8. Under **Object Ownership**, keep **Bucket owner enforced (ACLs disabled)**.
9. Under **Block Public Access**, keep **Block all public access** enabled for a private bucket.
10. Under **Bucket Versioning**, choose:
    - **Enable** if you want to keep and recover previous versions of objects.
    - **Disable** if you do not need version history and want to keep the lab simple.
11. Keep the remaining settings at their defaults unless your use case requires changes.
12. Select **Create bucket**.

> **Best practice:** Keep Block Public Access enabled and ACLs disabled unless you have a clear reason to make content public or use ACLs.

## 5. What does an S3 bucket contain?

An S3 bucket stores **objects**. An object consists of:

- **Object data:** The actual content, such as an image, PDF, or video.
- **Object key:** The object's unique name/path within the bucket, such as `images/photo.jpg`.
- **Metadata:** Information about the object, such as content type, size, and last-modified date. You can also add custom metadata.

The S3 console also provides several management areas. The exact tabs and features can vary by bucket type and console updates.

| Area | Purpose |
|---|---|
| **Objects** | View, upload, download, copy, move, and delete objects. |
| **Properties** | Configure settings such as versioning, encryption, logging, and static website hosting. |
| **Permissions** | Manage bucket access, public access blocks, bucket policies, and ownership settings. |
| **Metrics** | View storage and request metrics, including CloudWatch metrics where configured. |
| **Management** | Configure lifecycle rules, replication, inventory, and other management features. |
| **Access Points** | Create named access points to manage access to bucket data for different applications or users. |

### Is S3 a file system?

S3 is object storage, not a normal file system such as Windows File Explorer or an EBS file system. The console may display folder-like paths, but these are generally created from object key prefixes. S3 File Gateway is a separate feature that can provide file-system access to S3 for supported use cases.

## 6. S3 access control

S3 access can be controlled using identity-based and resource-based policies.

### Identity-based policy

- Attached to an IAM user, group, or role.
- Defines what that identity is allowed or denied to do.
- Example: Allow an IAM role to upload objects to a particular bucket.

### Resource-based policy

- Attached to a resource, such as an S3 bucket.
- Defines who can access that resource and what actions they can perform.
- A **bucket policy** is a resource-based policy.
- An **access point policy** is another example of a resource-based policy.

### Bucket policy vs IAM policy

| IAM policy | Bucket policy |
|---|---|
| Attached to an IAM identity (user, group, or role). | Attached to an S3 bucket. |
| Controls what the identity can do. | Controls who can access the bucket and its objects. |
| Identity-based policy. | Resource-based policy. |

> **Easy way to remember:** IAM policy = permissions attached to a user or role. Bucket policy = permissions attached to the bucket.

### Example: Public read-only bucket policy

The following is an example for a bucket that intentionally hosts public website files. Replace `YOUR-BUCKET-NAME` with your actual bucket name.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadOnly",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*"
    }
  ]
}
```

This policy allows anyone to **read/download objects**. It does not allow people to upload, edit, or delete objects.

> **Security warning:** Public access means anyone on the internet may be able to read the objects covered by the policy. Never store private files in a public website bucket.

## 7. Hosting a static website on S3

A static website contains files such as HTML, CSS, JavaScript, and images. S3 can host these files without running a web server.

### Before you start

Prepare a website folder containing files such as:

```text
my-website/
├── index.html
├── error.html
├── style.css
└── images/
    └── logo.png
```

The `index.html` file is the default home page.

### Steps using the S3 website endpoint

1. Create a **general purpose bucket** in the Region you want.
2. Open the bucket and upload your website files. Keep the folder structure intact.
3. Open the bucket's **Properties** tab.
4. Find **Static website hosting** and select **Edit**.
5. Select **Enable**.
6. Choose **Host a static website** if the console displays that option.
7. Enter `index.html` in the **Index document** field.
8. Optionally enter `error.html` in the **Error document** field.
9. Save the changes.
10. Open the bucket's **Permissions** tab.
11. For a direct public S3 website endpoint, edit **Block public access** and turn off the relevant block settings for this bucket. You may also need to check account-level Block Public Access settings.
12. Add a bucket policy like the public read-only example above, using your bucket name.
13. Return to **Properties → Static website hosting**.
14. Open the **Bucket website endpoint** shown there.

Your website should now load using the S3 website endpoint.

### Important notes about static website hosting

- You do **not** need to enable ACLs for this method. Keep **Bucket owner enforced (ACLs disabled)** and use a bucket policy instead.
- You do **not** need to make each object public one by one when a bucket policy grants `s3:GetObject` access to the website files.
- Uploading files in a particular sequence is not required. Uploading the complete folder structure is what matters.
- The direct S3 website endpoint supports **HTTP, not HTTPS**.
- A direct public S3 website requires public access. This is not recommended for sensitive data.
- For a more secure production setup, use **Amazon CloudFront** in front of S3. CloudFront can serve the website over HTTPS while the bucket remains private, using Origin Access Control (OAC).

> **Lab cleanup:** Delete the website bucket after the practical if you no longer need it. First delete all objects and, if versioning was enabled, delete all object versions and delete markers. Then delete the empty bucket. S3 charges can apply for stored data, requests, retrieval, and data transfer, so deleting only the bucket's contents may not remove every possible charge if other S3 resources remain.

## 8. S3 storage classes

A **storage class** determines how S3 stores an object and affects its cost, availability, and retrieval behavior. Choose a class based on how often you access the data and how quickly you need it.

All the main S3 storage classes are designed for **11 nines (99.999999999%) durability**, but their availability, resilience, retrieval charges, and minimum storage durations differ.

### 1. S3 Standard

- **Best for:** Frequently accessed data.
- **Examples:** Website files, mobile app images, and active application data.
- **Availability:** 99.99%, across at least 3 Availability Zones.
- **Retrieval:** Milliseconds; no retrieval fee.
- **Minimum storage duration:** None.

**Remember:** Standard = data used regularly.

### 2. S3 Intelligent-Tiering

- **Best for:** Data with unknown or changing access patterns.
- **How it works:** S3 automatically moves eligible objects between access tiers based on usage.
- **Availability:** 99.9%, across at least 3 Availability Zones.
- **Retrieval:** No retrieval fees for the Intelligent-Tiering access tiers.
- **Cost note:** A small monthly monitoring and automation fee applies to eligible objects.
- **Important:** Objects smaller than 128 KB are not monitored for automatic tiering and remain in the Frequent Access tier.

**Remember:** Intelligent = S3 chooses the suitable tier based on access.

### 3. S3 Express One Zone

- **Best for:** Applications that need very low latency and very fast data access.
- **Examples:** Latency-sensitive analytics and high-performance workloads.
- **Availability:** 99.95%, in one Availability Zone.
- **Retrieval:** Single-digit millisecond access is the design goal.
- **Minimum storage duration:** None.

**Remember:** Express = very fast, One Zone = one Availability Zone.

> S3 Express One Zone is a storage class used with S3 directory buckets.

### 4. S3 Standard-Infrequent Access (Standard-IA)

- **Best for:** Data accessed less frequently but still needed quickly.
- **Examples:** Backups and disaster recovery data.
- **Availability:** 99.9%, across at least 3 Availability Zones.
- **Retrieval:** Milliseconds; retrieval fee applies.
- **Minimum storage duration:** 30 days.
- **Minimum billable object size:** 128 KB.

**Remember:** Standard-IA = less frequent access, but quick retrieval.

### 5. S3 One Zone-Infrequent Access (One Zone-IA)

- **Best for:** Infrequently accessed data that can be recreated if lost.
- **Examples:** Secondary backups or reproducible data.
- **Availability:** 99.5%, in one Availability Zone.
- **Retrieval:** Milliseconds; retrieval fee applies.
- **Minimum storage duration:** 30 days.
- **Minimum billable object size:** 128 KB.
- **Important:** It is not resilient to the physical loss of its Availability Zone.

**Remember:** One Zone-IA = infrequent access and stored in one AZ.

### 6. S3 Glacier Instant Retrieval

- **Best for:** Archive data that is rarely accessed but must be retrieved immediately when needed.
- **Examples:** Medical images and long-term media archives.
- **Availability:** 99.9%, across at least 3 Availability Zones.
- **Retrieval:** Milliseconds; retrieval fee applies.
- **Minimum storage duration:** 90 days.
- **Minimum billable object size:** 128 KB.

**Remember:** Glacier Instant = archive price with instant access.

### 7. S3 Glacier Flexible Retrieval

- **Best for:** Backup and archive data that is rarely accessed.
- **Examples:** Long-term backups and disaster recovery archives.
- **Availability:** Designed for 99.99% after objects have been restored.
- **Retrieval options:** Expedited, Standard, and Bulk. Typical retrieval times are approximately 1–5 minutes, 3–5 hours, and 5–12 hours respectively; actual times and availability depend on the retrieval option and workload.
- **Minimum storage duration:** 90 days.
- **Important:** Restore the object before accessing it.

**Remember:** Flexible = choose a retrieval speed based on urgency and cost.

### 8. S3 Glacier Deep Archive

- **Best for:** Very long-term data that is rarely accessed.
- **Examples:** Compliance records and long-term archives.
- **Availability:** Designed for 99.99% after objects have been restored.
- **Retrieval:** Usually hours; Standard retrieval can take up to 12 hours and Bulk up to 48 hours.
- **Minimum storage duration:** 180 days.
- **Important:** Restore the object before accessing it.
- **Cost:** Generally the lowest-cost S3 storage class for long-term storage.

**Remember:** Deep Archive = keep data for a long time and access it very rarely.

### Storage class comparison

| Storage class | Best for | Availability Zones | Availability | Minimum storage duration |
|---|---|---:|---:|---:|
| S3 Standard | Frequently accessed data | 3 or more | 99.99% | None |
| S3 Intelligent-Tiering | Changing or unknown access | 3 or more | 99.9% | None |
| S3 Express One Zone | Very low-latency workloads | 1 | 99.95% | None |
| S3 Standard-IA | Infrequent access, quick retrieval | 3 or more | 99.9% | 30 days |
| S3 One Zone-IA | Re-creatable, infrequent data | 1 | 99.5% | 30 days |
| S3 Glacier Instant Retrieval | Rare access, instant retrieval | 3 or more | 99.9% | 90 days |
| S3 Glacier Flexible Retrieval | Archive, minutes-to-hours retrieval | 3 or more | 99.99% after restore | 90 days |
| S3 Glacier Deep Archive | Very long-term archive | 3 or more | 99.99% after restore | 180 days |

> **Exam tip:** Availability and durability are different. Durability describes the likelihood of keeping your data safe over time. Availability describes how often the service is designed to be accessible.

## 9. Easy way to remember S3 storage classes

Think of the classes as a journey from data you use every day to data you almost never open:

1. **Standard** – use it often.
2. **Intelligent-Tiering** – let S3 decide based on usage.
3. **Express One Zone** – need very fast access in one AZ.
4. **Standard-IA** – use it rarely, but need it quickly.
5. **One Zone-IA** – use it rarely and can accept one-AZ risk.
6. **Glacier Instant Retrieval** – archive it, but retrieve immediately.
7. **Glacier Flexible Retrieval** – archive it and wait minutes or hours.
8. **Glacier Deep Archive** – archive it for a very long time.

**Quick memory line:**

> **Standard → Intelligent → Express → IA → One Zone-IA → Glacier Instant → Glacier Flexible → Deep Archive**

## 10. S3 features worth remembering

- **Versioning:** Keeps multiple versions of an object. Helps recover from accidental overwrites or deletions.
- **Lifecycle rules:** Automatically transition objects to cheaper storage classes or expire objects after a chosen period.
- **Replication:** Copies objects to another bucket. Cross-Region Replication (CRR) copies across Regions; Same-Region Replication (SRR) copies within the same Region.
- **Encryption:** Protects data at rest. S3 automatically applies server-side encryption to new uploads by default.
- **Presigned URLs:** Provide time-limited access to an object without making the entire bucket public.
- **Access Points:** Provide named endpoints with separate access policies for different applications or teams.
- **Multipart upload:** Uploads large objects in parts and can improve reliability for large uploads.

## 11. Important interview questions

**Q1. What is Amazon S3?**  
Amazon S3 is a scalable object storage service used to store and retrieve data such as images, videos, documents, backups, and logs.

**Q2. What is the difference between a bucket and an object?**  
A bucket is a container in which objects are stored. An object is the actual data, along with its key and metadata.

**Q3. Is S3 global or regional?**  
S3 is accessed as a global AWS service, but each bucket is created in a specific AWS Region.

**Q4. What is the difference between durability and availability?**  
Durability is about protecting data from loss. Availability is about how often the data can be accessed.

**Q5. What is versioning?**  
Versioning stores multiple versions of an object, helping recover previous versions after accidental overwrite or deletion.

**Q6. What is a bucket policy?**  
A bucket policy is a resource-based JSON policy attached to an S3 bucket. It controls access to the bucket and its objects.

**Q7. What is the difference between Standard-IA and One Zone-IA?**  
Standard-IA stores data across multiple Availability Zones. One Zone-IA stores data in one Availability Zone and is suitable only when the data can be recreated.

**Q8. Which storage class is suitable when the access pattern is unknown?**  
S3 Intelligent-Tiering.

**Q9. Which storage class is suitable for long-term archival at the lowest storage cost?**  
S3 Glacier Deep Archive.

**Q10. Can we host a dynamic website directly on S3?**  
No. S3 static website hosting serves static content. A dynamic application needs a backend service, such as an application running on compute services or serverless services.

**Q11. Does S3 static website hosting provide HTTPS directly?**  
No. The direct S3 website endpoint supports HTTP. Use CloudFront to serve the website over HTTPS.

**Q12. Should we enable ACLs for a new S3 bucket?**  
Usually no. AWS recommends keeping ACLs disabled and managing access with IAM and resource-based policies unless a specific use case requires ACLs.


**Revision note:** AWS console labels and service features can change. Check the official AWS documentation for the latest details before using these notes in a production environment.


---

**Dated:** 11 December 2026