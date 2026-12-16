# Exploring S3 Storage Classes and S3 Lifecycle Configuration


## 1. Exploring S3 storage classes

Amazon S3 provides different storage classes to balance storage cost, access speed, and availability. Choose a class based on how frequently you access data and how quickly you need it.

| Storage class | Best for | Key idea |
|---|---|---|
| **S3 Standard** | Frequently accessed data | Everyday storage |
| **S3 Intelligent-Tiering** | Unknown or changing access patterns | Automatically moves eligible objects between access tiers |
| **S3 Express One Zone** | Very low-latency workloads | High performance in one Availability Zone |
| **S3 Standard-IA** | Infrequently accessed data that needs quick retrieval | Multi-AZ storage; retrieval charges apply |
| **S3 One Zone-IA** | Infrequent, re-creatable data | Stored in one Availability Zone |
| **S3 Glacier Instant Retrieval** | Rarely accessed archive data that needs immediate access | Millisecond retrieval |
| **S3 Glacier Flexible Retrieval** | Archive data where minutes or hours are acceptable | Restore before access |
| **S3 Glacier Deep Archive** | Very long-term archive data | Lowest-cost S3 storage class for long-term retention; restore takes hours |

**Remember:** All S3 storage classes are designed for high durability, but availability, resilience, retrieval fees, and minimum storage durations differ.

## 2. What is S3 Lifecycle Configuration?

An **S3 Lifecycle configuration** is a set of rules that automatically manages objects during their lifetime.

For example, imagine that you upload a file today:

- Initially, you access it frequently.
- After some time, you rarely access it.
- Later, you want to archive it.
- After a few years, you no longer need it.

Instead of manually changing the storage class or deleting the object, you can create a lifecycle rule to automate these actions.

### Why use lifecycle rules?

- Reduce storage costs by moving older objects to cheaper storage classes.
- Automatically delete objects that are no longer required.
- Manage old object versions.
- Clean up incomplete multipart uploads.
- Apply storage management consistently without manual work.

## 3. Types of lifecycle actions

There are two main categories of lifecycle actions.

### A. Transition actions

A transition action moves an object from one storage class to another.

Example:

```text
S3 Standard
     |
     | After 30 days
     v
S3 Standard-IA
     |
     | After 90 days
     v
S3 Glacier Flexible Retrieval
```

This is useful when files are frequently accessed when new, but become less important as they get older.

**Remember:** Transition = change the storage class.

### B. Expiration actions

An expiration action expires objects after a specified period.

Example:

```text
Object uploaded
      |
      | After 365 days
      v
Object expires
```

**Remember:** Expiration = remove objects when they are no longer needed.

> In a bucket without versioning, expiration permanently deletes the object. In a versioning-enabled bucket, expiration normally adds a delete marker; previous versions remain until separately removed by a noncurrent-version lifecycle action.

## 4. Practical: Create an S3 Lifecycle rule

### Example scenario

Suppose you have an S3 bucket named `my-lifecycle-demo-bucket`. You want S3 to:

1. Keep new files in S3 Standard.
2. Move files to S3 Standard-IA after 30 days.
3. Move files to S3 Glacier Flexible Retrieval after 90 days.
4. Expire files after 365 days.

This is a learning example. Check that each transition is supported for the selected object size and storage class before using it in a real bucket.

### Steps to create the lifecycle rule

1. Sign in to the **AWS Management Console**.
2. Search for **S3** and open it.
3. Select **Buckets**.
4. Open the bucket where you want to configure lifecycle management.
5. Open the **Management** tab.
6. Find the **Lifecycle rules** section.
7. Select **Create lifecycle rule**.
8. Enter a lifecycle rule name, for example:

   `move-old-files-and-delete`

9. Choose the rule scope:
   - **Apply to all objects in the bucket**, or
   - Apply only to objects matching a filter, such as a prefix or object tag.

10. If you want the rule to apply only to a folder-like prefix, enter a prefix such as:

    `documents/`

11. Under **Lifecycle rule actions**, select:
    - **Transition current versions of objects between storage classes**
    - **Expire current versions of objects**

12. Configure the first transition:
    - Storage class: **S3 Standard-IA**
    - Days after object creation: **30**

13. Add another transition:
    - Storage class: **S3 Glacier Flexible Retrieval**
    - Days after object creation: **90**

14. Configure expiration:
    - Days after object creation: **365**

15. Review the rule carefully.
16. Select **Create rule**.

The lifecycle rule is now saved and enabled.

> **Important:** S3 lifecycle processing is asynchronous. An object does not necessarily change storage class or disappear at the exact moment it reaches the configured age.

## 5. Understanding lifecycle rule filters

A lifecycle rule can apply to all objects or only to a selected group of objects.

| Filter | Example | Meaning |
|---|---|---|
| Prefix | `images/` | Apply to objects whose keys start with `images/` |
| Object tag | `department=finance` | Apply to objects with the specified tag |
| Object size | Minimum or maximum size | Apply based on object size |
| Combination | Prefix + tag | Apply only when the configured filters match |

### Example bucket structure

```text
bucket/
├── images/
│   ├── photo1.jpg
│   └── photo2.jpg
├── documents/
│   ├── report.pdf
│   └── invoice.pdf
└── videos/
    └── demo.mp4
```

If the lifecycle filter is `documents/`, the rule applies only to `report.pdf` and `invoice.pdf`.

> S3 uses object key prefixes, not actual folders. The console displays prefixes in a folder-like way.

## 6. Versioning and lifecycle rules

When S3 Versioning is enabled, an object can have multiple versions.

Example:

```text
report.pdf
  ├── Version 1
  ├── Version 2
  └── Version 3 (current version)
```

Lifecycle rules can manage these versions separately.

- **Current version:** The latest version of an object.
- **Noncurrent version:** An older version replaced by a newer version.
- **Noncurrent version transition:** Moves older versions to another storage class.
- **Noncurrent version expiration:** Permanently deletes older versions after a configured period.
- **Expired object delete marker cleanup:** Removes eligible expired delete markers.

**Example:** Keep older versions for 30 days, then permanently delete them using a noncurrent-version expiration action.

> Be careful: deleting noncurrent versions is permanent. Test rules with sample data before applying them to important files.

## 7. Incomplete multipart upload cleanup

Large files can be uploaded to S3 in multiple parts. This is called **multipart upload**.

Sometimes an upload is started but never completed. The uploaded parts can continue to occupy storage.

A lifecycle rule can automatically abort incomplete multipart uploads after a chosen number of days.

Example:

- Abort incomplete multipart uploads after 7 days.

This helps avoid paying for parts that are not part of a completed object.

## 8. Important lifecycle rule considerations

- Lifecycle actions are asynchronous; they may not happen immediately.
- Some transitions have minimum storage durations and minimum billable object sizes.
- Early deletion or transition can result in minimum-duration charges.
- Not every storage class transition is supported for every object or bucket type.
- Objects smaller than 128 KB are not transitioned by default under current general lifecycle behavior, unless you configure an applicable size filter.
- S3 Intelligent-Tiering has its own automatic tiering behavior; lifecycle transitions are a separate feature.
- Objects in archive classes may need to be restored before they can be read.
- If versioning is enabled, current and noncurrent versions need separate lifecycle planning.
- Test rules with sample objects before applying them to important data.

## 9. Transition vs Expiration

| Feature | Transition | Expiration |
|---|---|---|
| Purpose | Move an object to another storage class | Expire an object or version |
| Example | Standard → Standard-IA | Expire after 365 days |
| Main benefit | Reduce storage cost for older data | Remove data no longer required |
| Does the object remain? | Yes, in another storage class | It expires; versioning affects deletion behavior |

## 10. Interview questions

**Q1. What is an S3 Lifecycle rule?**  
An S3 Lifecycle rule automatically transitions objects between storage classes or expires objects after a specified period.

**Q2. What are the two main lifecycle action types?**  
Transition actions and expiration actions.

**Q3. What is a transition action?**  
It moves an object from one S3 storage class to another, for example, from S3 Standard to S3 Standard-IA.

**Q4. What is an expiration action?**  
It expires objects or object versions after a configured period.

**Q5. Can a lifecycle rule apply to only one folder?**  
Yes. Use an object key prefix, such as `images/`, to target objects with that prefix.

**Q6. What happens when an object expires in a versioned bucket?**  
S3 generally adds a delete marker. Older versions remain until a separate noncurrent-version expiration action removes them.

**Q7. Why should we abort incomplete multipart uploads?**  
To remove uploaded parts from unfinished uploads and avoid unnecessary storage charges.

**Q8. Does a lifecycle transition happen exactly on the configured day?**  
No. S3 processes lifecycle actions asynchronously, so an action may complete after the object becomes eligible.

**Q9. What is the difference between Intelligent-Tiering and Lifecycle rules?**  
Intelligent-Tiering automatically moves eligible objects between its access tiers based on access patterns. Lifecycle rules follow the time-based or filter-based actions configured by the bucket owner.

**Q10. Why use S3 Lifecycle configuration?**  
To automate storage management, reduce costs, and remove data that is no longer required.

---

**Revision note:** AWS console labels, pricing, and lifecycle behavior can change. Check the official AWS documentation for current transition restrictions and costs before applying rules to production data.

--- 

**Dated:** 14 December 2026